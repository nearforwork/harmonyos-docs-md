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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/8hzWbApZTtiP0xZzr1tkDg/zh-cn_image_0000002810364278.png?HW-CC-KV=V1&HW-CC-Date=20261217T121145Z&HW-CC-Expire=31536000000&HW-CC-Sign=04FFF869375F6EF54DD5018553AB519E5707D2D308D1EAA7595D2AB0C3BF677F)

### 步骤二：连接蓝牙设备进行调试

开启手机蓝牙，连接需要调试的蓝牙外设，进行设备连接调试或问题复现操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/1v_3Ax9lTCekJRDXkzKjVg/zh-cn_image_0000002838524175.png?HW-CC-KV=V1&HW-CC-Date=20261217T121145Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9D32EE40402569FB6263C5CB7481D21F6D33E759282C3AE54B0BA5067C86D27)

### 步骤三：一键采集HCI日志

连接调试操作完毕后，下拉通知栏，点击**开发者模式** 卡片，卡片下方会显示**收集**按钮，点击即可一键采集HCI日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/OLE3UUyhRE2IBVBUOivo2Q/zh-cn_image_0000002810524274.png?HW-CC-KV=V1&HW-CC-Date=20261217T121145Z&HW-CC-Expire=31536000000&HW-CC-Sign=03D5A99DF764B274698297D267CFA6AC832134C3F66155F5B4284CE6B7588BFA)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/IqiEzywuSsObeJlgwTg1Kw/zh-cn_image_0000002838484207.png?HW-CC-KV=V1&HW-CC-Date=20261217T121145Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E17834C6EE26EB1E7A10FB392F9965CA497BA1420F4119F8686DEF02F314822)
> 说明
>
> 点击"收集"后，系统开始采集HCI日志，采集过程约30秒，请耐心等待。
>
> 下拉通知栏的**开发者模式卡片** 可以被移除，移除后将无法抓取HCI日志。若卡片已被移除，需在保证**开发者模式开启** 的情况下，**重启手机**，卡片才可重新生效。请勿随意移除开发者模式卡片。

### 步骤四：查看与导出HCI日志

采集完成后，进入手机文件管理，选择**我的手机** ，点击**Documents**目录，即可找到日志压缩包

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/BmXY27zkQVKyXaJhp4n1hQ/zh-cn_image_0000002810364280.png?HW-CC-KV=V1&HW-CC-Date=20261217T121145Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB7203CD08EDDDC012DAE05D379326CA9D6BB46F81BA2F3002CBEE4DDC9B09F8)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/tJBXfNp3SFeLUm-l465auQ/zh-cn_image_0000002838524177.png?HW-CC-KV=V1&HW-CC-Date=20261217T121145Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4D9A1A216C6364D8011338578E721EBEA2A5D74BFB2BD3DA87DD5EB66FE8387)

通过**华为分享** 、**三方应用**等方式，将日志压缩包分享到PC侧。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/4ck-kpQFS_aRgji7HIcKhA/zh-cn_image_0000002810524276.png?HW-CC-KV=V1&HW-CC-Date=20261217T121145Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD61B8B679D0376327E9CCC66D1076D4CEEB04746383AEF80C935469DA5D3332)
> 说明
>
> 抓取的HCI日志仅保存在手机本地，不自动上传，日志文件完全由手机用户管理。

### 步骤五：在PC侧分析HCI日志

将日志压缩包从手机导出至PC后，使用蓝牙HCI日志分析工具（如Ellisys Bluetooth Analyzer、Wireshark等）打开日志文件进行分析。

