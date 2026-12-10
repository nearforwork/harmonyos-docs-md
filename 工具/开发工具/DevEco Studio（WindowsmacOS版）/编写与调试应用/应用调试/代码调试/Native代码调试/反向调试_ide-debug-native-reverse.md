# 反向调试

针对C/C++开发场景，DevEco Studio在提供基础调试能力的基础上，同时提供反向调试能力，帮助开发者更好地理解代码和更迅速定位问题。

反向调试是指在调试过程中可以回退到历史行和历史断点，查看历史调试信息，包括线程、堆栈和变量信息。支持的调试操作为：

* 进入/退出反向调试模式
* 反向Step Over回退到历史行
* 反向Resume执行到历史断点
* 在程序执行历史的记录点上查看全局、静态、局部变量值

## 前提条件

在**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> Build,Execution,Deployment > Debugger > C++ Debugger** 设置界面，勾选**Enable time travel debug**开启C++反向调试开关。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/MynZ9lZ9QUKiJgSpRVEEyg/zh-cn_image_0000002792862666.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFC81BB743CCE7E8164C0FA0C483E6EBE8F36E9FAAD56D21CC6D14B9A1B4A444)

## 操作步骤

1. 设置断点，进入调试模式。
2. 开启反向调试开关后，在Debugger中会出现反向调试相关按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/GDFUxLAaQJWTw9w0zA2_iw/zh-cn_image_0000002793022630.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD46B07A786646B60DEAE3450BA70C7E3FA65E2D6EDCAFD4BBDA82C983DCD356)

   需要查看历史调试信息时，点击"Open Time Travel Debug"按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/aRKE4p0iSVqAsaD6s7z_Fw/zh-cn_image_0000002821742575.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=05C2757870DFE4F9A5FCB30B2ECB1E68F9B748C58897E521E2D616DEC77E14A5)进入反向调试模式，您可以在此模式下进行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/GxwQRMLXTqu67vhVu8lRYg/zh-cn_image_0000002793022638.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C36A20AE2044E4261123464653AC76147EB51DCAFFAFE05D46DB365231E0DAE)

   其中，操作按钮说明如下：
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/9-eRQLDPSyeDmkb6du2vBw/zh-cn_image_0000002821822577.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3C98EA05E2A7DB8EA9B857448E4998A9B667E465E67CBA53E9AE8D2B1E65E53)：退出反向调试模式。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/ndcu0wU7TpmdrPPfPHSwiQ/zh-cn_image_0000002821742577.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=96BBCFC1A5B70CDE74C3F6C1376389D89E66E6A131D52D2CC1E338BCD45D4722)：切换当前高亮行到下一个历史断点，并显示断点相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/VDbu62APQUGBGoMyuOkoeA/zh-cn_image_0000002792862660.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8325DC14F248774DCAB96BA91744DF2D744C351A5B4BE1D8D7EE53431170F21)：切换当前高亮行到上一个历史断点，并显示断点相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/JXlrbmqlSCy6uZLk3Cs8WA/zh-cn_image_0000002793022632.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=83EB09456B6AB0F1F86DA7FEE15E994850AC2DACE599663207CCCE57D216566B)：切换当前高亮行到下一个历史行，并显示历史行相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/1egvDoQtS72homcERB-GpA/zh-cn_image_0000002792862670.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D9B80C4A245F8E290260A75F64AAC88D35DC8E956E32C4AE24F17B6D0FDEEBC)：切换当前高亮行到上一个历史行，并显示历史行相关信息。

> 说明
>
> 某些功能在反向调试模式下无法使用，此时会根据您的行为进行对应提示。

