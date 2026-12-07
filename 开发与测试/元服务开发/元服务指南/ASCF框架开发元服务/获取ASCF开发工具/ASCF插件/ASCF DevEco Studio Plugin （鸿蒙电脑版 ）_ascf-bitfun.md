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

4. 在侧边栏出现元服务图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/5uYzbMsZRsqqr0Tovj3sTQ/zh-cn_image_0000002800557156.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3D9E12DDF0B5CF1F3239CDAAEB3E083BBC4CB7FF8CF17C2692E9FBFF35ADAB5 "单击放大")即安装成功。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/EGlS-60YTzSpRXBemHv19Q/zh-cn_image_0000002829236965.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FA777E2654D26343E929C7BA8A54DF637F69EB2FD01F66AF203EDE7E8A2AFF8 "单击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/AP97nGnWQmmj4R2Dt3MgWg/zh-cn_image_0000002829117031.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED539B1B28310AD87685A789C6222B3BE586A50009372BFE4E90E40D98E3A85A)

## 新建/导入项目

### 新建项目

1. 点击新建项目按钮，打开新建项目页。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/XK1YB-qYRHiUxq4ZB-aZqg/zh-cn_image_0000002800717094.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CE540B15F0940C9C4D1F6ECF45C08788F2FFECF31FE36CE9FEFD4128827B855 "单击放大")
2. 按提示配置项目信息并创建项目。

   参考[ASCF助手配置项目信息](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#新建项目)。
3. 签名。

   构建元服务需要先配置好签名，可以使用自动签名或手动方式完成签名，详情请参见[签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/cEqoWeP4T6adtRh-9mzegw/zh-cn_image_0000002800557158.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=870082A8ED7A74E3DA40AF48C9F06FA1BC6B80A4DB12913BCADB0968071F9C5C)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/F-jVQTkoR66fixda3hATug/zh-cn_image_0000002829236967.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=C496F51A4EE60EB27B21E2C451D7AB4D1F7254462227A6664E404EBAE88FB01E)

### 导入ASCF项目

参考[导入ASCF项目](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#导入ascf项目)。

## 转换小程序项目为ASCF项目

1. 打开新建的ASCF项目，删除其中的ascf/ascf_src目录。

2. 点击转换按钮，选择小程序项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/6_eZRfM1RreYWY08PebafA/zh-cn_image_0000002829117033.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=143B75F4AC96FDE55763F242B8534A790ADDE54061847AAE27D27AFA11B57BF7 "单击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/qEyZwOJPQlmvSYl2sex6eg/zh-cn_image_0000002800717096.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=74CE7D6B09A3DCACDA2BC9E8F26B1C6386CDE286A38024BFBB6D393A13F23E44)

## 开发指导

在开发过程中，ASCF开发助手支持以下特性，能够帮助开发者更便捷、高效地开发元服务。

* ASCF开发助手支持一键创建页面、组件。

  通过在目录文件下右键，选择一键创建页面，即可快速生成页面所需的文件。
* 一键生成元服务图标。

  详细请参考[元服务图标生成工具](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#元服务图标生成工具)。

## 编译元服务

### 预览器

鸿蒙电脑版DevEco Studio支持在PC上运行元服务，无需额外的设备链接。需要先在系统设置中打开无线调试，然后重启ide。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/ayeshkClSQeQ_lOT41Ad_A/zh-cn_image_0000002800557162.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=27CB9DFC44B998C72588613025B7A8812B67450E0D84EA3FC573417F89A31F9F "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/vL5HbapvSca872SN9oLb5A/zh-cn_image_0000002829236969.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF19C5CAC0895501FE787A33EFF9F66A20AF4F495095792EC3BBD6FD0BC2BDC5)

可以点击鸿蒙电脑版DevEco Studio下方运行按钮，编译元服务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/kA0VgZzSQYWfa18Cb1Pmeg/zh-cn_image_0000002829117035.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=B43EF7D3343378C436261878BD7D5C2EEDA7658CEB388FCB7FD87DF8E65E4524)

## 功能按钮介绍

同[功能按钮介绍](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#功能按钮介绍)。

## 元服务图标生成工具

同[元服务图标生成工具](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#元服务图标生成工具)。

## 开发者主页

同[开发者主页](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#开发者主页)。

## 鸿蒙电脑版DevEco Studio顶部搜索框命令

按下快捷鍵Ctrl + Shift + A如图所示，可以执行ASCF相关的命令。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/3bX5dZlSTAiDapFpNm_cDg/zh-cn_image_0000002800717098.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=5035D3213148B8D6B87FB8200C65F11797B48EF2EF5F4475455E2384ECE15869)

### 插件内置命令

同[ASCF插件内置命令](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#插件内置命令)。

## 插件配置

可通过点击左上角图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/wafR-iGeShiEhhw7dF5YeA/zh-cn_image_0000002800557164.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=0540D12E8E7284C69B2F0C907EF1B60D736D50A82A84FDB91DB54E85D447F587 "单击放大")选择"设置" -> 在搜索设置中输入ascf，可设置ASCF助手插件的行为。插件配置同[ASCF插件配置](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#插件配置)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/-sD7k-BrTLO1ZTYni61iKA/zh-cn_image_0000002829236971.jpeg?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=978333869A66EB26E88BDE26A3B309788D844E478DC1FCC5E29BDBBB429B6874)

## 功能限制说明

在鸿蒙电脑版 DevEco Studio上，存在以下限制：

* 暂不支持视图层调试（webview调试）。

* 暂不支持swc编译。

* 暂不支持全局安装ASCF命令行。

* 暂不支持中英文切换。

* 暂不支持ASCF接口、组件语法提示和代码补全。

* 暂不支持缓存。

