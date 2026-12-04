# 使用仿真器运行轻量级智能穿戴应用

DevEco Studio提供的**Simulator**可以运行和调试Lite Wearable设备上的HarmonyOS应用，兼容签名与不签名两种类型的HAP。

## 操作步骤

1. 在DevEco Studio右上角的设备框中选择**Huawei Lite Wearable Simulator。**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/jMCbs4cLQU-J9Oq8M2Hb8A/zh-cn_image_0000002821822589.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB977214FCA0B2C45BDE8631DAA8BC85AE917142509673970BD386A3020B3739)
2. 点击**Run** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/934oxaQDTdGK-tb8bIIPOg/zh-cn_image_0000002792862698.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C18672AF8C5D55D25DFF7CD07A286EDF3C766DA9601D54925A9B4F7AC276455)或**Debug** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/6WUM2sq1QKa97OmiHpfhJA/zh-cn_image_0000002792862688.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=E22DB1D477006A82410EC55F02FCAE4BEB29C0670B0F3CD8A7C7E87135C35CA5)按钮，在弹框中选择设备形状和分辨率，点击**OK** 按钮，开始运行或调试应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/RH29jBaIRwSelO3G2I5wuQ/zh-cn_image_0000002793022652.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=55FE8835F91798E0FEFEDA15B0CF52B464148442CCC1218A945246392466C024 "点击放大")
3. DevEco Studio会启动编译构建和安装，完成后应用即可运行在Simulator上。

## 功能介绍

在Simulator界面中，点击设备上方的**More**可展开更多功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/FuZdKdkYSG-JCM5AIsbdCQ/zh-cn_image_0000002793022658.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2094850B91618F8E3B2BE15C5FFFC5578FB18EC8B7421ACA11127BB5D0BB154)

### 屏幕

* **Turn screen on：**控制屏幕开关。
* **Keep screen on：** 控制屏幕是否保持常亮状态。关闭开关时，息屏计时结束后，屏幕自动关闭，同时**Turn screen on** 开关自动关闭。开启屏幕后，打开**Keep screen on**开关才能使屏幕常亮。
* **Brightness adjustment mode：** 调节屏幕亮度。
  * **Manual：** 手动调节，可拖动滑动条，或直接输入亮度。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/Nt_EpHArRhGzJd6wHxroJg/zh-cn_image_0000002821742603.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6AD80D58ADEFA0220012E84DFB95F74C493F67B90C81C40CFD7B6F892CDE6AE)
  * **Automatic：**自动调节。
* **Resolution：** 运行/调试模式下暂不支持调整分辨率，如需调整，请停止运行后，按照[操作步骤](#section1332819367496)选择分辨率。

### 传感器

仿真器提供了虚拟传感器来模拟硬件传感器的能力。在该界面，您可以调节不同的传感器来测试您的应用，使用[@system.sensor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-system-sensor)模块监听传感器值的变化，使用[@system.geolocation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-system-location)模块监听地理位置的变化。仿真器提供以下虚拟传感器：

* **On-body status**：传感器所在设备穿戴状态，包括已穿戴和未穿戴。
* **Barometer：**气压传感器用于测量环境气压，单位为Pa。
* **Heart rate：**心率传感器用于测量心率数值，拖动滑动条，或直接输入心率大小。
* **Step count：**计步传感器用于统计行走步数，拖动滑动条，或直接输入步数。
* **Geographic location：**输入经度、纬度，模拟设备所处的地理位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/gXrhbVpGSzSX4LBsxTSh3Q/zh-cn_image_0000002792862692.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCB22B3EBBA4713C3087A808EC4370C61EA3E1F6A7594C11CFAD034F571DBEE4)

### 电池

您可以通过仿真器模拟不同的电池状态，包括以下三种充电状态，也可以手动输入或拖动滑动条来改变电量大小。在应用中，您可以通过[@system.battery](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-system-battery)模块查询仿真器的剩余电量以及充电状态。

* Not charging：未充电。
* Charging：正在充电。
* Wireless charging：无线充电。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/lXv5Vi01TxONFQsTjmmGNw/zh-cn_image_0000002821822591.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EF308920C9DD4F7D44F7419EE7623B29FDD0E952BFE9390999B6B029FB25EFC)

### 设备设置

您可以更改设备的语言和地区，当前仅运行模式可以更改，调试模式暂不支持。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/ADkfWtA6TGK5-SGyB6kyWQ/zh-cn_image_0000002792862686.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=B97757AFAA24B36CBC3595C44BD6FAC408C87827259C4EDC4551E66049EE6A81)

### 调试

* **Screen coordinate system** **：** 开启屏幕坐标系后，将光标移动到表盘上时，会显示屏幕坐标。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/8QzrF1rPQZuxqqAxvMHDjg/zh-cn_image_0000002821822601.gif?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=258CEEFA3BBD0EE72222C7FA653CF8EB19282C20766CC526DCBD7E2320C6E9EB "点击放大")
* **Show device mask** **：** 关闭开关后，表盘周围的表冠颜色淡化。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/xvAgYYvlT0mWtuhr5HS_bg/zh-cn_image_0000002821822597.gif?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=1536F9CE501BA9E28646723507D9D08E0B63A98F93F55FD5C841DD88927E5E62 "点击放大")

