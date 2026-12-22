# 设备投屏

从26.0.0版本开始，新增设备投屏功能，支持对已连接的设备进行投屏操作，方便查看设备屏幕内容并进行设备操控，提升开发调试效率。

## 使用约束

* 仅支持HarmonyOS设备（穿戴设备除外），并且已通过USB或Wi-Fi连接设备。
* 该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

## 操作步骤

1. 在DevEco Studio下方点击**Screen Mirroring，** 或点击菜单栏**View > Tool Windows >** **Screen Mirroring** ，打开设备投屏窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/fNY6EfqGTrC5njTdt1A5iA/zh-cn_image_0000002838591111.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C6B38C48B60695693DFEF330070915284F871D7DD8CD77E7CDCA1CB8BF3E908)
2. 从设备下拉列表中选择设备（设备需已连接），点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/q_a3NyjkT3mUTucmhyVieg/zh-cn_image_0000002810591202.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A4228339E27A57118489441C8CA21016AD6D0A369ED33EBE44F110AAFFB8304)按钮开始投屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/GKs9_s5LQrmiyLX6MhsWtw/zh-cn_image_0000002838711129.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=44648E0C632F6B723B9D284887571CB5CA6C8815C2DB30B1276C428D501CD67C)
3. 设备投屏后，支持对设备进行如下操作： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/CiKxGQ7NS_2az30Si0cCmw/zh-cn_image_0000002810591198.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD9160A96BFBA1FDD79E4E21E5D22AD63503B5D7F6AF99BF3BB6CF63697376BD)：停止投屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/ZQAAikqBQhK2Ho0C1bBz0w/zh-cn_image_0000002838591113.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C237DCC00E4ABFBF0EDFB3249B8C133B1692201A6566EF39C853203A89AF0FF)：刷新重连设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/EzjnlBQ5RgGrRfMtXATpgQ/zh-cn_image_0000002838711123.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=45310267BF82EACF08DD58AE6F511004EB6A4D4D308D7E3F51A0A7D2EE236C46)：对应设备返回键，返回上一屏幕或退出应用等。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/PD4tS60IQfiTgRZ02m7vyw/zh-cn_image_0000002810591206.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=0632613732DB3E0F219DC6B38F6CEDC256A7E99E92EC865973D5F3EBD1E7860E)：查看最近使用的应用列表。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/e_x6tue1SBqYs-eBNcWFBA/zh-cn_image_0000002810591194.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B99B4F35E8D8D8E58F229398CE694E503F51F2A98B708497D03A8BD9D12E47F)：对应Home键，返回主屏幕。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/0RiwSIV_QFGptiUJVc--hQ/zh-cn_image_0000002838711131.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF2223387E1934A49D3C5EAC3DA022F7EC7DC02AB960A10C5F1F3C39AE672325)：对应电源键，可以锁屏和亮屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/11-yfFSNQgitfB2DABTlYg/zh-cn_image_0000002810431204.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C88FDFFC21171544115F40E01B3D836673674A3F530042F2EAB3E3E6D7177B0)：屏幕点击模式，默认为鼠标模式，点击按钮后切换为触摸屏模式，同时图标切换为![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/PToNmS_mTiaFob0XJDbLhg/zh-cn_image_0000002838711135.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=01B262E51CEE0A2E1D14E51181B26397BA22E55C0AAC5363F0C2718CE54F92C3)。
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

