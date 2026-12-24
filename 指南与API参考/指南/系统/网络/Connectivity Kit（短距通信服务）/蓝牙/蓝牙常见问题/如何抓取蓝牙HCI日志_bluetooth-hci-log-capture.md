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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/idJGz4vgQHCyj0g9JnYltA/zh-cn_image_0000002840625277.png?HW-CC-KV=V1&HW-CC-Date=20261221T083118Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD7C3450401FFFDB8E31369D05EA19F1FDAFABA79373B163DC81C88B0AD8F9D1)

### 步骤二：连接蓝牙设备进行调试

开启手机蓝牙，连接需要调试的蓝牙外设，进行设备连接调试或问题复现操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/p2HF1vs3TgWUcOXKLM826g/zh-cn_image_0000002812585422.png?HW-CC-KV=V1&HW-CC-Date=20261221T083118Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCD3BD668432FBD6FC1345608DC4242AAD295F70679285D24E17C108BD0E8F46)

### 步骤三：一键采集HCI日志

连接调试操作完毕后，下拉通知栏，点击**开发者模式** 卡片，卡片下方会显示**收集**按钮，点击即可一键采集HCI日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/uM3wVh8RQPKQELdWWcPIig/zh-cn_image_0000002812745424.png?HW-CC-KV=V1&HW-CC-Date=20261221T083118Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E38949D98F9CA1E60BDE51EB8B6F5A6041EA08078410A0308AC4DD589366DB6)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/Uy8qxcLuQWaZa-0B1GXmjQ/zh-cn_image_0000002840745269.png?HW-CC-KV=V1&HW-CC-Date=20261221T083118Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDBA240A4B1881C3147A7637D0340A16545D5B13F0C5DAFDD7B1AAD422847C7F)
> 说明
>
> 点击"收集"后，系统开始采集HCI日志，采集过程约30秒，请耐心等待。
>
> 下拉通知栏的**开发者模式卡片** 可以被移除，移除后将无法抓取HCI日志。若卡片已被移除，需在保证**开发者模式开启** 的情况下，**重启手机**，卡片才可重新生效。请勿随意移除开发者模式卡片。

### 步骤四：查看与导出HCI日志

采集完成后，进入手机文件管理，选择**我的手机** ，点击**Documents**目录，即可找到日志压缩包

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/BRcvJvjkRlSytSSclgA5vg/zh-cn_image_0000002840625279.png?HW-CC-KV=V1&HW-CC-Date=20261221T083118Z&HW-CC-Expire=31536000000&HW-CC-Sign=12634180F12B8CA10CD3F67D07A405D65010715F2484EC8A70197D4C5AF2FE83)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/4PHI-Kp_TxWhrk3B1izR4A/zh-cn_image_0000002812585424.png?HW-CC-KV=V1&HW-CC-Date=20261221T083118Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB6828D54EEC87A1D182D061EA9EB13F4741C9DD23D904E12D2BA65BDB686F06)

通过**华为分享** 、**三方应用**等方式，将日志压缩包分享到PC侧。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/1YvBIoRTS-mTcSEtvuN_aw/zh-cn_image_0000002812745426.png?HW-CC-KV=V1&HW-CC-Date=20261221T083118Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFA21C8FA1CA0878B459762D91607B18B74C82888F7BF31513C2E2DDBEE57665)
> 说明
>
> 抓取的HCI日志仅保存在手机本地，不自动上传，日志文件完全由手机用户管理。

### 步骤五：在PC侧分析HCI日志

将日志压缩包从手机导出至PC后，使用蓝牙HCI日志分析工具（如Ellisys Bluetooth Analyzer、Wireshark等）打开日志文件进行分析。

