# 获取ASCF开发工具

## 在DevEco Studio中使用

### 获取方式

1. 单击[链接下载](https://developer.huawei.com/consumer/cn/download/)，下载ASCF Plugin。

2. 在DevEco Studio中，手动安装插件。

   在DevEco Studio顶部菜单栏中选择"**File** > **Setting** "。在打开的设置框中，选择"**Plugins** "。在"**Plugins** "页签中，点击"顶部的齿轮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/AXErubapTgmMl131_9N1hA/zh-cn_image_0000002839125497.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=1966D5CE16A9536F107DD2591A673014DB3CAA6232A16D8A97834B1847B70156) > **Install Plugin from Disk...** "，将插件手动安装到DevEco Studio中。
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/rMPlp6sBSzitDH32aKWk6Q/zh-cn_image_0000002839205515.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AA4C260FBC6F14FF11B6D776AD923354B3405960E23F8A0DA88F7DB34A4F419)

在侧边栏出现元服务图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/poT7DF5ERMSSX_szhqGwZA/zh-cn_image_0000002811005612.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D8810A18149450F56650200CE1360A5B7A5C33AF7C764F8331AE25DE504CD5C)即安装成功。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/fVfxxJp5RTqOZ06YJQEMlw/zh-cn_image_0000002811165582.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=C68D5A7DF167A52CF20ED022534784627CB4C64A6CBE7D715E0439751B78FD42)

### 支持的设备

|平台|OS版本|SDK版本|ASCF工具链版本|快应用加载器版本|
|:--------|:---------------|:--------------------|:--------|:--------|
|HarmonyOS|HarmonyOS 4及以下|HMSCore 6.11.0.300及以上|1.0.15及以上|16.0.1及以上|
|HarmonyOS|HarmonyOS 5.0及以上|ASCF 1.0.0及以上|1.0.0及以上|不涉及|

在HarmonyOS 4及以下设备中需要使用快应用加载器调试运行。使用ASCF开发助手运行会自动安装快应用加载器，也可以[手动下载快应用加载器](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/faqs-quickapp-loader-manual-installation)安装。

使用华为快应用加载器调试快应用的方法参见[华为快应用加载器使用指导](https://developer.huawei.com/consumer/cn/doc/quickApp-Guides/quickapp-loader-user-guide-0000001115925960)。

快应用加载器安装后，支持手动加载元服务app包运行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/34gkXc2CT-u3p7qIo7-iwQ/zh-cn_image_0000002839125499.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B148518CE27FA3E77EBE5938B0348EE11EABB99F927EF1F86BBCF44EDDC95D8 "单击放大")

支持关闭管控规则，临时放通域名管控和敏感权限管控，方便本地调试，通过"进入快应用加载器 >右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/RsP2IINXTw69CUEwIN97Pw/zh-cn_image_0000002839205517.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E0E5B206715449FE1377A627A44FE86F3B135C86E718A900E25D880329B8F7E "单击放大") > 设置 > 豁免管控"选择开启后关闭管控规则 。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/7UtSyQ57TQ661i22nJm3Fg/zh-cn_image_0000002811005614.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=3147713DF131BD25B4C0E69F87E3BA478D536DD8EFF6D9DC6FBC32028EC2DE62 "单击放大")

* **[ASCF Toolkit（CLI工具）](https://developer.huawei.com/consumer/cn/doc/atomic-guides/run-ascf-cli)**   
* **[ASCF插件](https://developer.huawei.com/consumer/cn/doc/atomic-guides/ascf-plugins)**   
* **[使用HarmonyOS开发助手开发](https://developer.huawei.com/consumer/cn/doc/atomic-guides/harmony_bot_ascf_docs)**   
