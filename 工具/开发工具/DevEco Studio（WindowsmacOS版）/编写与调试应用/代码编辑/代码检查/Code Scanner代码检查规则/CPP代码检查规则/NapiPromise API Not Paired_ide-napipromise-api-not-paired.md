# NapiPromise API Not Paired

使用napi_create_promise()创建的Promise后，需使用napi_resolve_deferred()或napi_reject_deferred()调用deferred进行释放，避免Promise对象和相关资源无法回收，造成内存泄漏。

## 规则配置

```json
// rules.json

{
  "rules": {
     "cpp": {
       "ResourceLeak": [
         {
           "ruleId": "NapiPromise API Not Paired",
           "severity": "error",
           "skip": false
         }
       ]
     }
   }
}
```

## 正例

```c
// 正例代码

#include "napi/native_api.h"
static void CreateAndResolvePromise(napi_env env, napi_callback_info info) 
{
    napi_deferred deferred;
    napi_value promise;
    
    napi_create_promise(env, &deferred, &promise);
    
    // 逻辑操作
    // ......
    
    // 正确 resolve Promise
    napi_resolve_deferred(env, deferred, promise);
}
static void CreateAndRejectPromise(napi_env env, napi_callback_info info) 
{
    napi_deferred deferred;
    napi_value promise;
    
    napi_create_promise(env, &deferred, &promise);
    
    // 逻辑操作
    // ......
    
    // 正确 reject Promise
    napi_reject_deferred(env, deferred, promise);
}
```

## 反例

```c
// 反例代码

#include "napi/native_api.h"
static void CreatePromiseWithoutResolve(napi_env env, napi_callback_info info) 
{
    napi_deferred deferred;
    napi_value promise;
    
    napi_create_promise(env, &deferred, &promise);
    
    // 创建了 Promise 但从未 resolve 或 reject
}
```

Code Scanner代码检查规则的配置指导请参考[1.6.3 代码检查工具（codescanner）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-command-line-codescanner)。

