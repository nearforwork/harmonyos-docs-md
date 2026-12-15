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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/_vlHuz8xSZmH4bu_dpqCJg/zh-cn_image_0000002806146432.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=F937B4528E926EEEC206937AFD2B4E42F047B7C22F8D88D3E4BCB9BE18487F22)
4. 参考"申请原因"中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击"提交"按钮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/f87PZ5xmRCqk6bWuM9U45g/zh-cn_image_0000002834386191.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=B79785724A0AC584E1300C8C0115392E78F136F80809DB066A8C47E5D69E386E)

返回"开放能力管理"页面，原"申请"变为"申请中"，1~3个工作日内反馈申请结果，请留意互动中心的"服务开通申请"信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/NCj0h7zISkWigssFqZwP9Q/zh-cn_image_0000002805986504.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=02C2E0D27710209FE340D0699C8769EA01A262B279C35CC664A91648098A7F29)

申请通过后，互动中心会发送通知给您，同时"申请中"会变为置灰显示的"申请"，至此，应用已成功开启室内高精度定位开放能力。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/AojpU3hFRbmxnNEdgVM3dQ/zh-cn_image_0000002834466187.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=38C85B9843C07FB8EE69B6EB2907B7B0C4CC14FAB5F822DEA1209FEBE820E960)

### 位置语义

为了更好的用户体验，系统侧对位置语义服务功能做了权限保护处理，使用相关接口开发者需先提交"位置语义"能力开关的申请。

若您的鸿蒙应用需感知用户周围的位置语义（如店铺、地铁站等）信息，请在申请通过后，再使用该能力。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择"开发与服务"。

2. 在项目列表选择项目，并在应用列表下选择需要申请位置语义功能的应用。

3. 进入"项目设置 > 开放能力管理"页面，选择能力名称为定位服务（HarmonyOS NEXT），然后点击"位置语义"对应的"申请"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/eJ8z9_eoRl-UQGW6lFrzrA/zh-cn_image_0000002806146432.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F9685C9BD33AC0BE1F2C55E7F28EC2C1A46CFB1FD374AD5783ED47E076C4AE1)
4. 参考"申请原因"中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击"提交"按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/R9csKWSxRTuyHg4_graBMw/zh-cn_image_0000002806146434.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=80BFD0DB43F6B098682FCCF629F155D739CB658D8966724851F2FD81E7FC1AE5)

   返回"开放能力管理"页面，原"申请"变为"申请中"，1~3个工作日内反馈申请结果，请留意互动中心的"服务开通申请"信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/KkYvw6MwR_m2hoJkvaukVA/zh-cn_image_0000002834386193.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=54A16BA61FB0A372C0790CE42E623330428855145A05D4510B34FF8ACDB8A72B)

   申请通过后，互动中心会发送通知给您，同时"申请中"会变为置灰显示的"申请"，至此，应用已成功开启位置语义开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/HxIvVvJ4TMyOSUqRKErpFQ/zh-cn_image_0000002805986506.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=39D2772558638D7A11471BE9B3236FAE644703B98BA248D4AB2366F9B05FDE06)

### 围栏后台唤醒

基于安全考虑，系统侧对围栏后台唤醒功能做了权限保护处理，使用相关接口开发者需先提交"围栏后台唤醒"能力开关的申请。

若您的鸿蒙应用在后台状态下需要接收用户进出围栏的事件通知，请在申请通过后，再使用该能力。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择"开发与服务"。

2. 在项目列表选择项目，并在应用列表下选择需要申请围栏后台唤醒功能的应用。

3. 进入"项目设置 > 开放能力管理"页面，选择能力名称为定位服务（HarmonyOS NEXT），然后点击"围栏后台唤醒"对应的"申请"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/1lllJanUTNyjd4fMmmLJrg/zh-cn_image_0000002806146432.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=123D8BB50AEC65F0219FD91D313AB79EF0C8DFE534B9B0F44E939F3B0CCAF356)
4. 参考"申请原因"中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击"提交"按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/6zoSizWtTAS7YfyTNpva9Q/zh-cn_image_0000002834466189.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CF2F30945ED88FEC2C0E3096BFE7E19B06A0F4BFD9828DB84CEEFAE72541009)

   返回"开放能力管理"页面，原"申请"变为"申请中"，1~3个工作日内反馈申请结果，请留意互动中心的"服务开通申请"信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/nSETF19fQWOTwLV8rbAQrw/zh-cn_image_0000002806146436.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CF7D1D84F196DE258D0CFA20B511684EF5EB71B459DD0567295776C83FDE803)

   申请通过后，互动中心会发送通知给您，同时"申请中"会变为置灰显示的"申请"，至此，应用已成功开启围栏后台唤醒开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/o5lwCgmxQfqaQ0XYooiogQ/zh-cn_image_0000002834386195.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AD0D0B85485BCE04D3879EF50703B51C4A71CE0DC40A77F30D30472BB010DA3)

### 获取蓝牙扫描信息

基于安全考虑，系统侧对获取蓝牙扫描信息功能做了权限保护处理，使用相关接口开发者需先提交"获取蓝牙扫描信息"能力开关的申请。

若您的鸿蒙应用需获取用户周围的蓝牙扫描信息，请在申请通过后，再使用该能力。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择"开发与服务"。

2. 在项目列表选择项目，并在应用列表下选择需要申请获取蓝牙扫描信息功能的应用。

3. 进入"项目设置 > 开放能力管理"页面，选择能力名称为定位服务（HarmonyOS NEXT），然后点击"获取蓝牙扫描信息"对应的"申请"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/8U3p7y2XQR2zRptr724Plg/zh-cn_image_0000002806146432.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=148554077ED748218D704119A8B02944DDF4E0C8A6A885B4B2E12EED7B06BB9C)
4. 参考"申请原因"中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击"提交"按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/ATQlq0bMRnmw9_9FclHl5w/zh-cn_image_0000002805986508.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C61301B4671BEB0A3EAE2BBA062662F99FA7E93573AF96EEC04A7AF98EA757C)

   返回"开放能力管理"页面，原"申请"变为"申请中"，1~3个工作日内反馈申请结果，请留意互动中心的"服务开通申请"信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/OYomMDjcQLiZL_fXCFw2eg/zh-cn_image_0000002834466191.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=D034A36F0502589150F670A602C67E6AC122C64E5AB5B4D944CF32BC35F7BC6B)

   申请通过后，互动中心会发送通知给您，同时"申请中"会变为置灰显示的"申请"，至此，应用已成功开启获取蓝牙扫描信息开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/Nh_8IYzGSU2De-DsrX93XQ/zh-cn_image_0000002806146438.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=11B1EAB54C1107576982DA0BC7C24903B862CAAE5551A0512BAEAF723516E178)

