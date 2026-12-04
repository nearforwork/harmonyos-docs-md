# 布局分析

开发者可以使用ArkUI 界面检查器，在鸿蒙电脑DevEco Studio上查看应用在真机上的UI显示效果，并通过查看多次操作后的界面状态，快速分析定位UI界面存在的问题。

ArkUI 检查器支持的功能包括：

* [查看设备上应用的UI显示效果](#section754645394618)。
* 在组件树上选择组件，UI界面自动框选对应组件，属性列表显示当前组件的属性信息。
* 在UI界面点击选择组件，组件树对应组件变化为选中状态，属性列表显示当前组件的属性信息。
* [UI组件源码跳转](#section44774145517)，选中UI组件后点击源码跳转按钮即可跳转至源码位置。
* [查看当前页面上所有组件显示区域](#section141101548183310)。
* 在组件树上选择自定义组件，属性列表显示当前组件配置的[状态变量信息以及影响组件](#section1267731618213)。

## 使用场景

针对界面较复杂的应用：

* 通过组件树查看组件的父子关系，检查是否存在冗余组件。
* 针对应用在真机上运行出现UI界面显示异常，尤其经过多次界面复杂操作后产生的界面错误以及后台逻辑错误，进行问题分析定位。

## 使用约束

* 已连接设备并运行应用或启动调试。
* 仅支持查看运行在前台的应用。
* 仅支持全屏应用。
* 不支持应用市场上架的发布签名应用。

## 操作步骤

1. 在DevEco Studio右侧边栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/_q0V7YHSR-qQgXYB6XniXg/zh-cn_image_0000002792001126.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=09F2D89810647907E893AC5806D66747C2A932C52BF5FF5DD38F7AB97ED23D3B "点击放大")图标展开ArkUI 界面检查器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/UoFsUtpJQSyVpil3BWyOMg/zh-cn_image_0000002820681085.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=387373F80E5FE8F8055C23050AA94480AAA669F36904C9E64CA5051A72CF5EBE)
2. 在设备应用列表选择要查看的设备和设备上的进程。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/B0y12nFiRsK7Bzl9p-ws4g/zh-cn_image_0000002820721089.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=A311DA1C5A12657283877F631CFDAFCF2A57FE9636FDC700F2D1D23CCA39BF5E)

3. ArkUI 界面检查器上方区域显示当前设备的UI界面，左下方区域为当前的组件树结构，右下方区域为选中组件的属性信息。 可以在左下方区域组件树上或在上方UI界面点击选择组件。当设备上UI发生变化时，可点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/WXab5J4AQT2YKRXr1X5mvQ/zh-cn_image_0000002792001122.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=25E4B7DC04D076A11E44E0A9F5E7C49939DDE250FB1B6E66570D4BC766E94C50 "点击放大")按钮同步设备上的UI效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/J5WOBjCxQrOlrYY9sXB8SQ/zh-cn_image_0000002792001120.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=48D421F4C76B27CDC91F49A88B45BD62358DDFF999DF7A3D556DFAF3D49E95C7)
4. 点击右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/JH9C0mqFQWyhYBzxMkPSgw/zh-cn_image_0000002791841150.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8BF62EFA4FB1099FE66AE9EAD63091D60B40BE6A529BB172394BB7AD7889C5E)按钮，可断开与设备的连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/Iv_zmrXKQ0iHPgl8aUox8w/zh-cn_image_0000002820721091.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9D5A07A52A825EC42065EE0E75CC3199C41C59187483AFCAA06501C72D6EFB2)

## 显示组件信息

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/ALs8vsmxRYyqsf7uyCpRgg/zh-cn_image_0000002820721087.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=71CA00AD3DA4C7CC2E236989CDFB562D9B0CAE6FC4D76C445F99CC1F2C21C54E)，勾选**显示统计数据** ，可显示组件树组件信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/zmIhCw1uRty5wk6HZ4ZnFA/zh-cn_image_0000002820681079.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=4546D95B0C97DC1058CF5EEF833EF2798B79C10DE4D14A14FFDBFC8994A2581E)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/0U-ml5lYQ329qeKBV_GQFA/zh-cn_image_0000002820721093.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC0DAF48E2211BEECCBA95A124544AB11E6891C380F6C3EEBE83318023697752)，勾选**显示隐藏组件** ，可显示隐藏的组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/LQ_3vQzxRdeEbsPiiwss9w/zh-cn_image_0000002791841146.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4D3AEE6C2E5016CAED00A92FABDC7D9D844F02F9C31DA43C99C88728291F932)

## UI组件源码跳转

1. 点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/2hDG5rEHSa-b21x1m_gSGQ/zh-cn_image_0000002791841148.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBD863F573AC2AE00DC59B413905E6CCBABEE7B3349989FCEAB987E8039F14F1)按钮，在菜单中点击**Application** 并选择相应模块，点击右侧编辑![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/TrsPvCfOTr2qS6uWutmeEg/zh-cn_image_0000002792001124.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7389A9A2BA721929744584FC59EB895428B66525B158FA281D1255A7676ECA9)按钮打开配置界面。在**通用** 中，勾选**启用源码行跳转** ，重新运行工程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/xBSM2l8OQKOSLv9hWUO8Fw/zh-cn_image_0000002820681083.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=6434CB1FFEA535EEE059FB9F3DEDB89B184D25483199AB49BB74E37FD01537AF)
2. 在ArkUI 检查器中，选中要进行源码跳转的UI组件。点击右下方的源码跳转，即可跳转到UI组件源码位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/95TnAbbXQSK-mQw3mZChiQ/zh-cn_image_0000002820721085.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B35327644EF6DB0049C94DFD99BE4ADBBBBB2A1C9E70BE04449037363400F49)

## 显示布局边框

点击组件树上方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/T4fyvpAzQl-Kebj5fjkAJw/zh-cn_image_0000002820681081.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=86FFEC794D231D3ECE4A56B25ADD35BFF070B0670301434C217DA4F81C0383C7 "点击放大")按钮，可显示当前页面组件的布局信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/7dfmX79iRj-FZSyvnQmBwQ/zh-cn_image_0000002791841152.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=A122206CF29C1577F31AC13419DBC8C7328DBA6381637C29B2448894C13161AD)

## 查看UI组件的状态变量

点击组件，可以查看组件的状态变量，以及状态变量影响的下一层组件

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/LNB5BnpIT1OlaKkWpePtsQ/zh-cn_image_0000002820681087.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=621F7FCE8943F823E1D1B870B220268FC9F06D1B8BC9C4A159554151ECE6ABF6)

