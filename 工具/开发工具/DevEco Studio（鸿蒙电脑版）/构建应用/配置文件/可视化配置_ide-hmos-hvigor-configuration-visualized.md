# 可视化配置

鸿蒙电脑DevEco Studio为开发者提供配置文件的可视化操作，在可视化配置界面中配置相关字段后，会自动同步到对应配置文件中。可视化界面支持对工程级[app.json5](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-configuration-file)、[build-profile.json5](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-build-profile-app)、[oh-package.json5](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-oh-package-json5)文件和模块级[module.json5](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)、[build-profile.json5](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-build-profile)、[oh-package.json5](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-oh-package-json5)文件部分字段的可视化配置。

点击菜单栏**文件** **> 项目结构**进入配置文件可视化界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/j2b3dOesQI60KvQbgmQ93A/zh-cn_image_0000002810167268.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=90B7467E56E72674F93533972B1B7BB984F63880031BD2F104D47490CB69CDEB "单击放大")

① Project可视化配置：配置应用信息，包含基础信息、构建信息等。

② Product可视化配置：配置工程级build-profile.json5中products、targets及products.buildOption等字段。

③ Module可视化配置：配置模块信息，包含基本信息、构建信息等。

④ Target可视化配置：配置模块级build-profile.json5中targets、buildOptionSet、buildModeBinder、targets.config.buildOption等字段。

在可视化配置界面，点击文件名称跳转至对应映射文件查看配置字段。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/TRCGYb6-QUmUR-e1s_CX7A/zh-cn_image_0000002810327254.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E161B2B818F2FBFDCE83C9BC35F2151B8945BA2B95E4D9BB5F16E255CF842D1 "单击放大")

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

