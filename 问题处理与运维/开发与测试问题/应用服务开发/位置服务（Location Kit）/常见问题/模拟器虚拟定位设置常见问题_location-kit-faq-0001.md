# 模拟器虚拟定位设置常见问题

**Q：使用DevEco Studio模拟器进行地图开发和调试时，如何配置设备模拟器的虚拟定位？**

**A**：DevEco Studio模拟器提供GPS虚拟定位能力，包括模拟设备当前位置、模拟设备运动轨迹、模拟运动场景。

前提条件：已[创建模拟器](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-emulator-create)并[启动模拟器](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-emulator-start-and-close)。

1. 点击模拟器右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/1efdOAgxTp-SN4WvPm9DNw/zh-cn_image_0000002765053126.png?HW-CC-KV=V1&HW-CC-Date=20261216T093752Z&HW-CC-Expire=31536000000&HW-CC-Sign=01AC9F1294B7A307175B4F2D54FC29CFC2F6FFF32673C628AD74184C01F8F9B8)设置按钮，在下拉菜单中选择"GPS"。
2. 在"GPS模拟"弹窗中，选择和配置对应模拟场景。
   * 模拟设备当前位置：选择"手动设置"页签，根据场景需要，输入模拟的"纬度"、"经度"、"高度"、"城市"、"方位"信息。在使用位置服务定位时，获取的当前位置信息即为配置的虚拟位置数据。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/-ptpGUZYSJOKNUGH0_AfdQ/zh-cn_image_0000002765213042.png?HW-CC-KV=V1&HW-CC-Date=20261216T093752Z&HW-CC-Expire=31536000000&HW-CC-Sign=01030ABBA8E93925569FB24C502B05EAA32F9D1EC4A3ABAF7F4B2B9FCC7481BA "点击放大")

   * 模拟设备运动轨迹：选择"导入"页签，上传准备好的gpx格式轨迹文件并打开，设置回放速率。点击播放按钮后，模拟器会模拟设备按照轨迹运动的效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/hZXvESQNTcGzINL9asrk-A/zh-cn_image_0000002765213044.png?HW-CC-KV=V1&HW-CC-Date=20261216T093752Z&HW-CC-Expire=31536000000&HW-CC-Sign=725B8D9B3B16C7AA7A25856361954EEA0A16A2C004939E71C7F2302B02A17942 "点击放大")

   * 模拟运动场景：选择"场景模拟"页签，模拟器提供了"户外跑步"、"户外骑行"、"驾驶导航"三种运动场景，点击对应的开始按钮后，模拟器会模拟设备正在进行对应运动的效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/Mugo_qayT4aow84s1ipK9w/zh-cn_image_0000002794571613.png?HW-CC-KV=V1&HW-CC-Date=20261216T093752Z&HW-CC-Expire=31536000000&HW-CC-Sign=574B1A75C56715A78B1A8B344462D65B710A30E4809E24E8FAD4DABEB4340699 "点击放大")

