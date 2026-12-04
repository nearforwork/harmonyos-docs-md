# 获取ASCF开发工具

## 在DevEco Studio中使用

### 获取方式

1. 单击[链接下载](https://developer.huawei.com/consumer/cn/download/)，下载ASCF Plugin。

2. 在DevEco Studio中，手动安装插件。

   在DevEco Studio顶部菜单栏中选择"**File** > **Setting** "。在打开的设置框中，选择"**Plugins** "。在"**Plugins** "页签中，点击"顶部的齿轮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/2C1yL0GaSm-dTkr7OXdaeA/zh-cn_image_0000002825599429.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE2778310632A30FBC419E2BD2F8EEE3D50108D916251AD5733BCD748E83E1F3) > **Install Plugin from Disk...** "，将插件手动安装到DevEco Studio中。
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/1y8OmGRmTRe3u2MAxxhQ8g/zh-cn_image_0000002825519463.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7C336331C21DDF8CAC5CC0747AADA4D853632018E1671D916A8332C45764185)

在侧边栏出现元服务图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/gSNHMaNTRXG6zJEWEF9yHQ/zh-cn_image_0000002797159464.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=616D11B2E4F77B7791E982A1F4204FC1566290A21B2A1075C894F8E19D2CD9BB)即安装成功。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/FRbfCPsGTle0aFfZRahYlQ/zh-cn_image_0000002796999524.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB036B02DCF707DF61A72BF7C0FF9F6108D049E4A41AE93CC0C2CABF993FF5E0)

### 支持的设备

|平台|OS版本|SDK版本|ASCF工具链版本|快应用加载器版本|
|:--------|:---------------|:--------------------|:--------|:--------|
|HarmonyOS|HarmonyOS 4及以下|HMSCore 6.11.0.300及以上|1.0.15及以上|16.0.1及以上|
|HarmonyOS|HarmonyOS 5.0及以上|ASCF 1.0.0及以上|1.0.0及以上|不涉及|

在HarmonyOS 4及以下设备中需要使用快应用加载器调试运行。使用ASCF开发助手运行会自动安装快应用加载器，也可以[手动下载快应用加载器](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/faqs-quickapp-loader-manual-installation)安装。

使用华为快应用加载器调试快应用的方法参见[华为快应用加载器使用指导](https://developer.huawei.com/consumer/cn/doc/quickApp-Guides/quickapp-loader-user-guide-0000001115925960)。

快应用加载器安装后，支持手动加载元服务app包运行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/r91DdGHrRo-IfoCfhdl7PA/zh-cn_image_0000002825599431.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2BE28011974C484F5F12780DC936661DD12C983A1E6CFB169B24136F840A5D0 "点击放大")

支持关闭管控规则，临时放通域名管控和敏感权限管控，方便本地调试，通过"进入快应用加载器 >右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/4inXEphiTzmgyksQ_4cqYA/zh-cn_image_0000002825519465.jpg?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5B5969A2D74DFAF36EE17028518752ED133799143D194DEF496A70329B8C0A3 "点击放大") > 设置 > 豁免管控"选择开启后关闭管控规则 。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/bVNdOf1cTwutgOWDrjToxw/zh-cn_image_0000002797159466.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=13C4438B0FC1E0676A52A62E006949C937CBAEC2D479ACBADF3C478895964A44 "点击放大")

* **[ASCF Toolkit（CLI工具）](https://developer.huawei.com/consumer/cn/doc/atomic-guides/run-ascf-cli)**   
* **[ASCF插件](https://developer.huawei.com/consumer/cn/doc/atomic-guides/ascf-plugins)**   
* **[使用HarmonyOS开发助手开发](https://developer.huawei.com/consumer/cn/doc/atomic-guides/harmony_bot_ascf_docs)**   
