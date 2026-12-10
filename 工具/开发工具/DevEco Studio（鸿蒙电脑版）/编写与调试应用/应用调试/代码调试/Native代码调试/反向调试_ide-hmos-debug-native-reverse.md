# 反向调试

针对C/C++开发场景，鸿蒙电脑DevEco Studio在提供基础调试能力的基础上，同时提供反向调试能力，帮助开发者更好地理解代码和更迅速定位问题。

反向调试是指在调试过程中可以回退到历史行和历史断点，查看历史调试信息，包括线程、堆栈和变量信息。支持的调试操作为：

* 进入/退出反向调试模式。
* 反向Step Over回退到历史行。
* 反向Resume执行到历史断点。
* 在程序执行历史的记录点上查看全局、静态、局部变量值。

## 前提条件

在**文件 > 设置 > 扩展 > C++调试** 界面，勾选**开启反向调试** 后点击**应用**，开启C++反向调试开关。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/v7iLcBy7RHem4GkM3aK0pQ/zh-cn_image_0000002798751164.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=3904E6461FA8C29B72895F5D648A5607042608E7E5EBE22EB193BC87B0C2D070)

## 操作步骤

1. 设置断点，进入调试模式。
2. 开启反向调试开关后，在调试器中会出现反向调试相关按钮。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/rUykDYzMS5a2IXLxzn9YIg/zh-cn_image_0000002827191085.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCDA302C45AD3DBE45F407A10980C4105D3A5A7BABAC0A2A29A207852D865C48 "单击放大")

   需要查看历史调试信息时，点击"Open Reverse Mode"按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/3CWdcO7VTP-RJZ21hqixCg/zh-cn_image_0000002798591244.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=95D5BF8377A45F6B4B346DC7BB0D442113058C4504C2026B507611EBDDF9B647 "单击放大")进入反向调试模式，您可以在此模式下进行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/VioqxMyZQl-pebHg2cBE5A/zh-cn_image_0000002827191095.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=813B20DBB6B8C0DEB7FE886E3A29424BB800E68B8E8FDD84B3C14840E0A2FEE1)

   其中，操作按钮说明如下：
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/iDyoVHPLTzuObHsZe7fMTQ/zh-cn_image_0000002798751170.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=02D3E3896EFC9A2B216B3CC10B34BAF58B1A8CF5C1099546F334F51A4884DE7F)：退出反向调试模式。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/eo9G-EnkSgiTD69rLrExXw/zh-cn_image_0000002827031139.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=170C11B095E228DA5D9168931D56D72F32BC2B320846EBFD6BDC029AADBC1313 "单击放大")：切换当前高亮行到下一个历史断点，并显示断点相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/i1gFQpX7RdK8L4ZWetD2zg/zh-cn_image_0000002798591254.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=645B91C884EA9E3736AEBF785E8B290707EA136E4C90B7DA0E10AAE40729B7AF "单击放大")：切换当前高亮行到上一个历史断点，并显示断点相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/YqX_J-N4RgqBzrEtoIQeSg/zh-cn_image_0000002798751166.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F90BF915B1B235EF620D140962A68AFD4427461A1A706AF7052540C6BA8DADA "单击放大")：切换当前高亮行到下一个历史行，并显示历史行相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/ekWhsLnnTu2TmZX3wOhSiQ/zh-cn_image_0000002798751162.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=B616C5BFBC0CB18C85B12AF5E94EEE10E7473CC6484C671F3AFB6B3D05E0412F)：切换当前高亮行到上一个历史行，并显示历史行相关信息。

## 时间线视图

进入反向调试模式后，支持C++调试流程中停留过的历史断点和历史行之间的跳转和调试信息查看。

图中的红点表示历史停留过的断点或行，点击跳转到对应断点或行，并显示相关栈帧信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/F-4UMUxvQHW_V4Q3ym9y9A/zh-cn_image_0000002798591252.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C01E953E60585FFDD105B7389863253B6197032EC593F400598198E0E603A99)

