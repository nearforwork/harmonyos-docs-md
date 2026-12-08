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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/Hu1Ha7YcT9Kl74EPUHbPYw/zh-cn_image_0000002829707379.png?HW-CC-KV=V1&HW-CC-Date=20261208T060810Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC8451B325BC19E77CA93BF2BF768FCB029F9EA39C7DA95F0D7E77EE5A681B3C)

### 步骤二：连接蓝牙设备进行调试

开启手机蓝牙，连接需要调试的蓝牙外设，进行设备连接调试或问题复现操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/ReXqJ_9rQD6NwVTK5CpR-w/zh-cn_image_0000002829747319.png?HW-CC-KV=V1&HW-CC-Date=20261208T060810Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D1AEF7CBB466B8CF8E4DB1B23A65B36758A5B0264FB626B543622E97CC59CF7)

### 步骤三：一键采集HCI日志

连接调试操作完毕后，下拉通知栏，点击**开发者模式** 卡片，卡片下方会显示**收集**按钮，点击即可一键采集HCI日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/NNOwtDllRd2hAz1A2osZPw/zh-cn_image_0000002801307470.png?HW-CC-KV=V1&HW-CC-Date=20261208T060810Z&HW-CC-Expire=31536000000&HW-CC-Sign=B46F4F91440A8F3BD2D048093560A3172FD67FC265A4562DE482FBFD89075CB6)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/VQ6hXDrcTz6pgx0AXdc32w/zh-cn_image_0000002801147522.png?HW-CC-KV=V1&HW-CC-Date=20261208T060810Z&HW-CC-Expire=31536000000&HW-CC-Sign=25DDB924B05DAECF7F07A900636E8FE396B78AE40BB51601CB97912186FF6E4E)
> 说明
>
> 点击"收集"后，系统开始采集HCI日志，采集过程约30秒，请耐心等待。
>
> 下拉通知栏的**开发者模式卡片** 可以被移除，移除后将无法抓取HCI日志。若卡片已被移除，需在保证**开发者模式开启** 的情况下，**重启手机**，卡片才可重新生效。请勿随意移除开发者模式卡片。

### 步骤四：查看与导出HCI日志

采集完成后，进入手机文件管理，选择**我的手机** ，点击**Documents**目录，即可找到日志压缩包

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/y3cOm_FMQQmIkbtQRvCKdA/zh-cn_image_0000002829707381.png?HW-CC-KV=V1&HW-CC-Date=20261208T060810Z&HW-CC-Expire=31536000000&HW-CC-Sign=F004DA314588EA36054C11FCED38B4F46646622F9C718F554A2A357188D84A2B)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/mAyXybvwT-u9H-xFRiYdLQ/zh-cn_image_0000002829747321.png?HW-CC-KV=V1&HW-CC-Date=20261208T060810Z&HW-CC-Expire=31536000000&HW-CC-Sign=F904D33B7B56CE87A70E4333D8A326CDBF2AE0DB92E4A1D8563BAC6DBFACDF41)

通过**华为分享** 、**三方应用**等方式，将日志压缩包分享到PC侧。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/MXvBCVuiT-auoSO_vfIUEQ/zh-cn_image_0000002801307472.png?HW-CC-KV=V1&HW-CC-Date=20261208T060810Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBBF7838CE64E5A99D5676E71D1D77D6510D38D429474CAF36A4F90EE7FBF3B5)
> 说明
>
> 抓取的HCI日志仅保存在手机本地，不自动上传，日志文件完全由手机用户管理。

### 步骤五：在PC侧分析HCI日志

将日志压缩包从手机导出至PC后，使用蓝牙HCI日志分析工具（如Ellisys Bluetooth Analyzer、Wireshark等）打开日志文件进行分析。

