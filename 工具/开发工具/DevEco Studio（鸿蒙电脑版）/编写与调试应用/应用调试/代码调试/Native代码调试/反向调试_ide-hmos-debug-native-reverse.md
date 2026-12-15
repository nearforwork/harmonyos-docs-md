# 反向调试

针对C/C++开发场景，鸿蒙电脑DevEco Studio在提供基础调试能力的基础上，同时提供反向调试能力，帮助开发者更好地理解代码和更迅速定位问题。

反向调试是指在调试过程中可以回退到历史行和历史断点，查看历史调试信息，包括线程、堆栈和变量信息。支持的调试操作为：

* 进入/退出反向调试模式。
* 反向Step Over回退到历史行。
* 反向Resume执行到历史断点。
* 在程序执行历史的记录点上查看全局、静态、局部变量值。

## 前提条件

在**文件 > 设置 > 扩展 > C++调试** 界面，勾选**开启反向调试** 后点击**应用**，开启C++反向调试开关。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/b_upqzO4RMC9-cwNMY3MJw/zh-cn_image_0000002798751164.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=000FDDC4719C7C03BDEF664D8A45E98CE4FB11150F0A462DCF74D20DBA2BACCE)

## 操作步骤

1. 设置断点，进入调试模式。
2. 开启反向调试开关后，在调试器中会出现反向调试相关按钮。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/32wMxpqWTSWnidjQwh5xIQ/zh-cn_image_0000002827191085.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E7AD743762C69AC57665B1776E64E79839222E3F7F5E7A57259B929CA867B70 "单击放大")

   需要查看历史调试信息时，点击"Open Reverse Mode"按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/7MoIdO0GTrKrFCPQp4QDeg/zh-cn_image_0000002798591244.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=07FEDF9D30C64BB52DDD324F6E49C463B12124A8127659F7CE74332A08A29508 "单击放大")进入反向调试模式，您可以在此模式下进行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/ZOCRrP4PTni2kWfttfHd3A/zh-cn_image_0000002827191095.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=F425AB04B1D33FB4E53EF9841613AC71424985ECD4E4A8A34C5BF17A9E6D21B7)

   其中，操作按钮说明如下：
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/nQ1uVeoDSJSI8H2QK0ZdvQ/zh-cn_image_0000002798751170.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=1AF5E55E50DE2127747A9A35B638995A4DAD6E4A591B27B6F46B0F3D8E1C85E3)：退出反向调试模式。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/juxL4bDZQNiUYy9qCKRFiQ/zh-cn_image_0000002827031139.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=01B74956901E37B1632E0CD555A16C31312DB7C67C289DED4ED834A6CA47B890 "单击放大")：切换当前高亮行到下一个历史断点，并显示断点相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/toNSGDlTSsyvHT-wYjaEzQ/zh-cn_image_0000002798591254.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=3ABE4917196869244146AF95FFD012B2FCE41E7F0279F62872E704B279DC87C3 "单击放大")：切换当前高亮行到上一个历史断点，并显示断点相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/-kldOoyqTcyoFBPk8giOzQ/zh-cn_image_0000002798751166.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=C560CFF2FCBA3C91D4476C74A8C55369F922D9BE4CB3DDFD7CCA08A5B79A94EE "单击放大")：切换当前高亮行到下一个历史行，并显示历史行相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/7KQ8PvooQPuwjtC2wSOY1g/zh-cn_image_0000002798751162.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8164610426E89312636FDEDDD4F8CED1159693FC68E440D68AF275087C25C51)：切换当前高亮行到上一个历史行，并显示历史行相关信息。

## 时间线视图

进入反向调试模式后，支持C++调试流程中停留过的历史断点和历史行之间的跳转和调试信息查看。

图中的红点表示历史停留过的断点或行，点击跳转到对应断点或行，并显示相关栈帧信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/OZ0wb1wBT4e5BbHceyJjkg/zh-cn_image_0000002798591252.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA7037C926C1DC43BE0DB4C1E34A0C98C493A8E6E4A4D7B3ED7E5037B8570181)

