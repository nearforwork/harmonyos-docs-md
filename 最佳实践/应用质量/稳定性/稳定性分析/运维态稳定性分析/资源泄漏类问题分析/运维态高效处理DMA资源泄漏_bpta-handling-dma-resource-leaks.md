# 运维态高效处理DMA资源泄漏

## 概述

DMA内存泄漏是指应用或驱动程序通过ION接口申请DMA Buffer后，在使用结束时未正常释放资源的现象。该问题会导致内核无法回收对应的物理内存，造成内存被持续占用且无法复用，进而引发系统资源的持续消耗。本文将详细介绍在运维阶段，如何依托应用质量管理（APMS）（[业务介绍](https://developer.huawei.com/consumer/cn/doc/doccenter-monitoring/agc-help-apms-introduction-0000002236333914)）实现对DMA资源泄漏的全链路处理，涵盖监控、分析、定位及修复等关键环节。

## 运维态DMA资源泄漏分析流程

### 整体流程图

运维态处理流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/O0mT5nHqSYSZwu65mO_ycg/zh-cn_image_0000002729540769.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=36668C4B023FBD93B2BDCD785AA38AA63B8E2ED5509053AEBD3677A5C068116C "点击放大")

### 排查步骤

1. 故障预警配置：在APMS平台配置DMA泄漏监控告警规则，设置监控时段、频率和触发条件。

2. 问题发现与筛选：通过故障预警或主动分析页面，筛选DMA类型的泄漏问题，即MEMORY_LEAK下的ION_LEAK，查看DMA泄漏趋势与Top问题列表。

3. 关键信息提取：分析故障模块、发生次数、影响设备数等关键信息，定位高优先级问题。

4. 根因定位：通过证据链、持有链分布和现场数据，深入分析泄漏原因。

5. 修复与验证：根据修复建议优化代码，并验证修复效果，形成闭环。

### 指标监控与关键信息提取

故障分析表格会将相同根因类型的故障聚类并排序。表格会展示故障模块、发生次数（占比）、影响设备数（占比）等关键信息，开发者可以通过发生占比和故障模块结合业务实际情况找出高优的问题，并在问题状态和优先级这一栏做出标记，优先解决高优的问题。

资源泄漏信息详情页面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/-N5ne88FS02mX35gtkus8w/zh-cn_image_0000002699661544.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=18F111B9632A8F7A8370B3E6A6113E648C45BDDFE56B1B9C2D8EC6C92421572D "点击放大")

**关键指标说明**

* 问题特征ID：故障模块的哈希值，同类故障模块会聚类到一起。


* 故障模块：发生泄漏的模块或组件，用于定位问题范围（例如Web组件、PixelMap组件、LastBuffer组件等）。
* 发生次数（占比）：泄漏问题发生的频率，帮助判断问题严重程度。
* 影响设备数（占比）：出现问题的设备数量，评估问题影响面。
* 最大泄漏数：单次泄漏的最大对象数量。

### 故障详情页面介绍

资源泄漏信息详情页面可以查看证据链、现场数据、线程调用栈profiler进一步深入分析泄漏的原因。通过上传.map或.so符号表文件，可将混淆后的堆栈地址还原为可读的代码行号与函数名。

故障详情页面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/LVhDxqd9QTmESTF7g3gQzw/zh-cn_image_0000002729420817.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=71D1FF61FA437330E41CDD144BCA07FE5EE6ECE89B12161C2E4BF4A53FA55A4A "点击放大")

## APMS平台DMA泄漏分析案例

### APMS故障预警

可以在故障预警平台的告警规则页面新建告警。根据实际的业务情况，选择合适监控时段、监控频率、告警触发条件以及其他告警指标，其中DMA泄漏对应的指标类型包含在MEMORY_LEAK中。

故障预警配置界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/_CO0h07jRf-XtvAstXRaEQ/zh-cn_image_0000002699821452.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=54C149CAFB5F622722D896714C74AB7954943A29430DA5609B5A7E48F21125A4 "点击放大")

创建告警之后，后台会开始收集数据。当泄漏达到告警阈值后，会触发故障预警。

故障预警通知如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/_B47dZAUQ4qf3hpc8-NlWQ/zh-cn_image_0000002729540771.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=79BCE6BDB2EE7EC9F31C5BE5AE2EDB708AB34482E013A709227EEE9A7A2D4E3D "点击放大")

### 问题查看与聚类

**聚类规则说明**

DMA资源泄漏聚类规则请参考[ASHMEM/DMA/GPU/GPU_RS聚类规则](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/resource-leak-guidelines#ashmemdmagpugpu_rs聚类规则)。

**Top问题查看**

通过故障告警的指引，在故障告警页面筛选出MEMORY_LEAK的泄漏类型。单击查看按钮，即可跳转到Top问题查看页签下的MEMORY_LEAK资源泄漏问题列表。

故障告警页界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/GdY16FzXTfiTxH_AKIH7QQ/zh-cn_image_0000002699661546.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=5347EC3B44E4DAFD33D257308CEAAB1B126F9FF5617864BAA3095BCD688E99B6 "点击放大")

**资源泄漏信息详情Top问题**

在左侧页面APMS菜单下的故障分析菜单中，在资源泄漏页签下选择泄漏类型为ION_LEAK，过滤出此应用的DMA资源泄漏问题。

DMA资源泄漏查询界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/IEl95L-BQbKyYui5_rr-kA/zh-cn_image_0000002729420819.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=D61AD73EDBEAE5A5A56EC86FFAAD23C94EED3D6971B7A3A988419E9A4D20A97F "点击放大")

在资源泄漏信息详情中，可查看当前应用的DMA资源泄漏情况。

DMA资源泄漏信息详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/XVqw8BQgSzC0wpKCeU_WTw/zh-cn_image_0000002699821454.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CDB3A8D30996EF641DCBB3AC80D777C9C7BF1B24B367228BF1A1890FE57FE43 "点击放大")

### 根因定位与分析

**证据链分析**

故障详情页面提供了证据链和现场数据等信息，证据链展示泄漏的具体标签内容、数量、大小。证据链列表根据这些泄漏最多的组件进行一个展示，展示其DMA内存，buffer类型等。

证据链详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/XM5kwkoyQRGGk5X7YKJZ-w/zh-cn_image_0000002729540773.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA88C8751589D01EFABB543484C0F75442B64FB1691CE65F31C160546B57CB64 "点击放大")

**现场数据分析**

现场数据页中，使用饼图展示了DMA泄漏的分布情况占比。

现场数据详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/cpimNcSOTD2_M6_rwgc8Ng/zh-cn_image_0000002699661548.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C45B684C7A1801E7D842FFA669574CC25133280CBBA8DD500C31BD948487280 "点击放大")

**线程调用栈信息**

线程调用栈信息是发生DMA泄漏故障后，系统从堆栈中抓取的堆栈信息。可参考堆栈中的疑似泄漏点，进行堆栈还原后，结合代码分析具体的DMA泄漏根因，并进行修复。

堆栈信息分析：三种形式（堆栈分配详情、堆栈树分配和火焰树）用于查看方法调用关系和疑似泄漏故障处。

堆栈信息分析界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/vyymfigtSrKbiH3AkRr4pw/zh-cn_image_0000002729420821.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=2889F9091882F82281DE5451830B065A02F4D3872B84F7FCC14A085386FB3B37 "点击放大")

堆栈树分配界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/n_pCIEkNTYOKhQJaar3Q1g/zh-cn_image_0000002699821456.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=62FD09503E8A69F7EC29BDF32BF9BAB11259D70DBAB91181DEBA1949ED20E514 "点击放大")

火焰树界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/pRh9oGk3QEm74ukjivB7oA/zh-cn_image_0000002729540775.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8A5A71A31750CFEC667F84FDF83B8966262A7587509535E4F5EAA81C9F5B5A6 "点击放大")

**下钻分析**

下钻分析是指从宏观汇总数据逐层深入至明细数据，以便分析DMA的泄漏趋势。平台会根据当前问题的故障特征ID，进行聚类并筛选TOP应用版本，并展示应用版本TOP5、系统版本TOP5、设备型号TOP5这三个维度的信息，帮助进一步缩小版本排查范围，明确问题在各个版本的趋势。开发者可根据此重点关注问题高发的版本及设备，更精确地定位问题。

下钻分析界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/ouAkbKy-RUmUSs6mRLqeFA/zh-cn_image_0000002699661550.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F4CFE26EBB3B90BE66A089C33920C0D13EE0C7875C535FFF92CC3863E1B642B "点击放大")

### 修复建议验证与闭环

**修复建议**

故障详情页面会提供修复建议，开发者可以通过给出的建议优化代码。

一般来说，开发者需要根据引用链尝试定位并断开应用侧的引用链路，释放对应的可疑泄漏对象。

修复建议界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/KTs1hJn_TiGFVfXvRS1-tg/zh-cn_image_0000002729420823.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=150AB1695FCFDB342C95FA0C0DF4395CD029DD3E9008C9CA4F0CFAC23FB98C59 "点击放大")

**验证与闭环**

开发者根据修改建议，在工程中释放DMA泄漏对象。应用发布之后，更新平台告警规则，并持续关注新版本的DMA资源泄漏数据。对比修复前后的问题发生率，确认修复是否有效。

## 基于Operation Analyzer平台分析

Operation Analyzer平台是指DevEco Studio的Operation Analyzer插件。在DevEco Studio上可以通过此插件查看到应用对应的故障数据，数据和APMS平台上一致，开发者在IDE上也可以使用相同的方式分析运维态的泄漏问题。

### Operation Analyzer平台入口

打开DevEco Studio后，在Tool Windows栏的Operation Analyzer进入平台，单击后根据包名选择应用，再单击资源泄漏（Resource Leak）即可查看该类故障相关数据。

Operation Analyzer平台界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/IZJYTn0nQ8urNqD2Za3FDA/zh-cn_image_0000002699821458.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFDB7F91B436DD17BFF36B605D15BD0DCF7F2C1C409AE3DC06874A6F6FCC66D4 "点击放大")

### 问题分析

**查看问题详情页**

开发者可自定义筛选条件筛选需要查看的问题，表格右侧是问题详情页。

问题详情页如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/hGpom0yhSGmD9S_aUoIClQ/zh-cn_image_0000002729540777.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAC792140A56A66D252452CA73F9F588F3C809AA3333FBBB1DA1D3632CC8963C "点击放大")

Operation Analyzer平台的问题详情页同APMS平台功能相同，开发者可查看证据链与修复建议排查问题。如果修复建议不能支撑解决问题，可进一步查看现场数据、线程调用栈profiler进行具体分析。

现场数据界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/mKIiYvbbQCq7pmLue1aMvQ/zh-cn_image_0000002699661552.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=76E80CEAFAAD670623CDD055D0D30D9843A72A36DDEC1776236937D30957C4E4 "点击放大")

线程调用栈profiler界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/7Zc7rChZSBKnHDfAyHAxMQ/zh-cn_image_0000002729420825.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=F61A61C351CC0F532574E23366C5244A78B0706D57C8A1F259870C8FE528F685 "点击放大")

**Operation Analyzer关联离线符号表**

Operation Analyzer平台提供了堆栈还原的能力，可以通过上传符号表（.so/.map/.json文件）完成堆栈还原（已有符号表则不需要上传），辅助分析问题。

关联离线符号表界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/PiS1-ZAPQrSfwxYxpO-71Q/zh-cn_image_0000002699821460.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CB68D64578D817ED58AF239CD66448DD5FE38C023DF0DD7EA5DE762A4FFF034 "点击放大")

上传符号表界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/lZRbRKrnTX6vk6Sr5dPtdQ/zh-cn_image_0000002729540779.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=A44C36E6554BC3935F479DD7E0E8EF63E6B84BF3660EED0266B07D3FECCB33EF "点击放大")

**Operation Analyzer关联代码**

堆栈还原后，Operation Analyzer平台可将故障处与项目代码相关联，单击故障处可跳转到对应源码中，可辅助开发者更高效地定位问题。

关联代码界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/-p9sdigPSrOCG6G0--tUtQ/zh-cn_image_0000002699661554.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=86FF41C663F8F7868C20ECECF53BD2ADE7018298C35B56E9A47A17959C97692D "点击放大")

查看故障处源码步骤如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/W2R3bOCTSly4zgcJN3ZiSQ/zh-cn_image_0000002729420827.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=337FCA038E7512D9F592DAB2554FD6041A5A29377B27C37CEBD1B424EA5BE874 "点击放大")

### 问题修复

Operation Analyzer平台会给出故障分析与修复建议，开发者可根据修复建议修复问题代码。

问题修复界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/ygQchIqfQ623wWdhQpJ3mw/zh-cn_image_0000002699821462.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CD300F4E125189844169B11FD93B2EA5D582E1D08AF61B2E3A29C36F94BBAA9 "点击放大")

