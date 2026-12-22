# 反向调试

针对C/C++开发场景，DevEco Studio在提供基础调试能力的基础上，同时提供反向调试能力，帮助开发者更好地理解代码和更迅速定位问题。

反向调试是指在调试过程中可以回退到历史行和历史断点，查看历史调试信息，包括线程、堆栈和变量信息。支持的调试操作为：

* 进入/退出反向调试模式
* 反向Step Over回退到历史行
* 反向Resume执行到历史断点
* 在程序执行历史的记录点上查看全局、静态、局部变量值

## 前提条件

在**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> Build,Execution,Deployment > Debugger > C++ Debugger** 设置界面，勾选**Enable time travel debug**开启C++反向调试开关。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/SC4sFDA0TPGXR4LjZ-LyZQ/zh-cn_image_0000002838591689.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D62AA8EAB2AEE9F8B39F09DDEF2BF294CBD9A75535CAB0870C704876F2F1914)

## 操作步骤

1. 设置断点，进入调试模式。
2. 开启反向调试开关后，在Debugger中会出现反向调试相关按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/xMLbbKn8ShK67WkCQ8h6CQ/zh-cn_image_0000002838591685.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C6B940B4D6B3CC18A784C924AA25934306C141A6DB7EC13A335EA7955937F20)

   需要查看历史调试信息时，点击"Open Time Travel Debug"按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/t56cUQCxR6el6YLHiNAidA/zh-cn_image_0000002838591681.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCCAA553FA58CF9A007909FBE866EB77F15EBCF16EA84E536CFBFED4B00C63CA)进入反向调试模式，您可以在此模式下进行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/FhnhJA7BSzKjtlz1v0nggw/zh-cn_image_0000002838711703.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=E794CDA27508E1338B654F86784D305E1E6CF783490FB66D76A734A757227D13)

   其中，操作按钮说明如下：
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/OUHnIWsETkanEoTq6H_c5Q/zh-cn_image_0000002810591770.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=08D752C4C0AEADFE2AF90492C9CD9CE6AEBF4FC21CD6142C8229B2CB7B72D6BE)：退出反向调试模式。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/yLMEo_lwSK2d07oIt_pCSg/zh-cn_image_0000002810591764.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FBBCB33CD14814E4769EE1AD1F98260BE8AB085087B8969BD2531E770D976BF)：切换当前高亮行到下一个历史断点，并显示断点相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/pxQ-7wGnRgexLTNYbci4yA/zh-cn_image_0000002810431770.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=964B194CFD7EB3158189D3DCFBE7321DA234F029135A4177ED21AF30EC78CAF0)：切换当前高亮行到上一个历史断点，并显示断点相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/2Fl2DJ1FQUCYqhanDHHRhg/zh-cn_image_0000002810431766.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5519AFADA7226450B57F910A0715DB0578C56AD3EF54F33AB6DA1BC75035892)：切换当前高亮行到下一个历史行，并显示历史行相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/ICJwU_e0Sr2QIk41rq6gnw/zh-cn_image_0000002810431772.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5AE00838BD377837BD8530D3ECD107B16E51BB76A142AD00002E51B663930DC)：切换当前高亮行到上一个历史行，并显示历史行相关信息。

> 说明
>
> 某些功能在反向调试模式下无法使用，此时会根据您的行为进行对应提示。

