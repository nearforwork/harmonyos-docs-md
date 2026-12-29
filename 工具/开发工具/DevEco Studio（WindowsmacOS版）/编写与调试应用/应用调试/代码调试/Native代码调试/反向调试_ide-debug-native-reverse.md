# 反向调试

针对C/C++开发场景，DevEco Studio在提供基础调试能力的基础上，同时提供反向调试能力，帮助开发者更好地理解代码和更迅速定位问题。

反向调试是指在调试过程中可以回退到历史行和历史断点，查看历史调试信息，包括线程、堆栈和变量信息。支持的调试操作为：

* 进入/退出反向调试模式
* 反向Step Over回退到历史行
* 反向Resume执行到历史断点
* 在程序执行历史的记录点上查看全局、静态、局部变量值

## 前提条件

在**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> Build,Execution,Deployment > Debugger > C++ Debugger** 设置界面，勾选**Enable time travel debug**开启C++反向调试开关。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/FSTrUxyYS32ijykAfFuknA/zh-cn_image_0000002792862666.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=22D2BC6E188A0F183B02154E3EA0C20497F15CC074FCAD2390DDDB2318DCCAAF)

## 操作步骤

1. 设置断点，进入调试模式。
2. 开启反向调试开关后，在Debugger中会出现反向调试相关按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/-Sxg6zthRD2RqpaQh9qPyg/zh-cn_image_0000002793022630.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C7B3496412D050637E89892B47202631E096962D720BE0ADD014A9012DD5EF9)

   需要查看历史调试信息时，点击"Open Time Travel Debug"按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/815JL2kzSxyj8bXGVBqKMQ/zh-cn_image_0000002821742575.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A8C17DE35BBB4E0E9561052850BA5E4784B24D32EB4A146770CD023E7B9943C)进入反向调试模式，您可以在此模式下进行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/SRIOs9QpT6as50KlmhCupA/zh-cn_image_0000002793022638.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AE0AB660930AA47B23B836BA5BAB831F78B35DA0710C4A0C41755EE323B9697)

   其中，操作按钮说明如下：
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/4vVerYMXQ76ZnzlK_2Mtjg/zh-cn_image_0000002821822577.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=4247CF12C3E7192B0488672FCB46D89AC56C6D54E750041EA9FD04B0B9383E26)：退出反向调试模式。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/SpwRw720R7qVjmhaQy8Nrw/zh-cn_image_0000002821742577.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=A80240C5FCCA3029A8602B2A3014C590CE5E7EB260A2B8401531A8DB1BBA6C06)：切换当前高亮行到下一个历史断点，并显示断点相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/aq-zw3t-T8mkSzC5M4GILQ/zh-cn_image_0000002792862660.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=56149E78BE299D2F882583F6DCA00E44CD031DB229C758B23DE11CA5A341A13C)：切换当前高亮行到上一个历史断点，并显示断点相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/goPuyhV-ShK5IPWGhHcVCA/zh-cn_image_0000002793022632.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D60CCF99EAB31AC5171FC3729979459C3F096FB4C198FFE818728ECA3B0A1E4)：切换当前高亮行到下一个历史行，并显示历史行相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/iA-MPHnYRsuc0zcWjSKlpw/zh-cn_image_0000002792862670.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=77FBB820DAD4CA7D924D1379868BA01FD88673F02F21E5993CC81F80912FB5FC)：切换当前高亮行到上一个历史行，并显示历史行相关信息。

> 说明
>
> 某些功能在反向调试模式下无法使用，此时会根据您的行为进行对应提示。

