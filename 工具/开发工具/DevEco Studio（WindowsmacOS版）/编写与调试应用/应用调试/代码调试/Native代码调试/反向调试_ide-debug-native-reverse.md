# 反向调试

针对C/C++开发场景，DevEco Studio在提供基础调试能力的基础上，同时提供反向调试能力，帮助开发者更好地理解代码和更迅速定位问题。

反向调试是指在调试过程中可以回退到历史行和历史断点，查看历史调试信息，包括线程、堆栈和变量信息。支持的调试操作为：

* 进入/退出反向调试模式
* 反向Step Over回退到历史行
* 反向Resume执行到历史断点
* 在程序执行历史的记录点上查看全局、静态、局部变量值

## 前提条件

在**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> Build,Execution,Deployment > Debugger > C++ Debugger** 设置界面，勾选**Enable time travel debug**开启C++反向调试开关。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/Y5fWkBovRsyyWcam8PhiOA/zh-cn_image_0000002792862666.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=236F41D8DFB214073A628CAFB59762A1E8CDDCAF4E378A96E8E3CB60EDFD114B)

## 操作步骤

1. 设置断点，进入调试模式。
2. 开启反向调试开关后，在Debugger中会出现反向调试相关按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/KiF-pcq-QEOyRrzQfBBdPw/zh-cn_image_0000002793022630.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=26624E419BD264B440C9A8D33CFB83703359DBA1236FDD455F7386F90542FE05)

   需要查看历史调试信息时，点击"Open Time Travel Debug"按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/PWQXRIzDRnqjhiw1ja6QJA/zh-cn_image_0000002821742575.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9EB7806875EE89274245666181AC1B7340DDBF62B95B2AB582A1A9F00088107)进入反向调试模式，您可以在此模式下进行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/2lKrXNwQSsOkU1K8vBPEbQ/zh-cn_image_0000002793022638.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=B21CA5C9ECFBFD0F78956F1989EDEAE018177553004D0731D41EF24F9170A0C9)

   其中，操作按钮说明如下：
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/TQLQbolBT6uUpZP3FBhW4A/zh-cn_image_0000002821822577.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=822583D84663B5AAA31161B1222856A39485E355776AEF77AB3865937297C441)：退出反向调试模式。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/LR5cjqWwTBy7OjugGjWn0Q/zh-cn_image_0000002821742577.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DACC0F4F0E950BC55329DFA55F9612F6EEB865C4F7DB1B3E9A7A195E32530A0)：切换当前高亮行到下一个历史断点，并显示断点相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/yfuVVegqRES6jiOZlXPqZw/zh-cn_image_0000002792862660.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE3DDBC98C383EE53106F1618BDC1E8DF6C7B66ACF8DFFDED2229E720C31A566)：切换当前高亮行到上一个历史断点，并显示断点相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/tZG5EsLEQUiQEd4mw5XqTA/zh-cn_image_0000002793022632.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5F8D99BECDE6E0AB7879A6C5FC2EB099263B82BAF47673D12A2CC8FC25CCC9E)：切换当前高亮行到下一个历史行，并显示历史行相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/30Ro1b-5QHStEtit874gfA/zh-cn_image_0000002792862670.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5F6539D6431D8D27C2AA3314AEC026EFC729C4E9FF101C7BAE65B5663FF08CC)：切换当前高亮行到上一个历史行，并显示历史行相关信息。

> 说明
>
> 某些功能在反向调试模式下无法使用，此时会根据您的行为进行对应提示。

