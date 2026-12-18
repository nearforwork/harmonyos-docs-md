# 开发态快速定位Native泄漏

## 概述

Native内存泄漏是指在C/C++层（通过NDK或系统底层）分配的内存，由于未正确释放而导致的泄漏。本文将通过高频泄漏场景和Native内存泄漏分析案例，帮助开发者快速定位应用中的Native内存泄漏问题。

## 常见泄漏场景

**Native自身异常导致泄漏**

* 基础对象泄漏：使用malloc/new等手动分配堆内存后，因未调用free/delete、提前返回或指针丢失，导致内存无法回收。

* 循环引用：多个shared_ptr或sptr之间相互持有形成环，导致引用计数无法归零，无法自动析构。

* 生命周期管理不当：通过系统接口申请的原生资源（如文件句柄、NativeWindow、相机会话、编解码器等）在使用完毕后未调用资源对应的释放接口，造成内核或系统服务资源泄漏。

* 过量缓存：为提升性能引入缓存，但未设上限或淘汰策略有缺陷，造成缓存内容持续增长，内存被长期无效占用。

* 业务过载（消费不及时）：生产者持续产生数据，而消费者因逻辑错误、阻塞或处理能力不足停止消费，导致缓冲队列无限积压，内存急剧膨胀。

* 业务过载（资源消耗极大）：业务一次性申请超大块内存，或同时持有多个高消耗资源（如高分辨率解码、模型纹理），超出设备可用内存上限。

**ArkTS引用导致Native泄漏**

* 跨语言导致泄漏：ArkTS对象通过NAPI持有Native对象，因Finalizer缺失、未实现或GC不可达导致Native对象永远无法释放。

## 标准化排查流程

主要有以下两种排查Native泄漏的方式：使用Native Leaks分析和使用Native Heap分析。

* Native Leaks适合检测明确的内存泄漏点（如基础对象泄漏等），可以直接定位到代码位置。部分场景可能检测不到泄漏点。
* Native Heap适合检测复杂泄漏模式（如生命周期管理不当，过量缓存等），需结合调用栈和业务场景分析。

建议优先使用Native Leaks分析，如未检测到泄漏点，则使用Native Heap结合调用栈进行分析。

### 使用Native Leaks分析

1. 复现与日志获取：使用DevEco Studio Profiler的Allocation模板关闭统计模式录制泄漏场景，重复操作多次以复现疑似泄漏问题。
2. 分析泄漏对象：在Native Leaks泳道中定位异常存活的对象。
   * Native Leaks泳道检测到泄漏点：点击查看泄漏对象，分析泄漏对象的调用栈。
   * Native Leaks泳道未检测到泄漏点：参考使用Native Heap分析。
3. 分析调用栈：根据泄漏对象的调用栈，跳转至对应代码调用函数，锁定异常调用点。
4. 代码审查：结合调用栈，梳理相关代码中的内存持有逻辑，定位泄漏根因。
   * 业务逻辑无异常：则为ArkTS引用导致Native泄漏，参考[ArkTS内存泄漏分析案例](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-arkts-leak-in-develop#arkts内存泄漏分析案例)。
   * 业务逻辑存在异常：修改相关代码。
5. 修复与验证：修改代码后，重复步骤1～2，确认原异常对象不再存活，内存恢复正常且无新增泄漏。

### 使用Native Heap分析

1. 复现与日志获取：使用DevEco Profiler的Allocation模板开启统计模式录制泄漏场景，重复多次操作疑似泄漏场景复现问题。

2. 识别泄漏点：点击Native Heap泳道，在下方详情Call Tree标签页中选择Created & Existing，查看内存占比较高的调用栈。

3. 分析调用栈：优先在调用栈信息中寻找占比较高且与业务代码强相关的Symbol Name，即Category中为亮色。根据调用栈分析相关代码（双击跳转源码），排查内存未释放原因。

4. 代码审查：结合调用栈，梳理相关代码中的内存持有逻辑，定位泄漏根因。

   * 业务逻辑无异常：则为ArkTS引用导致Native泄漏，参考[ArkTS内存泄漏分析案例](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-arkts-leak-in-develop#arkts内存泄漏分析案例)。
   * 业务逻辑存在异常：修改相关代码。
5. 修复与验证：修改代码后，重复步骤1～2，确认内存曲线回归平稳。

分析整体流程图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/p5cX3EsUTZWRGlj8mATDgg/zh-cn_image_0000002838671143.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB96C1B1B6AB4500FF4C7B551F0BD4D7C542281836A46F15B3278A3155115AA1)

## Native内存泄漏分析案例

### 使用Native Leaks分析

**案例背景**

**现象**：本案例中，有个场景存在内存泄漏：多次反复操作，应用内存占用持续上涨。

**初步判断**：使用Allocation统计模式录制内存上涨过程，观察Memory泳道中的Native Heap曲线，呈现出典型的"阶梯式增长"，确认存在Native内存泄漏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/FcD5FBN3SYGju-sjEQjQxw/zh-cn_image_0000002838671147.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=82186C1F70FAA9BBE32F02A6F07C0F81A608370E6FDDF20AD27770F7318CEAAB)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/9I3RoB8ESbKEbLtnOmmbtg/zh-cn_image_0000002810551220.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAC21E8DF7F0C8F1CAC26F975A6D2910F2C43319597052E707983D6D503C6990)

**分析流程**

**步骤1：通过Native Leaks录制泄漏内存对象**

1. 基于DevEco Studio Profiler插件的Allocation模板分析堆内存分配、释放的信息，memory mapping信息，调用栈信息。这些信息中包括已释放内存和未释放内存。操作步骤如下：启动应用进程，选择Profiler工具 → 选择设备与应用进程 → 选择Allocation模板 → 创建Session → 配置录制选项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/0vQH4AXAR4u5MhZBFbNEqw/zh-cn_image_0000002838551123.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA14947FC6C056A1401E3C7F0AA7AADF3BF8AB3D786FF3CC9033F2A9CE349C0C)
2. 录制Native Leaks需要关闭统计模式，同时开启录制异步栈（便于追溯到业务代码）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/Dz5ozE2IQo2-H0BUQHUzAw/zh-cn_image_0000002810391206.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=E870C7E3BD084338C09E9DA4A319D516F3104B3696347DF7CFEBFE9E04D6C04C)
3. 点击按钮启动录制并复现问题场景。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/TDC9RKStSxSvo9v6KpTO4A/zh-cn_image_0000002810551212.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6EA30D43FBB008B6B139654E0E0E2F48F8E7CAF7D38F64EED7757E43A511A26)

**步骤2：查看泄漏对象**

1. 查看Native Leaks泳道，泳道中"X"表示检测点存在泄漏对象。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/NwYYzSmfRVCg6ovP9ftKpg/zh-cn_image_0000002810391202.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5B5396B6A98CDED360E7229576C9B907476936976DBD964DF280CDE52E74724)
2. 点击"X"，底部详情区域点击任意一行调用栈帧，查看泄漏对象详情。Symbol Name显示格式：线程名（内存地址）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/bEVzJ-PRRSWFd9B4LGqlsQ/zh-cn_image_0000002810391198.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=86D6FB068C59632631B8DC3881B23B75CA7682500AA78FF6FE8C4821CD104E0D)
3. 根据调用栈分析相关代码（双击跳转源码），排查内存未释放原因。可以看到业务代码malloc中进行了缓存操作，但未添加free方法释放内存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/ys4sPviQQ4KwqHxlfND-IQ/zh-cn_image_0000002838551125.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=31387B9AC3821797482A3E5E5227228576AC089A7827DC94D6D8AA609EDEAD43)

### 优化修复

1. 修改代码增加free方法释放内存。

2. 重新运行应用，再次使用Allocation录制内存分配栈。

3. 重复多次操作泄漏场景。

4. 验证结果：

   * 内存曲线无明显上涨，每次退出后回落至基线
   * Native Leaks未检测到异常泄漏对象，泄露问题已修复。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/IMaN1qUCTAmAK6WL7l_HLA/zh-cn_image_0000002838551121.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FD3CE0F10561BF71ABEAC40E653CBB75ECBAC6AEDBE7DDA73E59DFED223FDF2)

### 使用Native Heap分析

**案例背景**

**现象**：本案例中，通过反复操作复现问题场景，观察到应用Native Heap内存占用呈现"阶梯式持续增长"趋势。

**初步判断**：使用Allocation统计模式录制内存上涨过程，观察Memory泳道中的Native Heap曲线，呈现出典型的"阶梯式增长"，确认存在Native内存泄漏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/AkHyXy7WQSGk7sjbunbsQQ/zh-cn_image_0000002810391200.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BC526B1FD1D5DA4829DFEB2D1CE36D249A11173B70F587073C8CFE02EB87500)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/yIn2Wx9sRbaKXh__FqwXdA/zh-cn_image_0000002810391214.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5224FA7DB1DB545C4EE62CF3B881BE483D2E290C0F755EBAB5E9BD573995D1A)

**分析流程**

**步骤1：通过Allocation录制泄漏场景**

1. 基于DevEco Studio Profiler插件的Allocation模板分析堆内存分配、释放的信息，memory mapping信息，调用栈信息。这些信息中包括已释放内存和未释放内存。操作步骤如下：启动应用进程，选择Profiler工具 → 选择设备与应用进程 → 选择Allocation模板 → 创建Session → 配置录制选项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/w8RuGtILSl2Pe0ltoUkobA/zh-cn_image_0000002838551133.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=F50448CDABAE1921F6F80DABA4C7D9876F402A40DE094A44B2591C485449C928)
2. 开启统计模式，同时开启录制异步栈（方便追溯到业务代码）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/23ACnW-XS9eqGiYdi3RgWw/zh-cn_image_0000002810551222.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=B94240C11E38B84DD24D8B2F9A17C9F2A0E13D0AA8BB87333847F9962A2A10F6)
3. 点击按钮启动录制并复现问题场景。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/liTjJNJrTI6HU2bfyHvFDw/zh-cn_image_0000002810391210.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=F455434BF9029A9F16215BC415C85F5CDE21366E251A04CA77AFF7286975B90F)

**步骤2：查看内存分配栈**

1. 框选All Heap中的Native Heap子泳道。

2. 在下方详情区的"Statistics"页签中选择Created & Existing。

   * All Allocations：框选的时间段的所有分配内存信息。
   * Created & Existing：默认选中，在框选范围的起点之后分配的，且在框选范围的终点之前没有释放的内存数据。
   * Created & Released：在框选范围的起点之后分配的，且在框选范围的终点之前已经释放的内存数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/5UgXIRidS62WvtuzrjSJ1w/zh-cn_image_0000002838551137.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=7143C0A288F75AC11267BCE359CDC70AB7B704AD92A9DBAE1F7D7D0690D42908)
3. 切换到"Call Trees"页签，该部分数据展示了详细的内存分配栈信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/uCOhu1lXSCSNTtwjVek-rA/zh-cn_image_0000002838551135.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AE4FBF88ED502347EC92E8508717ABBB2F875B5ECF892F85F21852B8D23F92B)

**步骤3：分析内存分配栈**

优先在内存分配栈信息中寻找占比较高且与业务代码强相关的Symbol Name，即Category中为亮色。根据调用栈分析相关代码（双击跳转源码），排查内存未释放原因。可以看到业务代码malloc中进行了缓存操作，但未添加free方法释放内存。

* Category中亮色代表开发者调用栈，其中绿色代表ArkTS栈帧，橙色代表Native栈帧；灰色代表系统调用栈。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/NExiIj3YTrGwPaBnG5kIkQ/zh-cn_image_0000002838671153.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA190ED8A52C18F4CEE413EED63C38F752667DA98DF2669C9B4ECA79AF70506B)

### 优化修复

1. 修改代码增加free方法释放内存。

2. 重新运行应用，再次使用Allocation录制内存分配栈。

3. 重复多次操作泄漏场景。

4. 验证结果：

   * 内存曲线无明显上涨。
   * 泄漏问题已修复。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/4okOYgkdT5KOd2FJpbnlkg/zh-cn_image_0000002838551139.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EFE3093BE968D2DD3CD94D4EA64614DFAB9400021017FFE1A5BF0052AC2B997)

