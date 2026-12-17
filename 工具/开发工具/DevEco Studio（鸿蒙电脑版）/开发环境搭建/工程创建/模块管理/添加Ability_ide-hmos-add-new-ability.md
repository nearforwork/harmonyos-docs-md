# 添加Ability

Ability是应用/元服务所具备的能力的抽象，应用的一个Module可以包含一个或多个Ability，元服务仅包含一个Ability。应用/元服务先后提供了两种应用模型：

* Ability组件：包含UI界面，提供展示UI的能力，主要用于和用户交互。
* ExtensionAbility组件：提供特定场景的扩展能力，满足更多的使用场景。

## 在模块中添加Ability

1. 在工程目录选中对应的模块，单击鼠标右键，选择**新建 > Ability**。
2. 设置**Ability名称** ，单击**确认** 完成创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/dTiWCcgVSuaWr3ulNAgPBw/zh-cn_image_0000002810167120.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0CC4CCE0C7471B4FD11A7F343BC51C77A5F92EA8E54F609A30F2B17DBC7E5D3 "单击放大")

## 在模块中添加Extension Ability

1. 在工程中选中对应的模块，单击鼠标右键，选择**新建> Extension Ability** ，选择不同的场景类型 。
   * **Accessibility** ：用于提供[辅助功能业务/无障碍](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/accessibilitykit-overview)能力。
   * **InputMethod**：用于提供输入法功能业务的能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/YYbe0Cb2R5-dLTqywQyjvw/zh-cn_image_0000002810327108.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0C542436C31DAD7C88F7E9DECF673852B0EFA554F9AFF04B9F0EDE3DBC44E61)
2. 设置**Ability名称** ，单击**确认** 完成Extension Ability创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/qFBfj3rXSzGlywGHpRBF0w/zh-cn_image_0000002838447053.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=2246FC039B887021C1F57AC7D53B9FD8411DF6C8DB4C6172880BD6BE9F079AE5 "单击放大")

