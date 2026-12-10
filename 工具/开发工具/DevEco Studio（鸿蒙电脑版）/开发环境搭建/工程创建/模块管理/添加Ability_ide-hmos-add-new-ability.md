# 添加Ability

Ability是应用/元服务所具备的能力的抽象，应用的一个Module可以包含一个或多个Ability，元服务仅包含一个Ability。应用/元服务先后提供了两种应用模型：

* Ability组件：包含UI界面，提供展示UI的能力，主要用于和用户交互。
* ExtensionAbility组件：提供特定场景的扩展能力，满足更多的使用场景。

## 在模块中添加Ability

1. 在工程目录选中对应的模块，单击鼠标右键，选择**新建 > Ability**。
2. 设置**Ability名称** ，单击**确认** 完成创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/uGFc0N5hSPKOO_DNd9qHPg/zh-cn_image_0000002798591290.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=276B8D7C865243078E3FCF36CB74BEBB4303DBDB98FD1BCC9E17B2F36AF6DD89 "单击放大")

## 在模块中添加Extension Ability

1. 在工程中选中对应的模块，单击鼠标右键，选择**新建> Extension Ability** ，选择不同的场景类型 。
   * **Accessibility** ：用于提供[辅助功能业务/无障碍](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/accessibilitykit-overview)能力。
   * **InputMethod**：用于提供输入法功能业务的能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/ytbatMT-SMiVRr-GyfIi2w/zh-cn_image_0000002827191133.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D6BE13AD7FE46D6395467134DDAB8794C27DC3FF3D75BF94E47D1F09CAA8066 "单击放大")
2. 设置**Ability名称** ，单击**确认** 完成Extension Ability创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/vMluwTmTS1auz0atR_9_2A/zh-cn_image_0000002798751208.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD40CBFC58DCEB2741873D20F3A88A51210186DB7C52117EB7A0B54D27B439ED "单击放大")

