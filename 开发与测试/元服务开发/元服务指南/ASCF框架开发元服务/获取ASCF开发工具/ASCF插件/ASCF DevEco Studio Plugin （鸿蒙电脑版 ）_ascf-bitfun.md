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

4. 在侧边栏出现元服务图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/WrVIIqyWSuesKmNevIlddg/zh-cn_image_0000002835422855.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DA02AC3EF16645D96F254805D772A606E57F7FFFBBA7E155516720D6F883300 "单击放大")即安装成功。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/9ynyK4VMRYO8NvfjPcEAzg/zh-cn_image_0000002835582837.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=8524196AAA1CBC390E18B40581D32C4C9F102E4426C09F18CDC4A30405386397 "单击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/FMmnpRvRRMu9NAhIpg3fzQ/zh-cn_image_0000002807143192.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B12EA957242F53317677A25D97DC1138C90D178C9069E44F41425E9F424507C)

## 新建/导入项目

### 新建项目

1. 点击新建项目按钮，打开新建项目页。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/5BOe_rNJQO-53mDvTeoL6A/zh-cn_image_0000002807303126.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=874CA37D44FB9EB8FEA20E436F5235D6361A41670CD3B165D9BA7098D8B76264 "单击放大")
2. 按提示配置项目信息并创建项目。

   参考[ASCF助手配置项目信息](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#新建项目)。
3. 签名。

   构建元服务需要先配置好签名，可以使用自动签名或手动方式完成签名，详情请参见[签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/4s5CFjsMS6qfaQdssloBuQ/zh-cn_image_0000002835422857.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D155F730BE3BBE1B2D4290A3EAC496DCB1A2FF4130D7A92B9240209B43567F4)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/HtZj9K96SJiYoabuBO28Pw/zh-cn_image_0000002835582839.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=765241EB8369A2CF100C84B57E1FAE6B502E828E63071AF294BF720E3A7237B4)

### 导入ASCF项目

参考[导入ASCF项目](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#导入ascf项目)。

## 转换小程序项目为ASCF项目

1. 打开新建的ASCF项目，删除其中的ascf/ascf_src目录。

2. 点击转换按钮，选择小程序项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/fX5-hDIjQ_KkQZ1oNDLzSA/zh-cn_image_0000002807143194.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E1B3BA9361E91E062085BDAF5CAEFC9A9821EA978750EE8568BAE86CCBB3681 "单击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/rQwCC4TAQUqxLYQSZmIrxw/zh-cn_image_0000002807303128.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AA99CFF3C4614D09E2E0B5BDA48E541AF702FCD215F8DDF0BF26B992C194F57)

## 开发指导

在开发过程中，ASCF开发助手支持以下特性，能够帮助开发者更便捷、高效地开发元服务。

* ASCF开发助手支持一键创建页面、组件。

  通过在目录文件下右键，选择一键创建页面，即可快速生成页面所需的文件。
* 一键生成元服务图标。

  详细请参考[元服务图标生成工具](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#元服务图标生成工具)。

## 编译元服务

### 预览器

鸿蒙电脑版DevEco Studio支持在PC上运行元服务，无需额外的设备链接。需要先在系统设置中打开无线调试，然后重启ide。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/U8avqDEYRVS3Stv-cvAIPQ/zh-cn_image_0000002835422859.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=55931D64B1522CCA14744697745A7D04DFDC8B81B24483A88F3A43A8D7CA9A13 "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/IjmucztZRvybVi4HccnvZw/zh-cn_image_0000002835582841.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=D014135F7FB3740A96A3BA5F331E5AE1CA737A734DFD3EB0551C3657D0FFFE4D)

可以点击鸿蒙电脑版DevEco Studio下方运行按钮，编译元服务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/fMS_Np6dS822vhZw4zN8wA/zh-cn_image_0000002807143196.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=A193605BA2421252EFA9A63737F6B7AA32C24B5335A0CD99EBA77AD6466974B5)

## 功能按钮介绍

同[功能按钮介绍](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#功能按钮介绍)。

## 元服务图标生成工具

同[元服务图标生成工具](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#元服务图标生成工具)。

## 开发者主页

同[开发者主页](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#开发者主页)。

## 鸿蒙电脑版DevEco Studio顶部搜索框命令

按下快捷鍵Ctrl + Shift + A如图所示，可以执行ASCF相关的命令。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/qD6kmu5wSeeVCZ2fsRM86A/zh-cn_image_0000002807303130.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=D061127318E89ED3DF26ED4E4E3D097B530458E81B9F815EFF8EE2F5B1A61BB1)

### 插件内置命令

同[ASCF插件内置命令](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#插件内置命令)。

## 插件配置

可通过点击左上角图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/PlUKtlJ9QEenEOsKm_tqLQ/zh-cn_image_0000002835422861.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=04F84533EDF64E2D9037A2CEB19FFB296DB46A7EF9CAF7BDC25D04B577290C72 "单击放大")选择"设置" -> 在搜索设置中输入ascf，可设置ASCF助手插件的行为。插件配置同[ASCF插件配置](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-assistant#插件配置)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/okME70ngSMaHAoGsRrrJpg/zh-cn_image_0000002835582843.jpeg?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=86212EE629FB916F589E85A5C35FEB9025E50E721136BF5A7A6E3DEBA7980AAA)

## 功能限制说明

在鸿蒙电脑版 DevEco Studio上，存在以下限制：

* 暂不支持视图层调试（webview调试）。

* 暂不支持swc编译。

* 暂不支持全局安装ASCF命令行。

* 暂不支持中英文切换。

* 暂不支持ASCF接口、组件语法提示和代码补全。

* 暂不支持缓存。

