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

4. 在侧边栏出现元服务图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/dH7cdbqwQ5OKuhoQuZwXlQ/zh-cn_image_0000002811165590.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=77D79A1453FAE43F36760CE2CB0E7E0E1425F20AA73F49DDBC1CAA4CA74CF0CB "单击放大")即安装成功。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/Sa4AD12BQiCiLqC3Jg8d-w/zh-cn_image_0000002839125507.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=612E119F545247F361E5CD74C857CFBB0921E5E3622A762211B3960C4CED9483 "单击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/ZHwUb_PeSLC84OzNFIetyA/zh-cn_image_0000002839205525.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E682F4FC473C33BAE373CC87A0BC3B68A7655EDB28B532E7857B60B155604F3)

## 新建/导入项目

### 新建项目

1. 点击新建项目按钮，打开新建项目页。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/w1OU3OAxSnG-RMznj-Lgcg/zh-cn_image_0000002811005622.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=4689C214CDB6FF0FE85139BC1A0F4E07DF5EE5383862524B4B673C8980F51C84 "单击放大")
2. 按提示配置项目信息并创建项目。

   参考[ASCF助手配置项目信息](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#新建项目)。
3. 签名。

   构建元服务需要先配置好签名，可以使用自动签名或手动方式完成签名，详情请参见[签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/0ddloK7yS4ikobeYXumfuA/zh-cn_image_0000002811165592.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E4356A9E5AC9929114138999C1EDADFC9325068F37FB4A304A830EDAA5D8629)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/NzGakd09TM2w5JSx8olCUw/zh-cn_image_0000002839125509.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=83A8E00B8AFF6A4281B445574C7F99AEBE54CE8145B4C48EE450FAACB9244B0F)

### 导入ASCF项目

参考[导入ASCF项目](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#导入ascf项目)。

## 转换小程序项目为ASCF项目

1. 打开新建的ASCF项目，删除其中的ascf/ascf_src目录。

2. 点击转换按钮，选择小程序项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/jJO-kx30RIi4-SRjq5mnVg/zh-cn_image_0000002839205527.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=ADA1E885FF5E42B0FEB5D549882E5DB48AB81FA86156095A80C72CBA93CF14B5 "单击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/UU31NdQAQCq2v3x2CqyIFA/zh-cn_image_0000002811005624.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBBC26000EE86507976C1BD45F869D92DF52E38120109C02F8A1FBDF34DA485E)

## 开发指导

在开发过程中，ASCF开发助手支持以下特性，能够帮助开发者更便捷、高效地开发元服务。

* ASCF开发助手支持一键创建页面、组件。

  通过在目录文件下右键，选择一键创建页面，即可快速生成页面所需的文件。
* 一键生成元服务图标。

  详细请参考[元服务图标生成工具](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#元服务图标生成工具)。

## 编译元服务

### 预览器

鸿蒙电脑版DevEco Studio支持在PC上运行元服务，无需额外的设备链接。需要先在系统设置中打开无线调试，然后重启ide。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/BQjjgUWgQhKqobduo6BUGA/zh-cn_image_0000002811165594.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE0DBA1AA3B17E23CA1EA904173D380B75D7462D42C5A1117EBCC92B5FC336C4 "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/t8pgqLHQRTqbxaqXe3OHeA/zh-cn_image_0000002839125511.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFB054876C6FCB484C7032FDF2D0B00AB0F80ACDDA6B8BD8B7285128B989734E)

可以点击鸿蒙电脑版DevEco Studio下方运行按钮，编译元服务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/ZfHxsFuoQaiMM_WzyCU5yg/zh-cn_image_0000002839205529.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=8893241530DA00E950B62056BAD6A3DF2AF082941811EC01170C430F52161E33)

## 功能按钮介绍

同[功能按钮介绍](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#功能按钮介绍)。

## 元服务图标生成工具

同[元服务图标生成工具](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#元服务图标生成工具)。

## 开发者主页

同[开发者主页](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#开发者主页)。

## 鸿蒙电脑版DevEco Studio顶部搜索框命令

按下快捷鍵Ctrl + Shift + A如图所示，可以执行ASCF相关的命令。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/F4jXbbJjRqudKyfn_MkyIA/zh-cn_image_0000002811005626.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=897EA21446B144DC4139F4867A56AD860E3D9439E98311CDAC38A9C3FA155864)

### 插件内置命令

同[ASCF插件内置命令](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#插件内置命令)。

## 插件配置

可通过点击左上角图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/wUMXk0NXRzCdn4b11oARTQ/zh-cn_image_0000002811165596.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=577A60F2CAEF45C82C18B2E621675C47E70B5FF905978F20B87E1615A0FAF6B6 "单击放大")选择"设置" -> 在搜索设置中输入ascf，可设置ASCF助手插件的行为。插件配置同[ASCF插件配置](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#插件配置)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/AiKX-nDZS5yPbk8a73b2zg/zh-cn_image_0000002839125513.jpeg?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F7FF15136EE4387BC54B8610EA493599737307C1C6B7C370C62093DFB9EB11D)

## 功能限制说明

在鸿蒙电脑版 DevEco Studio上，存在以下限制：

* 暂不支持视图层调试（webview调试）。

* 暂不支持swc编译。

* 暂不支持全局安装ASCF命令行。

* 暂不支持中英文切换。

* 暂不支持ASCF接口、组件语法提示和代码补全。

* 暂不支持缓存。

