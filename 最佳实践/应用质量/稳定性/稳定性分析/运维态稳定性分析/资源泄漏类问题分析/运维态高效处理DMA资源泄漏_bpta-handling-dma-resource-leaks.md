# 运维态高效处理DMA资源泄漏

## 概述

DMA内存泄漏是指应用或驱动程序通过ION接口申请DMA Buffer后，在使用结束时未正常释放资源的现象。该问题会导致内核无法回收对应的物理内存，造成内存被持续占用且无法复用，进而引发系统资源的持续消耗。本文将详细介绍在运维阶段，如何依托应用质量管理（APMS）（[业务介绍](https://developer.huawei.com/consumer/cn/doc/doccenter-monitoring/agc-help-apms-introduction-0000002236333914)）实现对DMA资源泄漏的全链路处理，涵盖监控、分析、定位及修复等关键环节。

## 运维态DMA资源泄漏分析流程

### 整体流程图

运维态处理流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/pNQvkapjRD2XkO_hPMBdtA/zh-cn_image_0000002835942759.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=57A309341B771088C36DCB2499A350898E786EF90EC17CE402A72E12BA04F96B)

### 排查步骤

1. 故障预警配置：在APMS平台配置DMA泄漏监控告警规则，设置监控时段、频率和触发条件。

2. 问题发现与筛选：通过故障预警或主动分析页面，筛选DMA类型的泄漏问题，即MEMORY_LEAK下的ION_LEAK，查看DMA泄漏趋势与Top问题列表。

3. 关键信息提取：分析故障模块、发生次数、影响设备数等关键信息，定位高优先级问题。

4. 根因定位：通过证据链、持有链分布和现场数据，深入分析泄漏原因。

5. 修复与验证：根据修复建议优化代码，并验证修复效果，形成闭环。

### 指标监控与关键信息提取

故障分析表格会将相同根因类型的故障聚类并排序。表格会展示故障模块、发生次数（占比）、影响设备数（占比）等关键信息，开发者可以通过发生占比和故障模块结合业务实际情况找出高优的问题，并在问题状态和优先级这一栏做出标记，优先解决高优的问题。

资源泄漏信息详情页面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/ywyd5jEiRN66ptYMaXxS_A/zh-cn_image_0000002807502766.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D71B451FDBB2D2EA2E61000B1755198B07CD7BBBA749CD29C8E1F3E92B4088C)

**关键指标说明**

* 问题特征ID：故障模块的哈希值，同类故障模块会聚类到一起。

* 故障模块：发生泄漏的模块或组件，用于定位问题范围（例如Web组件、PixelMap组件、LastBuffer组件等）。

* 发生次数（占比）：泄漏问题发生的频率，帮助判断问题严重程度。

* 影响设备数（占比）：出现问题的设备数量，评估问题影响面。

* 最大泄漏数：单次泄漏的最大对象数量。

### 故障详情页面介绍

资源泄漏信息详情页面可以查看证据链、现场数据、线程调用栈profiler进一步深入分析泄漏的原因。通过上传.map或.so符号表文件，可将混淆后的堆栈地址还原为可读的代码行号与函数名。

故障详情页面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/b-iMdu68QXy2kCfiQR4E9A/zh-cn_image_0000002807782758.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC2059CEE360606CFD0EB765E9011A1F85C11733ECCCDC2DEB113B9C3295F221)

## APMS平台DMA泄漏分析案例

### APMS故障预警

可以在故障预警平台的告警规则页面新建告警。根据实际的业务情况，选择合适监控时段、监控频率、告警触发条件以及其他告警指标，其中DMA泄漏对应的指标类型包含在MEMORY_LEAK中。

故障预警配置界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/6KsMx8fkS66MhPfGCMzpcg/zh-cn_image_0000002835662759.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BAD2660F6B9E24C49FA12CFCBB617428E1765D9ADF8A98F01E933CD134B0C53)

创建告警之后，后台会开始收集数据。当泄漏达到告警阈值后，会触发故障预警。

故障预警通知如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/IucuVXgtQiaP4sb5nrZr0Q/zh-cn_image_0000002835942761.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=4ACFE1880E9B3F8EB90A9648E308924CF53697AEAD81407B27DD358919E080E1)

### 问题查看与聚类

**聚类规则说明**

DMA资源泄漏聚类规则请参考[ASHMEM/DMA/GPU/GPU_RS聚类规则](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/resource-leak-guidelines#ashmemdmagpugpu_rs聚类规则)。

**Top问题查看**

通过故障告警的指引，在故障告警页面筛选出MEMORY_LEAK的泄漏类型。单击查看按钮，即可跳转到Top问题查看页签下的MEMORY_LEAK资源泄漏问题列表。

故障告警页界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/ZMjqDu1LQsWGFopSYa6FOg/zh-cn_image_0000002807502768.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9FC5DA6B1D3A8D215082FFEE4EEDA238023E5B741EBFD438579D708CBCEB248)

**资源泄漏信息详情Top问题**

在左侧页面APMS菜单下的故障分析菜单中，在资源泄漏页签下选择泄漏类型为ION_LEAK，过滤出此应用的DMA资源泄漏问题。

DMA资源泄漏查询界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/Onj8WqP2QYWK0JiGqxEW4Q/zh-cn_image_0000002807782760.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=B89074466589A77F0CA517F1129E49A3CA3955993C2DD89C1D564CDC61BC445D)

在资源泄漏信息详情中，可查看当前应用的DMA资源泄漏情况。

DMA资源泄漏信息详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/pvCNvaLdRWu8QNPIPYy6EA/zh-cn_image_0000002835662761.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEE5BD5C7D7AE5C4A57BE4EFDE815CBBDCE6A32CE0974925F3D677F25FAC978C)

### 根因定位与分析

**证据链分析**

故障详情页面提供了证据链和现场数据等信息，证据链展示泄漏的具体标签内容、数量、大小。证据链列表根据这些泄漏最多的组件进行一个展示，展示其DMA内存，buffer类型等。

证据链详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/eGOjxldCTKu5006S06W7Xw/zh-cn_image_0000002835942763.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=335BFB2E1CCE1DB09140825C40DCB4D3B308A65CAC512B80184B2F6BF0268C0B)

**现场数据分析**

现场数据页中，使用饼图展示了DMA泄漏的分布情况占比。

现场数据详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/KPvHJ4ScRjSY0Z0J59hU2w/zh-cn_image_0000002807502770.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=C260509E786E001112617B2EB00E598378D3B916DD65B40266240C515D994836)

**线程调用栈信息**

线程调用栈信息是发生DMA泄漏故障后，系统从堆栈中抓取的堆栈信息。可参考堆栈中的疑似泄漏点，进行堆栈还原后，结合代码分析具体的DMA泄漏根因，并进行修复。

堆栈信息分析：三种形式（堆栈分配详情、堆栈树分配和火焰树）用于查看方法调用关系和疑似泄漏故障处。

堆栈信息分析界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/b3v0ZT0qTh-kpMTcKqAuDA/zh-cn_image_0000002807782762.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B0A33CCF41F0B493BBB57EEF50F46757EC20C8EF3A92CEE4498D5A41734CC4F)

堆栈树分配界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/1b6Jmw6GRxSOV_2jnlAwdQ/zh-cn_image_0000002835662763.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=33E7A517061C4F30683B9CD3E7F42A518D4C02872298599569258B53FD371087)

火焰树界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/ZySl7y1hQEaXKe-cXKAmgA/zh-cn_image_0000002835942765.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=358D3F40A77E3CB4A12A4AA324016CF5CF1C4B1FCE7DF11C4CA7F1167F383E5A)

**下钻分析**

下钻分析是指从宏观汇总数据逐层深入至明细数据，以便分析DMA的泄漏趋势。平台会根据当前问题的故障特征ID，进行聚类并筛选TOP应用版本，并展示应用版本TOP5、系统版本TOP5、设备型号TOP5这三个维度的信息，帮助进一步缩小版本排查范围，明确问题在各个版本的趋势。开发者可根据此重点关注问题高发的版本及设备，更精确地定位问题。

下钻分析界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/SfJYvhoQSM-PqYXBC1EOaQ/zh-cn_image_0000002807502772.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DF100AD5531B962B179DD0FCD27500C09C2C31EA7CE165A544B2FFCFC78F2AA)

### 修复建议验证与闭环

**修复建议**

故障详情页面会提供修复建议，开发者可以通过给出的建议优化代码。

一般来说，开发者需要根据引用链尝试定位并断开应用侧的引用链路，释放对应的可疑泄漏对象。

修复建议界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/vCUs7b-QR6CTIvw68COwQw/zh-cn_image_0000002807782764.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=956C868A7822DB91BBABFFACEEA2EA1A5C39AE1F8E0372FAAA0575951BE30BBC)

**验证与闭环**

开发者根据修改建议，在工程中释放DMA泄漏对象。应用发布之后，更新平台告警规则，并持续关注新版本的DMA资源泄漏数据。对比修复前后的问题发生率，确认修复是否有效。

## 基于Operation Analyzer平台分析

Operation Analyzer平台是指DevEco Studio的Operation Analyzer插件。在DevEco Studio上可以通过此插件查看到应用对应的故障数据，数据和APMS平台上一致，开发者在IDE上也可以使用相同的方式分析运维态的泄漏问题。

### Operation Analyzer平台入口

打开DevEco Studio后，在Tool Windows栏的Operation Analyzer进入平台，单击后根据包名选择应用，再单击资源泄漏（Resource Leak）即可查看该类故障相关数据。

Operation Analyzer平台界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/ZwqyiX29RMugaC672DOIsw/zh-cn_image_0000002835662765.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=976CC5845484E13F9BF6C96E3AF2E4E294D0F814C26657872108813F4C01AE14)

### 问题分析

**查看问题详情页**

开发者可自定义筛选条件筛选需要查看的问题，表格右侧是问题详情页。

问题详情页如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/E8iH2SlRSOmxPCiZcKbuMA/zh-cn_image_0000002835942767.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EA7FD6C3005A2CEECAA5BFABC44880D7325AF55AF3D36B961BE92D7357ED5E4)

Operation Analyzer平台的问题详情页同APMS平台功能相同，开发者可查看证据链与修复建议排查问题。如果修复建议不能支撑解决问题，可进一步查看现场数据、线程调用栈profiler进行具体分析。

现场数据界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/ULQMuuuWQdGVPbqh13yHlg/zh-cn_image_0000002807502774.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=8042CCF33CA075ED9C7F382C14C591AC761328D45CE2CD6AC8F21EE0B0F9139D)

线程调用栈profiler界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/iah1aCsHR5G96tqES27pMA/zh-cn_image_0000002807782766.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=96C18FB7382D6FF093AA4CD5E6A47837A679B741BB73E2D8AF08BF8FDC704FB1)

**Operation Analyzer关联离线符号表**

Operation Analyzer平台提供了堆栈还原的能力，可以通过上传符号表（.so/.map/.json文件）完成堆栈还原（已有符号表则不需要上传），辅助分析问题。

关联离线符号表界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/PcaNB5atTq6AqUJtgxpaLg/zh-cn_image_0000002835662767.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=967C18429B1A7931F6E6E94DEFA205D98D377AB1C31BB79AFD0C2C761D2FA07A)

上传符号表界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/4_7W2fVaSZG4QvOgoaNP7A/zh-cn_image_0000002835942769.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=613A209D036733FF29CEE7A6D774E0BB2B09618AA3DCA77238FE4CDE543ED7D0)

**Operation Analyzer关联代码**

堆栈还原后，Operation Analyzer平台可将故障处与项目代码相关联，单击故障处可跳转到对应源码中，可辅助开发者更高效地定位问题。

关联代码界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/yewW9wRVSK6YU7jAN8uftQ/zh-cn_image_0000002807502776.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=19521481DCBFE6116C08EF51E9542891DBE1E2907DDDCEB78C14ABECBC69331B)

查看故障处源码步骤如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/tGkUrDx2Sy2I58clOGfgbA/zh-cn_image_0000002807782768.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=F92157C891875D2D38965C947B3648F392110ABB188C950B5580E57671E24366)

### 问题修复

Operation Analyzer平台会给出故障分析与修复建议，开发者可根据修复建议修复问题代码。

问题修复界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/GPU__IFxSri-e1LXNUhw4g/zh-cn_image_0000002835662769.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DF5054AE78A528BCE49EA4D89DDD81E3158588F47B2E3BA493754D29319D7C0)

