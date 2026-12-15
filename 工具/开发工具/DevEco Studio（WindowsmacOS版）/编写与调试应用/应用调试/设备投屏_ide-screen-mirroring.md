# 设备投屏

从26.0.0版本开始，新增设备投屏功能，支持对已连接的设备进行投屏操作，方便查看设备屏幕内容并进行设备操控，提升开发调试效率。

## 使用约束

* 仅支持HarmonyOS设备（穿戴设备除外），并且已通过USB或Wi-Fi连接设备。
* 该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

## 操作步骤

1. 在DevEco Studio下方点击**Screen Mirroring，** 或点击菜单栏**View > Tool Windows >** **Screen Mirroring** ，打开设备投屏窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/5BjmRt-YSTWkB2ZuZd8uMw/zh-cn_image_0000002793023068.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F21BE8DBCEFC0157E5FD177CB07675CAF86179E8895FCBC03AD23F1199C7867)
2. 从设备下拉列表中选择设备（设备需已连接），点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/0BRZeRsaRCyDM6b09I7uNw/zh-cn_image_0000002793023076.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A2B3DF0E9FAAA8D4E28B84BB41D8A44A7FA6818CD159E1CD6C360AEB2E7E509)按钮开始投屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/gHuKLmoET321xBLoj9VnJA/zh-cn_image_0000002792863096.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=A09EEA63D094204B1EC20CDD389DD8170F7179104102928995541B86D130F80E)
3. 设备投屏后，支持对设备进行如下操作： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/CGa4vkO6REW3Y5mmbV6X3g/zh-cn_image_0000002793023056.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E962D462E40002A0AAACB696CCCD4809EBB1E948F861FF3824D759A29D3B733)：停止投屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/HiIvRyFGRfy9RTas8DpfAQ/zh-cn_image_0000002821743005.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=B190663F629D75A31376FBD007CAE4DCBADB9F7CCA81821F497926AA355363FA)：刷新重连设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/oNmkMCE9S7u-GTuWKMh5Nw/zh-cn_image_0000002821823013.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=700E40611209972BD580A271CEC41A17F22BD719413AB19BAD604A2873660A95)：对应设备返回键，返回上一屏幕或退出应用等。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/7gBSfK5rRle1CfB5UY7Tyw/zh-cn_image_0000002792863108.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3750B778BF41B3FD0EF8C75FC79AB24EDE9E684DDBF8A946AB7D214D0C233F3)：查看最近使用的应用列表。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/B3iYxGMsTka_INhMBxImoA/zh-cn_image_0000002792863104.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=08DEF731086CC940800302D5CF2B5412A44580CF68B318CB05464E6939466F20)：对应Home键，返回主屏幕。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/1EczNQdiSx63XG7x8oRB7g/zh-cn_image_0000002821743019.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8A16093E2599CB817EF97E9AC450DF71CABD0FB06942CC412AF6F5ED30AD86D)：对应电源键，可以锁屏和亮屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/N9AqCn7wSjOxcz0lv9YzCQ/zh-cn_image_0000002821823017.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0F8C38E8397945A902D876AE61B557CFE0D5384874FFC0E48569A693B69EF72)：屏幕点击模式，默认为鼠标模式，点击按钮后切换为触摸屏模式，同时图标切换为![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/4wl3rCXdQSWpL7rxKmM9pQ/zh-cn_image_0000002793023062.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=D889C822EE19B3840DBD4F99DD327CA0191FA4D597074FB2B68FB06E1A542E1A)。
4. 支持使用鼠标操控屏幕、使用键盘输入等，具体参考下文介绍。

## 操控屏幕

支持使用鼠标来模拟手指/鼠标与设备屏幕界面进行交互的场景。

|常用操作|描述|
|:------|:-------------------------------------------------------------------|
|单击屏幕|单击鼠标左键可以模拟点击操作，如点击应用图标等。|
|双击屏幕|双击鼠标左键可以模拟在2in1设备上的双击操作，如双击应用图标等。|
|单击/长按右键|单击/长按鼠标右键可以弹出菜单，操作方式和设备上弹出菜单的方式一致，例如设备上是通过长按弹出菜单的，在投屏中也通过长按鼠标右键弹出菜单。|
|拖动项目|长按鼠标左键可以模拟长按操作，例如长按图标进行拖动。|
|滑动屏幕|按下鼠标左键并滑动可以模拟滑动操作，鼠标模式下可用于选择文本等，触摸屏模式下可用于滚动列表、翻页等。|

## 使用键盘输入

鼠标点击输入框，可以使用计算机键盘输入字符到设备上。

## 安装应用和上传文件

通过拖拽文件可以安装应用和上传文件到设备上。

* **安装应用：**拖拽HAP/HSP包会自动安装到设备上，支持一次性拖拽安装多个HAP/HSP包。
* **上传文件：** 支持将本地文件上传到设备中，只需将文件拖拽到屏幕即可。支持批量上传，上传的文件存放在设备的/storage/media/100/local/files/Docs/Download/目录下，同名文件会覆盖，如果文件总大小过大（10G以上）可能会上传失败。上传文件后，可以在设备的**文件管理 > 我的手机 > 下载**中查看。

