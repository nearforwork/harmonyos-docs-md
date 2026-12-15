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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/z7LFSt1KSyi7ylajyxUBMg/zh-cn_image_0000002834385491.png?HW-CC-KV=V1&HW-CC-Date=20261215T061736Z&HW-CC-Expire=31536000000&HW-CC-Sign=940F2C5412172263CE8A38153439E5FD3CD56BF7101BF84A10D25CB41B84E86A)

### 步骤二：连接蓝牙设备进行调试

开启手机蓝牙，连接需要调试的蓝牙外设，进行设备连接调试或问题复现操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/wBOrV-GHQRKDcQ5lOtItuw/zh-cn_image_0000002805985802.png?HW-CC-KV=V1&HW-CC-Date=20261215T061736Z&HW-CC-Expire=31536000000&HW-CC-Sign=167E716481973BCE91EAC63A59053060F15797ED62847ED89A445F98B9ABDD37)

### 步骤三：一键采集HCI日志

连接调试操作完毕后，下拉通知栏，点击**开发者模式** 卡片，卡片下方会显示**收集**按钮，点击即可一键采集HCI日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/-4MkgQ8JSEG1I7cXQjZ9xA/zh-cn_image_0000002834465485.png?HW-CC-KV=V1&HW-CC-Date=20261215T061736Z&HW-CC-Expire=31536000000&HW-CC-Sign=98B1E5561A1DD088F69AC8A4311F85E28891BAD623723CA0763CD7BF79684853)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/zN8LQa42Q8e9SOORLw_glw/zh-cn_image_0000002806145736.png?HW-CC-KV=V1&HW-CC-Date=20261215T061736Z&HW-CC-Expire=31536000000&HW-CC-Sign=575F0BFDB1EC73ADE4FCF12D865CD26B48F079237496F06D0C1068F0FF1EB626)
> 说明
>
> 点击"收集"后，系统开始采集HCI日志，采集过程约30秒，请耐心等待。
>
> 下拉通知栏的**开发者模式卡片** 可以被移除，移除后将无法抓取HCI日志。若卡片已被移除，需在保证**开发者模式开启** 的情况下，**重启手机**，卡片才可重新生效。请勿随意移除开发者模式卡片。

### 步骤四：查看与导出HCI日志

采集完成后，进入手机文件管理，选择**我的手机** ，点击**Documents**目录，即可找到日志压缩包

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/RnNNU_0ERair5UrtxSpqwA/zh-cn_image_0000002834385493.png?HW-CC-KV=V1&HW-CC-Date=20261215T061736Z&HW-CC-Expire=31536000000&HW-CC-Sign=2820D8AFEF66BD874ABC9D8D0426F89A808560E11747C3D7D268374FF939EAE3)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/GJ393ptMT1qO2OZIx5el-g/zh-cn_image_0000002805985804.png?HW-CC-KV=V1&HW-CC-Date=20261215T061736Z&HW-CC-Expire=31536000000&HW-CC-Sign=7046C823E107ACD20FE1785AACF724E3E0102C189BEFE11F3ED507CF12E6ABC1)

通过**华为分享** 、**三方应用**等方式，将日志压缩包分享到PC侧。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/gVxxECzESX-n_SIXM1Zy-w/zh-cn_image_0000002834465487.png?HW-CC-KV=V1&HW-CC-Date=20261215T061736Z&HW-CC-Expire=31536000000&HW-CC-Sign=0260C11366A5CDD20F079DC0C4F253F51179C05FF08E45005224342AF786E906)
> 说明
>
> 抓取的HCI日志仅保存在手机本地，不自动上传，日志文件完全由手机用户管理。

### 步骤五：在PC侧分析HCI日志

将日志压缩包从手机导出至PC后，使用蓝牙HCI日志分析工具（如Ellisys Bluetooth Analyzer、Wireshark等）打开日志文件进行分析。

