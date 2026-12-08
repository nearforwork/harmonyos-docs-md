# 设备投屏

从26.0.0版本开始，新增设备投屏功能，支持对已连接的设备进行投屏操作，方便查看设备屏幕内容并进行设备操控，提升开发调试效率。

## 使用约束

* 仅支持HarmonyOS设备（穿戴设备除外），并且已通过USB或Wi-Fi连接设备。
* 该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

## 操作步骤

1. 在DevEco Studio下方点击**Screen Mirroring，** 或点击菜单栏**View > Tool Windows >** **Screen Mirroring** ，打开设备投屏窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/SYXZLzi5TsWW96qVUwrgow/zh-cn_image_0000002793023068.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B1D2233B56F87AA7BDF70A926960E921F7AF7AD1704BAC0F405A67F0B8BCB6D)
2. 从设备下拉列表中选择设备（设备需已连接），点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/76anN5poRymKsZRKK8PeKg/zh-cn_image_0000002793023076.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5790F303E51BDF7260E3A8D837E27FF78589AFE58F0480202AD111351E10C05)按钮开始投屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/0TnCEGYDRbOwZSqjQTifoQ/zh-cn_image_0000002792863096.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=B18FC20B97198D46690D83C4F6573231195457AF7792FEC40FD578E8C782D87D)
3. 设备投屏后，支持对设备进行如下操作： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/Egb6k_YfRDWQD65u9_hg9A/zh-cn_image_0000002793023056.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=37F262FD5AD0819342A8918CF6CDFDB3B62648389AE526C16C85EB7D17E6CAD7)：停止投屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/L0QoCyLrRy67gu3KQ_3Nvw/zh-cn_image_0000002821743005.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C1550DAF9B23F54388D5B583EDEA063182EA46A142736E9685C4CDFBF5B0594)：刷新重连设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/_NC9CC-5QwqZiaAcC-KQsw/zh-cn_image_0000002821823013.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC06C7A9AAACD05732389C56E33F565377D8F331C16A375EECCAC25C9E63AC33)：对应设备返回键，返回上一屏幕或退出应用等。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/ff1ttIu0SaqtUtLHwXaD4A/zh-cn_image_0000002792863108.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B4872094D66C8A34D160E105065486CEC907758F9C0E097D74208838DE26020)：查看最近使用的应用列表。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/apuTCenkRrGV85OANy3mSA/zh-cn_image_0000002792863104.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4590640041E4075E0214E6264FD9EAD0A2A5071F153F6230085F1D8DAAF88C7)：对应Home键，返回主屏幕。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/_YVhHJxZT_KCh0SUS7xRaw/zh-cn_image_0000002821743019.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BB9F1BC0B87053718797F8A6D13E03AEAEE35DDAED47AD136BB1B203E203706)：对应电源键，可以锁屏和亮屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/B1WBZ46NSeeh1fcnGHSFTA/zh-cn_image_0000002821823017.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C7CFA4A9FB9C46C94B2528B75C8892AFC28300422EC1A4D42D2BA6DCF5D6650)：屏幕点击模式，默认为鼠标模式，点击按钮后切换为触摸屏模式，同时图标切换为![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/0fei5w20Qq2TXlSv2K-_qg/zh-cn_image_0000002793023062.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=EEB4309409FC513A117D94694311C4DA6655586CA7EC1921A6191FBC50833A17)。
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

