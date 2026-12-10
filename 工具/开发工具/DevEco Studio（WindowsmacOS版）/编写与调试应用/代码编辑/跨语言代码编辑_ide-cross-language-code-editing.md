# 跨语言代码编辑

## 生成胶水代码函数框架

DevEco Studio提供跨语言代码编辑功能。当开发者需要使用NAPI封装暴露给ArkTS/JS的接口时，在C++头文件内，通过右键Generate > NAPI，快速生成当前函数或类的胶水代码函数框架。

1. 检查当前C++的entry > src > main > cpp路径下，是否已包含napi_init.cpp文件。如不存在该文件，请在头文件（头文件支持类型：.hpp，.hxx，.hh，.h）中，将光标放置在任意函数名/类名处（当前支持bool，int，string，void，float，double，std::array，std::vector等参数类型），单击右键选择Generate > NAPI，生成胶水代码框架文件napi_init.cpp。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/Z_aJSwLNR_eOtEAzzrhYzw/zh-cn_image_0000002792862914.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=C33AACA5365E86F945791774092534DCDEDD841A6FD2FA92D02C1A9DB72F9D21 "单击放大")

2. 若工程中已存在或创建完成napi_init.cpp文件，请在头文件中需要被调用的函数/类名处，单击右键选择Generate > NAPI，将在napi_init.cpp文件napi_property_descriptor字段中分别注册对应的函数/类的信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/N8YRGFF5TbOPlL4qEV1Cfg/zh-cn_image_0000002821742821.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C2F53DF0629F1A63CBFDB746832B58B63A85BF3E52ACBD1E52992FB1585CDA6)

3. 在napi_init.cpp文件中TODO位置，补充相应的功能实现代码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/b6aPErYoR8CuO79FjAgBhw/zh-cn_image_0000002821822827.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=0464E5558CB08701E83FA45F6AA1AC76E40CF34DE545B057C438E3B4DAA4FF92)

## 跨语言快速生成函数定义

当前支持在跨语言的d.ts文件中，通过Generate native implementation功能，一键生成C++文件中对应函数定义。

将光标悬浮在未定义的函数名处，在悬浮窗中点击**Generate native implementation** ，或点击页面上出现的红色灯泡图标，选择**Generate native implementation**，生成函数定义。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/RV5bhUWpTfeSWp9zYGPlOQ/zh-cn_image_0000002792862912.gif?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4B297BB40B79C3DE76C510C1343873DA8163E0DBA02DF83D92D0AC3F4E55D06)

