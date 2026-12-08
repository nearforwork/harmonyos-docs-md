# 添加Ability

Ability是应用/元服务所具备的能力的抽象，应用的一个Module可以包含一个或多个Ability，元服务仅包含一个Ability。应用/元服务先后提供了两种应用模型：

* Ability组件：包含UI界面，提供展示UI的能力，主要用于和用户交互。
* ExtensionAbility组件：提供特定场景的扩展能力，满足更多的使用场景。

## 在模块中添加Ability

1. 在工程目录选中对应的模块，单击鼠标右键，选择**新建 > Ability**。
2. 设置**Ability名称** ，单击**确认** 完成创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/JQIsZoCSQwWoGAEzyjAkuQ/zh-cn_image_0000002798591290.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A1DC36F00EF8886B26E4FF6AF8B15EAF4C3BEB12D70F032E2C696AF4AB1B0CA "单击放大")

## 在模块中添加Extension Ability

1. 在工程中选中对应的模块，单击鼠标右键，选择**新建> Extension Ability** ，选择不同的场景类型 。
   * **Accessibility** ：用于提供[辅助功能业务/无障碍](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/accessibilitykit-overview)能力。
   * **InputMethod**：用于提供输入法功能业务的能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/au4qDoyRQUKlJAUTNkSl2g/zh-cn_image_0000002827191133.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF2DBD47FB801610FCFF2092C4ED3824AB3C5E33ED80B5C7FFD88DEF56531781 "单击放大")
2. 设置**Ability名称** ，单击**确认** 完成Extension Ability创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/nPIYKwLNQQCNCoFcVsMKVw/zh-cn_image_0000002798751208.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=F396887C6A865ED9A1D9F2371DBA06A62F2B1E56B57F7FD14A8646E06CD6BDA5 "单击放大")

