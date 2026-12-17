# 反向调试

针对C/C++开发场景，鸿蒙电脑DevEco Studio在提供基础调试能力的基础上，同时提供反向调试能力，帮助开发者更好地理解代码和更迅速定位问题。

反向调试是指在调试过程中可以回退到历史行和历史断点，查看历史调试信息，包括线程、堆栈和变量信息。支持的调试操作为：

* 进入/退出反向调试模式。
* 反向Step Over回退到历史行。
* 反向Resume执行到历史断点。
* 在程序执行历史的记录点上查看全局、静态、局部变量值。

## 前提条件

在**文件 > 设置 > 扩展 > C++调试** 界面，勾选**开启反向调试** 后点击**应用**，开启C++反向调试开关。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/tChuBqLKSoCgZfISK2OFzQ/zh-cn_image_0000002838447009.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=52BFD17808B131C50B97DEDA05AE9AB5C82BAA432D7DB89FF8A50ABE287118AD)

## 操作步骤

1. 设置断点，进入调试模式。
2. 开启反向调试开关后，在调试器中会出现反向调试相关按钮。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/btxv-n1EQe-psvTdSXULaA/zh-cn_image_0000002838447007.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=688F20CCFD92FFBD8A62F735A1538169434C29E290171A4839E60E872AEB9D61 "单击放大")

   需要查看历史调试信息时，点击"Open Reverse Mode"按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/EPx4meXNSY-GdZegugyDzQ/zh-cn_image_0000002810167076.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=03471F93D4FCCED5E7887E180EA6FE7879AC172BF48DE1074026159AA0608581 "单击放大")进入反向调试模式，您可以在此模式下进行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/s-VnX2-7QCCUMXRDDWqVXg/zh-cn_image_0000002838367001.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF2DE05DC33C29CD21045BE2DDE9BB3EB1BD38098616C7C193463993DAFDB24E)

   其中，操作按钮说明如下：
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/vVljt-2jTX6ri8wckTe6IA/zh-cn_image_0000002810327068.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E1D1B4D1EDDF335EC81ED3CB87F99CBE64D9619250EE0782E09A5812DE78D96)：退出反向调试模式。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/TrVDgcYIQuSO2oWmf6y9PQ/zh-cn_image_0000002810327066.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AF9CFD4FEC4751F301692E0CCF63E4A3B4C0873E11D8760A771F02176CE87FF "单击放大")：切换当前高亮行到下一个历史断点，并显示断点相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/an7NbLopQVy8J98BxP10pg/zh-cn_image_0000002810167082.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=A56C32FBCE45257CAB63040D3A834DE2D33187D15367C6C722981DC2B386AD21 "单击放大")：切换当前高亮行到上一个历史断点，并显示断点相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/enZ2xaUuRAG6A4uvZZTyWA/zh-cn_image_0000002810167078.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=61E59384F2F3F221FB3F0DB79F5FE25DD5FDD69D5671B75DE2A0BB1F9AECDBA5 "单击放大")：切换当前高亮行到下一个历史行，并显示历史行相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/9yjrKBvMREGmscA7xCib9w/zh-cn_image_0000002810327064.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=551FF0C96B838F7F116BDA684E882FF26E936B70D9671B34B96FD6A551053A68)：切换当前高亮行到上一个历史行，并显示历史行相关信息。

## 时间线视图

进入反向调试模式后，支持C++调试流程中停留过的历史断点和历史行之间的跳转和调试信息查看。

图中的红点表示历史停留过的断点或行，点击跳转到对应断点或行，并显示相关栈帧信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/0nUyazseRxu3O5tYIJMRAw/zh-cn_image_0000002838447011.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DDEFB32E6E18F7FCB843CC8E6036EF0B34AB5E17066B3A50E3E86DC99D3C4D3)

