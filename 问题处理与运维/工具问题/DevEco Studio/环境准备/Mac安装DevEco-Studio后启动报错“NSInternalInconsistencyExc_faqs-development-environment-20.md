# Mac安装DevEco-Studio后启动报错"NSInternalInconsistencyException"如何解决

## 问题现象

Mac环境下，安装DevEco Studio后启动报错：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/WpSiU82MQTW68uZMaIVbWA/zh-cn_image_0000002658924269.png?HW-CC-KV=V1&HW-CC-Date=20261216T093753Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CD2263CAE06AC2EC58EA1BFAD7BD7F2AA9CA42EE4E0D5C609D058311F2309EE "点击放大")

报错信息如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/XY1P2FWYQpaGUeagPQiTBg/zh-cn_image_0000002658804323.png?HW-CC-KV=V1&HW-CC-Date=20261216T093753Z&HW-CC-Expire=31536000000&HW-CC-Sign=28EFFC95AA5D70BF16A5670FBB0504E7CC33EEF8486DC37860D2486C05ABDB81 "点击放大")

## 背景知识

Mac环境下安装DevEco Studio[操作指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-software-install#section102166218352)。

## 解决方案

对于启动报错可以按照如下步骤处理：

1. 找到DevEco Studio安装目录，用命令行sh bin/inspect.sh启动DevEco Studio，分析终端打印的错误日志。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/tOnlTHQFQqym0wQWMantiQ/zh-cn_image_0000002628564966.png?HW-CC-KV=V1&HW-CC-Date=20261216T093753Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F93D270F67814ADF440A9102FEFA13A6EA4B60D8ADB024AB92516F43E745546 "点击放大")

2. 根据报错内容DEVECOSTUDIO_VM_OPTIONS = /Users/{USER_NAME}/Downloads/jihuo.live/jihuo-tool/vmoptions/devecostudio.vmoptions，可以判断启动脚本被修改了。
3. 删除启动脚本，启动脚本默认路径为"/Users/{USER_NAME}/Library/LaunchAgents/jetbrains.vmoptions.plist"，删除后重启Mac即可。

## 总结

* 由于DevEco Studio和Jetbrains用的是相同的启动脚本，且脚本会一直沿用，如果脚本被修改，会导致不可知的问题。
* 如果运行过Jetbrains的破解软件，修改了Jetbrains启动脚本中的环境变量，会导致Java虚拟机无法启动，DevEco Studio无法打开。

