# ASCF DevEco Studio Plugin （鸿蒙电脑版 ）

ASCF DevEco Studio Plugin 推出了适配鸿蒙电脑版的版本，旨在为元服务（HarmonyOS元服务）开发者提供高效、便捷的一站式开发体验。该助手集成了项目创建、代码转换、热更新，调试等核心功能。

## 环境要求

为保证功能正常运行，PC系统及ASCF版本要求如下：

* 鸿蒙PC系统版本：HarmonyOS 6及以上。
* ASCF Toolkit：1.0.16及以上。
* ASCF助手：1.0.9及以上。

## 安装使用

1. 申请[鸿蒙电脑版DevEco Studio](https://developer.huawei.com/consumer/cn/activity/developerbeta/deveco-studio-preview)体验名额。

   > 说明
   >
   > 当前鸿蒙电脑版DevEco Studio处于测试阶段，申请通过后即可下载体验。
2. 下载[ASCF助手](https://h5hosting-drcn.dbankcdn.cn/cch5/wallet/ascf-cn/ascf-plugin-bitfun/ascf-plugin-bitfun.bfx)。

3. 点击左侧面板中的插件面板，点击"+"号选择插件，选择下载的ASCF助手进行添加。

4. 在侧边栏出现元服务图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/iPr32pG-QZumt6h8mqC4uQ/zh-cn_image_0000002796999532.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=D35D7F12F6757D1FA5370AEB7672AD63E387ADD30D0AD2F674608293F932AA6C "点击放大")即安装成功。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/Hh4j_9WDTUygAEUITEHWZg/zh-cn_image_0000002825599439.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=34BFA463E2128F8954AFAA100DB3F9CFE00F4EF02B92AC60A3FDD5A7873B0CC4 "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/rvHtenQhQKqSCHSIbrS42A/zh-cn_image_0000002825519473.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=200CECDE06A90D6B0B3DDDDCDA8C184B47CFA95AEC501F21EAA6D21E7B13ECE1)

## 新建/导入项目

### 新建项目

1. 点击新建项目按钮，打开新建项目页。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/ti0nRlZaTCiXvx9H-dx3cw/zh-cn_image_0000002797159474.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=F38F05EE60DEFA9C94EA85811A67379DB46A58A0975B30321FDB8EA8E619388B "点击放大")
2. 按提示配置项目信息并创建项目。

   参考[ASCF助手配置项目信息](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#新建项目)。
3. 签名。

   构建元服务需要先配置好签名，可以使用自动签名或手动方式完成签名，详情请参见[签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/Nvx51p5WRQCyIP-3c_EyKw/zh-cn_image_0000002796999534.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=26C671B9BC1A709D8A9FD195AB99E1742788D090B50971E3573E59A5859A8A5E)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/gkVvOF0oRQyx4oIaOpB_Qg/zh-cn_image_0000002825599441.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=2206588FDAA02A1FEC19506C730CAB1A1779023D23FDC86757F9029EF1B4B55D)

### 导入ASCF项目

参考[导入ASCF项目](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#导入ascf项目)。

## 转换小程序项目为ASCF项目

1. 打开新建的ASCF项目，删除其中的ascf/ascf_src目录。

2. 点击转换按钮，选择小程序项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/o7ku_sgQT1GioBXtuF7I8Q/zh-cn_image_0000002825519475.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA7CC436076E199080709337E647F3068FE65F4B5AF11060F5B3F98F5C474BF7 "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/TTHJYpkSR7yNqL1s0UtSig/zh-cn_image_0000002797159476.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=03D8B92F40C6AF695435B8D4E959721161EB74B26E36F5D2AE0A0BB795A1CD06)

## 开发指导

在开发过程中，ASCF开发助手支持以下特性，能够帮助开发者更便捷、高效地开发元服务。

* ASCF开发助手支持一键创建页面、组件。

  通过在目录文件下右键，选择一键创建页面，即可快速生成页面所需的文件。
* 一键生成元服务图标。

  详细请参考[元服务图标生成工具](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#元服务图标生成工具)。

## 编译元服务

### 预览器

鸿蒙电脑版DevEco Studio支持在PC上运行元服务，无需额外的设备链接。需要先在系统设置中打开无线调试，然后重启ide。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/9C8jTsjSQ3OxbcVBrNKbkA/zh-cn_image_0000002796999536.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=213DF7F42CC65A4FADA480EF711112E440D78AA5C0D3C00282E042BFE9E5A870 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/ZqD25KGEQjm1EWwqsL45ZA/zh-cn_image_0000002825599443.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=76CCD5D5D09737B974B700301C11F7E0D94FF8FDB4D49321A9F6DBBFA6155743)

可以点击鸿蒙电脑版DevEco Studio下方运行按钮，编译元服务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/GsHIreDCRwShm2JCAeUeqA/zh-cn_image_0000002825519477.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A417C0560A9A4F68F2CCF3BB65439489EC9D13C4F9A109FC12B749468FAE552)

## 功能按钮介绍

同[功能按钮介绍](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#功能按钮介绍)。

## 元服务图标生成工具

同[元服务图标生成工具](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#元服务图标生成工具)。

## 开发者主页

同[开发者主页](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#开发者主页)。

## 鸿蒙电脑版DevEco Studio顶部搜索框命令

按下快捷鍵Ctrl + Shift + A如图所示，可以执行ASCF相关的命令。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/1cCB7YimTPuSDiX3xL_1FQ/zh-cn_image_0000002797159478.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=535986BFD201894CCBB74BB233524A87EB1973B01858ABAA2EE2591B751B054C)

### 插件内置命令

同[ASCF插件内置命令](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#插件内置命令)。

## 插件配置

可通过点击左上角图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/iPqcBWlgTPyfRdOrcpfVqg/zh-cn_image_0000002796999538.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6F8AAE0098A093D84DFB99DC1BA90B41C9856EFB0028766D5B7AF570350DBDA "点击放大")选择"设置" -> 在搜索设置中输入ascf，可设置ASCF助手插件的行为。插件配置同[ASCF插件配置](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#插件配置)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/S5MPBLjyRseNAVbY5SK1tw/zh-cn_image_0000002825599445.jpeg?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BDBE1DEAF4C5F5558B3CBDC2EC6DDDF94911F226BBF5C2CFAF4E32509412169)

## 功能限制说明

在鸿蒙电脑版 DevEco Studio上，存在以下限制：

* 暂不支持视图层调试（webview调试）。

* 暂不支持swc编译。

* 暂不支持全局安装ASCF命令行。

* 暂不支持中英文切换。

* 暂不支持ASCF接口、组件语法提示和代码补全。

* 暂不支持缓存。

