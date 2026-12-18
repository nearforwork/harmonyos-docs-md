# 使用HTTP全局拦截器 (C/C++)

## 场景介绍

从API version 24开始，通过HTTP全局拦截器（全局HTTP拦截器包含只读拦截器和可修改拦截器），开发者可以在只读拦截器中监控HTTP流量，实现日志记录功能，也可以在可修改拦截器中添加自定义逻辑，实现修改请求头、修改响应头、修改响应体等功能。

## 接口说明

HTTP全局拦截器常用接口如下表所示，详细的接口说明请参考[http_interceptor.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-net-http-interceptor-h)。

|接口名|描述|
|:----------------------------------------------------------------------|:-------------------|
|OH_Http_AddReadOnlyInterceptor(struct OH_Http_Interceptor *interceptor)|添加一个HTTP全局只读拦截器。|
|OH_Http_AddWritableInterceptor(struct OH_Http_Interceptor *interceptor)|添加一个HTTP全局可修改拦截器。|
|OH_Http_RemoveInterceptor(struct OH_Http_Interceptor *interceptor)|删除指定的HTTP全局拦截器。|
|OH_Http_RemoveAllInterceptors(int32_t groupId)|删除指定组ID的所有HTTP全局拦截器。|
|OH_Http_StartAllInterceptors(int32_t groupId)|启用指定组ID的所有HTTP全局拦截器。|
|OH_Http_StopAllInterceptors(int32_t groupId)|停用指定组ID的所有HTTP全局拦截器。|

## 开发步骤

使用本文档涉及接口创建并使用HTTP全局拦截器时，需先创建Native C++工程，在源文件中封装相关接口，然后在ArkTS层调用封装好的接口，使用hilog或console.info等方法将日志打印到控制台或生成设备日志。

本文以添加HTTP全局只读响应拦截器、可修改请求拦截器、可修改响应拦截器为例，提供具体的开发指导。

### 添加开发依赖

**添加动态链接库**

CMakeLists.txt中添加以下lib:

```txt
libace_napi.z.so
libhttp_interceptor.so
```

**头文件**

```c
#include "napi/native_api.h"
#include "network/netstack/http_interceptor.h"
#include "network/netstack/http_interceptor_type.h"
```

### 构建工程

1. 在源文件中编写调用该API的代码，实现HTTP全局拦截器的处理函数和相关操作。

       #include "napi/native_api.h"
       #include "network/netstack/http_interceptor.h"
       #include "network/netstack/http_interceptor_type.h"
       #include "hilog/log.h"

       #include <cstring>
       #include <cstdlib>
       #include <string>

       #undef LOG_DOMAIN
       #undef LOG_TAG
       #define LOG_DOMAIN 0x3200 // 全局domain宏，标识业务领域
       #define LOG_TAG "HttpInterceptorDemo"  // 全局tag宏，标识模块日志tag

       // 全局只读响应拦截器实例
       static OH_Http_Interceptor g_readOnlyResponseInterceptor = {
           .groupId = 1,
           .stage = OH_STAGE_RESPONSE,
           .type = OH_TYPE_READ_ONLY,
           .enabled = 1,
           .handler = nullptr,
       };

       // 可修改请求拦截器实例（用于修改Network Kit的请求数据包）
       static OH_Http_Interceptor g_modifyRequestInterceptor = {
           .groupId = 2,
           .stage = OH_STAGE_REQUEST,
           .type = OH_TYPE_MODIFY_NETWORK_KIT,
           .enabled = 1,
           .handler = nullptr,
       };

       // 可修改响应拦截器实例（用于修改Network Kit的响应数据包）
       static OH_Http_Interceptor g_modifyResponseInterceptor = {
           .groupId = 3,
           .stage = OH_STAGE_RESPONSE,
           .type = OH_TYPE_MODIFY_NETWORK_KIT,
           .enabled = 1,
           .handler = nullptr,
       };

       // 内存分配和字符串拷贝辅助函数
       char *MallocCString(const std::string &origin)
       {
           if (origin.empty()) {
               return nullptr;
           }

           auto len = origin.length() + 1;
           char *res = static_cast<char *>(malloc(sizeof(char) * len));
           if (res == nullptr) {
               return nullptr;
           }
           return std::char_traits<char>::copy(res, origin.c_str(), len);
       }

       // 日志打印辅助函数
       void LogHeader(OH_Http_Interceptor_Headers *headers)
       {
           OH_LOG_INFO(LOG_APP, "---------------------header begin---------------------");
           while (headers != nullptr) {
               if (headers->data != nullptr) {
                   OH_LOG_INFO(LOG_APP, "%{public}s", headers->data);
               }
               headers = headers->next;
           }
           OH_LOG_INFO(LOG_APP, "---------------------header end---------------------");
       }

       // 打印响应信息
       void PrintResponseInfo(OH_Http_Interceptor_Response *response)
       {
           OH_LOG_INFO(LOG_APP, "-----PrintResponseInfo Begin-----");
           if (response != nullptr) {
               OH_LOG_INFO(LOG_APP, "responseCode = %{public}d", response->responseCode);
               if (response->body.buffer != nullptr) {
                   OH_LOG_INFO(LOG_APP, "body = %{public}s", response->body.buffer);
               }
               if (response->headers != nullptr) {
                   LogHeader(response->headers);
               }

               OH_LOG_INFO(LOG_APP, "dns: %{public}lf", response->performanceTiming.dnsTiming);
               OH_LOG_INFO(LOG_APP, "tcp: %{public}lf", response->performanceTiming.tcpTiming);
               OH_LOG_INFO(LOG_APP, "tls: %{public}lf", response->performanceTiming.tlsTiming);
               OH_LOG_INFO(LOG_APP, "snd: %{public}lf", response->performanceTiming.firstSendTiming);
               OH_LOG_INFO(LOG_APP, "rcv: %{public}lf", response->performanceTiming.firstReceiveTiming);
               OH_LOG_INFO(LOG_APP, "tot: %{public}lf", response->performanceTiming.totalFinishTiming);
               OH_LOG_INFO(LOG_APP, "rdr: %{public}lf", response->performanceTiming.redirectTiming);
               OH_LOG_INFO(LOG_APP, "-----PrintResponseInfo End-----");
           }
       }

       // 只读响应拦截器处理函数
       OH_Interceptor_Result ReadOnlyResponseInterceptorHandler(
           OH_Http_Interceptor_Request *request,
           OH_Http_Interceptor_Response *response,
           int32_t *isModified)
       {
           (void)request;
           (void)isModified;
           
           if (response != nullptr) {
               OH_LOG_INFO(LOG_APP, "---ReadOnly Response Interceptor Handler---");
               PrintResponseInfo(response);
           }
           return OH_CONTINUE;
       }

       // 修改请求方法
       static void ModifyRequestMethod(OH_Http_Interceptor_Request *request)
       {
           if (request->method.buffer != nullptr) {
               // 释放原有内存，必须使用free释放由malloc分配的内存
               free((void *)request->method.buffer);
               
               // 重新申请内存并设置新值，必须使用malloc分配内存
               const std::string newMethodStr = "GET";
               char *newMethodBuffer = MallocCString(newMethodStr);
               if (newMethodBuffer != nullptr) {
                   request->method.buffer = newMethodBuffer;
                   request->method.length = newMethodStr.length();
                   OH_LOG_INFO(LOG_APP, "Modified Method: %{public}s", request->method.buffer);
               }
           }
       }

       // 修改第一个header节点
       static void ModifyFirstHeaderNode(OH_Http_Interceptor_Headers **headers, const char *headerData)
       {
           size_t headerLen = strlen(headerData) + 1;
           
           if (*headers != nullptr) {
               // 修改第一个header节点
               if ((*headers)->data != nullptr) {
                   // 释放原有内存，必须使用free释放由malloc分配的内存
                   free((void *)(*headers)->data);
               }
               // 必须使用malloc分配内存
               const std::string headerDataStr = headerData;
               char *headerBuffer = MallocCString(headerDataStr);
               if (headerBuffer != nullptr) {
                   (*headers)->data = headerBuffer;
                   OH_LOG_INFO(LOG_APP, "Modified first header: %{public}s", headerData);
               }
           } else {
               // 若没有header节点，创建新的第一个节点
               // 创建新的header节点，必须使用malloc分配内存
               OH_Http_Interceptor_Headers *newHeader =
                   (OH_Http_Interceptor_Headers *)malloc(sizeof(OH_Http_Interceptor_Headers));
               if (newHeader != nullptr) {
                   // 必须使用malloc分配内存
                   const std::string headerDataStr = headerData;
                   char *headerBuffer = MallocCString(headerDataStr);
                   if (headerBuffer != nullptr) {
                       newHeader->data = headerBuffer;
                       newHeader->next = nullptr;
                       *headers = newHeader;
                       OH_LOG_INFO(LOG_APP, "Created first header: %{public}s", headerData);
                   } else {
                       // 内存分配失败，释放header节点，必须使用free释放由malloc分配的内存
                       free((void *)newHeader);
                   }
               }
           }
       }

       // 修改body内容
       static void ModifyBodyContent(Http_Buffer *body, const char *newBodyContent)
       {
           // 释放原有body内存，必须使用free释放由malloc分配的内存
           if (body->buffer != nullptr) {
               free((void *)body->buffer);
           }
           
           // 重新申请内存并设置新的body内容，必须使用malloc分配内存
           const std::string bodyContentStr = newBodyContent;
           char *bodyBuffer = MallocCString(bodyContentStr);
           if (bodyBuffer != nullptr) {
               body->buffer = bodyBuffer;
               body->length = bodyContentStr.length();
               OH_LOG_INFO(LOG_APP, "Modified Body: %{public}s", body->buffer);
           }
       }

       // 可修改请求拦截器处理函数（修改Network Kit的请求数据包）
       OH_Interceptor_Result ModifyRequestInterceptorHandler(
           OH_Http_Interceptor_Request *request,
           OH_Http_Interceptor_Response *response,
           int32_t *isModified)
       {
           (void)response;
           
           if (request != nullptr) {
               OH_LOG_INFO(LOG_APP, "---Modify Interceptor Handler---");
               OH_LOG_INFO(LOG_APP, "Original URL: %{public}s", request->url.buffer);
               OH_LOG_INFO(LOG_APP, "Original Method: %{public}s", request->method.buffer);
               
               // 修改请求方法
               ModifyRequestMethod(request);
               
               // 修改第一个请求头
               const char *requestHeaderData = "X-Custom-Header: CustomValue";
               ModifyFirstHeaderNode(&request->headers, requestHeaderData);
               
               // 修改请求体
               const char *requestBodyData = "{\"key\": \"value\"}";
               ModifyBodyContent(&request->body, requestBodyData);
               
               // 标记为已修改
               *isModified = 1;
               OH_LOG_INFO(LOG_APP, "Request modified: %{public}d", *isModified);
           }
           
           // 返回OH_CONTINUE表示继续处理请求
           // 返回OH_ABORT表示中止请求，请求将不会发送到服务器
           return OH_CONTINUE;
       }

       // 可修改响应拦截器处理函数（修改Network Kit的响应数据包）
       OH_Interceptor_Result ModifyResponseInterceptorHandler(
           OH_Http_Interceptor_Request *request,
           OH_Http_Interceptor_Response *response,
           int32_t *isModified)
       {
           (void)request;
           
           if (response != nullptr) {
               OH_LOG_INFO(LOG_APP, "---Modify Response Interceptor Handler---");
               OH_LOG_INFO(LOG_APP, "Original Response Code: %{public}d", response->responseCode);
               if (response->body.buffer != nullptr) {
                   OH_LOG_INFO(LOG_APP, "Original Response Body: %{public}s", response->body.buffer);
               }
               
               // 修改响应体
               const char *responseBodyData = "{\"modified\": true, \"message\": \"Response modified by interceptor\"}";
               ModifyBodyContent(&response->body, responseBodyData);
               
               // 修改第一个响应头
               const char *responseHeaderData = "X-Intercepted: true";
               ModifyFirstHeaderNode(&response->headers, responseHeaderData);
               
               // 标记为已修改
               *isModified = 1;
               OH_LOG_INFO(LOG_APP, "Response modified: %{public}d", *isModified);
           }
           
           // 返回OH_CONTINUE表示继续处理响应
           // 返回OH_ABORT表示终止当前拦截器链的执行
           return OH_CONTINUE;
       }

       // 添加只读响应拦截器
       static napi_value AddReadOnlyResponseInterceptor(napi_env env, napi_callback_info info)
       {
           napi_value result;
           
           // 设置拦截器处理函数
           g_readOnlyResponseInterceptor.handler = ReadOnlyResponseInterceptorHandler;
           
           // 添加拦截器
           int ret = OH_Http_AddReadOnlyInterceptor(&g_readOnlyResponseInterceptor);
           
           OH_LOG_INFO(LOG_APP, "AddReadOnlyResponseInterceptor ret: %{public}d", ret);
           napi_create_int32(env, ret, &result);
           return result;
       }

       // 移除只读响应拦截器
       static napi_value RemoveReadOnlyResponseInterceptor(napi_env env, napi_callback_info info)
       {
           napi_value result;
           
           // 移除拦截器
           int ret = OH_Http_RemoveInterceptor(&g_readOnlyResponseInterceptor);
           
           OH_LOG_INFO(LOG_APP, "RemoveReadOnlyResponseInterceptor ret: %{public}d", ret);
           napi_create_int32(env, ret, &result);
           return result;
       }

       // 启用只读响应拦截器组
       static napi_value StartReadOnlyResponseInterceptors(napi_env env, napi_callback_info info)
       {
           napi_value result;
           
           // 启用组ID为1的所有拦截器
           int ret = OH_Http_StartAllInterceptors(1);
           
           OH_LOG_INFO(LOG_APP, "StartReadOnlyResponseInterceptors ret: %{public}d", ret);
           napi_create_int32(env, ret, &result);
           return result;
       }

       // 停用只读响应拦截器组
       static napi_value StopReadOnlyResponseInterceptors(napi_env env, napi_callback_info info)
       {
           napi_value result;
           
           // 停用组ID为1的所有拦截器
           int ret = OH_Http_StopAllInterceptors(1);
           
           OH_LOG_INFO(LOG_APP, "StopReadOnlyResponseInterceptors ret: %{public}d", ret);
           napi_create_int32(env, ret, &result);
           return result;
       }

       // 删除只读响应拦截器组
       static napi_value RemoveAllReadOnlyResponseInterceptors(napi_env env, napi_callback_info info)
       {
           napi_value result;
           
           // 删除组ID为1的所有拦截器
           int ret = OH_Http_RemoveAllInterceptors(1);
           
           OH_LOG_INFO(LOG_APP, "RemoveAllReadOnlyResponseInterceptors ret: %{public}d", ret);
           napi_create_int32(env, ret, &result);
           return result;
       }

       // 添加可修改请求拦截器（OH_TYPE_MODIFY_NETWORK_KIT类型）
       static napi_value AddModifyRequestInterceptor(napi_env env, napi_callback_info info)
       {
           napi_value result;
           
           // 设置拦截器处理函数
           g_modifyRequestInterceptor.handler = ModifyRequestInterceptorHandler;
           
           // 添加可修改拦截器
           int ret = OH_Http_AddWritableInterceptor(&g_modifyRequestInterceptor);
           
           OH_LOG_INFO(LOG_APP, "AddModifyRequestInterceptor ret: %{public}d", ret);
           napi_create_int32(env, ret, &result);
           return result;
       }

       // 移除可修改请求拦截器
       static napi_value RemoveModifyRequestInterceptor(napi_env env, napi_callback_info info)
       {
           napi_value result;
           
           // 移除拦截器
           int ret = OH_Http_RemoveInterceptor(&g_modifyRequestInterceptor);
           
           OH_LOG_INFO(LOG_APP, "RemoveModifyRequestInterceptor ret: %{public}d", ret);
           napi_create_int32(env, ret, &result);
           return result;
       }

       // 启用可修改请求拦截器组
       static napi_value StartModifyRequestInterceptors(napi_env env, napi_callback_info info)
       {
           napi_value result;
           
           // 启用组ID为2的所有拦截器
           int ret = OH_Http_StartAllInterceptors(2);
           
           OH_LOG_INFO(LOG_APP, "StartModifyRequestInterceptors ret: %{public}d", ret);
           napi_create_int32(env, ret, &result);
           return result;
       }

       // 停用可修改请求拦截器组
       static napi_value StopModifyRequestInterceptors(napi_env env, napi_callback_info info)
       {
           napi_value result;
           
           // 停用组ID为2的所有拦截器
           int ret = OH_Http_StopAllInterceptors(2);
           
           OH_LOG_INFO(LOG_APP, "StopModifyRequestInterceptors ret: %{public}d", ret);
           napi_create_int32(env, ret, &result);
           return result;
       }

       // 删除可修改请求拦截器组
       static napi_value RemoveAllModifyRequestInterceptors(napi_env env, napi_callback_info info)
       {
           napi_value result;
           
           // 删除组ID为2的所有拦截器
           int ret = OH_Http_RemoveAllInterceptors(2);
           
           OH_LOG_INFO(LOG_APP, "RemoveAllModifyRequestInterceptors ret: %{public}d", ret);
           napi_create_int32(env, ret, &result);
           return result;
       }

       // 添加可修改响应拦截器（OH_TYPE_MODIFY_NETWORK_KIT类型）
       static napi_value AddModifyResponseInterceptor(napi_env env, napi_callback_info info)
       {
           napi_value result;
           
           // 设置拦截器处理函数
           g_modifyResponseInterceptor.handler = ModifyResponseInterceptorHandler;
           
           // 添加可修改拦截器
           int ret = OH_Http_AddWritableInterceptor(&g_modifyResponseInterceptor);
           
           OH_LOG_INFO(LOG_APP, "AddModifyResponseInterceptor ret: %{public}d", ret);
           napi_create_int32(env, ret, &result);
           return result;
       }

       // 移除可修改响应拦截器
       static napi_value RemoveModifyResponseInterceptor(napi_env env, napi_callback_info info)
       {
           napi_value result;
           
           // 移除拦截器
           int ret = OH_Http_RemoveInterceptor(&g_modifyResponseInterceptor);
           
           OH_LOG_INFO(LOG_APP, "RemoveModifyResponseInterceptor ret: %{public}d", ret);
           napi_create_int32(env, ret, &result);
           return result;
       }

       // 启用可修改响应拦截器组
       static napi_value StartModifyResponseInterceptors(napi_env env, napi_callback_info info)
       {
           napi_value result;
           
           // 启用组ID为3的所有拦截器
           int ret = OH_Http_StartAllInterceptors(3);
           
           OH_LOG_INFO(LOG_APP, "StartModifyResponseInterceptors ret: %{public}d", ret);
           napi_create_int32(env, ret, &result);
           return result;
       }

       // 停用可修改响应拦截器组
       static napi_value StopModifyResponseInterceptors(napi_env env, napi_callback_info info)
       {
           napi_value result;
           
           // 停用组ID为3的所有拦截器
           int ret = OH_Http_StopAllInterceptors(3);
           
           OH_LOG_INFO(LOG_APP, "StopModifyResponseInterceptors ret: %{public}d", ret);
           napi_create_int32(env, ret, &result);
           return result;
       }

       // 删除可修改响应拦截器组
       static napi_value RemoveAllModifyResponseInterceptors(napi_env env, napi_callback_info info)
       {
           napi_value result;
           
           // 删除组ID为3的所有拦截器
           int ret = OH_Http_RemoveAllInterceptors(3);
           
           OH_LOG_INFO(LOG_APP, "RemoveAllModifyResponseInterceptors ret: %{public}d", ret);
           napi_create_int32(env, ret, &result);
           return result;
       }

   上述代码实现了多种HTTP全局拦截器，包括只读响应拦截器、可修改请求拦截器和可修改响应拦截器。在拦截器处理函数中，会打印请求或响应的相关信息，如状态码、请求体/响应体、请求头/响应头以及性能指标等。
2. 初始化并导出通过N-API封装的napi_value类型对象，通过外部函数接口将函数提供给JavaScript调用。

       EXTERN_C_START
       static napi_value Init(napi_env env, napi_value exports)
       {
           napi_property_descriptor desc[] = {
               {"AddReadOnlyResponseInterceptor", nullptr, AddReadOnlyResponseInterceptor, nullptr, nullptr, nullptr,
                   napi_default, nullptr},
               {"RemoveReadOnlyResponseInterceptor", nullptr, RemoveReadOnlyResponseInterceptor, nullptr, nullptr, nullptr,
                   napi_default, nullptr},
               {"StartReadOnlyResponseInterceptors", nullptr, StartReadOnlyResponseInterceptors, nullptr, nullptr, nullptr,
                   napi_default, nullptr},
               {"StopReadOnlyResponseInterceptors", nullptr, StopReadOnlyResponseInterceptors, nullptr, nullptr, nullptr,
                   napi_default, nullptr},
               {"RemoveAllReadOnlyResponseInterceptors", nullptr, RemoveAllReadOnlyResponseInterceptors, nullptr, nullptr,
                   nullptr, napi_default, nullptr},
               {"AddModifyRequestInterceptor", nullptr, AddModifyRequestInterceptor, nullptr, nullptr, nullptr,
                   napi_default, nullptr},
               {"RemoveModifyRequestInterceptor", nullptr, RemoveModifyRequestInterceptor, nullptr, nullptr, nullptr,
                   napi_default, nullptr},
               {"StartModifyRequestInterceptors", nullptr, StartModifyRequestInterceptors, nullptr, nullptr, nullptr,
                   napi_default, nullptr},
               {"StopModifyRequestInterceptors", nullptr, StopModifyRequestInterceptors, nullptr, nullptr, nullptr,
                   napi_default, nullptr},
               {"RemoveAllModifyRequestInterceptors", nullptr, RemoveAllModifyRequestInterceptors, nullptr, nullptr, nullptr,
                   napi_default, nullptr},
               {"AddModifyResponseInterceptor", nullptr, AddModifyResponseInterceptor, nullptr, nullptr, nullptr,
                   napi_default, nullptr},
               {"RemoveModifyResponseInterceptor", nullptr, RemoveModifyResponseInterceptor, nullptr, nullptr, nullptr,
                   napi_default, nullptr},
               {"StartModifyResponseInterceptors", nullptr, StartModifyResponseInterceptors, nullptr, nullptr, nullptr,
                   napi_default, nullptr},
               {"StopModifyResponseInterceptors", nullptr, StopModifyResponseInterceptors, nullptr, nullptr, nullptr,
                   napi_default, nullptr},
               {"RemoveAllModifyResponseInterceptors", nullptr, RemoveAllModifyResponseInterceptors, nullptr, nullptr,
                   nullptr, napi_default, nullptr},
           };
           napi_define_properties(env, exports, sizeof(desc) / sizeof(desc[0]), desc);
           return exports;
       }
       EXTERN_C_END

3. 将上一步中初始化成功的对象通过RegisterEntryModule函数，使用napi_module_register函数将模块注册到Node.js中。

       static napi_module demoModule = {
           .nm_version = 1,
           .nm_flags = 0,
           .nm_filename = nullptr,
           .nm_register_func = Init,
           .nm_modname = "entry",
           .nm_priv = ((void *)0),
           .reserved = {0},
       };

       extern "C" __attribute__((constructor)) void RegisterEntryModule(void)
       {
           napi_module_register(&demoModule);
       }

4. 在工程的Index.d.ts文件中定义函数的类型。

   ```TypeScript
   export const AddReadOnlyResponseInterceptor: () => number;
   export const RemoveReadOnlyResponseInterceptor: () => number;
   export const StartReadOnlyResponseInterceptors: () => number;
   export const StopReadOnlyResponseInterceptors: () => number;
   export const RemoveAllReadOnlyResponseInterceptors: () => number;
   export const AddModifyRequestInterceptor: () => number;
   export const RemoveModifyRequestInterceptor: () => number;
   export const StartModifyRequestInterceptors: () => number;
   export const StopModifyRequestInterceptors: () => number;
   export const RemoveAllModifyRequestInterceptors: () => number;
   export const AddModifyResponseInterceptor: () => number;
   export const RemoveModifyResponseInterceptor: () => number;
   export const StartModifyResponseInterceptors: () => number;
   export const StopModifyResponseInterceptors: () => number;
   export const RemoveAllModifyResponseInterceptors: () => number;
   ```

5. 在Index.ets文件中对上述封装好的接口进行调用。

   ```TypeScript
   import { hilog } from '@kit.PerformanceAnalysisKit';
   import httpInterceptor from 'libentry.so';
   import { http } from '@kit.NetworkKit';

   const LOG_TAG: string = 'HttpInterceptorDemo';
   const HTTP_URL_BAIDU: string = "http://www.baidu.com";

   @Entry
   @Component
   struct Index {
     @State message: string = 'ReadOnly Network Kit Response Interceptor';
     scroller: Scroller = new Scroller();

     build() {
       Scroll(this.scroller) {
         Column() {
           Text(this.message)
             .fontSize(20)
             .margin({ bottom: 30 })

           Button('Add ReadOnly Response Interceptor')
             .margin({ top: 10 })
             .width(350)
             .borderRadius(8)
             .id('AddInterceptor')
             .onClick(() => {
               let ret = httpInterceptor.AddReadOnlyResponseInterceptor();
               hilog.info(0x0000, LOG_TAG, `AddReadOnlyResponseInterceptor ret: ${ret}`);
             })

           Button('Start ReadOnly Response Interceptors')
             .id('StartInterceptors')
             .width(350)
             .borderRadius(8)
             .margin({ top: 15 })
             .onClick(() => {
               let ret = httpInterceptor.StartReadOnlyResponseInterceptors();
               hilog.info(0x0000, LOG_TAG, `StartReadOnlyResponseInterceptors ret: ${ret}`);
             })

           Button('Stop ReadOnly Response Interceptors')
             .id('StopInterceptors')
             .width(350)
             .borderRadius(8)
             .margin({ top: 15 })
             .onClick(() => {
               let ret = httpInterceptor.StopReadOnlyResponseInterceptors();
               hilog.info(0x0000, LOG_TAG, `StopReadOnlyResponseInterceptors ret: ${ret}`);
             })

           Button('Remove ReadOnly Response Interceptor')
             .id('RemoveInterceptor')
             .width(350)
             .borderRadius(8)
             .margin({ top: 15 })
             .onClick(() => {
               let ret = httpInterceptor.RemoveReadOnlyResponseInterceptor();
               hilog.info(0x0000, LOG_TAG, `RemoveReadOnlyResponseInterceptor ret: ${ret}`);
             })

           Button('Remove All ReadOnly Response Interceptors')
             .id('RemoveAllInterceptors')
             .width(350)
             .borderRadius(8)
             .margin({ top: 15, bottom: 30 })
             .onClick(() => {
               let ret = httpInterceptor.RemoveAllReadOnlyResponseInterceptors();
               hilog.info(0x0000, LOG_TAG, `RemoveAllReadOnlyResponseInterceptors ret: ${ret}`);
             })

           Text('Modify Network Kit Request Interceptor')
             .fontSize(20)
             .margin({ bottom: 30 })

           Button('Add Modify Request Interceptor')
             .id('AddModifyRequestInterceptor')
             .width(350)
             .borderRadius(8)
             .margin({ top: 10 })
             .onClick(() => {
               let ret = httpInterceptor.AddModifyRequestInterceptor();
               hilog.info(0x0000, LOG_TAG, `AddModifyRequestInterceptor ret: ${ret}`);
             })

           Button('Start Modify Request Interceptors')
             .id('StartModifyRequestInterceptors')
             .width(350)
             .borderRadius(8)
             .margin({ top: 15 })
             .onClick(() => {
               let ret = httpInterceptor.StartModifyRequestInterceptors();
               hilog.info(0x0000, LOG_TAG, `StartModifyRequestInterceptors ret: ${ret}`);
             })

           Button('Stop Modify Request Interceptors')
             .id('StopModifyRequestInterceptors')
             .width(350)
             .borderRadius(8)
             .margin({ top: 15 })
             .onClick(() => {
               let ret = httpInterceptor.StopModifyRequestInterceptors();
               hilog.info(0x0000, LOG_TAG, `StopModifyRequestInterceptors ret: ${ret}`);
             })

           Button('Remove Modify Request Interceptor')
             .id('RemoveModifyRequestInterceptor')
             .width(350)
             .borderRadius(8)
             .margin({ top: 15 })
             .onClick(() => {
               let ret = httpInterceptor.RemoveModifyRequestInterceptor();
               hilog.info(0x0000, LOG_TAG, `RemoveModifyRequestInterceptor ret: ${ret}`);
             })

           Button('Remove All Modify Request Interceptors')
             .id('RemoveAllModifyRequestInterceptors')
             .width(350)
             .borderRadius(8)
             .margin({ top: 15, bottom: 30 })
             .onClick(() => {
               let ret = httpInterceptor.RemoveAllModifyRequestInterceptors();
               hilog.info(0x0000, LOG_TAG, `RemoveAllModifyRequestInterceptors ret: ${ret}`);
             })

           Text('Modify Network Kit Response Interceptor')
             .fontSize(20)
             .margin({ bottom: 30 })

           Button('Add Modify Response Interceptor')
             .id('AddModifyResponseInterceptor')
             .width(350)
             .borderRadius(8)
             .margin({ top: 10 })
             .onClick(() => {
               let ret = httpInterceptor.AddModifyResponseInterceptor();
               hilog.info(0x0000, LOG_TAG, `AddModifyResponseInterceptor ret: ${ret}`);
             })

           Button('Start Modify Response Interceptors')
             .id('StartModifyResponseInterceptors')
             .width(350)
             .borderRadius(8)
             .margin({ top: 15 })
             .onClick(() => {
               let ret = httpInterceptor.StartModifyResponseInterceptors();
               hilog.info(0x0000, LOG_TAG, `StartModifyResponseInterceptors ret: ${ret}`);
             })

           Button('Stop Modify Response Interceptors')
             .id('StopModifyResponseInterceptors')
             .width(350)
             .borderRadius(8)
             .margin({ top: 15 })
             .onClick(() => {
               let ret = httpInterceptor.StopModifyResponseInterceptors();
               hilog.info(0x0000, LOG_TAG, `StopModifyResponseInterceptors ret: ${ret}`);
             })

           Button('Remove Modify Response Interceptor')
             .id('RemoveModifyResponseInterceptor')
             .width(350)
             .borderRadius(8)
             .margin({ top: 15 })
             .onClick(() => {
               let ret = httpInterceptor.RemoveModifyResponseInterceptor();
               hilog.info(0x0000, LOG_TAG, `RemoveModifyResponseInterceptor ret: ${ret}`);
             })

           Button('Remove All Modify Response Interceptors')
             .id('RemoveAllModifyResponseInterceptors')
             .width(350)
             .borderRadius(8)
             .margin({ top: 15, bottom: 30 })
             .onClick(() => {
               let ret = httpInterceptor.RemoveAllModifyResponseInterceptors();
               hilog.info(0x0000, LOG_TAG, `RemoveAllModifyResponseInterceptors ret: ${ret}`);
             })

           Text('Send HTTP Request')
             .fontSize(20)
             .margin({ bottom: 30 })

           Button('Send HTTP Request')
             .id('networkRequest')
             .width(350)
             .borderRadius(8)
             .margin({ top: 15 })
             .onClick(() => {
               let httpRequest: http.HttpRequest = http.createHttp();
               let options: http.HttpRequestOptions = {
                 method: http.RequestMethod.POST,
               };
               httpRequest.request(HTTP_URL_BAIDU, options, (err: BusinessError, res: http.HttpResponse) => {
                 if (err) {
                   hilog.info(0x0000, LOG_TAG, `request fail, error code: ${err.code}, msg: ${err.message}`);
                   httpRequest.destroy();
                 } else {
                   hilog.info(0x0000, LOG_TAG, `res:${JSON.stringify(res)}`);
                   httpRequest.destroy();
                 }
               });
             })
         }
         .width('100%')
       }
     }
   }
   ```

6. 配置CMakeLists.txt，本模块需要用到的共享库是libhttp_interceptor.so，在工程自动生成的CMakeLists.txt中的target_link_libraries中添加此共享库。

   注意：如图所示，在add_library中的entry是工程自动生成的module name，若要做修改，需和步骤 3 中.nm_modname保持一致。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/JReCckNGSGufwPkFTR2OPw/zh-cn_image_0000002810364286.png?HW-CC-KV=V1&HW-CC-Date=20261217T121149Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCCDB4DDC44DB0FF26C51B69FD60F96E0B828669247DE0E91464F2C401D36605)
7. 调用HTTP全局拦截器C API接口要求应用拥有ohos.permission.INTERNET权限，在module.json5中的requestPermissions项添加该权限。

完成上述步骤后，工程搭建已全部完成，后续可连接设备运行工程并查看日志。

## 测试步骤

1. 连接设备，使用DevEco Studio打开搭建好的工程。

2. 运行工程，设备上会弹出以下图片所示界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/TKXH5ylPRb2zhDjWlzhkzw/zh-cn_image_0000002838524183.png?HW-CC-KV=V1&HW-CC-Date=20261217T121149Z&HW-CC-Expire=31536000000&HW-CC-Sign=03E2AB12324339B037C3D02CFDE75C2E45A9482C4C14CC773EFF0A4C8A7B8189)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/XBjMqJf-SsuWXHShfnOsNA/zh-cn_image_0000002810524282.png?HW-CC-KV=V1&HW-CC-Date=20261217T121149Z&HW-CC-Expire=31536000000&HW-CC-Sign=19E733EBA5B3E627AEEAFF9C7BE39038407F5721CDBF5B1B58E58A4ECA5F03CF)

* 点击Add Read Only Response Interceptor按钮，添加一个HTTP全局只读响应拦截器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/p-ZnDiTeT02UtQu6wK2lMw/zh-cn_image_0000002838484215.png?HW-CC-KV=V1&HW-CC-Date=20261217T121149Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFF926049559DCE0CA1645B5825BFA9CC59FDA908D00D4AB274437A42FA341AC)

* 点击Start Read Only Response Interceptors按钮，启用组ID为1的所有只读响应拦截器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/UCKj4cocQv6RQTcdDW688w/zh-cn_image_0000002810364288.png?HW-CC-KV=V1&HW-CC-Date=20261217T121149Z&HW-CC-Expire=31536000000&HW-CC-Sign=392F944B15FD1A173EF39213965FC2180867FAB68539188CBA0074938AEB82C4)

* 点击Add Modify Request Interceptor按钮，添加一个HTTP全局可修改请求拦截器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/NdMU9QUrRhGDKbrNowgUNg/zh-cn_image_0000002838524185.png?HW-CC-KV=V1&HW-CC-Date=20261217T121149Z&HW-CC-Expire=31536000000&HW-CC-Sign=511F9FB584AC5EDD7A29046D2A8AD4C4C241BCCE6658FA30C91EC166AAAE79EA)

* 点击Start Modify Request Interceptors按钮，启用组ID为2的所有可修改请求拦截器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/kCPWGPlVQbqcD3IrqXRPow/zh-cn_image_0000002810524284.png?HW-CC-KV=V1&HW-CC-Date=20261217T121149Z&HW-CC-Expire=31536000000&HW-CC-Sign=12E537B25B4DECBA21AD1196FCC889AE4EA5248220DA95EEA8A62DFCE7079F6A)

* 点击Add Modify Response Interceptor按钮，添加一个HTTP全局可修改响应拦截器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/Yuvuo4isRrKHEqhiWttqIQ/zh-cn_image_0000002838484217.png?HW-CC-KV=V1&HW-CC-Date=20261217T121149Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EBEE0DF26AF955B5BB933C55914E49ED47EFA4C8132264E0160440FE021CC9D)

* 点击Start Modify Response Interceptors按钮，启用组ID为3的所有可修改响应拦截器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/zriyg_LwToKiNVFJzmDOcQ/zh-cn_image_0000002810364290.png?HW-CC-KV=V1&HW-CC-Date=20261217T121149Z&HW-CC-Expire=31536000000&HW-CC-Sign=C43C0293F110CCD21AA9B8A7A4983BF2BF04F49E846F56857E232A1722691C97)

* 点击Send HTTP Request按钮，拦截器会捕获响应并打印相关信息到日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/0YuJqTCFQXWNvd_JF-bM_w/zh-cn_image_0000002838524187.png?HW-CC-KV=V1&HW-CC-Date=20261217T121149Z&HW-CC-Expire=31536000000&HW-CC-Sign=14B86AB0679407ACA0A66B1DD9C199B331F928DDB3A0F13334755360ACB4287D)

* 点击Stop Read Only Response Interceptors按钮，停用组ID为1的只读响应拦截器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/iQB63UuDT0yJQM2uD1zTVw/zh-cn_image_0000002810524286.png?HW-CC-KV=V1&HW-CC-Date=20261217T121149Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE1A569D422D64C13491947AB6A52B0BD8797894676C33BFC873FC8E4544610B)

* 点击Stop Modify Request Interceptors按钮，停用组ID为2的可修改请求拦截器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/v1soQrOXQVabmxgl2wRHRw/zh-cn_image_0000002838484219.png?HW-CC-KV=V1&HW-CC-Date=20261217T121149Z&HW-CC-Expire=31536000000&HW-CC-Sign=622714B32EDD8FED59A24FFEB639C3BF2474F0FA8D466CD3A732D7C55F64894C)

* 点击Stop Modify Response Interceptors按钮，停用组ID为3的可修改响应拦截器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/UEYo5q_1R86xLBupdST6zA/zh-cn_image_0000002810364292.png?HW-CC-KV=V1&HW-CC-Date=20261217T121149Z&HW-CC-Expire=31536000000&HW-CC-Sign=56AEEC80CFB9FD501E5507CC575292A1738C0E76AACB6D9D742DBE256CF1D839)

* 点击Remove Read Only Response Interceptor按钮，移除之前添加的只读响应拦截器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/p-LbwnqfQrC9ixc6uccqBA/zh-cn_image_0000002838524189.png?HW-CC-KV=V1&HW-CC-Date=20261217T121149Z&HW-CC-Expire=31536000000&HW-CC-Sign=587522CD93F766BD440E78F858B7A489F65FAADA75A5E343910B1A3F3C6E1DEF)

* 点击Remove Modify Request Interceptor按钮，移除之前添加的可修改请求拦截器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/v8GF9TK1SGKsroVPuFbY3g/zh-cn_image_0000002810524288.png?HW-CC-KV=V1&HW-CC-Date=20261217T121149Z&HW-CC-Expire=31536000000&HW-CC-Sign=298B1E868C71B889F051EFF6151F22CC224C4B002669EED2245C76573482905F)

* 点击Remove Modify Response Interceptor按钮，移除之前添加的可修改响应拦截器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/03hfCpyrTxKufvq28hqqAw/zh-cn_image_0000002838484221.png?HW-CC-KV=V1&HW-CC-Date=20261217T121149Z&HW-CC-Expire=31536000000&HW-CC-Sign=373CB3E94DA808EAA5EF5945FC3CA919952A5F9383671F154C0541206F9F9460)

* 点击Remove All Read Only Response Interceptors按钮，移除组ID为1的所有只读响应拦截器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/qUFU-qmdQiq0DsNd12dydg/zh-cn_image_0000002810364294.png?HW-CC-KV=V1&HW-CC-Date=20261217T121149Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAD3D06B97DC1F46F857C1B6ADBA50CE915B33098A9D0969BD28D0C6801D9882)

* 点击Remove All Modify Request Interceptors按钮，移除组ID为2的所有可修改请求拦截器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/r9qGFCj3Q7uKul2zyiJRpQ/zh-cn_image_0000002838524191.png?HW-CC-KV=V1&HW-CC-Date=20261217T121149Z&HW-CC-Expire=31536000000&HW-CC-Sign=278F914F1474DE85DDBEF5F7C48391BCD9B2F5DD4BBD233B6A8727029C5F8DDB)

* 点击Remove All Modify Response Interceptors按钮，移除组ID为3的所有可修改响应拦截器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/sPYBcZOkQmmCmuvsOikqgg/zh-cn_image_0000002810524290.png?HW-CC-KV=V1&HW-CC-Date=20261217T121149Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3EDAEAA4B66ABF2CD3D08C0AE2608E903155C085B9A2A570E5DA73431C427AF)

