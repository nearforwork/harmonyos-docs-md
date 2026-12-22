# 应用图标名称显示异常问题排查与解决

## 设置应用列表无图标显示

### 问题现象

在系统的"设置->应用和元服务"中，列表中无图标显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/UIMVa8_PRWiVDMAT4l8Iqw/zh-cn_image_0000002796221526.png?HW-CC-KV=V1&HW-CC-Date=20261218T030508Z&HW-CC-Expire=31536000000&HW-CC-Sign=90D98736F987ABA42C28708DB02C361B21E6053A1B904E09F08F1B02AB5F8530 "单击放大")

在系统的"设置->应用和元服务"中，列表中无图标显示。

### 定位过程

根据[配置优先级和生成策略](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/layered-image#配置优先级和生成策略)，查看[app.json5](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-configuration-file)或[module.json5配置文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)文件，配置项icon是否配置错误。

根据[配置优先级和生成策略](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/layered-image#配置优先级和生成策略)，查看[app.json5](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-configuration-file)或[module.json5配置文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)文件，配置项icon是否配置错误。

### 分析结论

配置项icon配置，前景图和背景图设置错误。从而导致在系统的"设置->应用和元服务"中，列表中无图标显示。

配置项icon配置，前景图和背景图设置错误。从而导致在系统的"设置->应用和元服务"中，列表中无图标显示。

### 修改建议

参考[配置应用图标和名称](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/layered-image#配置优先级和生成策略)，在[app.json5](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-configuration-file)或[module.json5配置文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)文件中，正确配置icon配置项为带有前景图和背景图的资源变量。

参考[配置应用图标和名称](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/layered-image#配置优先级和生成策略)，在[app.json5](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-configuration-file)或[module.json5配置文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)文件中，正确配置icon配置项为带有前景图和背景图的资源变量。

## 应用安装后图标名称显示错误

### 问题现象

应用安装后图标和名称显示错误。

应用安装后图标和名称显示错误。

### 定位过程

检查[module.json5配置文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)中入口UIAbility的icon配置项，确认前景图和背景图资源是否指向了正确的图标资源。

检查[module.json5配置文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)中入口UIAbility的icon配置项，确认前景图和背景图资源是否指向了正确的图标资源。

### 分析结论

入口UIAbility的icon配置项中，前景图和背景图资源指向了错误的图标资源，导致应用安装后显示的图标和名称与预期不符。

入口UIAbility的icon配置项中，前景图和背景图资源指向了错误的图标资源，导致应用安装后显示的图标和名称与预期不符。

### 修改建议

在[module.json5配置文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)中，将入口UIAbility的icon配置项修改为正确的前景图和背景图资源，然后重新打包安装。

在[module.json5配置文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)中，将入口UIAbility的icon配置项修改为正确的前景图和背景图资源，然后重新打包安装。

