# Mac安装DevEco-Studio后启动报错"NSInternalInconsistencyException"如何解决

## 问题现象

Mac环境下，安装DevEco Studio后启动报错：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/WpSiU82MQTW68uZMaIVbWA/zh-cn_image_0000002658924269.png?HW-CC-KV=V1&HW-CC-Date=20261204T072904Z&HW-CC-Expire=31536000000&HW-CC-Sign=82CC0004B0B5634FE03CD77BFAF7E22F478CC7064BC0208FFE97FF3E36C97887 "点击放大")

报错信息如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/XY1P2FWYQpaGUeagPQiTBg/zh-cn_image_0000002658804323.png?HW-CC-KV=V1&HW-CC-Date=20261204T072904Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF9958651D84523B12DFF468A723452197A23C6B7144CBD8646BDB35003FDF2F "点击放大")

## 背景知识

Mac环境下安装DevEco Studio[操作指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-software-install#section102166218352)。

## 解决方案

对于启动报错可以按照如下步骤处理：

1. 找到DevEco Studio安装目录，用命令行sh bin/inspect.sh启动DevEco Studio，分析终端打印的错误日志。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/tOnlTHQFQqym0wQWMantiQ/zh-cn_image_0000002628564966.png?HW-CC-KV=V1&HW-CC-Date=20261204T072904Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F3F3BAD670DDA56C7E100EC7B491FFC869F5C3F2B594D76F6D2F443C1C8884C "点击放大")

2. 根据报错内容DEVECOSTUDIO_VM_OPTIONS = /Users/{USER_NAME}/Downloads/jihuo.live/jihuo-tool/vmoptions/devecostudio.vmoptions，可以判断启动脚本被修改了。
3. 删除启动脚本，启动脚本默认路径为"/Users/{USER_NAME}/Library/LaunchAgents/jetbrains.vmoptions.plist"，删除后重启Mac即可。

## 总结

* 由于DevEco Studio和Jetbrains用的是相同的启动脚本，且脚本会一直沿用，如果脚本被修改，会导致不可知的问题。
* 如果运行过Jetbrains的破解软件，修改了Jetbrains启动脚本中的环境变量，会导致Java虚拟机无法启动，DevEco Studio无法打开。

