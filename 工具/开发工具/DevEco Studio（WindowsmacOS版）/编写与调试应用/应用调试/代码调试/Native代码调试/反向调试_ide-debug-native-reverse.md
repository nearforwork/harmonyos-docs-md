# 反向调试

针对C/C++开发场景，DevEco Studio在提供基础调试能力的基础上，同时提供反向调试能力，帮助开发者更好地理解代码和更迅速定位问题。

反向调试是指在调试过程中可以回退到历史行和历史断点，查看历史调试信息，包括线程、堆栈和变量信息。支持的调试操作为：

* 进入/退出反向调试模式
* 反向Step Over回退到历史行
* 反向Resume执行到历史断点
* 在程序执行历史的记录点上查看全局、静态、局部变量值

## 前提条件

在**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> Build,Execution,Deployment > Debugger > C++ Debugger** 设置界面，勾选**Enable time travel debug**开启C++反向调试开关。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/yvrl30FPRqimPU95ZdKySg/zh-cn_image_0000002792862666.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=231B4A5E4D8F93535133239D60847E1046C2C83C647C8C575F5E510F60488274)

## 操作步骤

1. 设置断点，进入调试模式。
2. 开启反向调试开关后，在Debugger中会出现反向调试相关按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/yogRpxswTuyGbEL1iyIZnw/zh-cn_image_0000002793022630.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0B59ED749FD4C56FAD41CCC881D90392E114D8B61FBEB5D7EF11A2BB20A1CB0)

   需要查看历史调试信息时，点击"Open Time Travel Debug"按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/DxGYxWZ2TlS5LdkEf3xI4Q/zh-cn_image_0000002821742575.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3570742A02B6DF0BE647FFC4238D2F15322FA9C602B390A46B025C7C00ECB23)进入反向调试模式，您可以在此模式下进行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/-8xKiN8-TMWtvQN93bLHjg/zh-cn_image_0000002793022638.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C5125B00357A1EF4EFED114882347DDB2A97B6FF130F2CCB9E716775756D615)

   其中，操作按钮说明如下：
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/gJ9_hdLjQ_mtMi1D4Q4vZQ/zh-cn_image_0000002821822577.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A780C8FD95851C12F1D122F0683EA3C0E257BB7ACC4A7C95B0F13A0297D3690)：退出反向调试模式。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/N3d-OrJmQteAm-u7Yes87w/zh-cn_image_0000002821742577.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=88B7913AC2B84DC3281B8B1EA4777A8498BD30B45540D0C8A1D05326915FE39C)：切换当前高亮行到下一个历史断点，并显示断点相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/f1t9Y8NPRw2YkP_XBj3nmQ/zh-cn_image_0000002792862660.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F6D3F6DC497D73995B0BD15D9FC4E80196BDE6A5AAA21012D0097CE14B8DA5D)：切换当前高亮行到上一个历史断点，并显示断点相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/f1d-bxfKRUi-1r5H3usw4A/zh-cn_image_0000002793022632.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=D89BB37207E3EEE6BB3C30204D85C630BEA4390FA61840CA9FBC08DE64EF2F21)：切换当前高亮行到下一个历史行，并显示历史行相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/2yr2gSUvSoGH-09w0qOX5g/zh-cn_image_0000002792862670.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=691ABF73782E64EC49FFEAC64B30CDA86E66A96C9E650A363C7CDFAA30E5859D)：切换当前高亮行到上一个历史行，并显示历史行相关信息。

> 说明
>
> 某些功能在反向调试模式下无法使用，此时会根据您的行为进行对应提示。

