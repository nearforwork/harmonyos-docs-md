# 反向调试

针对C/C++开发场景，鸿蒙电脑DevEco Studio在提供基础调试能力的基础上，同时提供反向调试能力，帮助开发者更好地理解代码和更迅速定位问题。

反向调试是指在调试过程中可以回退到历史行和历史断点，查看历史调试信息，包括线程、堆栈和变量信息。支持的调试操作为：

* 进入/退出反向调试模式。
* 反向Step Over回退到历史行。
* 反向Resume执行到历史断点。
* 在程序执行历史的记录点上查看全局、静态、局部变量值。

## 前提条件

在**文件 > 设置 > 扩展 > C++调试** 界面，勾选**开启反向调试** 后点击**应用**，开启C++反向调试开关。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/Zqnb3FMQRMafwPEAOKdYAQ/zh-cn_image_0000002838447009.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=93D58E0D826458A65C0766330D25E295922EE6E5098495A3971B085B41C92D95)

## 操作步骤

1. 设置断点，进入调试模式。
2. 开启反向调试开关后，在调试器中会出现反向调试相关按钮。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/WFrWnrTsSvqlzgm9Kg9Lgg/zh-cn_image_0000002838447007.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FC211FCE9205B6CDE8E0AC30908E2F6AB087E731BF2B441BC6D117EE105D0A5 "单击放大")

   需要查看历史调试信息时，点击"Open Reverse Mode"按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/QDJy33YPQISYT1x8Zzxeuw/zh-cn_image_0000002810167076.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=09B048E8F7E9C3231C2AF3707199843F8E941472672B85AB73E9E43E4D6059F0 "单击放大")进入反向调试模式，您可以在此模式下进行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/p13OH0V5TlaEZfnpuf0DHw/zh-cn_image_0000002838367001.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=F509E58E05923149E736C6D8C645221962ACF23C2D54F836CCD2489CC77B5D37)

   其中，操作按钮说明如下：
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/D1-j3BVxSyO1lXEp0ffptQ/zh-cn_image_0000002810327068.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=640FA22532124A1AC6AD46D3992CC55E145D4FBC9FD0A728B378138166467DDE)：退出反向调试模式。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/8OgAsv8YRP-RHbC66iBkFA/zh-cn_image_0000002810327066.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=661986181BC6C4447DED7735E8A88A6C963E216955FAD100164895703FDFF680 "单击放大")：切换当前高亮行到下一个历史断点，并显示断点相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/Ysvp1bezS4qbDQDs9fQ0Fg/zh-cn_image_0000002810167082.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=910103E365BF3B051CD85CB19974B41BEDFEF04AFE2EAC71E28FCE473F7526F3 "单击放大")：切换当前高亮行到上一个历史断点，并显示断点相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/YYQYKz4jQ3q081ku9qH9_w/zh-cn_image_0000002810167078.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C8680E895CD8CDAE60AD98FA302476DA1786E556C7C4D8F3F81A4554FAD9647 "单击放大")：切换当前高亮行到下一个历史行，并显示历史行相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/W-H78cTVSfO3jqEjIZr5kw/zh-cn_image_0000002810327064.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=95BDCD3FDA0BC3B8807FB2EE4D56F6BCBAB9CF061AB8D350858FD6BAFADB5467)：切换当前高亮行到上一个历史行，并显示历史行相关信息。

## 时间线视图

进入反向调试模式后，支持C++调试流程中停留过的历史断点和历史行之间的跳转和调试信息查看。

图中的红点表示历史停留过的断点或行，点击跳转到对应断点或行，并显示相关栈帧信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/ZzCh52b8R6K_ubxUtwdrHw/zh-cn_image_0000002838447011.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=A59D5577F264A4383A2DEA0E42AA260A994BCE943B7749FC3E5226B39531CACA)

