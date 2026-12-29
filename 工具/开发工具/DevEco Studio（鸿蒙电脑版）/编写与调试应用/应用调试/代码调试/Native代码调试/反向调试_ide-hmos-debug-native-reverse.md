# 反向调试

针对C/C++开发场景，鸿蒙电脑DevEco Studio在提供基础调试能力的基础上，同时提供反向调试能力，帮助开发者更好地理解代码和更迅速定位问题。

反向调试是指在调试过程中可以回退到历史行和历史断点，查看历史调试信息，包括线程、堆栈和变量信息。支持的调试操作为：

* 进入/退出反向调试模式。
* 反向Step Over回退到历史行。
* 反向Resume执行到历史断点。
* 在程序执行历史的记录点上查看全局、静态、局部变量值。

## 前提条件

在**文件 > 设置 > 扩展 > C++调试** 界面，勾选**开启反向调试** 后点击**应用**，开启C++反向调试开关。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/D8oFtQfNSBWUPWJHJnVpng/zh-cn_image_0000002838447009.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AADB699EE1CE86AA3F21E153D957936E3E20FD0FB9C68FF90B5A3E153FA315E)

## 操作步骤

1. 设置断点，进入调试模式。
2. 开启反向调试开关后，在调试器中会出现反向调试相关按钮。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/3-979WcQRE2oTIfJgJ-WTQ/zh-cn_image_0000002838447007.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAF16B3D2AA46C08CA24FEDF920AD8DAB4068B9E0D8170259D36FD9E11F86612 "单击放大")

   需要查看历史调试信息时，点击"Open Reverse Mode"按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/geeLaNOQR_qlHxOpINmtKw/zh-cn_image_0000002810167076.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EEA712CE5869DCE58335DDCC357F94D8D158F057CD16C04DA2A6F1E428087EA "单击放大")进入反向调试模式，您可以在此模式下进行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/05gLxo9KRXaOaAMt_S33kg/zh-cn_image_0000002838367001.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F518559F477279BBDC905CBFFC487620A5839F46821E325D1610E9932AB2D30)

   其中，操作按钮说明如下：
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/VxZAwedZR5GcQvmBtHlr4g/zh-cn_image_0000002810327068.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B6039EBDCE67478635134499F809A8459E0DE0E7D51DA2FA4060B4BF19BD659)：退出反向调试模式。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/LrLMQJRGQ7ybw3hCs8zmGw/zh-cn_image_0000002810327066.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB4CD681E84823C739EE2230C3EE2B9741C865879D206A52D767EFB6C21F51D8 "单击放大")：切换当前高亮行到下一个历史断点，并显示断点相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/kQFygHNkRgeuM5B8Y8joSw/zh-cn_image_0000002810167082.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1B70214BF9F7D9A0FB3539DFDA11C95200A8A67B76E9F77823A6FB2B53D1277 "单击放大")：切换当前高亮行到上一个历史断点，并显示断点相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/FWLNZpE8TRWSn8fJryvuDw/zh-cn_image_0000002810167078.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA82F3ADCBAA61B7C23D6F8C2796B0C09F6F7BE81C69CBFE40C6DEAAC87FEAD2 "单击放大")：切换当前高亮行到下一个历史行，并显示历史行相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/EzJUaCqtRVWj2_ELivswYA/zh-cn_image_0000002810327064.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=361299721F4A8D4B0B3505D029915C39B0285F5268DEFBA693E9F23ACDE4B1DA)：切换当前高亮行到上一个历史行，并显示历史行相关信息。

## 时间线视图

进入反向调试模式后，支持C++调试流程中停留过的历史断点和历史行之间的跳转和调试信息查看。

图中的红点表示历史停留过的断点或行，点击跳转到对应断点或行，并显示相关栈帧信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/tgYxBs85QCWoa1RcFXsUzQ/zh-cn_image_0000002838447011.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=50C215FB02E658053FA8DAC1B9B9883720A9547364848E89FD11867E4434539D)

