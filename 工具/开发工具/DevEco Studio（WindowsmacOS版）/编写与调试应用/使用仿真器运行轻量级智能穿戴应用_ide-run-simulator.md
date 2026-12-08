# 使用仿真器运行轻量级智能穿戴应用

DevEco Studio提供的**Simulator**可以运行和调试Lite Wearable设备上的HarmonyOS应用，兼容签名与不签名两种类型的HAP。

## 操作步骤

1. 在DevEco Studio右上角的设备框中选择**Huawei Lite Wearable Simulator。**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/LeA6fhASTK6xAG9rw0mF7g/zh-cn_image_0000002821822589.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3F513F2BF59959804840E2A08F89A18E8B745BE0B292EADCD959C184AE0B7BB)
2. 点击**Run** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/jZIsg-jwSA-rHFKGiueTQA/zh-cn_image_0000002792862698.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=12D9263FA84CAC596706B4B12DB09EAA3F12E7C94549FD21362C9E6B3BD071FE)或**Debug** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/TFovqOeDTBSD74p_64TvrQ/zh-cn_image_0000002792862688.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CE71873E1EF1210AE48AC99474FB3DC48BEC4601EBE9ED52F497E2FAA6FCDAF)按钮，在弹框中选择设备形状和分辨率，点击**OK** 按钮，开始运行或调试应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/IDtb82_6Ro-XuIWZmgvZPQ/zh-cn_image_0000002793022652.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F4643E8CA7508D786F4044A15A83FA291B0F79213D367615CC920710F8D7FDE "单击放大")
3. DevEco Studio会启动编译构建和安装，完成后应用即可运行在Simulator上。

## 功能介绍

在Simulator界面中，点击设备上方的**More**可展开更多功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/K29rWdDiSHqRQtHbFo4wWA/zh-cn_image_0000002793022658.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=F293F67D5CD587EE52B810A78793574E3819F09C40BC0E4F15870A02D16321DC)

### 屏幕

* **Turn screen on：**控制屏幕开关。
* **Keep screen on：** 控制屏幕是否保持常亮状态。关闭开关时，息屏计时结束后，屏幕自动关闭，同时**Turn screen on** 开关自动关闭。开启屏幕后，打开**Keep screen on**开关才能使屏幕常亮。
* **Brightness adjustment mode：** 调节屏幕亮度。
  * **Manual：** 手动调节，可拖动滑动条，或直接输入亮度。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/QUZhUJm1SryqEAcPmWEC6A/zh-cn_image_0000002821742603.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=2532D23199367ADF309993763E3D35943E0B47960F4DF38698FACEAAFEC6C9D3)
  * **Automatic：**自动调节。
* **Resolution：** 运行/调试模式下暂不支持调整分辨率，如需调整，请停止运行后，按照[操作步骤](#section1332819367496)选择分辨率。

### 传感器

仿真器提供了虚拟传感器来模拟硬件传感器的能力。在该界面，您可以调节不同的传感器来测试您的应用，使用[@system.sensor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-system-sensor)模块监听传感器值的变化，使用[@system.geolocation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-system-location)模块监听地理位置的变化。仿真器提供以下虚拟传感器：

* **On-body status**：传感器所在设备穿戴状态，包括已穿戴和未穿戴。
* **Barometer：**气压传感器用于测量环境气压，单位为Pa。
* **Heart rate：**心率传感器用于测量心率数值，拖动滑动条，或直接输入心率大小。
* **Step count：**计步传感器用于统计行走步数，拖动滑动条，或直接输入步数。
* **Geographic location：**输入经度、纬度，模拟设备所处的地理位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/Fq0jUR1sQjuphpT1z-IsiQ/zh-cn_image_0000002792862692.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD29E8B6229A2D334CB8DDF0CB28613DF62FF75AC89E5BAED0F1A1CD30DE4FDD)

### 电池

您可以通过仿真器模拟不同的电池状态，包括以下三种充电状态，也可以手动输入或拖动滑动条来改变电量大小。在应用中，您可以通过[@system.battery](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-system-battery)模块查询仿真器的剩余电量以及充电状态。

* Not charging：未充电。
* Charging：正在充电。
* Wireless charging：无线充电。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/BV40KhNXTmu-TpTFdKLcaA/zh-cn_image_0000002821822591.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=74F4665ADA6D2179A7DFF21177AB53862F7FB2554E719430D60D3873FE2DCE4A)

### 设备设置

您可以更改设备的语言和地区，当前仅运行模式可以更改，调试模式暂不支持。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/ccUNcjZNS5qdS4K-iUWe3g/zh-cn_image_0000002792862686.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=0876E886941A6D34F853D367D164CD8CCA3C82372A4077987CE35AD973F82870)

### 调试

* **Screen coordinate system** **：** 开启屏幕坐标系后，将光标移动到表盘上时，会显示屏幕坐标。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/3J9HlUHORIeDOb-3BYJhgw/zh-cn_image_0000002821822601.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=5296DC2D1E827A769B6EE85E33A6FC7E5F5396593B68A4EC5D670DD620ED0700 "单击放大")
* **Show device mask** **：** 关闭开关后，表盘周围的表冠颜色淡化。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/jwlIGMF_SBO2v1rRVY9jPw/zh-cn_image_0000002821822597.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F202A64700219985B37AB3292EDFBFBEC232CBCA34E53C3440CB8532D4CAC10 "单击放大")

