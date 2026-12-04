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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/cOGOO8W7RvuVGwwgwYDyVQ/zh-cn_image_0000002826631995.png?HW-CC-KV=V1&HW-CC-Date=20261202T085835Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E7A80B9107C30A461249D89AC83C60A8B312E00C29EE87B7DF78FF9B7771950)

### 步骤二：连接蓝牙设备进行调试

开启手机蓝牙，连接需要调试的蓝牙外设，进行设备连接调试或问题复现操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/Q4ysnebnTl-s6aLKhc5rjw/zh-cn_image_0000002826512055.png?HW-CC-KV=V1&HW-CC-Date=20261202T085835Z&HW-CC-Expire=31536000000&HW-CC-Sign=8184BCAB5675EBD43854C577921451679B907DACFD931784AD1197BE4AD9CFF0)

### 步骤三：一键采集HCI日志

连接调试操作完毕后，下拉通知栏，点击**开发者模式** 卡片，卡片下方会显示**收集**按钮，点击即可一键采集HCI日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/B-EcytUxSVuDEeiYJ9E-Tg/zh-cn_image_0000002798152056.png?HW-CC-KV=V1&HW-CC-Date=20261202T085835Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4504D0677367B959F29A56AA9FAD44EAB618B808B7FA487D562238A4B08E5D5)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/Dl8K-JwzTIC-8PVjst9doA/zh-cn_image_0000002797992128.png?HW-CC-KV=V1&HW-CC-Date=20261202T085835Z&HW-CC-Expire=31536000000&HW-CC-Sign=32650FC3E835B272BFD541E5B1CA2CF4C8CF01DAB5A2C758D4BD4D3C32ADAFEA)
> 说明
>
> 点击"收集"后，系统开始采集HCI日志，采集过程约30秒，请耐心等待。
>
> 下拉通知栏的**开发者模式卡片** 可以被移除，移除后将无法抓取HCI日志。若卡片已被移除，需在保证**开发者模式开启** 的情况下，**重启手机**，卡片才可重新生效。请勿随意移除开发者模式卡片。

### 步骤四：查看与导出HCI日志

采集完成后，进入手机文件管理，选择**我的手机** ，点击**Documents**目录，即可找到日志压缩包

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/PLv9XsyFSyik-P34kuWHnQ/zh-cn_image_0000002826631997.png?HW-CC-KV=V1&HW-CC-Date=20261202T085835Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2E20E4BD2EB435732E76BA937EEFE6DF82E96F2A13B0EEB196E0D945DB32BD3)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/ZZh93zPgTN-D9fPaje-2iw/zh-cn_image_0000002826512057.png?HW-CC-KV=V1&HW-CC-Date=20261202T085835Z&HW-CC-Expire=31536000000&HW-CC-Sign=20E5F39F646C5F3E373C42139AFF9FE69D13E63C4897E1587B94D33BA20E6055)

通过**华为分享** 、**三方应用**等方式，将日志压缩包分享到PC侧。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/LvQ3wKBaRs6Wy6oRnGkm0w/zh-cn_image_0000002798152058.png?HW-CC-KV=V1&HW-CC-Date=20261202T085835Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D1DCC96D099CAF00000A2A68C1DDB40CD420D7C8B7E35281536D7EA2DE6A2C8)
> 说明
>
> 抓取的HCI日志仅保存在手机本地，不自动上传，日志文件完全由手机用户管理。

### 步骤五：在PC侧分析HCI日志

将日志压缩包从手机导出至PC后，使用蓝牙HCI日志分析工具（如Ellisys Bluetooth Analyzer、Wireshark等）打开日志文件进行分析。

