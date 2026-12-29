# 工具概述

> 说明
>
> DevEco Studio内置的AI Coding插件已升级为[DevEco Code插件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-overview)，CodeGenie插件已下架。详情参见[AI辅助编程工具CodeGenie下架公告](https://developer.huawei.com/consumer/cn/notice/detail/?id=9002212769773009004)。

DevEco CodeGenie是DevEco Studio AI辅助编程工具，支持智能问答、代码生成、页面生成、万能卡片生成、单元测试用例生成、代码智能解读、编译报错智能分析、智慧调优、应用UI生成、意图装饰器生成、小艺智能体创建、自定义Agent等能力，帮助开发者更高效地开发应用。

## 使用方式

在DevEco Studio右侧边栏点击**CodeGenie** ，26.0.0 Beta1之前版本，可直接进入CodeGenie问答界面；从26.0.0 Beta1版本开始，进入CodeGenie后界面如下图显示，点击**View Installation Guide** 可查看DevEco Code的具体操作指导，点击**Continue with CodeGenie**可进入CodeGenie问答界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/zLk90-WxRgeN-qgkw3-tdw/zh-cn_image_0000002821743837.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=900CDBD3B46F0B077CC3B8326DEFC39B20B75AE12E60B48F4C5453CE45F7E700 "单击放大")

进入CodeGenie问答界面后，若未登录点击**Sign in** ，跳转至华为账号登录页面。授权登录完成后返回DevEco Studio，提示登录成功后点击**Agree**，同意隐私安全政策及使用条款后开始体验。

若需使用最新版本的CodeGenie，可通过[下载中心](https://developer.huawei.com/consumer/cn/download/deveco-codegenie)获取并使用相关功能，具体请参考[插件获取及安装](#section18337533718)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/qkeYLjmvSU2NaN0KEAxI7A/zh-cn_image_0000002792863936.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC2921A34DFFAD9EDE6C0D8CE755D66C9129A36C89E87E62EC141E51C5D2FEB8)
> 说明
>
> * 若已经安装DevEco Code，打开CodeGenie后直接进入CodeGenie问答界面。
> * 支持通过快捷键**Alt** **/Option+U**，进入或隐藏CodeGenie问答界面。

## 插件获取及安装

若在历史版本的DevEco Studio中使用最新版本的CodeGenie，可通过[下载中心](https://developer.huawei.com/consumer/cn/download/deveco-codegenie)获取最新的CodeGenie插件版本，并根据下载中心页面**工具完整性**指导进行完整性校验。插件安装包的存放路径不能包含中文字符。

下载完成后，插件安装包**无需解压**，依照下方步骤进行安装：

1. 在DevEco Studio菜单栏，点击**File > Settings** （macOS为**DevEco Studio > Preferences** **/** **Settings** ）**> Plugins** ，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/Iz_f165PS5S04Wv7NLAucA/zh-cn_image_0000002793023888.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CF74C4B296EBCF8A226E307176571FCD2345DB24A768B3679E19AC688DF1CBD) **> Install Plugin from Disk...** 安装本地插件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/kGEOu_r-T0CpJxUJzeMGpg/zh-cn_image_0000002821743835.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=DECB2A3E4CFE173CE72A41EEF918A84B76408121AFFD2A72EFB09EC7EF34655D)
2. 在弹出的文件选择窗口中，选择**未解压的插件** **包** 的存放位置，点击**OK** 确认安装插件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/S-RWiYfxQ2ijICn7tqBdtA/zh-cn_image_0000002792863934.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=A99FF9C0D7F2107876C35811A8185555273CD3C9766CBB86D5B86CF02F7204E8)
3. 点击**Restart IDE** ，重新启动DevEco Studio。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/sVFRoN2IQ7a9ZO9pBztdMw/zh-cn_image_0000002821823841.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB9E78845CB38145D97954E93199A38384B2F038F2A632E3E4E17E75B09BA72E)
4. 在DevEco Studio右侧边栏点击**CodeGenie**，完成登录并开始体验。

> 说明
>
> 进入**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> CodeGenie** **> General** 页面，勾选**Auto Update**，可以自动升级插件配置。
>
> 若管理台配置的插件可以静默升级，且系统检测到插件需要更新时，插件会自动升级；不勾选时会有弹框提示用户手动升级。若管理台配置的插件不支持静默升级，均有弹框提示用户手动升级。

