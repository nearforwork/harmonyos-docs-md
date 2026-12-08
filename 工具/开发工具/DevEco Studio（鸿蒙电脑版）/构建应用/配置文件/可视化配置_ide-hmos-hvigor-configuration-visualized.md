# 可视化配置

鸿蒙电脑DevEco Studio为开发者提供配置文件的可视化操作，在可视化配置界面中配置相关字段后，会自动同步到对应配置文件中。可视化界面支持对工程级[app.json5](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-configuration-file)、[build-profile.json5](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-build-profile-app)、[oh-package.json5](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-oh-package-json5)文件和模块级[module.json5](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)、[build-profile.json5](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-build-profile)、[oh-package.json5](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-oh-package-json5)文件部分字段的可视化配置。

点击菜单栏**文件** **> 项目结构**进入配置文件可视化界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/vYx_xuKKQ-O85GPOy1vbdA/zh-cn_image_0000002827191205.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8896EE9EAF307AD4A338E6555E4F7646FF63C545F2644F587B051EB4D840F73 "单击放大")

① Project可视化配置：配置应用信息，包含基础信息、构建信息等。

② Product可视化配置：配置工程级build-profile.json5中products、targets及products.buildOption等字段。

③ Module可视化配置：配置模块信息，包含基本信息、构建信息等。

④ Target可视化配置：配置模块级build-profile.json5中targets、buildOptionSet、buildModeBinder、targets.config.buildOption等字段。

在可视化配置界面，点击文件名称跳转至对应映射文件查看配置字段。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/gW5JNgIJTtKiD54mA76EIg/zh-cn_image_0000002827031255.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=C757F90AD0C9576E1044BD304EECB6D067023616A833B89CEF8A96A0F7DA587D "单击放大")

可视化配置内容及映射文件如下表所示：

|层级|分类|说明|映射文件|
|:------|:-------|:---------------------------------------------------------|:-----------------------|
|Project|App信息|配置应用的全局信息，包含应用名称、开发厂商、版本号等基本信息。|工程级app.json5文件|
|Project|编译模式|配置工程级build-profile.json5中buildModeSet字段。|工程级build-profile.json5文件|
|Project|依赖|配置工程级依赖相关字段。|工程级oh-package.json5文件|
|Product|产品信息|配置工程级build-profile.json5中products、targets字段。|工程级build-profile.json5文件|
|Product|签名配置|配置工程签名。|工程级build-profile.json5文件|
|Product|编译选项|配置工程级build-profile.json5的products中buildOption字段。|工程级build-profile.json5文件|
|Module|模块信息|配置模块类型、描述、API类型等基本信息。|模块级module.json5文件|
|Module|编译配置|配置模块级build-profile.json5的buildOption字段。|模块级build-profile.json5文件|
|Module|依赖|配置模块级依赖相关字段。|模块级oh-package.json5文件|
|Target|Target信息|配置模块级build-profile.json5中targets字段。|模块级build-profile.json5文件|
|Target|编译模式|配置模块级build-profile.json5的buildOptionSet、buildModeBinder字段。|模块级build-profile.json5文件|
|Target|编译选项|配置模块级build-profile.json5中的targets.config.buildOption。|模块级build-profile.json5文件|

