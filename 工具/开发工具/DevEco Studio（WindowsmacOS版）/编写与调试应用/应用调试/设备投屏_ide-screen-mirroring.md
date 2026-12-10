# 设备投屏

从26.0.0版本开始，新增设备投屏功能，支持对已连接的设备进行投屏操作，方便查看设备屏幕内容并进行设备操控，提升开发调试效率。

## 使用约束

* 仅支持HarmonyOS设备（穿戴设备除外），并且已通过USB或Wi-Fi连接设备。
* 该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

## 操作步骤

1. 在DevEco Studio下方点击**Screen Mirroring，** 或点击菜单栏**View > Tool Windows >** **Screen Mirroring** ，打开设备投屏窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/NNiHQtfUTneMz-SeoIT7KQ/zh-cn_image_0000002793023068.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=98C659D285271821C5869012026A0EB15AF33000E8F174D4A4F45BD54BF11AD3)
2. 从设备下拉列表中选择设备（设备需已连接），点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/5_ab3d8NT9q01ay-Pxpqlg/zh-cn_image_0000002793023076.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9951FECBCAF2FE665CD6E121D36E2243598A79B0A2BA9C45D267F2ACCCE20C3)按钮开始投屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/d6T4bhM1RhO-7lf48EO0pw/zh-cn_image_0000002792863096.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=99BB94B547CF84A79109733C8A61CF61F516C9B8D40DFFE83B87F202C1AAB677)
3. 设备投屏后，支持对设备进行如下操作： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/UEqYnONzRRi7y49A-Mlo5w/zh-cn_image_0000002793023056.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C04C7C75EF5ADB581C3096B4B538D547C6E7A889CFEBB6B6530C5077A27576E)：停止投屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/xSJnLDTfS5C2JWrA6cBYIA/zh-cn_image_0000002821743005.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA79F467C1D32424C7E3C9DC2839083BED4D38AABCDF1D6B7340812374FF4CA6)：刷新重连设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/yC0NDSg6SgissfzNOfEJpw/zh-cn_image_0000002821823013.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8A3FC43708B426DFC8C6352ACACD3ED95E26287046253883545D1130D6A3368)：对应设备返回键，返回上一屏幕或退出应用等。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/tDDVAuKnRm6H1VFLkB-Row/zh-cn_image_0000002792863108.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFD915254F2C182F0EA765251A3B3F56C689532E0EBF9671451A952CE253BF89)：查看最近使用的应用列表。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/bsWAh6mRTF-8Rz8dfXetnA/zh-cn_image_0000002792863104.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=2368CC4551BC213BC78E7F34DE6981939E3271F20D8A5B5AB75155009472BDFD)：对应Home键，返回主屏幕。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/ho891nAMSouzragEgskgUg/zh-cn_image_0000002821743019.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=08ED06D914DEFDE9173F97B78DD4FAB4965357088AA3807B2565C2A20A30342E)：对应电源键，可以锁屏和亮屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/X1RwmDVHRzaoc99w2bziyw/zh-cn_image_0000002821823017.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3A7AA65815E7E322FF88CF56D0872D90057B7F3BF8FEE476505C3BC8944FAB7)：屏幕点击模式，默认为鼠标模式，点击按钮后切换为触摸屏模式，同时图标切换为![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/a4NDcOTZTDW1LvznMA0nTw/zh-cn_image_0000002793023062.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA4CC8F281AD54966868CEED7DE1F0605C3852E1DBE3D87C6F101D24D5FA703B)。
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

