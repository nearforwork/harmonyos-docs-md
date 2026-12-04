# 设备投屏

从26.0.0版本开始，新增设备投屏功能，支持对已连接的设备进行投屏操作，方便查看设备屏幕内容并进行设备操控，提升开发调试效率。

## 使用约束

* 仅支持HarmonyOS设备（穿戴设备除外），并且已通过USB或Wi-Fi连接设备。
* 该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

## 操作步骤

1. 在DevEco Studio下方点击**Screen Mirroring，** 或点击菜单栏**View > Tool Windows >** **Screen Mirroring** ，打开设备投屏窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/9pXTaOMJQ7658NH02cMmRA/zh-cn_image_0000002793023068.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBD898BF2986940E0794D74FFDB0608CACA415A3B0F87655A538055DD37290BB)
2. 从设备下拉列表中选择设备（设备需已连接），点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/r2fMxfcEQDybNkivYQC_qQ/zh-cn_image_0000002793023076.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=D52A418A9F9097057C04AC503D8A2A63BD247C83A294B5DD68211AA233177768)按钮开始投屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/Y6Qdy-_GRw6gBupPjJzCNA/zh-cn_image_0000002792863096.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7E9D44B79BCC218D632133B98109C5594B1124DDE0013DD23533C7CD7797D0D)
3. 设备投屏后，支持对设备进行如下操作： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/zhPFeHtXT9-WBot2kH2KIw/zh-cn_image_0000002793023056.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=E87DDF425208BB41F4C5774E9FF7FEEF4270A7E1CC72D6A1E476343C31D5D6DA)：停止投屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/ntLuZZ-5RyyPMmcKNOT1hg/zh-cn_image_0000002821743005.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9EB559B18BA82A8C774FFDD45D4EB4A56B24DA2B340A80FECAA014EB574F991)：刷新重连设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/ctbZ9_wsQgCQhidWyCgJKg/zh-cn_image_0000002821823013.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4A27D002AAFB59D49F0B0E283104EF8B97D10C159FE3FF16BC971EF98A0F229)：对应设备返回键，返回上一屏幕或退出应用等。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/X280e17HT3KiMnXmwvwukA/zh-cn_image_0000002792863108.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=69BF9C4110F3AC1086B3694DFDBFF2518CCD9F8A6455966A0AC55E0BC4BCF062)：查看最近使用的应用列表。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/vxdVJSC8RL2G6AAsJlyCCQ/zh-cn_image_0000002792863104.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=28394F9C318DB1C76ECE3F33087844EA833708EC4DA6E00859F462D9E4433B8D)：对应Home键，返回主屏幕。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/IAXAeKYHRnm19PgrxIGCRg/zh-cn_image_0000002821743019.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=34AC6C8D0C54137C0D9F0A597A84BE39CEFD197B3E2E935996F25A00813EFF56)：对应电源键，可以锁屏和亮屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/4XctJqY8QrC0aii1_wnbGw/zh-cn_image_0000002821823017.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF4306BD9AD8A9BFF858023EB0B4377F8B1B90820C368824C9954FBFA7284B2D)：屏幕点击模式，默认为鼠标模式，点击按钮后切换为触摸屏模式，同时图标切换为![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/r03DDDjeRzqL8ZjV5T8lyQ/zh-cn_image_0000002793023062.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BE6C3245339114DA01DCAF79C65CB9C81622F303253137F3DBDA399A2BC3A34)。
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

