# Hypium是否支持在模拟器上执行测试用例

## 问题现象

Hypium自动化的测试用例是否支持在模拟器上运行以及如何操作。

## 背景知识

* [DevEco Studio](https://developer.huawei.com/consumer/cn/deveco-studio/)提供[使用模拟器](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-emulator-use?ha_source=sousuo&ha_sourceId=89000251)（Emulator），为开发者提供了运行和调试HarmonyOS应用/元服务的便捷方式。模拟器还原了真实设备的基本功能，如屏幕旋转、音量调节、模拟的硬件传感器和指定设备的位置等。这使得您无需拥有不同类型的物理设备，就可以在各种虚拟环境中轻松测试您的应用程序。
* [DevEco Testing Hypium](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hypium-python-guidelines#section16890204264419)以下简称（Hypium）是HarmonyOS平台的UI自动化测试框架，支持开发者使用python语言为应用编写UI自动化测试脚本。

## 解决方案

Hypium自动化测试用例支持在模拟器中运行。步骤如下：

1. 步骤一：DevEco Studio启动模拟器。

   点击菜单栏的Tools > Device Manager > Run如图：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/zCEy2FAPS12KOAs-eY-sjw/zh-cn_image_0000002658808819.png?HW-CC-KV=V1&HW-CC-Date=20261216T093753Z&HW-CC-Expire=31536000000&HW-CC-Sign=B36211459C5B02BCDE98687760623D094774077219ED5974B7F5DF13480BB8DD "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/KVzivaURR26NhSl71C7yPA/zh-cn_image_0000002628409552.png?HW-CC-KV=V1&HW-CC-Date=20261216T093753Z&HW-CC-Expire=31536000000&HW-CC-Sign=B249FAA58123EA15E0E45A953798E01D34F87F0367F2DC84F4D67B46624CEA41 "点击放大")

2. 步骤二：PyCharm运行用例。

   模拟器启动后PyCharm可以查看本地模拟器已连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/flS6nxRLQlOsWL0l9wft1w/zh-cn_image_0000002628569450.png?HW-CC-KV=V1&HW-CC-Date=20261216T093753Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CF8B5A0D29008E3C8020607A01BF6725108030FFF63AB0C32602C24E8B05738 "点击放大")

   单台设备直接执行用例正常运行成功，同时模拟器正常展示用例运行过程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/FK5yh0ICR4uP7SUHhAN8pA/zh-cn_image_0000002658928767.png?HW-CC-KV=V1&HW-CC-Date=20261216T093753Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D8C5B32D0B8C61BDB7060643CED5A71CAE90A3B153B1EEA54E8E7BF03688753 "点击放大")

   多台设备需在user_config.xml指定运行设备的sn，若指定运行设备是模拟器配置如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/8yTC9h5eRhudJm-w5T7cAQ/zh-cn_image_0000002658808821.png?HW-CC-KV=V1&HW-CC-Date=20261216T093753Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF7960432B251B80A2EDA31D0187687BA80829952C903DEA9ABC4A6690102E4F "点击放大")

