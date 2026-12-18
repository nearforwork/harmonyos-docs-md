# 运维态高效处理DMA资源泄漏

## 概述

DMA内存泄漏是指应用或驱动程序通过ION接口申请DMA Buffer后，在使用结束时未正常释放资源的现象。该问题会导致内核无法回收对应的物理内存，造成内存被持续占用且无法复用，进而引发系统资源的持续消耗。本文将详细介绍在运维阶段，如何依托应用质量管理（APMS）（[业务介绍](https://developer.huawei.com/consumer/cn/doc/doccenter-monitoring/agc-help-apms-introduction-0000002236333914)）实现对DMA资源泄漏的全链路处理，涵盖监控、分析、定位及修复等关键环节。

## 运维态DMA资源泄漏分析流程

### 整体流程图

运维态处理流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/1TzdtiH1QBabLYTmoRBTWg/zh-cn_image_0000002838552287.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9EE9EA5908F8B2EA1F490D2AAB7E5E197503BDCB8ADFDBF0A5F0AC794CC395B)

### 排查步骤

1. 故障预警配置：在APMS平台配置DMA泄漏监控告警规则，设置监控时段、频率和触发条件。

2. 问题发现与筛选：通过故障预警或主动分析页面，筛选DMA类型的泄漏问题，即MEMORY_LEAK下的ION_LEAK，查看DMA泄漏趋势与Top问题列表。

3. 关键信息提取：分析故障模块、发生次数、影响设备数等关键信息，定位高优先级问题。

4. 根因定位：通过证据链、持有链分布和现场数据，深入分析泄漏原因。

5. 修复与验证：根据修复建议优化代码，并验证修复效果，形成闭环。

### 指标监控与关键信息提取

故障分析表格会将相同根因类型的故障聚类并排序。表格会展示故障模块、发生次数（占比）、影响设备数（占比）等关键信息，开发者可以通过发生占比和故障模块结合业务实际情况找出高优的问题，并在问题状态和优先级这一栏做出标记，优先解决高优的问题。

资源泄漏信息详情页面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/bGbKc2O3SIyz3XdB2zR3OQ/zh-cn_image_0000002810552376.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9E2686B348FA2155F2BB71A97DAF3D6547D755C2CB075DB089CACD4E5C3B34B)

**关键指标说明**

* 问题特征ID：故障模块的哈希值，同类故障模块会聚类到一起。

* 故障模块：发生泄漏的模块或组件，用于定位问题范围（例如Web组件、PixelMap组件、LastBuffer组件等）。

* 发生次数（占比）：泄漏问题发生的频率，帮助判断问题严重程度。

* 影响设备数（占比）：出现问题的设备数量，评估问题影响面。

* 最大泄漏数：单次泄漏的最大对象数量。

### 故障详情页面介绍

资源泄漏信息详情页面可以查看证据链、现场数据、线程调用栈profiler进一步深入分析泄漏的原因。通过上传.map或.so符号表文件，可将混淆后的堆栈地址还原为可读的代码行号与函数名。

故障详情页面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/uE6DbA9_S4qZAlnzXtlrWQ/zh-cn_image_0000002810392352.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDDBAA846AE94647DA7F09AF096EDA5199F9897761AA405925C61ED450F78915)

## APMS平台DMA泄漏分析案例

### APMS故障预警

可以在故障预警平台的告警规则页面新建告警。根据实际的业务情况，选择合适监控时段、监控频率、告警触发条件以及其他告警指标，其中DMA泄漏对应的指标类型包含在MEMORY_LEAK中。

故障预警配置界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/kkqfOZVwTauZaX7OniaWcQ/zh-cn_image_0000002838672293.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFB29BD0B801884AC966E393B3156E03B4B10BCAE60C2BDF9AB5A4BA6928CEB4)

创建告警之后，后台会开始收集数据。当泄漏达到告警阈值后，会触发故障预警。

故障预警通知如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/BhRHULzyQLyV3c-eB2iN6w/zh-cn_image_0000002838672287.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EC214FA4399BE92BFD61294D17DB9B064125B1F21A697ABB03FC25C413DA1FF)

### 问题查看与聚类

**聚类规则说明**

DMA资源泄漏聚类规则请参考[ASHMEM/DMA/GPU/GPU_RS聚类规则](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/resource-leak-guidelines#ashmemdmagpugpu_rs聚类规则)。

**Top问题查看**

通过故障告警的指引，在故障告警页面筛选出MEMORY_LEAK的泄漏类型。单击查看按钮，即可跳转到Top问题查看页签下的MEMORY_LEAK资源泄漏问题列表。

故障告警页界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/d-D1fxUjQdasqvY7BWwkmA/zh-cn_image_0000002810552356.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=2894436D3C14ACEBDAF6AFBE49E93EC43F7AA9CC76400601382ADC8A731DE1EB)

**资源泄漏信息详情Top问题**

在左侧页面APMS菜单下的故障分析菜单中，在资源泄漏页签下选择泄漏类型为ION_LEAK，过滤出此应用的DMA资源泄漏问题。

DMA资源泄漏查询界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/vESK6r23R3CcbvLqSqtnww/zh-cn_image_0000002810392344.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CE2F153CFC356A0035B9CE24FCD7E7001255E698ACF9124A36892129895C212)

在资源泄漏信息详情中，可查看当前应用的DMA资源泄漏情况。

DMA资源泄漏信息详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/Tet696kmS42-NytUKQ2zyg/zh-cn_image_0000002838672307.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=E761AF2D9BD344281634DEF2637E125FAFEB8F024BB2BC8C3B4ADEC83EF633C2)

### 根因定位与分析

**证据链分析**

故障详情页面提供了证据链和现场数据等信息，证据链展示泄漏的具体标签内容、数量、大小。证据链列表根据这些泄漏最多的组件进行一个展示，展示其DMA内存，buffer类型等。

证据链详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/hOczIk-DTOSAmjpy_fsnJQ/zh-cn_image_0000002838552263.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F596AE2631BDA13446275CEB9483C296309DBEE1D145D072424D7458F4DB768)

**现场数据分析**

现场数据页中，使用饼图展示了DMA泄漏的分布情况占比。

现场数据详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/pGx7WZxQRLq5Xu7mFdlkVQ/zh-cn_image_0000002810392342.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7018264F40E68002A830AC5E0508D4E915830493238D362E9E04D2EC582E9EC)

**线程调用栈信息**

线程调用栈信息是发生DMA泄漏故障后，系统从堆栈中抓取的堆栈信息。可参考堆栈中的疑似泄漏点，进行堆栈还原后，结合代码分析具体的DMA泄漏根因，并进行修复。

堆栈信息分析：三种形式（堆栈分配详情、堆栈树分配和火焰树）用于查看方法调用关系和疑似泄漏故障处。

堆栈信息分析界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/VHf7S0J-TGmK-FsyUUkY_g/zh-cn_image_0000002810552382.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4BFF56FCD07E9871306D4E691E892E6B8A5C4823A15FE7D729D53D96403C462)

堆栈树分配界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/EO0z9SYiTyWDXOQJ6qVdGA/zh-cn_image_0000002810392372.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2FB90C4D78E80D9BB32C94082024EDFD03364FBFA97E120EF880A10201A710D)

火焰树界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/PJTBRhBrSmmJ1Xjjp8uBkg/zh-cn_image_0000002838672309.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D2D36AC2D6E269649A250191920E09FE0BDCDB1C8F2FE4D798E9A2F4C225E80)

**下钻分析**

下钻分析是指从宏观汇总数据逐层深入至明细数据，以便分析DMA的泄漏趋势。平台会根据当前问题的故障特征ID，进行聚类并筛选TOP应用版本，并展示应用版本TOP5、系统版本TOP5、设备型号TOP5这三个维度的信息，帮助进一步缩小版本排查范围，明确问题在各个版本的趋势。开发者可根据此重点关注问题高发的版本及设备，更精确地定位问题。

下钻分析界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/CngLS1iNSSSbIDIyzAQZkQ/zh-cn_image_0000002810392356.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBFCF8360EF996BE66AE9CFF4A1F6A1DD285097C74D5A85F413A0D1CD235B9CE)

### 修复建议验证与闭环

**修复建议**

故障详情页面会提供修复建议，开发者可以通过给出的建议优化代码。

一般来说，开发者需要根据引用链尝试定位并断开应用侧的引用链路，释放对应的可疑泄漏对象。

修复建议界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/7Jy9zqZ2R8e9TxvGFVnoSw/zh-cn_image_0000002810552374.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=8399CCB35D780A8FD3CDDC3F55590A517EC8B8A4DD4347002EDCFE181EF19B60)

**验证与闭环**

开发者根据修改建议，在工程中释放DMA泄漏对象。应用发布之后，更新平台告警规则，并持续关注新版本的DMA资源泄漏数据。对比修复前后的问题发生率，确认修复是否有效。

## 基于Operation Analyzer平台分析

Operation Analyzer平台是指DevEco Studio的Operation Analyzer插件。在DevEco Studio上可以通过此插件查看到应用对应的故障数据，数据和APMS平台上一致，开发者在IDE上也可以使用相同的方式分析运维态的泄漏问题。

### Operation Analyzer平台入口

打开DevEco Studio后，在Tool Windows栏的Operation Analyzer进入平台，单击后根据包名选择应用，再单击资源泄漏（Resource Leak）即可查看该类故障相关数据。

Operation Analyzer平台界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/QX-SoVjBQPeCfdS6PMXZqg/zh-cn_image_0000002838552281.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=E179621CD3EFC3181191D092D37182D0A5645110D31C11C3F2C3867F9AF1B185)

### 问题分析

**查看问题详情页**

开发者可自定义筛选条件筛选需要查看的问题，表格右侧是问题详情页。

问题详情页如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/HXawgdNpQT2uBIuNrZiXvg/zh-cn_image_0000002838672305.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D988A6421BE8F3F5AE0FFF8B54D060FF55EA53074A13AD02C9D5F6F091073D0)

Operation Analyzer平台的问题详情页同APMS平台功能相同，开发者可查看证据链与修复建议排查问题。如果修复建议不能支撑解决问题，可进一步查看现场数据、线程调用栈profiler进行具体分析。

现场数据界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/Y1MVmqZRRQaIs4GL2UcHHA/zh-cn_image_0000002810552364.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=238D0473CBA3B97120BAD8FF1815CAFC89AE68EB11166455FC079027C8D5A68A)

线程调用栈profiler界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/QmNUqnFqRE2XURg8vn0_xg/zh-cn_image_0000002838552285.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=D35CC2FBF2D3F50A95D817A2FAFE0FB0DE2A193AD0DDD6DADBC6F7943963E298)

**Operation Analyzer关联离线符号表**

Operation Analyzer平台提供了堆栈还原的能力，可以通过上传符号表（.so/.map/.json文件）完成堆栈还原（已有符号表则不需要上传），辅助分析问题。

关联离线符号表界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/9GvQLfJrTn2ABm49lV06rw/zh-cn_image_0000002838672303.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D3B1E90712FC897C18E54FF32C865D7660C50A5A4986E6257A7BF0205E7CF14)

上传符号表界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/QJKwrgufSF-PzfJWYb7wxg/zh-cn_image_0000002810392360.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AC1176F9DC0110FFA40C8C1FD2E81F341B649EFBCD9664F9CFDCA5F088AF1D9)

**Operation Analyzer关联代码**

堆栈还原后，Operation Analyzer平台可将故障处与项目代码相关联，单击故障处可跳转到对应源码中，可辅助开发者更高效地定位问题。

关联代码界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/QADPVTA2Ria1y5CrpldGDw/zh-cn_image_0000002810552384.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=76A5F7D2AD58051966C9055E7C2D4E0028EABF2D0FABDE8248C17E34C581CCE2)

查看故障处源码步骤如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/5WyMoFFNTXuk80NEI2CVaA/zh-cn_image_0000002838672295.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A8DEC1B733DEF049BDC7C0A528C54B5FCFC7E33BABB5329C2BB52E85A865B06)

### 问题修复

Operation Analyzer平台会给出故障分析与修复建议，开发者可根据修复建议修复问题代码。

问题修复界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/1AWnR8IiQhiUVf4BM6LuQw/zh-cn_image_0000002810392346.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=E308BC18FA2F41E3B71D1B0B5BEB6261318DE19EF2A9F87092F8A95E16B3EE90)

