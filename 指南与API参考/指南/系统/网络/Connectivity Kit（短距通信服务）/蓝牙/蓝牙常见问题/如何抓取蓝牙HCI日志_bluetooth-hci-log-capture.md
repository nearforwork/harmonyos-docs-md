# 如何抓取蓝牙HCI日志

## 简介

蓝牙/全场景开发者，可以通过开发者模式，一键采集蓝牙连接HCI日志，高效完成APP连接性能调试。该功能具有以下特点：

* 一键采集：操作简单，下拉通知栏点击开发者模式卡片，点击收集按钮即可完成HCI日志采集。
* 本地管理：抓取的HCI日志保存在文件管理可访问路径下，日志文件由手机用户管理。

> 说明
>
> 蓝牙HCI日志抓取功能面向开发者提供便捷高效的蓝牙HCI日志抓取能力。
>
> 开发者抓取蓝牙HCI日志功能从API版本26.0.0开始支持，目前支持Phone、Tablet。
>
> Release版本出于数据安全与隐私保护，会屏蔽HCI日志中蓝牙报文的payload数据，仅保留Header信息，因此若HCI日志报文数据解析不完整属正常现象。

## 操作步骤

### 步骤一：开启开发者模式

在调测手机上进入开发者模式，开启方法请参考 **[开启开发者选项](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-developer-mode#section530763213432)**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/HZHGAip8QluqLxho7SbMWQ/zh-cn_image_0000002843858147.png?HW-CC-KV=V1&HW-CC-Date=20261225T101721Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3DFC4A59071BAD6F3B1048CEB631A69BB085371C7AA3D1F47912500496D6E6C)

### 步骤二：连接蓝牙设备进行调试

开启手机蓝牙，连接需要调试的蓝牙外设，进行设备连接调试或问题复现操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/qjB268eDTM6A8QjcSsOwnw/zh-cn_image_0000002843778167.png?HW-CC-KV=V1&HW-CC-Date=20261225T101721Z&HW-CC-Expire=31536000000&HW-CC-Sign=9192646ACA2A40C692A0C4FB9A54E5F5971848A97ADEE4FFE514878E30949CA4)

### 步骤三：一键采集HCI日志

连接调试操作完毕后，下拉通知栏，点击**开发者模式** 卡片，卡片下方会显示**收集**按钮，点击即可一键采集HCI日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/GzqrJgmxTSmaFq42NrGH2g/zh-cn_image_0000002815738376.png?HW-CC-KV=V1&HW-CC-Date=20261225T101721Z&HW-CC-Expire=31536000000&HW-CC-Sign=C224CA700D7E12CF8C5AB45ED8513EB01B65389FCB81DE77B6D87371E732A3D4)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/pwGbW5ajTOWIgGeRitRr4A/zh-cn_image_0000002815578406.png?HW-CC-KV=V1&HW-CC-Date=20261225T101721Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AE9FA106AB61A13D138FA21A5453CEA0074B27539E096B845E63B7D3DC5FA41)
> 说明
>
> 点击"收集"后，系统开始采集HCI日志，采集过程约30秒，请耐心等待。
>
> 下拉通知栏的**开发者模式卡片** 可以被移除，移除后将无法抓取HCI日志。若卡片已被移除，需在保证**开发者模式开启** 的情况下，**重启手机**，卡片才可重新生效。请勿随意移除开发者模式卡片。

### 步骤四：查看与导出HCI日志

采集完成后，进入手机文件管理，选择**我的手机** ，点击**Documents**目录，即可找到日志压缩包

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/5SG2lsSnRLSZrk3fCznnkA/zh-cn_image_0000002843858149.png?HW-CC-KV=V1&HW-CC-Date=20261225T101721Z&HW-CC-Expire=31536000000&HW-CC-Sign=D22942489D555606C4BC0858ADEFB970167685486A8809E7D277620A3DFCF8FE)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/l5S8QuPqQBS5UpiaaI9e6A/zh-cn_image_0000002843778169.png?HW-CC-KV=V1&HW-CC-Date=20261225T101721Z&HW-CC-Expire=31536000000&HW-CC-Sign=7818FE946B3C9672CA563DC5953F27F3133A0A8A9BA37FBA3D0987B5DC513240)

通过**华为分享** 、**三方应用**等方式，将日志压缩包分享到PC侧。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/WyFAYPxvSlqeVazRo8lMQw/zh-cn_image_0000002815738378.png?HW-CC-KV=V1&HW-CC-Date=20261225T101721Z&HW-CC-Expire=31536000000&HW-CC-Sign=0971601C04A8F373C820FFEF3B0DF7B1B7B1B77A2F71548495DE830A7583F7DE)
> 说明
>
> 抓取的HCI日志仅保存在手机本地，不自动上传，日志文件完全由手机用户管理。

### 步骤五：在PC侧分析HCI日志

将日志压缩包从手机导出至PC后，使用蓝牙HCI日志分析工具（如Ellisys Bluetooth Analyzer、Wireshark等）打开日志文件进行分析。

