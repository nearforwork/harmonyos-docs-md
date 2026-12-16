# JS对象被Native持有导致内存泄漏故障模式说明

JSVM-API允许开发者通过创建引用、作用域等方式管理JS对象的生命周期，应合理使用这些接口，避免应用运行过程中产生过大的内存峰值。本文列举了五种JSVM-API错误使用的场景，分析JS对象被Native侧引用导致内存未及时释放的问题，并通过堆快照文件展示这些场景的堆内存特征。

本文将介绍以下内容：

* [根因描述](#根因描述)
* [问题分析思路](#问题分析思路)
* [关键字](#关键字)
* [案例一：JS对象引用未删除导致内存泄漏](#案例一js对象引用未删除导致内存泄漏)
* [案例二：未正确管理引用计数导致内存泄漏](#案例二未正确管理引用计数导致内存泄漏)
* [案例三：大对象生命周期超出实际业务需要导致内存泄漏](#案例三大对象生命周期超出实际业务需要导致内存泄漏)
* [案例四：未关闭Handle Scope导致内存泄漏](#案例四未关闭handle-scope导致内存泄漏)
* [案例五：未销毁env导致内存泄漏](#案例五未销毁env导致内存泄漏)

## 根因描述

JSVM-API允许Native侧通过接口持有JS对象或其引用，辅助业务逻辑完整执行。有五种典型的使用场景，以及可能触发OOM的情况：

1. JS对象引用未删除导致内存泄漏：[OH_JSVM_CreateReference()](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/capi-jsvm-h#oh_jsvm_createreference)、[OH_JSVM_DeleteReference()](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/capi-jsvm-h#oh_jsvm_deletereference)可以让Native（如C++代码）侧引用某个JS对象，延长JS对象的生命周期， 配合完成业务逻辑。当大量引用未调用删除接口时，会引发OOM。
2. 未正确管理引用计数导致内存泄漏：[OH_JSVM_ReferenceRef()](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/capi-jsvm-h#oh_jsvm_referenceref)、[OH_JSVM_ReferenceUnref()](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/capi-jsvm-h#oh_jsvm_referenceunref)可以管理引用计数，这两个接口通常与第一点中提到的引用创建、删除接口一起使用。业务逻辑通常会在OH_JSVM_ReferenceUnref()出参返回的新计数值为零时，调用OH_JSVM_DeleteReference()删除引用关系。因此，引用计数管理出现非预期的引用值时，会导致引用未删除，引发OOM。
3. 大对象生命周期超出实际业务需要导致内存泄漏：[OH_JSVM_OpenHandleScope()](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/capi-jsvm-h#oh_jsvm_openhandlescope)、[OH_JSVM_CloseHandleScope()](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/capi-jsvm-h#oh_jsvm_closehandlescope)可以管理Native侧创建的JS对象的生命周期。当大对象生命周期超出实际业务需要，应用内存占用处于较高水平，容易引发OOM。
4. 未关闭Handle Scope导致内存泄漏：OH_JSVM_OpenHandleScope()、OH_JSVM_CloseHandleScope()未成对调用，JS对象的生命周期和内存占用与开发者预期不符，容易引发OOM。
5. 未销毁env导致内存泄漏：[OH_JSVM_CreateEnv()](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/capi-jsvm-h#oh_jsvm_createenv)、[OH_JSVM_DestroyEnv()](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/capi-jsvm-h#oh_jsvm_destroyenv)可以管理用于执行JS代码的上下文结构（简称env），env中会存放生命周期较长的对象，包含虚拟机本身的各种方法，以及JS源码创建的Global对象。当env中包含大量Global对象，且未销毁时，会引发OOM。

## 问题分析思路

1. 获取问题场景的Heap Snapshot，使用Chrome浏览器的DevTools展示各类JS对象在内存中的占比。
2. 将内存占比从高到低排序，关注Global handles、Handle scope、NativeContext的内存占用。
3. 开发者可结合源码，逐对象分析内存占用的合理性，找到引发OOM的对象。

## 关键字

在Heap Snapshot引用链中找到以下关键字：

* Global handles：C++代码为了长期保留一个JS对象的引用而创建的持久化句柄，在生成Heap Snapshot时归入Global handles。
* Handle scope：Handle scope本身不是具体的JS对象，它可以抽象为作用域的概念。在Heap Snapshot文件中，Handle scope下面挂着的JS对象是在当前Handle scope范围内创建的JS对象，这些对象会随着Handle scope的销毁被释放。
* NativeContext：可将其理解为独立的JS运行沙盒，global_object展示了它所包含的JS Global对象。
* global_object：JSVM-API创建的env下包含的Global对象，在生成Heap Snapshot时归入global_object。

## 案例一：JS对象引用未删除导致内存泄漏

以下为负向用例，用于说明JS对象引用使用完成后未删除导致的内存泄漏。该用例首先调用[OH_JSVM_CreateArray()](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/capi-jsvm-h#oh_jsvm_createarray)在当前作用域创建数组对象，随后调用OH_JSVM_CreateReference()创建数组对象的引用，并注释掉了对OH_JSVM_DeleteReference()的调用，最后调用OH_JSVM_CloseHandleScope()关闭当前作用域。由于对象引用未被删除，其引用的数组对象也无法随作用域关闭而回收，最终导致内存泄漏。

```cpp
static int32_t TestJsvmReference()
{
    OH_LOG_INFO(LOG_APP, "TestJsvmReference");
    JSVM_InitOptions initOptions = {0};
    JSVM_VM vm;
    JSVM_Env env = nullptr;
    JSVM_VMScope vmScope;
    JSVM_EnvScope envScope;
    JSVM_HandleScope handleScope;

    // Initialize the JS engine instance.
    if (g_aa == 0) {
        g_aa++;
        Check(OH_JSVM_Init(&initOptions));
    }

    // Prepare the JSVM environment.
    Check(OH_JSVM_CreateVM(nullptr, &vm));
    Check(OH_JSVM_OpenVMScope(vm, &vmScope));
    Check(OH_JSVM_CreateEnv(vm, sizeof(descriptor) / sizeof(descriptor[0]), descriptor, &env));
    CheckRet(OH_JSVM_OpenEnvScope(env, &envScope), env);
    CheckRet(OH_JSVM_OpenHandleScope(env, &handleScope), env);

    // Create a JS array object and fill its elements.
    JSVM_Value array = nullptr;
    const size_t arrayLength = 1024;
    OH_JSVM_CreateArray(env, &array);
    for (int i = 0; i < arrayLength; i++) {
        char newStr[] = "AABBCCDDEEFFGGHHIIJJKKLLMMNNOOPPQQIISSTTUUVVWWXXYYZZ"
                        "AABBCCDDEEFFGGHHIIJJKKLLMMNNOOPPQQIISSTTUUVVWWXXYYZZ"
                        "AABBCCDDEEFFGGHHIIJJKKLLMMNNOOPPQQIISSTTUUVVWWXXYYZZ";
        JSVM_Value string = nullptr;
        CheckRet(OH_JSVM_CreateStringUtf8(env, newStr, JSVM_AUTO_LENGTH, &string), env);
        CheckRet(OH_JSVM_SetElement(env, array, i, string), env);
    }

    // Create a reference to the array object.
    JSVM_Ref ref;
    uint32_t refCountInit = 2;
    OH_JSVM_CreateReference(env, array, refCountInit, &ref);

    // In principle, when the usage of an object reference ends, it is necessary to call the
    // OH_JSVM_DeleteReference(env, ref) interface to delete the reference, ensuring that the memory occupied by the
    // reference and the referenced object can be properly released. Here, we deliberately omit calling the
    // OH_JSVM_DeleteReference(env, ref) interface to observe the heap memory situation.

    // Destroy the JSVM environment.
    CheckRet(OH_JSVM_CloseHandleScope(env, handleScope), env);

    // Export the JS heap memory in Heap Snapshot format.
    JSVM_CallbackInfo info;
    HeapMgmtTest(env, info);

    CheckRet(OH_JSVM_CloseEnvScope(env, envScope), env);
    Check(OH_JSVM_DestroyEnv(env));
    Check(OH_JSVM_CloseVMScope(vm, vmScope));
    Check(OH_JSVM_DestroyVM(vm));
    return 0;
}

static napi_value RunTestJsvmReference([[maybe_unused]] napi_env env, [[maybe_unused]] napi_callback_info info)
{
    TestJsvmReference();
    return nullptr;
}
```

[HeapMgmtTest()](https://gitcode.com/HarmonyOS_Samples/BestPracticeSnippets/blob/master/Jsvm/entry/src/main/cpp/napi_init.cpp#L78-L110)函数封装了[OH_JSVM_TakeHeapSnapshot()](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/capi-jsvm-h#oh_jsvm_takeheapsnapshot)的调用细节。作用域关闭后，调用HeapMgmtTest()函数导出堆内存快照，开发者可通过分析该快照了解对象引用在堆内存快照上的特征，以辅助分析类似问题场景。

### 分析思路

获取问题场景中Heap Snapshot的方法已在[堆内存快照](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-overview-of-jsvm-oom-fault-modes#堆内存快照)章节中介绍，本节介绍通过Chrome浏览器DevTools分析Heap Snapshot文件的流程。

1. 打开Chrome浏览器，按F12打开DevTools。

2. 在Memory页中，单击Load profile，上传内存快照文件，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/xEToeseeSH6MoRETW8il6g/zh-cn_image_0000002807782888.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=74EC390BA32EB4E193E143E5A3771021C20D57258518D55BB1EBBDA18C45B99B)

3. 打开后，默认显示Summary视图（按对象构造函数分组），按Retained size从大到小排序，可见68%的内存分布在Array对象中，Array中包含大量字符串元素，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/GxcF6PqXRQa444_YivrFuA/zh-cn_image_0000002835662889.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=F323EC4A5D1F42A7EE456C2FDDB4A4443A86C27CE39C518840BA97956414FFB8)

4. 切换至Containment视图（按引用关系追溯），按Retained size从大到小排序，依次展开Retained size最大的节点，直至无法进一步细分，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/46a-XV4RQeiiYlJwu4xHog/zh-cn_image_0000002835942891.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=34C5CBCAAFAEA94498FBDDE51170462C9E6D11971032901728E245483EC5A4A4)

可见大量内存被Global handles引用，这是Native侧对JS对象的引用。

5. 结合内存快照中给出的对象类型以及其他信息，找到OH_JSVM_CreateReference()调用点，并梳理其对应的OH_JSVM_DeleteReference()是否正确执行。

### 预防建议

引用的管理与Native代码结合，注意引用创建、删除是否成对出现。

## 案例二：未正确管理引用计数导致内存泄漏

以下为负向用例，用于说明未正确管理引用计数导致的内存泄漏。该用例依次调用OH_JSVM_CreateArray()创建数组对象、OH_JSVM_CreateReference()创建数组对象引用、两次OH_JSVM_ReferenceRef()将引用计数增加2、一次OH_JSVM_ReferenceUnref()将引用计数减少1。由于引用计数与创建引用的初始值时不一致，OH_JSVM_DeleteReference()未被调用，导致内存泄漏。

```cpp
static int32_t TestJsvmReferenceRef()
{
    OH_LOG_INFO(LOG_APP, "TestJsvmReferenceRef");
    JSVM_InitOptions initOptions = {0};
    JSVM_VM vm;
    JSVM_Env env = nullptr;
    JSVM_VMScope vmScope;
    JSVM_EnvScope envScope;
    JSVM_HandleScope handleScope;

    // Initialize the JS engine instance.
    if (g_aa == 0) {
        g_aa++;
        Check(OH_JSVM_Init(&initOptions));
    }

    // Prepare the JSVM environment.
    Check(OH_JSVM_CreateVM(nullptr, &vm));
    Check(OH_JSVM_OpenVMScope(vm, &vmScope));
    Check(OH_JSVM_CreateEnv(vm, sizeof(descriptor) / sizeof(descriptor[0]), descriptor, &env));
    CheckRet(OH_JSVM_OpenEnvScope(env, &envScope), env);
    CheckRet(OH_JSVM_OpenHandleScope(env, &handleScope), env);

    // Create a JS array object and fill its elements.
    JSVM_Value array = nullptr;
    const size_t arrayLength = 1024;
    OH_JSVM_CreateArray(env, &array);
    for (int i = 0; i < arrayLength; i++) {
        char newStr[] = "AABBCCDDEEFFGGHHIIJJKKLLMMNNOOPPQQIISSTTUUVVWWXXYYZZ"
                        "AABBCCDDEEFFGGHHIIJJKKLLMMNNOOPPQQIISSTTUUVVWWXXYYZZ"
                        "AABBCCDDEEFFGGHHIIJJKKLLMMNNOOPPQQIISSTTUUVVWWXXYYZZ";
        JSVM_Value string = nullptr;
        CheckRet(OH_JSVM_CreateStringUtf8(env, newStr, JSVM_AUTO_LENGTH, &string), env);
        CheckRet(OH_JSVM_SetElement(env, array, i, string), env);
    }

    // Create a reference to the array object.
    JSVM_Ref ref;
    uint32_t refCountInit = 2;
    OH_JSVM_CreateReference(env, array, refCountInit, &ref);

    uint32_t refCount;
    // Increase the reference count using OH_JSVM_ReferenceRef.
    OH_JSVM_ReferenceRef(env, ref, &refCount);
    OH_JSVM_ReferenceRef(env, ref, &refCount);
    // Decrease the reference count using OH_JSVM_ReferenceUnref.
    OH_JSVM_ReferenceUnref(env, ref, &refCount);
    // Because OH_JSVM_ReferenceUnref was called one less time, the reference count differs from its initial value when
    // the reference was created. As a result, the following condition is not met, and the OH_JSVM_DeleteReference
    // interface is never called.
    if (refCount == refCountInit) {
        OH_JSVM_DeleteReference(env, ref);
    }

    // Destroy the JSVM environment.
    CheckRet(OH_JSVM_CloseHandleScope(env, handleScope), env);

    // Export the JS heap memory in Heap Snapshot format.
    JSVM_CallbackInfo info;
    HeapMgmtTest(env, info);

    CheckRet(OH_JSVM_CloseEnvScope(env, envScope), env);
    Check(OH_JSVM_DestroyEnv(env));
    Check(OH_JSVM_CloseVMScope(vm, vmScope));
    Check(OH_JSVM_DestroyVM(vm));
    return 0;
}

static napi_value RunTestJsvmReferenceRef([[maybe_unused]] napi_env env, [[maybe_unused]] napi_callback_info info)
{
    TestJsvmReferenceRef();
    return nullptr;
}
```

HeapMgmtTest()函数封装了OH_JSVM_TakeHeapSnapshot()的调用细节。在作用域关闭后，调用HeapMgmtTest()函数导出堆内存快照，开发者可通过分析该快照了解对象引用在堆内存快照中的特征，以辅助分析类似问题。

### 分析思路

获取问题场景中Heap Snapshot的方法已在[堆内存快照](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-overview-of-jsvm-oom-fault-modes#堆内存快照)章节中介绍，本节介绍通过Chrome浏览器DevTools分析Heap Snapshot文件的流程。

1. 打开Chrome浏览器，按F12打开DevTools。

2. 在Memory页中，单击Load profile，上传内存快照文件，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/u8T3lv3NRj6-NRoWxpRX0A/zh-cn_image_0000002807782888.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=5752A66D8D9F7C3B99E50804FF96506C7C1EDCA77D6E997D1F34FFB161FFBC67)

3. 打开后，默认显示Summary视图（按对象构造函数分组），按Retained size从大到小排序，可见68%的内存分布在Array对象中，Array中包含大量的字符串元素，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/j-UWno27TgKbbizXHoVyDg/zh-cn_image_0000002807502898.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=53B18B350701B69B98E962880F79592F81B7E1C53F2FBEE922AB655B65F6F275)

4. 切换至Containment视图（按引用关系追溯），按Retained size从大到小排序，依次展开Retained size最大的节点，直至无法进一步细分，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/BFunJfDyRqGUxXCyT0j-hQ/zh-cn_image_0000002807782890.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED2DEDDFFFC1F48886D13B5884C7A71AA80B38B17D9164BC1FCEDA043DA1EAD2)

可见大量内存被Global handles引用，通常情况下这是Native侧对JS对象的引用。

5. 结合内存快照中给出的对象类型以及其他信息，走读代码，找到OH_JSVM_CreateReference()对应的JSVM_Ref对象，在业务代码上下文中梳理对该JSVM_Ref对象引用计数的管理，即OH_JSVM_ReferenceRef()、OH_JSVM_ReferenceUnref()是否成对出现。

### 预防建议

引用管理在Native侧代码应用较多，需注意引用的创建与删除及引用计数的管理逻辑，在多线程场景下需注意数据竞争导致引用计数出现非预期的情况。

## 案例三：大对象生命周期超出实际业务需要导致内存泄漏

以下为负向用例，用于说明大对象生命周期超出业务需求导致的内存泄漏。该用例调用OH_JSVM_OpenHandleScope()构建管理JS对象的作用域，随后使用花括号构建C++作用域，在C++作用域内调用OH_JSVM_CreateArray()创建数组对象。由于C++语法限制，该数组对象仅在花括号内可用，但其生命周期与管理JS对象的作用域一致。因此，在右花括号至OH_JSVM_CloseHandleScope()接口调用之间，数组对象占用的内存即为泄漏。该用例借助花括号语法凸显问题关键，在实际业务场景中，开发者应注意大对象生命周期管理，尽可能早地释放大对象。

```cpp
static int32_t TestJsvmHandleScopeEscape()
{
    OH_LOG_INFO(LOG_APP, "TestJsvmHandleScopeEscape");
    JSVM_InitOptions initOptions = {0};
    JSVM_VM vm;
    JSVM_Env env = nullptr;
    JSVM_VMScope vmScope;
    JSVM_EnvScope envScope;
    JSVM_HandleScope handleScope;

    // Initialize the JS engine instance.
    if (g_aa == 0) {
        g_aa++;
        Check(OH_JSVM_Init(&initOptions));
    }

    // Prepare the JSVM environment.
    Check(OH_JSVM_CreateVM(nullptr, &vm));
    Check(OH_JSVM_OpenVMScope(vm, &vmScope));
    Check(OH_JSVM_CreateEnv(vm, sizeof(descriptor) / sizeof(descriptor[0]), descriptor, &env));
    CheckRet(OH_JSVM_OpenEnvScope(env, &envScope), env);

    // Create the outer Handle Scope.
    CheckRet(OH_JSVM_OpenHandleScope(env, &handleScope), env);
    {
        // Due to business logic requirements, a large array object needs to be created here. In principle, this large
        // array object requires an independent Handle Scope to precisely manage its lifecycle and avoid prolonged
        // memory occupation.
        JSVM_Value array = nullptr;
        const size_t arrayLength = 1024;
        // Because the inner Handle Scope was not created,
        // the lifecycle of the large array object is bound to the outer Handle Scope.
        OH_JSVM_CreateArray(env, &array);
        for (int i = 0; i < arrayLength; i++) {
            char newStr[] = "AABBCCDDEEFFGGHHIIJJKKLLMMNNOOPPQQIISSTTUUVVWWXXYYZZ"
                            "AABBCCDDEEFFGGHHIIJJKKLLMMNNOOPPQQIISSTTUUVVWWXXYYZZ"
                            "AABBCCDDEEFFGGHHIIJJKKLLMMNNOOPPQQIISSTTUUVVWWXXYYZZ";
            JSVM_Value string = nullptr;
            CheckRet(OH_JSVM_CreateStringUtf8(env, newStr, JSVM_AUTO_LENGTH, &string), env);
            CheckRet(OH_JSVM_SetElement(env, array, i, string), env);
        }
    }
    // Outside the scope, the array object cannot be used, but the memory it occupies is still not released.

    // Export the JS heap memory in Heap Snapshot format.
    JSVM_CallbackInfo info;
    HeapMgmtTest(env, info);

    // Destroy the JSVM environment.
    CheckRet(OH_JSVM_CloseHandleScope(env, handleScope), env);
    CheckRet(OH_JSVM_CloseEnvScope(env, envScope), env);
    Check(OH_JSVM_DestroyEnv(env));
    Check(OH_JSVM_CloseVMScope(vm, vmScope));
    Check(OH_JSVM_DestroyVM(vm));
    return 0;
}

static napi_value RunTestJsvmHandleScopeEscape([[maybe_unused]] napi_env env, [[maybe_unused]] napi_callback_info info)
{
    TestJsvmHandleScopeEscape();
    return nullptr;
}
```

HeapMgmtTest()函数封装了OH_JSVM_TakeHeapSnapshot()的调用细节。在右花括号至OH_JSVM_CloseHandleScope()接口调用之间，调用HeapMgmtTest()函数导出堆内存快照，开发者可分析该快照，了解作用域中JS对象在堆内存快照中的特征，以辅助分析相关问题场景。

### 分析思路

获取问题场景中Heap Snapshot的方法已在[堆内存快照](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-overview-of-jsvm-oom-fault-modes#堆内存快照)章节中介绍，本节介绍通过Chrome浏览器DevTools分析Heap Snapshot文件的流程。

1. 打开Chrome浏览器，按下F12打开DevTools。

2. 在Memory页中，单击Load profile，上传内存快照文件，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/awUOTtX8TF2yp_PVitQqxQ/zh-cn_image_0000002807782888.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F55B16595538BC302DE71D5A67F0244B5BF8B8520616B4A16134943DF518BAA)

3. 打开后，默认显示Summary视图（按对象构造函数分组），按Retained size从大到小排序，可见66%的内存分布在(string)类对象中，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/5LP1mT8MRLuUJWOPUtq95w/zh-cn_image_0000002835662891.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D41E1E3C927DAEBDEBDF19A7669284E16F753709C0C7FEA73776D6ACDBC0A7B)

4. 切换至Containment视图（按引用关系追溯），按Retained size从大到小排序，依次展开Retained size最大的节点，直到无法进一步拆解，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/RtH3ELbgR0Sl0mlszbHNAg/zh-cn_image_0000002835942893.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=E310750F25B76CE19A94C7FFE7C27DE21BEFBA1968495764C0D0B3D8AC1E9AC8)

可见大部分内存被Handle scopes引用，这是创建在作用域内的JS对象。

5. 结合内存快照中给出的对象类型以及其他信息，走读代码，结合业务上下文，找到该大对象创建的位置。

### 预防建议

大对象在符合业务需求的前提下应尽可能早地释放。

## 案例四：未关闭Handle Scope导致内存泄漏

以下为负向用例，用于说明未关闭Handle Scope导致的内存泄漏。该用例两次调用OH_JSVM_OpenHandleScope()构建出内外两层Handle Scope，并在内层Handle Scope中调用OH_JSVM_CreateArray()创建数组对象。该用例注释了内层Handle Scope的OH_JSVM_CloseHandleScope()调用，导致数组对象的生命周期从注释处延长到下一个OH_JSVM_CloseHandleScope()调用之前。在此期间，数组对象所占据的内存属于泄漏。

```cpp
static int32_t TestJsvmUnUseCloseHandleScope()
{
    OH_LOG_INFO(LOG_APP, "TestJsvmUnUseCloseHandleScope");
    JSVM_InitOptions initOptions = {0};
    JSVM_VM vm;
    JSVM_Env env = nullptr;
    JSVM_VMScope vmScope;
    JSVM_EnvScope envScope;
    JSVM_HandleScope handleScope;

    // Initialize the JS engine instance.
    if (g_aa == 0) {
        g_aa++;
        Check(OH_JSVM_Init(&initOptions));
    }

    // Prepare the JSVM environment.
    Check(OH_JSVM_CreateVM(nullptr, &vm));
    Check(OH_JSVM_OpenVMScope(vm, &vmScope));
    Check(OH_JSVM_CreateEnv(vm, sizeof(descriptor) / sizeof(descriptor[0]), descriptor, &env));
    CheckRet(OH_JSVM_OpenEnvScope(env, &envScope), env);

    // Create the outer Handle Scope.
    CheckRet(OH_JSVM_OpenHandleScope(env, &handleScope), env);
    {
        // Due to business logic requirements, a large array object needs to be created here, and an independent Handle
        // Scope should be constructed to precisely manage its lifecycle, avoiding prolonged memory occupation.
        CheckRet(OH_JSVM_OpenHandleScope(env, &handleScope), env);
        JSVM_Value array = nullptr;
        const size_t arrayLength = 1024;
        // The lifecycle of the array object is bound to the inner Handle Scope.
        OH_JSVM_CreateArray(env, &array);
        for (int i = 0; i < arrayLength; i++) {
            char newStr[] = "AABBCCDDEEFFGGHHIIJJKKLLMMNNOOPPQQIISSTTUUVVWWXXYYZZ"
                            "AABBCCDDEEFFGGHHIIJJKKLLMMNNOOPPQQIISSTTUUVVWWXXYYZZ"
                            "AABBCCDDEEFFGGHHIIJJKKLLMMNNOOPPQQIISSTTUUVVWWXXYYZZ";
            JSVM_Value string = nullptr;
            CheckRet(OH_JSVM_CreateStringUtf8(env, newStr, JSVM_AUTO_LENGTH, &string), env);
            CheckRet(OH_JSVM_SetElement(env, array, i, string), env);
        }
        // The OH_JSVM_CloseHandleScope interface was not called to close the inner Handle Scope,
        // so the large array object remains alive.
    }

    // Export the JS heap memory in Heap Snapshot format.
    JSVM_CallbackInfo info;
    HeapMgmtTest(env, info);

    // Destroy the JSVM environment.
    CheckRet(OH_JSVM_CloseHandleScope(env, handleScope), env);
    CheckRet(OH_JSVM_CloseEnvScope(env, envScope), env);
    Check(OH_JSVM_DestroyEnv(env));
    Check(OH_JSVM_CloseVMScope(vm, vmScope));
    Check(OH_JSVM_DestroyVM(vm));
    return 0;
}

static napi_value RunTestJsvmUnUseCloseHandleScope([[maybe_unused]] napi_env env,
                                                   [[maybe_unused]] napi_callback_info info)
{
    TestJsvmUnUseCloseHandleScope();
    return nullptr;
}
```

HeapMgmtTest()函数封装了OH_JSVM_TakeHeapSnapshot()的调用细节。在右花括号到OH_JSVM_CloseHandleScope()接口调用之间，调用HeapMgmtTest()函数导出堆内存快照，开发者可通过分析该快照了解JS对象作用域中的对象在堆内存快照上的特征，以辅助分析类似问题场景。

### 分析思路

获取问题场景中Heap Snapshot的方法已在[堆内存快照](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-overview-of-jsvm-oom-fault-modes#堆内存快照)章节中介绍，本节介绍通过Chrome浏览器DevTools分析Heap Snapshot文件的流程。

1. 打开Chrome浏览器，按下F12打开DevTools。

2. 在Memory页中，单击Load profile，上传内存快照文件，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/G0vsZAEFQW6xC87XKsPlmw/zh-cn_image_0000002807782888.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6240D69ED4DA7379603D77ED54DE7D75439340583BB2EFD563F20A980CBD555)

3. 打开后，默认显示Summary视图（按对象构造函数分组），按Retained size从大到小排序，可见66%的内存分布在(string)类对象中，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/AClf786xTdChRwDqvIJKoA/zh-cn_image_0000002807502900.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=C776AD1D5999B7CF020D40749D56D430FCDC7DBB05241284F0917CA0CA00312B)

4. 切换至Containment视图（按引用关系追溯），按Retained size从大到小排序，依次展开Retained size最大的节点，直至无法进一步细分，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/GTRlzPzsQYaM7pX0pfgU_Q/zh-cn_image_0000002807782892.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A7DBDA41EB93342C9CF34EB1FD5B9B270AEB87A419A1757DD5C6F45B8F91E9B)

可见大量内存被Handle scopes引用，这些是创建在作用域内的JS对象。

5. 结合内存快照中给出的对象类型以及其他信息，走读代码，结合业务上下文，找到这个大对象创建的位置，并检查对象所在作用域的OH_JSVM_OpenHandleScope()、OH_JSVM_CloseHandleScope()是否成对出现，OH_JSVM_CloseHandleScope()是否有被执行。

### 预防建议

要确保OH_JSVM_OpenHandleScope()、OH_JSVM_CloseHandleScope()成对出现，正确管理Handle Scope。

## 案例五：未销毁env导致内存泄漏

以下为负向用例，用于说明未销毁env导致的内存泄漏。该用例调用JSVM-API构建JS代码执行环境，随后执行JS代码创建全局对象largeArray。JS代码执行完毕后调用JSVM-API销毁JS代码执行环境，在销毁环境的过程中，注释OH_JSVM_DestroyEnv()调用，env被保留。因此，挂载在env中的全局变量也不会被回收，导致内存泄漏。

```cpp
const char *SRC_CALL_NATIVE_UN_USE_DESTROY_ENV = R"JS(
    var largeArray = new Array(1024 * 1024 * 20).fill(0);
)JS";

static int32_t TestJsvmUnUseDestroyEnv()
{
    OH_LOG_INFO(LOG_APP, "TestJsvmUnUseDestroyEnv");
    JSVM_InitOptions initOptions = {0};
    JSVM_VM vm;
    JSVM_Env env = nullptr;
    JSVM_VMScope vmScope;
    JSVM_EnvScope envScope;
    JSVM_HandleScope handleScope;
    JSVM_Value result;

    // Initialize the JS engine instance.
    if (g_aa == 0) {
        g_aa++;
        Check(OH_JSVM_Init(&initOptions));
    }

    // Prepare the JSVM environment.
    Check(OH_JSVM_CreateVM(nullptr, &vm));
    Check(OH_JSVM_OpenVMScope(vm, &vmScope));
    Check(OH_JSVM_CreateEnv(vm, sizeof(descriptor) / sizeof(descriptor[0]), descriptor, &env));
    CheckRet(OH_JSVM_OpenEnvScope(env, &envScope), env);
    CheckRet(OH_JSVM_OpenHandleScope(env, &handleScope), env);

    // Execute JS code, which will create global variables. The lifecycle of these global variables is bound to the env.
    JSVM_Script script;
    JSVM_Value jsSrc;
    CheckRet(OH_JSVM_CreateStringUtf8(env, SRC_CALL_NATIVE_UN_USE_DESTROY_ENV, JSVM_AUTO_LENGTH, &jsSrc), env);
    JSVM_Status status = OH_JSVM_CompileScript(env, jsSrc, nullptr, 0, true, nullptr, &script);
    if (status != JSVM_OK) {
        OH_LOG_INFO(LOG_APP, "JSVM OOM Test: UnUseDestroyEnv compile failed");
    } else {
        OH_LOG_INFO(LOG_APP, "JSVM OOM Test: UnUseDestroyEnv compile success: ret is %{public}d", status);
    }
    Check(OH_JSVM_RunScript(env, script, &result));

    // Destroy the JSVM environment.
    CheckRet(OH_JSVM_CloseHandleScope(env, handleScope), env);
    CheckRet(OH_JSVM_CloseEnvScope(env, envScope), env);
    // Without calling OH_JSVM_DestroyEnv to destroy the env, the global variables bound to the env remain alive.

    // Export the JS heap memory in Heap Snapshot format.
    JSVM_CallbackInfo info;
    HeapMgmtTest(env, info);

    Check(OH_JSVM_CloseVMScope(vm, vmScope));
    Check(OH_JSVM_DestroyVM(vm));
    return 0;
}

static napi_value RunTestJsvmUnUseDestroyEnv([[maybe_unused]] napi_env env, [[maybe_unused]] napi_callback_info info)
{
    TestJsvmUnUseDestroyEnv();
    return nullptr;
}
```

HeapMgmtTest()函数封装了OH_JSVM_TakeHeapSnapshot()的调用细节。在OH_JSVM_DestroyEnv()注释点到[OH_JSVM_CloseVMScope()](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/capi-jsvm-h#oh_jsvm_closevmscope)接口调用之间，调用HeapMgmtTest()函数导出堆内存快照，开发者可通过分析该快照，了解JS全局对象在堆内存快照上的特征，以辅助分析类似问题场景。

### 分析思路

获取问题场景中Heap Snapshot的方法已在[堆内存快照](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-overview-of-jsvm-oom-fault-modes#堆内存快照)章节中介绍，本节介绍通过Chrome浏览器DevTools分析Heap Snapshot文件的流程。

1. 打开Chrome浏览器，按下F12打开DevTools。

2. 在Memory页中，单击Load profile，上传内存快照文件，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/89O5ZpBmTMqMRxSKnIUTIg/zh-cn_image_0000002807782888.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEB429D5E769C1A4426224F310B6F47724D4F5FD7DBBE949C9671C12723B2886)

3. 打开后，默认显示Summary视图（按对象构造函数分组），按Retained size从大到小排序，可见100%的内存分布在global_object中，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/eLLJR8iDReyfp3k2Xn9_Wg/zh-cn_image_0000002835662893.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=284161D4D597ADF34A1F677957ED68A941AD16B86B573BF1D477DAC4B357093F)

4. 切换至Containment视图（按引用关系追溯），按Retained size从大到小排序，依次展开Retained size最大的节点，直至无法进一步细分，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/bxVH0t8oQ7KUcxTQU3_Szg/zh-cn_image_0000002835942895.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=8271A7821F8D8D06FFD040C95D33DD42BE244A29F70EA478DC86766B803FFEB5)

可见大量内存被global_object引用，内存占用集中在全局对象。

5. 结合内存快照中给出的对象类型以及其他信息，走读代码，找到这个全局对象对应的上下文环境，检查OH_JSVM_CreateEnv()、OH_JSVM_DestroyEnv()是否成对出现，OH_JSVM_DestroyEnv()是否有被执行。

### 预防建议

要确保OH_JSVM_CreateEnv()、OH_JSVM_DestroyEnv()成对出现，正确管理env。

