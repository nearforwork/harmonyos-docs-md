# 如何在Native侧集成三方库Curl，并进行HTTP数据请求

可以将Curl移植到HarmonyOS，并在Native侧开发时直接使用Curl的C++库实现。具体的移植方法请参考相关链接。

具体使用步骤如下：

1. 将移植后的Curl的so库放入Native工程的entry/libs/arm64-v8a/目录，将包含头文件的include目录放入entry/src/main/cpp目录。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/Ho9ga33ITKWFMCadIDLnGA/zh-cn_image_0000002624475894.png?HW-CC-KV=V1&HW-CC-Date=20261204T072908Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7822C113BC8B79F9172F16E473538D67D14E7AE3C933BB8D4014E7005699461 "点击放大")

2. 在CMakeLists.txt文件中链接Curl对应的so库。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/9JUkAn_GRFmbAhwQPw2oZg/zh-cn_image_0000002654835203.png?HW-CC-KV=V1&HW-CC-Date=20261204T072908Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7D7478B6FE17941A03645A3F8599DD11E55775F8B38B29F716F7A1ADC0C7683 "点击放大")

3. 在Native侧的.cpp文件中引入头文件curl.h，使用Curl的相关能力。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/cXBoMZdFSNCoMxAdg_r_KQ/zh-cn_image_0000002654795267.png?HW-CC-KV=V1&HW-CC-Date=20261204T072908Z&HW-CC-Expire=31536000000&HW-CC-Sign=33629A71240FDC85D26EE187C871F8F3C630FBDE9E624ECB9F3468AF0841646D "点击放大")

   具体可参考以下代码：

   ```cpp
   #include "curl/curl.h"

   // ...

   // Get request and post request data response functions
   size_t ReqReply(void *ptr, size_t size, size_t nmemb, void *userdata) {
       string *str = reinterpret_cast<string *>(userdata);
       (*str).append((char *)ptr, size * nmemb);
       return size * nmemb;
   }

   // http GET Request configuration
   CURLcode CurlGetReq(const std::string &url, std::string &response) {
      // Curl initialization
       CURL *curl = curl_easy_init();
      // Curl return value
       CURLcode res;
       if (curl) {
          // Set the request header for Curl
           struct curl_slist *headers = NULL;
           headers = curl_slist_append(headers, "Content-Type:application/json");
           curl_easy_setopt(curl, CURLOPT_HTTPHEADER, headers);

          // Set the URL address for the request
           curl_easy_setopt(curl, CURLOPT_URL, url.c_str());

         // Receive response header data, 0 represents not receiving, 1 represents receiving
           curl_easy_setopt(curl, CURLOPT_HEADER, 1);

         // Set data receiving function
           curl_easy_setopt(curl, CURLOPT_WRITEFUNCTION, ReqReply);
           curl_easy_setopt(curl, CURLOPT_WRITEDATA, (void *)&response);

         // Set to not use any signal/alarm handlers
           curl_easy_setopt(curl, CURLOPT_NOSIGNAL, 1);

         // Set timeout period
           curl_easy_setopt(curl, CURLOPT_CONNECTTIMEOUT, 10);
           curl_easy_setopt(curl, CURLOPT_TIMEOUT, 10);

          // Open request
           res = curl_easy_perform(curl);
       }
      // Release curl
       curl_easy_cleanup(curl);
       return res;
   }

   static napi_value NatReq(napi_env env, napi_callback_info info) {
       string getUrlStr = "http://app.huawei.com";
       string getResponseStr;
       auto res = CurlGetReq(getUrlStr, getResponseStr);
       if (res == CURLE_OK) {
           OH_LOG_Print(LOG_APP, LOG_INFO, 0xFF00, "pure", "response: \n%{public}s", getResponseStr.c_str());
       }

     // ...
   }
   ```

结果展示

终端使用curl指令获取的网站信息一致。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/VF2GP3tnS_2UsOGRIA-UlQ/zh-cn_image_0000002624635800.png?HW-CC-KV=V1&HW-CC-Date=20261204T072908Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F1DFAF41C5AAA50013DF76493B3975D25FFE7FED0A4D1355B592E1F5670D707 "点击放大")

**参考链接**

[使用命令行CMake构建NDK工程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/build-with-ndk-cmake)

[使用lycium工具快速编译三方库](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/toolchain-lycium-build-project)

