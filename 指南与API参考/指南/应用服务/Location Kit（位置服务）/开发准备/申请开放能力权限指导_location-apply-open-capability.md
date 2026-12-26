# 申请开放能力权限指导

## 开放能力申请准备

请先参考[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)完成基本准备工作，再继续以下开放能力准备项。

本文涉及的开放能力仅面向已完成企业实名认证的开发者开放，暂不支持个人开发者申请。

企业开发者需根据实际业务场景提交申请，经审核通过后方可使用相应能力。

### 室内高精度定位

为了更好的用户体验，系统侧对室内高精度定位服务功能做了权限保护处理，使用相关接口开发者需先提交"室内高精度定位"能力开关的申请，请在申请通过后，再使用该能力。

室内高精度定位仅支持商场、高铁站、机场和医院等场所，支持的建筑列表如下。

[支持室内定位建筑列表](https://openlocation-portal-drcn.partner.petalmaps.com/indoormap/index.html#/homePage)

在这些建筑中支持楼层识别，定位精度约10~20米左右。

未开通室内高精度定位服务时Location Kit仍然支持在室内场景进行网络定位获取定位结果。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择"开发与服务"。

2. 在项目列表选择项目，并在应用列表下选择需要申请室内高精度定位功能的应用。

3. 进入"项目设置 > 开放能力管理"页面，选择能力名称为定位服务（HarmonyOS NEXT），然后点击"室内高精度定位"对应的"申请"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/V2sG68jPROKH3OTPu5_9FA/zh-cn_image_0000002843778861.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=125CDF9400799443EB56281E33FF809F96145AFF944A92FBC2BB063A9943EAAB)
4. 参考"申请原因"中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击"提交"按钮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/AastypjBQNec06kK-RaIig/zh-cn_image_0000002815739070.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=64E21DED0B987D5904A0883939F6F7C2BD8C6B4B31E188E63C5D2013FC5C63B7)

返回"开放能力管理"页面，原"申请"变为"申请中"，1~3个工作日内反馈申请结果，请留意互动中心的"服务开通申请"信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/m1KowyvEQwO-0UpreIH18g/zh-cn_image_0000002815579100.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C8C885CE46429A92714DB0A154B5150F96CF45A6316BF65C607107371E821CC)

申请通过后，互动中心会发送通知给您，同时"申请中"会变为置灰显示的"申请"，至此，应用已成功开启室内高精度定位开放能力。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/hf0WyEH5STSvZOMQWBa7NA/zh-cn_image_0000002843858843.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4DA034157911FA60FC6DEB29B8BCCBB194A1CFDC6EFF47CC7D930DBD1FB3849)

### 位置语义

为了更好的用户体验，系统侧对位置语义服务功能做了权限保护处理，使用相关接口开发者需先提交"位置语义"能力开关的申请。

若您的鸿蒙应用需感知用户周围的位置语义（如店铺、地铁站等）信息，请在申请通过后，再使用该能力。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择"开发与服务"。

2. 在项目列表选择项目，并在应用列表下选择需要申请位置语义功能的应用。

3. 进入"项目设置 > 开放能力管理"页面，选择能力名称为定位服务（HarmonyOS NEXT），然后点击"位置语义"对应的"申请"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/N5lvlIQ9TM-8E5Zc5yQuaQ/zh-cn_image_0000002843778861.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=CEF260D9C3ADD0091E2CA6D71CE501CB67DE4710005D38F975BD03E81BD1511B)
4. 参考"申请原因"中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击"提交"按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/s6b_Kp6LTy-3IaeTpVUFaw/zh-cn_image_0000002843778863.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=99618AB0023D2EA55DB93E063A4E59626734F8F70067AD89E36BE16468DBC87A)

   返回"开放能力管理"页面，原"申请"变为"申请中"，1~3个工作日内反馈申请结果，请留意互动中心的"服务开通申请"信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/XWn9UZa9TpWvN-MWU5azlQ/zh-cn_image_0000002815739072.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=435C9F98BFFBD900DB52B570F767191C361530292574152FC81152F70347E709)

   申请通过后，互动中心会发送通知给您，同时"申请中"会变为置灰显示的"申请"，至此，应用已成功开启位置语义开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/Hiz6JzCzRauJ2jGZf-itJQ/zh-cn_image_0000002815579102.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A741125D8E133B3C8B24D996F98E5F79D724A39814ABF208B711916FAD0C9FB)

### 围栏后台唤醒

基于安全考虑，系统侧对围栏后台唤醒功能做了权限保护处理，使用相关接口开发者需先提交"围栏后台唤醒"能力开关的申请。

若您的鸿蒙应用在后台状态下需要接收用户进出围栏的事件通知，请在申请通过后，再使用该能力。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择"开发与服务"。

2. 在项目列表选择项目，并在应用列表下选择需要申请围栏后台唤醒功能的应用。

3. 进入"项目设置 > 开放能力管理"页面，选择能力名称为定位服务（HarmonyOS NEXT），然后点击"围栏后台唤醒"对应的"申请"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/mxn3sJPgQleoBW8BqmgmVQ/zh-cn_image_0000002843778861.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF3A6E5F7D91470EFBF847001E12EE5701B3786EDEB48D17F499972482E252C3)
4. 参考"申请原因"中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击"提交"按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/iIbR7Ix8QbWVeYkQyADs6g/zh-cn_image_0000002843858845.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=655D483818FAB8547EAA183CA5D8CBECB093EE4D17A4629387DC046451AA760D)

   返回"开放能力管理"页面，原"申请"变为"申请中"，1~3个工作日内反馈申请结果，请留意互动中心的"服务开通申请"信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/vI9jW37XQem8CFvVcBkvgg/zh-cn_image_0000002843778865.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=E25D678961EF32C5336C5AD912BA79AA04AD3CD4095480EC806923A480771791)

   申请通过后，互动中心会发送通知给您，同时"申请中"会变为置灰显示的"申请"，至此，应用已成功开启围栏后台唤醒开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/GDVqt1ZKSMi61pqvd8p5Og/zh-cn_image_0000002815739074.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=13563F07B04A8CE24347E579AF2E033293A25266D31BF42D18D4F489431EF7E0)

### 获取蓝牙扫描信息

基于安全考虑，系统侧对获取蓝牙扫描信息功能做了权限保护处理，使用相关接口开发者需先提交"获取蓝牙扫描信息"能力开关的申请。

若您的鸿蒙应用需获取用户周围的蓝牙扫描信息，请在申请通过后，再使用该能力。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择"开发与服务"。

2. 在项目列表选择项目，并在应用列表下选择需要申请获取蓝牙扫描信息功能的应用。

3. 进入"项目设置 > 开放能力管理"页面，选择能力名称为定位服务（HarmonyOS NEXT），然后点击"获取蓝牙扫描信息"对应的"申请"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/MutYsWS7RR6ei5kH_1Ds6w/zh-cn_image_0000002843778861.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A9312468ADF72737794F83206749277DA36779E0BDEBEDEB82A1774D847C0C1)
4. 参考"申请原因"中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击"提交"按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/tTEzY6q2SEKvnSzugnrjAQ/zh-cn_image_0000002815579104.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D6E5C05B5D310224A80C648DE147A0F3C6115543FB8292D97ACC1EC305B5D11)

   返回"开放能力管理"页面，原"申请"变为"申请中"，1~3个工作日内反馈申请结果，请留意互动中心的"服务开通申请"信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/QBwMYaa9TDyuxgms7fxCcQ/zh-cn_image_0000002843858847.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A42476EA52D656707C6DA8E973FE38AB65FA8B18992F78A22C218438FEE0AF0)

   申请通过后，互动中心会发送通知给您，同时"申请中"会变为置灰显示的"申请"，至此，应用已成功开启获取蓝牙扫描信息开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/_euYmuAVS4mqQ2Iipi5knw/zh-cn_image_0000002843778867.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF24B24DB6B2FCE116769DE3C374A44D0C4D9B79DEBA289CDC3F0DBB7F416117)

