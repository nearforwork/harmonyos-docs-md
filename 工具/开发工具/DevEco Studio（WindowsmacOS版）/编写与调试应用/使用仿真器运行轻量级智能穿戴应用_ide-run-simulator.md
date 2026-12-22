# 使用仿真器运行轻量级智能穿戴应用

DevEco Studio提供的**Simulator**可以运行和调试Lite Wearable设备上的HarmonyOS应用，兼容签名与不签名两种类型的HAP。

## 操作步骤

1. 在DevEco Studio右上角的设备框中选择**Huawei Lite Wearable Simulator。**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/1tzErbcVSIeznqwTMpuo9A/zh-cn_image_0000002838711303.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF2412FBAC45D3BFFA08D7DB8134D7BCEDEC0A0CEAB981240C42750E9DC9E383)
2. 点击**Run** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/gCZDKFUJQPehe73vXapjFQ/zh-cn_image_0000002810591370.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BFF1A92BBDC1570795B56DEC46C552D552AD26CE924A1887D82BB2105F5A592)或**Debug** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/2VHrg9RjRtaPWn2pqEDSwg/zh-cn_image_0000002838711297.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A81DABA39C00D3D8FD1DBF38101A74FAA30A1FE4E9BA1024ED4416AB7D25BC2)按钮，在弹框中选择设备形状和分辨率，点击**OK** 按钮，开始运行或调试应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/OPmfi4M4RSSL2IVS_onArA/zh-cn_image_0000002838711291.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=3176E7B78C8D47A5017CB9FA375469AD6BC14171C988C0E1701B030F25DC0526 "单击放大")
3. DevEco Studio会启动编译构建和安装，完成后应用即可运行在Simulator上。

## 功能介绍

在Simulator界面中，点击设备上方的**More**可展开更多功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/JWuLBc0hQ9qsc4tJES5uog/zh-cn_image_0000002838711299.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=5470C49D01BE894617521F6FE36BB4CF758C9A03E6BD03384EBB6A72CC35154D)

### 屏幕

* **Turn screen on：**控制屏幕开关。
* **Keep screen on：** 控制屏幕是否保持常亮状态。关闭开关时，息屏计时结束后，屏幕自动关闭，同时**Turn screen on** 开关自动关闭。开启屏幕后，打开**Keep screen on**开关才能使屏幕常亮。
* **Brightness adjustment mode：** 调节屏幕亮度。
  * **Manual：** 手动调节，可拖动滑动条，或直接输入亮度。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/EhfNvN3zRqC1aPBwb9kmlQ/zh-cn_image_0000002838711293.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=87A3F2E51B49C5CAA1A8DFB137C8167852564893CBFF8F967213BED5E5FF6F56)
  * **Automatic：**自动调节。
* **Resolution：** 运行/调试模式下暂不支持调整分辨率，如需调整，请停止运行后，按照[操作步骤](#section1332819367496)选择分辨率。

### 传感器

仿真器提供了虚拟传感器来模拟硬件传感器的能力。在该界面，您可以调节不同的传感器来测试您的应用，使用[@system.sensor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-system-sensor)模块监听传感器值的变化，使用[@system.geolocation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-system-location)模块监听地理位置的变化。仿真器提供以下虚拟传感器：

* **On-body status**：传感器所在设备穿戴状态，包括已穿戴和未穿戴。
* **Barometer：**气压传感器用于测量环境气压，单位为Pa。
* **Heart rate：**心率传感器用于测量心率数值，拖动滑动条，或直接输入心率大小。
* **Step count：**计步传感器用于统计行走步数，拖动滑动条，或直接输入步数。
* **Geographic location：**输入经度、纬度，模拟设备所处的地理位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/MdlzaMFLQcKBBaTM6hCzrw/zh-cn_image_0000002810591366.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=5713BD781FF9588B50551AFA9E744FF1754F0673A21A1B1EBD3522799E2CE157)

### 电池

您可以通过仿真器模拟不同的电池状态，包括以下三种充电状态，也可以手动输入或拖动滑动条来改变电量大小。在应用中，您可以通过[@system.battery](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-system-battery)模块查询仿真器的剩余电量以及充电状态。

* Not charging：未充电。
* Charging：正在充电。
* Wireless charging：无线充电。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/VXCF_tbeTsCIrNfH4m1Yrg/zh-cn_image_0000002810431364.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C51FB30AF7DD36FB40D5CED7BF1EA5DA1ED171C8F4CF4CCD7C0FA9CEC10C0C8)

### 设备设置

您可以更改设备的语言和地区，当前仅运行模式可以更改，调试模式暂不支持。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/RVUfgaAbQLi9LyGE4PpHSw/zh-cn_image_0000002810591362.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F7D68C86E8045F266F342E36A93DD34B66FAEEA8963784631A37260BB4B8419)

### 调试

* **Screen coordinate system** **：** 开启屏幕坐标系后，将光标移动到表盘上时，会显示屏幕坐标。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/Shp6PV1PQYSjVlhp7jMhFw/zh-cn_image_0000002810591374.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=5487582EB870D8B56D22E4DF688BEE1DB4A21E12BC1B3FA9DA70CEC7BA8025BC "单击放大")
* **Show device mask** **：** 关闭开关后，表盘周围的表冠颜色淡化。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/yLb_sqblTluLxhDehggdcA/zh-cn_image_0000002810591368.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB2389300167BAA442E7E30ABDA130BB18DED0463EABCDBE7F46579567CFC084 "单击放大")

