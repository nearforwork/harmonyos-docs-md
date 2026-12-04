# 跨语言代码编辑

## 生成胶水代码函数框架

DevEco Studio提供跨语言代码编辑功能。当开发者需要使用NAPI封装暴露给ArkTS/JS的接口时，在C++头文件内，通过右键Generate > NAPI，快速生成当前函数或类的胶水代码函数框架。

1. 检查当前C++的entry > src > main > cpp路径下，是否已包含napi_init.cpp文件。如不存在该文件，请在头文件（头文件支持类型：.hpp，.hxx，.hh，.h）中，将光标放置在任意函数名/类名处（当前支持bool，int，string，void，float，double，std::array，std::vector等参数类型），单击右键选择Generate > NAPI，生成胶水代码框架文件napi_init.cpp。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/8-XnJduEQ_KQgJqSx1-cnQ/zh-cn_image_0000002792862914.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF46798C3837AC755DD55E4E70589573547DDDD16967D2934A434FB3C20A8A26 "点击放大")

2. 若工程中已存在或创建完成napi_init.cpp文件，请在头文件中需要被调用的函数/类名处，单击右键选择Generate > NAPI，将在napi_init.cpp文件napi_property_descriptor字段中分别注册对应的函数/类的信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/3qE2yw_ITb6kbwz6rz0v5g/zh-cn_image_0000002821742821.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BDC685B8349364E25F93B116B554C0D8EB2816E8A1DB0554220678D5AA36611)

3. 在napi_init.cpp文件中TODO位置，补充相应的功能实现代码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/yRJ6ko79Tf2XCVikEwJNeA/zh-cn_image_0000002821822827.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=487FD843548E77EDF35FD3B5B293FA0CACC696AC7253DDED435061C128660E5A)

## 跨语言快速生成函数定义

当前支持在跨语言的d.ts文件中，通过Generate native implementation功能，一键生成C++文件中对应函数定义。

将光标悬浮在未定义的函数名处，在悬浮窗中点击**Generate native implementation** ，或点击页面上出现的红色灯泡图标，选择**Generate native implementation**，生成函数定义。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/Fm-ENc-CSteHP3d8a9cYXQ/zh-cn_image_0000002792862912.gif?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=E235D0FEC5D50FBF05EE39D0B5CCAEBEA396567580BE189F48A1C3C5F1AF5902)

