# 获取ASCF开发工具

## 在DevEco Studio中使用

### 获取方式

1. 单击[链接下载](https://developer.huawei.com/consumer/cn/download/)，下载ASCF Plugin。

2. 在DevEco Studio中，手动安装插件。

   在DevEco Studio顶部菜单栏中选择"**File** > **Setting** "。在打开的设置框中，选择"**Plugins** "。在"**Plugins** "页签中，点击"顶部的齿轮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/4Y1HRl9DTx6arHeSVKsRcQ/zh-cn_image_0000002829236955.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBF85075E6F6756C133C973C56C5AE349B858437B65BA20CD3FE56AF9F63902C) > **Install Plugin from Disk...** "，将插件手动安装到DevEco Studio中。
   > 注意
   >
   > 请直接安装下载的zip文件，不要解压后安装。MacOS用户如果使用Safari浏览器下载，请关闭自动解压缩功能。

ASCF框架版本发布的新增特性及变更说明请查阅[版本变更说明](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/release-note-ascf-runtime)。

### 自动升级ASCF Plugin

ASCF Plugin新版本发布后，支持自动检查版本并提示升级，请确保能够正常访问互联网。

### 升级已有项目的ASCF运行时版本

修改entry/oh-package.json5中的"@atomicservice/ascfapi": "^1.0.0"为最新的已发布ohpm中的@atomicservice/ascfapi版本。

### 升级已有项目的ASCF Toolkit版本

**场景1**：当前为1.0.1版本，升级到1.0.2版本：

请手动修改hvigor/hvigor-config.json5的dependencies设置为"@atomicservice/ascf-toolkit-hvigor-plugin": "~1.0.2"。

**场景2**：在beta版本阶段，当前为1.0.1版本，升级到1.0.1-beta.1版本：

请手动修改hvigor/hvigor-config.json5的dependencies设置为"@atomicservice/ascf-toolkit-hvigor-plugin": "~1.0.1-beta.1"。

## 在VS Code中使用

### 获取方式

在VSCode中，点击"扩展"，在应用商店搜索"ASCF Assistant"并选择安装。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/7HWJYt7DR0GH2fAQwhD-rg/zh-cn_image_0000002829117021.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB942FE733834A1649B540AD58E2E2C18339A9934CDF981FEB01766C4461D305)

在侧边栏出现元服务图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/RJB0hpknT36QdnozEuAMMA/zh-cn_image_0000002800717084.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=258487AEB1E3E3D157E2D0B52160782DA5CBC070B02AD51A136D6733D4E2A5C2)即安装成功。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/OZZgMbKoR-KM_BfZZEQmgg/zh-cn_image_0000002800557148.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=3500A000D336D4979766411643521526E39A23F29F86FEF467F5D62BB165735F)

### 支持的设备

|平台|OS版本|SDK版本|ASCF工具链版本|快应用加载器版本|
|:--------|:---------------|:--------------------|:--------|:--------|
|HarmonyOS|HarmonyOS 4及以下|HMSCore 6.11.0.300及以上|1.0.15及以上|16.0.1及以上|
|HarmonyOS|HarmonyOS 5.0及以上|ASCF 1.0.0及以上|1.0.0及以上|不涉及|

在HarmonyOS 4及以下设备中需要使用快应用加载器调试运行。使用ASCF开发助手运行会自动安装快应用加载器，也可以[手动下载快应用加载器](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/faqs-quickapp-loader-manual-installation)安装。

使用华为快应用加载器调试快应用的方法参见[华为快应用加载器使用指导](https://developer.huawei.com/consumer/cn/doc/quickApp-Guides/quickapp-loader-user-guide-0000001115925960)。

快应用加载器安装后，支持手动加载元服务app包运行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/9z-zJac_SK--84c23uJkaQ/zh-cn_image_0000002829236957.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=84318C2A748B6D658E524D6D674002216D863BF28196AF6A76529159BA4BD12C "单击放大")

支持关闭管控规则，临时放通域名管控和敏感权限管控，方便本地调试，通过"进入快应用加载器 >右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/XN1hOg1USSqX56OYqCB9bA/zh-cn_image_0000002829117023.jpg?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=50A9B7D0CB16147C9CDDEF500786AD8C62499B5A5CEC0FC53B0A3B4B31D3069F "单击放大") > 设置 > 豁免管控"选择开启后关闭管控规则 。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/VrcAgOHJRmy636fSUF6DJQ/zh-cn_image_0000002800717086.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B0FF6622B7CDF13217AE4DC4B3C84E76489C0176E3E514EA4304A4E00B7C877 "单击放大")

* **[ASCF Toolkit（CLI工具）](https://developer.huawei.com/consumer/cn/doc/atomic-guides/run-ascf-cli)**   
* **[ASCF插件](https://developer.huawei.com/consumer/cn/doc/atomic-guides/ascf-plugins)**   
* **[使用HarmonyOS开发助手开发](https://developer.huawei.com/consumer/cn/doc/atomic-guides/harmony_bot_ascf_docs)**   
