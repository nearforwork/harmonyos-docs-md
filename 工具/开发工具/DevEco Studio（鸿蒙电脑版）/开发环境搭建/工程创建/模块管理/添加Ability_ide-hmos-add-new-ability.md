# 添加Ability

Ability是应用/元服务所具备的能力的抽象，应用的一个Module可以包含一个或多个Ability，元服务仅包含一个Ability。应用/元服务先后提供了两种应用模型：

* Ability组件：包含UI界面，提供展示UI的能力，主要用于和用户交互。
* ExtensionAbility组件：提供特定场景的扩展能力，满足更多的使用场景。

## 在模块中添加Ability

1. 在工程目录选中对应的模块，单击鼠标右键，选择**新建 > Ability**。
2. 设置**Ability名称** ，单击**确认** 完成创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/a997xFzWQoOkDFskSJGmEA/zh-cn_image_0000002791841142.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B815356FB3C3911E1EAB7E9FC95242986BB16A4113CEF1F3AB3BB44AE9650FB "点击放大")

## 在模块中添加Extension Ability

1. 在工程中选中对应的模块，单击鼠标右键，选择**新建> Extension Ability** ，选择不同的场景类型 。
   * **Accessibility** ：用于提供[辅助功能业务/无障碍](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/accessibilitykit-overview)能力。
   * **InputMethod**：用于提供输入法功能业务的能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/FOUdUys2R52X9nD0Y4IvAA/zh-cn_image_0000002820721083.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB5073DE56C03517528226FD5F83CDE2C52F643AAF73815612D01D051AE3121D "点击放大")
2. 设置**Ability名称** ，单击**确认** 完成Extension Ability创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/nkdwK2-zRpqO5ztPyjt_-w/zh-cn_image_0000002792001116.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1F83EC053FFB39D010B649B98BCC8DBEB829EDA3172FE9CD3D332BBADB3463D "点击放大")

