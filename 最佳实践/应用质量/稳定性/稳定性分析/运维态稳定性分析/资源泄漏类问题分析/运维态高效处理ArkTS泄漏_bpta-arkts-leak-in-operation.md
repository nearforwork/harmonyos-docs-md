# 运维态高效处理ArkTS泄漏

## 概述

ArkTS泄漏是应用性能优化的重要问题，本文介绍在运维态下如何通过应用质量管理（APMS）平台（[业务介绍](https://developer.huawei.com/consumer/cn/doc/doccenter-monitoring/agc-help-apms-introduction-0000002236333914)）进行ArkTS泄漏事件的标准化排查、分析、定位和修复闭环流程。

## 运维态ArkTS内存泄漏分析流程

### 标准化排查流程

排查流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/1kndQz6ASXOCom8j-M0xbw/zh-cn_image_0000002829205125.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3A4141B1C095DC3EA4330E50DEF3196437A5D76DE14EEBDEFDB5C94E46AA39D "单击放大")

**排查步骤**

1. 故障预警配置：在APMS平台配置ArkTS泄漏监控告警规则，设置监控时段、频率和触发条件。
2. 问题发现与筛选：通过故障预警或主动分析页面，筛选JS_LEAK类型的泄漏问题。
3. 关键信息提取：分析故障模块、发生次数、影响设备数等关键信息，定位高优先级问题。
4. 根因定位：通过证据链、持有链分布和现场数据，深入分析泄漏原因。
5. 修复与验证：根据修复建议优化代码，并验证修复效果，形成闭环。

### 指标监控与关键信息提取

**资源泄漏监控信息详情**

故障分析表格会将相同根因类型的故障聚类并排序。表格会展示故障模块、发生次数（占比）、影响设备数（占比）等关键信息，开发者可以通过发生占比和故障模块结合业务实际情况找出高优先级的问题，并在问题状态和优先级这一栏做出标记，解决高优先级的问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/q6gIQvixQ2SqGqx0mmPVVg/zh-cn_image_0000002829205129.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=98B64EDB861D5D83667A437C175B529D754983618170D3CF4443072AA3D6C5CA "单击放大")

关键指标说明如下：

* 问题特征ID：按照故障模块取的哈希值。


* 故障模块：发生泄漏的模块或组件，用于定位问题范围。
* 发生次数（占比）：泄漏问题发生的频率，帮助判断问题严重程度。
* 影响设备数（占比）：受影响的设备数量，评估问题影响面。
* 最大泄漏数：单次泄漏的最大对象数量。
* Retained Size：表示当垃圾回收该对象时，能释放的总内存大小（包括对象自身及其所有可达引用的对象）。

**故障详情页面介绍**

故障详情页面可以通过证据链和现场数据进一步深入分析泄漏的原因。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/LoUNqQRzTFuF0K8-2lp8Kg/zh-cn_image_0000002829085165.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5EC0E83A67FF7683FA1A29AE90E82DB08199A24063EAA6E6EF33EB1357C6ACE "单击放大")

**证据链**

证据链表格根据泄漏类型的大小，可以查看主泄漏对象和次泄漏对象，以及对象泄漏大小的占比。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/I-xf0r6oQcuKoT0M-ec3Xg/zh-cn_image_0000002800525298.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5C120331F2AA687298CA0BEE74C35F233FAF0A1C5EFEE1F0BC221CA061A711B "单击放大")

**持有链分布**

通过持有链可以查看各泄漏对象及其持有情况。一般来说应该从根节点入手，分析是否可以释放掉持有的子对象。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/_um1MYlNTrGKZnhTrXjNAg/zh-cn_image_0000002829205127.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDADFBB220B3F0A6F691052D285493F2E1D3AF119DB8D516BFF72F3DCB5A3D0B "单击放大")

**现场数据分析**

现场数据是堆快照中TOP10的相同最短引用链的聚合情况。开发者可以通过现场快照分析最短引用链，也可以下载日志，结合日志进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/R0WfqwYZQKW8qI4_3TfnIA/zh-cn_image_0000002829205109.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E515893D411DF4DC5DAC739F4D523E2F95F3A5B9C0DE7F846542B8281B250D1 "单击放大")

关键指标说明：

* Shortest Path To GCRoot：表示从垃圾回收根节点（GC Root）到目标对象的最短引用链。这条路径显示了对象为何无法被回收的最直接的引用关系，是定位内存泄漏的关键信息。
* Count：引用链数量。
* Shallow Size：表示该对象的实际大小，不包含其引用对象的大小。
* Shallow Size Ratio（%）：Shallow Size百分占比。
* Retained Size：表示Shallow Size的总大小加上因为此类对象而驻留（因此类对象引用而无法释放）的其他对象的总大小。
* Retained Size Ratio（%）：Retained Size百分占比。

## APMS平台ArkTS泄漏分析案例

### 灰度任务创建

应用灰度特性是一种运维态功能，用于精准采集故障日志。开发者在端侧集成[应用灰度采集](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hiretrieval)功能后，该应用可参与应用灰度活动。通过云端平台进行[灰度采集](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apms-gray-scale-collect-0000002619401669)，可圈选部分设备开启故障日志精准采集，帮助开发者快速定位故障。

### APMS故障预警

可以在故障预警平台的告警规则页面新建告警。根据实际的业务情况，选择合适监控时段、监控频率、告警触发条件以及其他告警指标，其中ArkTS泄漏对应的指标类型为MEMORY_LEAK。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/e7SW7X8xTA6SN5cIIHEEYQ/zh-cn_image_0000002829205121.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=44D6C8ADC1BE9BF8F8C4EA48A54CCA9B99BBFB7347368A3642FBF21AF0737391 "单击放大")

创建告警之后，后台会开始收集数据。当泄漏达到告警阈值后，会触发故障预警。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/f-GNOUe9Souq_gORMKqC2A/zh-cn_image_0000002829085179.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF564B4DC71E229C434E27DA12B8180F115CF93749330B01B14DB585206438A0 "单击放大")

通过操作查看选项可以跳转到故障指标页面查看故障详情。也可以在故障分析页面通过泄漏类型、应用版本等相关信息筛选出对应的泄漏信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/_Xc39VQ3R6S5ty8ofwlmzQ/zh-cn_image_0000002800685252.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=55DA5AA0CA2BBB21B2956D70430048E5E968DBADA0849038688B26AF282DC79A "单击放大")

### 问题查看与聚类

**聚类规则说明**

聚类规则主要分为三种：名称聚类、引用链聚类和属性聚类。不同类型的对象需要使用不同的聚类方法。具体的聚类规则可以参考[JS泄漏聚类规则](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/resource-leak-guidelines#js泄漏聚类规则)。

**问题查看**

* TOP问题查看 1. 通过故障预警的指引，在故障分析页面筛选出JS_LEAK的泄漏类型。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/IUFSc24WRfWowpQjxNDfsg/zh-cn_image_0000002800525296.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=19DF8042712CC6C3BF521D80F84856A3A9E266C87A9CB1033258B86B47942D22 "单击放大")

  2. 开发者需要关注页面的故障模块、发生次数和最大泄漏数量。如果泄漏对象是开发者自定义对象，可以通过故障模块，确认自定义对象的位置，进一步缩小排查范围。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/e5sPo2OZTe-P1eDHhE5Vzw/zh-cn_image_0000002800525312.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=2591DB21E601AA0DE2E8663A71210584EB622160CF251513E97CB192362F3F35 "单击放大")

  3. 开发者可在问题状态、优先级、问题备注内填写信息，结合故障模块、异常发生占比与实际业务场景，筛选高优先级问题并完成标注。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/-IIzOqeCR0KRpiTBJEgLYQ/zh-cn_image_0000002800525314.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=59D281586C8391D073E6D643DB538A2BB612D548FE24FDC7F01F8E09F60FCC92 "单击放大")

  4. 点击操作列的查看按钮，即可查看泄漏对象完整故障详情，进一步确认泄漏对象。
* TOP ArkTS泄漏对象聚合 平台会根据ArkTS泄漏对象的类型做聚合，开发者通过这个页签，可以查看泄漏对象的对象信息、对象总次数、出现快照数、最大Retained Size和平均Retained Size等数据。

  当泄漏的对象为开发者自定义对象时，对象信息会显示出对应的对象名称，开发者可以通过名称找到业务代码中泄漏的对象，并优化相关代码。点击查看按钮可以查看当前泄漏对象故障详情，进一步确认泄漏对象。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/arzGkaMnR-mEBX6t3br7NQ/zh-cn_image_0000002800685254.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=C23E7E1982FF88E93F5DAC2028A6BBDF7799022C34BEB9CFEB9B701D48047018 "单击放大")

### 根因定位与分析

通过TOP问题页签的查看操作或者点击ArkTS泄漏对象聚合页签查看个例按钮，可以跳转到泄漏故障详情页面。故障详情页面提供了证据链和现场数据等信息，帮助开发者定位到问题根因。

**证据链分析**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/ro8bTPNAQ-WtHdTHE6R3qQ/zh-cn_image_0000002800525316.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A11E4E1B2BF2181BC13B22BE9072F729566E007ECDFFCF9D4266DE3486036FC "单击放大")

* 主泄漏对象：泄漏问题中Retained Size占比最大的对象，主泄漏对象展示了泄漏对象的名称、Retained Size的大小、占总Retained Size的百分比以及存在实例个数。
* 次泄漏对象：泄漏问题中Retained Size占比最大之外的其他对象。
* 持有链分布：从GC Root到对象的引用路径，显示哪些对象持有该对象的引用。
* 持有链分布详情：泄漏对象的持有链详细信息。包含对象名称、数量、对象的实际大小、以及引用链关联的对象。

**现场数据分析**

以下是堆快照中TOP10的相同最短引用链的聚合情况，如果证据链中的泄漏信息不足以支持定位，可以查看最短引用链进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/erdQi5hGQWSbXSDzD3k60Q/zh-cn_image_0000002829205115.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=A544230F5C0B0AC3E5BEF4883EC281E6F46F955610516EE6746100B605C23C3D "单击放大")

**下钻分析**

下钻分析是指从宏观汇总数据，逐层点进来看更细的明细数据，用来定位问题、找到原因。平台会根据当前问题的故障特征ID，进行筛选，并展示应用版本TOP5、系统版本TOP5、设备型号TOP5这三个维度的信息，帮助开发者进一步缩小版本排查范围。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/8EtMgqljT82HatQEThZofA/zh-cn_image_0000002829085173.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=32E496D7CA722229431A1685F43F809559077D02DB1FA0E266FC254701519C0E "单击放大")

### 修复建议验证与闭环

**修复建议**

故障详情页面会提供修复建议，开发者可以通过给出的建议优化代码。

一般来说，开发者需要根据引用链尝试定位并断开应用侧的引用链路，释放对应的可疑泄漏对象。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/vgv0DlZOQ0OCr18c9bhirQ/zh-cn_image_0000002800525306.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=A59EBD68D585AC7CCDC525A4E581FE713BF0F571E8EA37EC7F5FAF72FC3208F8 "单击放大")

如需修改global handle，请参考[开发态快速定位ArkTS泄漏](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-arkts-leak-in-develop)。

**修复建议与闭环**

* **问题修改**

  开发者根据修改建议，在工程中优化掉主要的泄漏对象。
* **问题标记**

  优化之后，可以在分析页面对泄漏对象进行标记。
* **应用发布**

  应用发布之后，更新平台告警规则，并持续关注新版本的崩溃数据。对比修复前后的问题发生率，确认修复是否有效。

**故障模式库**

故障模式库中会收录常见的ArkTS泄漏事件，针对不同的ArkTS泄漏事件提供最佳实践和修复方案，并提供案例库，收录ArkTS泄漏问题案例和解决过程。开发者可以根据故障匹配到对应的案例，更方便高效的优化问题。

## 基于Operation Analyzer平台分析

Operation Analyzer平台是指DevEco Studio的Operation Analyzer 插件。在DevEco Studio上可以通过此插件查看到应用对应的故障数据，数据和APMS平台上一致，开发者在DevEco Studio上也可以使用相同的方式分析运维态的泄漏问题。

### Operation Analyzer平台入口

打开DevEco Studio后，在Tool Windows栏的Operation Analyzer进入平台，点击后根据包名选择应用，再点击资源泄漏（Resource Leak）即可查看该类故障相关数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/F7xhOfb4SJat2B3TxNJbAQ/zh-cn_image_0000002800525318.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=B819BD0B6A4CB2238260CCEAD8501CBE40C119313355BC0D511D87DC0A7E79A4 "单击放大")

### 问题分析

**分析证据链**

数据和流程同[根因定位与分析](#section1831731688)流程一致，开发者可查看故障分析与修复建议以排查问题，具体操作步骤如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/fSf0SeXbTTac6FPuGpwzhA/zh-cn_image_0000002800525300.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AF13F29F8B65DC468285FB2E0F403419569B8EFB54ADDEA470B1C2A8983E2EE "单击放大")

**分析现场数据**

数据和流程同[根因定位与分析](#section1831731688)流程一致，具体操作步骤如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/6nmtrnyGRuSCuuVIV7dFig/zh-cn_image_0000002800685260.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=839C49615F5DAD02D76891CD7D5D84BE3EE926AA1087C1A63C0DC8E3F9177303 "单击放大")

