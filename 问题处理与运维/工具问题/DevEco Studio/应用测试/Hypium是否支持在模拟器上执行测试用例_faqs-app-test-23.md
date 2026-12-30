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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/zCEy2FAPS12KOAs-eY-sjw/zh-cn_image_0000002658808819.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A34F978CABE12F147A2C98B63FCBA8DA61681320C535D2DBE8BF95FB13B65FB "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/KVzivaURR26NhSl71C7yPA/zh-cn_image_0000002628409552.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=873C5AB245F978917F59FF1C2D03F8781B8738B2BD92988E97E122456297CE74 "点击放大")

2. 步骤二：PyCharm运行用例。

   模拟器启动后PyCharm可以查看本地模拟器已连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/flS6nxRLQlOsWL0l9wft1w/zh-cn_image_0000002628569450.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=9026A60A01430A4FF7D19EA4E659F80FC798C2DA22D95198A2C2263ECC9D2278 "点击放大")

   单台设备直接执行用例正常运行成功，同时模拟器正常展示用例运行过程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/FK5yh0ICR4uP7SUHhAN8pA/zh-cn_image_0000002658928767.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD805A95275C22955141F7DC71CAE0260713CC155158DBFD184D7F43EF5864D6 "点击放大")

   多台设备需在user_config.xml指定运行设备的sn，若指定运行设备是模拟器配置如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/8yTC9h5eRhudJm-w5T7cAQ/zh-cn_image_0000002658808821.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=0704AAE9937AF7F5D57DFC268ABCC471382473E7F081924DC1C13CA66AD56187 "点击放大")

