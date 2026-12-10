# 使用仿真器运行轻量级智能穿戴应用

DevEco Studio提供的**Simulator**可以运行和调试Lite Wearable设备上的HarmonyOS应用，兼容签名与不签名两种类型的HAP。

## 操作步骤

1. 在DevEco Studio右上角的设备框中选择**Huawei Lite Wearable Simulator。**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/u0vviCIzQY6InqxuxXP5FA/zh-cn_image_0000002821822589.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=1726B4D4F66D756A3770E8422C2EBBDD1D079A9B8C944D7736D82895A62CD53A)
2. 点击**Run** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/6XzkrzjOS9WZwwCFHILxCg/zh-cn_image_0000002792862698.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F674677BDE2046F6B1FD597CD985334F6ABAAF374F5413C351B7D017F5357C3)或**Debug** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/qEQTpIagQEaOpknZZLY7AA/zh-cn_image_0000002792862688.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=EEDC97D650624CC77B700634300950627F6C256D99254C0C120615D1489F4BA3)按钮，在弹框中选择设备形状和分辨率，点击**OK** 按钮，开始运行或调试应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/kLqivKw8QcW_IujbOqPK4w/zh-cn_image_0000002793022652.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDB8559C1BC109507BB592D8A3278AC4ADF14F756203DC7A60147008ED50B7E5 "单击放大")
3. DevEco Studio会启动编译构建和安装，完成后应用即可运行在Simulator上。

## 功能介绍

在Simulator界面中，点击设备上方的**More**可展开更多功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/cTklrSewQUWoS-SI17iklw/zh-cn_image_0000002793022658.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB8C598017A7F97687BAF93EB044EEA32DA08A04169C431DA43B6611C26023D8)

### 屏幕

* **Turn screen on：**控制屏幕开关。
* **Keep screen on：** 控制屏幕是否保持常亮状态。关闭开关时，息屏计时结束后，屏幕自动关闭，同时**Turn screen on** 开关自动关闭。开启屏幕后，打开**Keep screen on**开关才能使屏幕常亮。
* **Brightness adjustment mode：** 调节屏幕亮度。
  * **Manual：** 手动调节，可拖动滑动条，或直接输入亮度。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/eKg82MfPR2a6ozA-7bgpgw/zh-cn_image_0000002821742603.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D8056644FE3070D1C51C4DA9709155D427FFA42F82B34308681191DC2C6E0FC)
  * **Automatic：**自动调节。
* **Resolution：** 运行/调试模式下暂不支持调整分辨率，如需调整，请停止运行后，按照[操作步骤](#section1332819367496)选择分辨率。

### 传感器

仿真器提供了虚拟传感器来模拟硬件传感器的能力。在该界面，您可以调节不同的传感器来测试您的应用，使用[@system.sensor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-system-sensor)模块监听传感器值的变化，使用[@system.geolocation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-system-location)模块监听地理位置的变化。仿真器提供以下虚拟传感器：

* **On-body status**：传感器所在设备穿戴状态，包括已穿戴和未穿戴。
* **Barometer：**气压传感器用于测量环境气压，单位为Pa。
* **Heart rate：**心率传感器用于测量心率数值，拖动滑动条，或直接输入心率大小。
* **Step count：**计步传感器用于统计行走步数，拖动滑动条，或直接输入步数。
* **Geographic location：**输入经度、纬度，模拟设备所处的地理位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/13IEpBWmQs2ALzUJ6mtGNQ/zh-cn_image_0000002792862692.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=BECFD43071D6A77CDEB32091C18116E024F7494BC0EA9B3E68D10936DA352A1B)

### 电池

您可以通过仿真器模拟不同的电池状态，包括以下三种充电状态，也可以手动输入或拖动滑动条来改变电量大小。在应用中，您可以通过[@system.battery](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-system-battery)模块查询仿真器的剩余电量以及充电状态。

* Not charging：未充电。
* Charging：正在充电。
* Wireless charging：无线充电。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/FEQAUZIGTBe5OSgHgjrIRw/zh-cn_image_0000002821822591.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=53CDA89C79DE79D0C0315ABA2097C730C9C7AC366D0A62AA537E95E1E684B1B7)

### 设备设置

您可以更改设备的语言和地区，当前仅运行模式可以更改，调试模式暂不支持。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/TXqZMmWvQ-6L3jyWTW6YlQ/zh-cn_image_0000002792862686.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=2ED7516251808800B312BCBE675E69DCEA499AD78DA55D8623C5D4911780EDE5)

### 调试

* **Screen coordinate system** **：** 开启屏幕坐标系后，将光标移动到表盘上时，会显示屏幕坐标。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/b-PRj_AWRmmYam6J_jJ3yQ/zh-cn_image_0000002821822601.gif?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=C569F95917ECC6FAB8C62AD5D0C4B4AE2AF91651712A7020230F800D23988B28 "单击放大")
* **Show device mask** **：** 关闭开关后，表盘周围的表冠颜色淡化。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/GMhydXggQtGmvX_K7zu5iw/zh-cn_image_0000002821822597.gif?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=0960F9F9FCAFE4249D251FFEAB24CFA365523F26965E871431609FF77FB013BD "单击放大")

