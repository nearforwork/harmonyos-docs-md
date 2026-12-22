# 下载与安装DevEco Studio

## 下载软件

请前往[下载中心](https://developer.huawei.com/consumer/cn/download/deveco-studio)，登录华为账号后下载DevEco Studio，并根据下载中心页面**工具完整性**指导进行完整性校验。

DevEco Studio支持Windows和macOS系统，下面将针对两种操作系统的软件安装方式分别进行介绍。

## Windows环境

### 运行环境要求

为保证DevEco Studio正常运行，建议电脑配置满足如下要求：

* 操作系统：Windows10 64位、Windows11 64位
* 内存：16GB及以上
* 硬盘：100GB及以上
* 分辨率：1280*800像素及以上

### 安装DevEco Studio

1. 下载并解压完成后，双击下载的"deveco-studio-xxxx.exe"，进入DevEco Studio安装向导。在如下界面选择安装路径，默认安装于C:\Program Files路径下，也可以单击**浏览（B）...** 指定其他安装路径，然后单击**下一步**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/_rLUL4-iS5-FPpqNmTxe6g/zh-cn_image_0000002838591603.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CAFD45AF43BC104C9CECC23D22AF841DFAF2259E9AB01007DBB57432061606C)

2. 在如下安装选项界面勾选**DevEco Studio** 后，单击**下一步**，直至安装完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/05nSa4_KTBWO2mduZKw03A/zh-cn_image_0000002838711619.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CFD6C548E1D16D0BC6DCB468AD85210F3AD74283EDDCE467CD6A4EAE60E59BD)

3. 单击**Finish** 完成安装。安装完成后，如有需要请根据[配置代理](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-environment-config)，检查和配置开发环境。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/kf7gFp4GS0WKeReqJxNBRg/zh-cn_image_0000002838711615.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=0647289DBE169A46B11D201C78A57B06550D99269554B4E39D7CB2D29DAD08D1)
   > 说明
   > * DevEco Studio提供开箱即用的开发体验，将HarmonyOS SDK、Node.js、Hvigor、OHPM、模拟器平台等进行合一打包，简化DevEco Studio安装配置流程。
   > * HarmonyOS SDK已嵌入DevEco Studio中，无需额外下载配置。HarmonyOS SDK可以在DevEco Studio安装位置下DevEco Studio\sdk目录中查看。如需进行OpenHarmony应用开发，可通过File > Settings > OpenHarmony SDK页签下载OpenHarmony SDK。
   > * 首次运行DevEco Studio时，若出现**Import DevEco Studio Settings** 弹窗，请选择**Do not import settings** 后单击**OK**。

## macOS环境

### 运行环境要求

为保证DevEco Studio正常运行，建议电脑配置满足如下要求：

* 操作系统：macOS(X86) 11/12/13/14/15/26、 macOS(ARM) 12/13/14/15/26
* 内存：8GB及以上
* 硬盘：100GB及以上
* 分辨率：1280*800像素及以上

### 安装DevEco Studio

1. 在安装界面中，将"**DevEco-Studio.app** "拖拽到"**Applications**"中，等待安装完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/IPQIwH9AQb6YX9f-c0XOVA/zh-cn_image_0000002838591599.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAE43E86E5BE8BAA42F71D9A986E01D93BBD2FF54344BCCCBB1AC38562BBCB9D "单击放大")

2. 安装完成后，如有需要请根据[配置代理](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-environment-config)，检查和配置开发环境。

   > 说明
   > * DevEco Studio提供开箱即用的开发体验，将HarmonyOS SDK、Node.js、Hvigor、OHPM、模拟器平台等进行合一打包，简化DevEco Studio安装配置流程。
   > * HarmonyOS SDK已嵌入DevEco Studio中，无需额外下载配置。HarmonyOS SDK可以在DevEco Studio安装位置下DevEco Studio\sdk目录中查看。如需进行OpenHarmony应用开发，可通过DevEco Studio > Preferences/Settings **>**OpenHarmony SDK页签下载OpenHarmony SDK。

## 诊断开发环境

DevEco Studio提供开发环境诊断功能，帮助您检查开发环境是否完备。您可以在欢迎页面单击**Diagnose** 进行诊断。如果您已经打开了工程开发界面，也可以在菜单栏单击**Help > Diagnostic Tools > Diagnose Development Environment**进行诊断。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/m6fsGJQ8Qm6EzuPQtz-1cA/zh-cn_image_0000002810591690.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=45AFE898F014A57F3C4536627250C7FFA0079DAF535EF92B367FFA03D52918B5)

DevEco Studio开发环境诊断项包括电脑的配置、网络的连通情况、依赖的工具是否安装等。如果检测结果为未通过，请根据检查项的描述和修复建议进行处理。

## 启用中文化插件

该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

* 从DevEco Studio 6.0.0 Beta1版本开始，中文化插件默认启用。如需切换为中文显示效果，在菜单栏进入**File > Settings...** （macOS为**DevEco Studio > Preferences/Settings** ）**> Appearance & Behavior > System Settings** > **Language** ，语言选择**Chinese** 并点击**Apply** ，在弹窗中点击**Restart** 重启即可完成语言切换。若语言选择时未找到Chinese，请按照[之前版本操作](#li1956431816322)启用插件后，再选择。 说明
  >
  > 从DevEco Studio 6.1.0 Beta1版本开始，语言选择时**Chinese** 变更为**Chinese(Simplified)**简体中文。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/tEq0uquLQ3GT1ZIK9cvbdQ/zh-cn_image_0000002838711621.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=3016E7333876ADF78D6519BE909D83474483ABFA4C2F61AFC00DCFE8AAC62E99)


* 若使用DevEco Studio 6.0.0 Beta1以下版本，请在菜单栏进入**File > Settings** （macOS为**DevEco Studio > Preferences** **/Settings** ）**> Plugins** ，选择**Installed** 页签，在搜索框输入"Chinese"，搜索结果里将出现**Chinese(Simplified)** ，在右侧单击**Enable** ，点击**OK** ，在弹窗中单击**Restart** ，重启DevEco Studio后即可生效。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/poqjqsd1Q-y0x0_a-d6NoA/zh-cn_image_0000002810431688.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FFD85CCE57C5A4F45EF9C5CFD36A58D35934D54EF78854307797E946E77B7FB)

