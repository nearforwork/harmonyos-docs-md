# 获取ASCF开发工具

## 在DevEco Studio中使用

### 获取方式

1. 单击[链接下载](https://developer.huawei.com/consumer/cn/download/)，下载ASCF Plugin。

2. 在DevEco Studio中，手动安装插件。

   在DevEco Studio顶部菜单栏中选择"**File** > **Setting** "。在打开的设置框中，选择"**Plugins** "。在"**Plugins** "页签中，点击"顶部的齿轮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/SXME5Q1dRAuByaojbtKtcA/zh-cn_image_0000002835582827.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=534BCBB2B1F9EFFFEA2632E76E2271ABED0BB0426266C42C5B85EC29B1BAABD4) > **Install Plugin from Disk...** "，将插件手动安装到DevEco Studio中。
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/OBPh5WrZQf2NOZ7VSqnqCA/zh-cn_image_0000002807143182.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=22176F53B30B46FA8B0978AD9D6E303D750FC14E6BD47BDCA4D12070AE91DD1B)

在侧边栏出现元服务图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/3wpJMKlSTL2sQ_EomGyFQw/zh-cn_image_0000002807303116.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=530E4A9E3B28DA9B31919D9898C4FCD3DF1160E1095E48CA0E07AD47ECCDECC3)即安装成功。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/gJEU4ZJXQ2-VSHX6shgwrw/zh-cn_image_0000002835422847.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1CEFCE42793351A38428686EB9CF9E20048800229D2BCDC4135E7790EEFA1C0)

### 支持的设备

|平台|OS版本|SDK版本|ASCF工具链版本|快应用加载器版本|
|:--------|:---------------|:--------------------|:--------|:--------|
|HarmonyOS|HarmonyOS 4及以下|HMSCore 6.11.0.300及以上|1.0.15及以上|16.0.1及以上|
|HarmonyOS|HarmonyOS 5.0及以上|ASCF 1.0.0及以上|1.0.0及以上|不涉及|

在HarmonyOS 4及以下设备中需要使用快应用加载器调试运行。使用ASCF开发助手运行会自动安装快应用加载器，也可以[手动下载快应用加载器](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/faqs-quickapp-loader-manual-installation)安装。

使用华为快应用加载器调试快应用的方法参见[华为快应用加载器使用指导](https://developer.huawei.com/consumer/cn/doc/quickApp-Guides/quickapp-loader-user-guide-0000001115925960)。

快应用加载器安装后，支持手动加载元服务app包运行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/EY63Zy2RSZWHHkeRLdRDmQ/zh-cn_image_0000002835582829.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=1AD3E7F1ECA9C91616AF2C7609B7AE01A5CDFB0E468DCC929A8305A739D1DDE6 "单击放大")

支持关闭管控规则，临时放通域名管控和敏感权限管控，方便本地调试，通过"进入快应用加载器 >右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/JuI4nvWiTICLrtSUD_S2lw/zh-cn_image_0000002807143184.jpg?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FE8A61CEB6BC691C1F793EA29AE3229E8B6559B60FD0C278175811EBFA18194 "单击放大") > 设置 > 豁免管控"选择开启后关闭管控规则 。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/EWzusuNISxG1gIitLqJXYg/zh-cn_image_0000002807303118.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=990AD20780AD53345BBE69EEFA77E524CE301DED6DD9613CB7217D1C3CB2F340 "单击放大")

* **[ASCF Toolkit（CLI工具）](https://developer.huawei.com/consumer/cn/doc/atomic-guides/run-ascf-cli)**   
* **[ASCF插件](https://developer.huawei.com/consumer/cn/doc/atomic-guides/ascf-plugins)**   
* **[使用HarmonyOS开发助手开发](https://developer.huawei.com/consumer/cn/doc/atomic-guides/harmony_bot_ascf_docs)**   
