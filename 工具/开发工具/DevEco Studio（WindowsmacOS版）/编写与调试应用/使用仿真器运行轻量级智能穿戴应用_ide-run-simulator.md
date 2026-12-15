# 使用仿真器运行轻量级智能穿戴应用

DevEco Studio提供的**Simulator**可以运行和调试Lite Wearable设备上的HarmonyOS应用，兼容签名与不签名两种类型的HAP。

## 操作步骤

1. 在DevEco Studio右上角的设备框中选择**Huawei Lite Wearable Simulator。**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/R7FZ0SppQXWjCJ_PTjlgIw/zh-cn_image_0000002821822589.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=89B6BABC0EB261123AF1B8ECEB0205E5D1EFBAE08C9F668436C16D699D406A6B)
2. 点击**Run** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/bfu_tSKcQkiEiXuTwj6X0g/zh-cn_image_0000002792862698.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=B869DAC8EA72D21C899A4CEE4D0B2B637B9A22AEA83ADCA2737F43D0C43F906B)或**Debug** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/gbYVOC2ERq2liVLo2gPOMw/zh-cn_image_0000002792862688.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6305EF00B081F66BBC68ECCAE7493B6FD488B65B5ED1B1A624B244E310CC7CE)按钮，在弹框中选择设备形状和分辨率，点击**OK** 按钮，开始运行或调试应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/JHLR3GhwQuWDa_MOqHeP9A/zh-cn_image_0000002793022652.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=35C278EEFD036E99705D0B9E7B9E287E9D8D296F609D74802A5EB2BB56C30C87 "单击放大")
3. DevEco Studio会启动编译构建和安装，完成后应用即可运行在Simulator上。

## 功能介绍

在Simulator界面中，点击设备上方的**More**可展开更多功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/YqSIzcp1Tiyt8XhmWFMY6w/zh-cn_image_0000002793022658.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=29CEA46A26BFDD95C25D8866D42E514481A5A7B5ECDBF2FDC726B98D117AC49D)

### 屏幕

* **Turn screen on：**控制屏幕开关。
* **Keep screen on：** 控制屏幕是否保持常亮状态。关闭开关时，息屏计时结束后，屏幕自动关闭，同时**Turn screen on** 开关自动关闭。开启屏幕后，打开**Keep screen on**开关才能使屏幕常亮。
* **Brightness adjustment mode：** 调节屏幕亮度。
  * **Manual：** 手动调节，可拖动滑动条，或直接输入亮度。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/0r-45uR4RLOlSSC2awN3xQ/zh-cn_image_0000002821742603.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=00A2D5AB4737849D34AED3EAE8602EB566A0C0D555C71873804F184C186AD93A)
  * **Automatic：**自动调节。
* **Resolution：** 运行/调试模式下暂不支持调整分辨率，如需调整，请停止运行后，按照[操作步骤](#section1332819367496)选择分辨率。

### 传感器

仿真器提供了虚拟传感器来模拟硬件传感器的能力。在该界面，您可以调节不同的传感器来测试您的应用，使用[@system.sensor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-system-sensor)模块监听传感器值的变化，使用[@system.geolocation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-system-location)模块监听地理位置的变化。仿真器提供以下虚拟传感器：

* **On-body status**：传感器所在设备穿戴状态，包括已穿戴和未穿戴。
* **Barometer：**气压传感器用于测量环境气压，单位为Pa。
* **Heart rate：**心率传感器用于测量心率数值，拖动滑动条，或直接输入心率大小。
* **Step count：**计步传感器用于统计行走步数，拖动滑动条，或直接输入步数。
* **Geographic location：**输入经度、纬度，模拟设备所处的地理位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/m12Z230sSCSOn4c4Z-5tJA/zh-cn_image_0000002792862692.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8627A273FEFE885544F1091DBE854AC8210349C99610EAD54AF34287B194E11)

### 电池

您可以通过仿真器模拟不同的电池状态，包括以下三种充电状态，也可以手动输入或拖动滑动条来改变电量大小。在应用中，您可以通过[@system.battery](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-system-battery)模块查询仿真器的剩余电量以及充电状态。

* Not charging：未充电。
* Charging：正在充电。
* Wireless charging：无线充电。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/ytImQDAWSC6XiUqJ90t80A/zh-cn_image_0000002821822591.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=1301EEA083AAD007A4F33C0672D52C498E3A40693AB38239ABF188BAE2BFCC01)

### 设备设置

您可以更改设备的语言和地区，当前仅运行模式可以更改，调试模式暂不支持。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/14-jGOPyR6iVV8gUvPhEZw/zh-cn_image_0000002792862686.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=80A69F393D2F6D8229FCE54D78C2F8B2F1C2F1966C0494A3421C81BC03E7DA0C)

### 调试

* **Screen coordinate system** **：** 开启屏幕坐标系后，将光标移动到表盘上时，会显示屏幕坐标。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/mSpkOmaSShq32rXDTCwctw/zh-cn_image_0000002821822601.gif?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=260638A16FEC672D4544F17EF8892F66F066181612DD7BF49CD802D72E1CB845 "单击放大")
* **Show device mask** **：** 关闭开关后，表盘周围的表冠颜色淡化。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/KDo5peZ0Sw2YifSJJb9sZg/zh-cn_image_0000002821822597.gif?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E09B1103ADDBC4DEC636FDE8988C5B81B71C14338996FAF5939EA231E875272 "单击放大")

