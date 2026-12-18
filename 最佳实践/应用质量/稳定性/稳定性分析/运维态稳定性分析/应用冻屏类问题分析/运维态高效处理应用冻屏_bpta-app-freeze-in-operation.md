# 运维态高效处理应用冻屏

## 概述

应用冻屏是应用性能优化的重要问题，本文介绍在运维态下如何通过应用质量管理（APMS）平台（[业务介绍](https://developer.huawei.com/consumer/cn/doc/doccenter-monitoring/agc-help-apms-introduction-0000002236333914)）对应用冻屏事件进行标准化排查、分析、定位和修复的闭环流程。

## 运维态应用冻屏分析流程

### 标准化排查流程

排查流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/P3hj7wtNTxm-3Xu8Am8xlQ/zh-cn_image_0000002810551816.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E2BE1B7EAF5A118A2E3DD7F1A88AFC1A5F7B4156E129D774E9B923DAD854AD4)

**排查步骤**

1. 在APMS平台配置应用冻屏监控告警规则，设置监控时段、频率和触发条件。

2. 通过APMS故障指标、APMS故障分析页面，可筛选冻屏类型问题，查看冻屏趋势、TOP问题列表与TOP耗时函数。

3. 分析故障模块、发生次数、影响设备数等关键信息，定位高优问题。查看问题详情，通过AI分析、证据链、现场数据、采样栈数据，深入分析冻屏原因。

4. 根据修复建议优化代码，并验证修复效果，形成闭环。

### 指标监控与关键信息提取

**1、应用冻屏监控信息详情**

在故障分析页面中，开发者可查看应用的TOP问题列表，结合业务对问题进行描述，标记优先级与问题状态，优先处理未修复的高优先级问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/O24MautyRYmOpBEDcqGtrw/zh-cn_image_0000002838671781.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=86F3EB722C40548433F38D92CCBBE2B4349B285972BB0A010F53B3DADAFFDBF6)

页面也展示应用的TOP耗时函数，开发者可重点关注问题高发的函数并结合业务优先级进行修改优化。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/F8kppW5tRA-rDX2tntk95Q/zh-cn_image_0000002810391808.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD405B6133E86ADBB59EAD2769AEDCE18F91789E703693A0ABEA1898C9973B97)

**2、关键指标说明**

* 故障模块：发生冻屏的模块或组件，用于定位问题范围。

* 发生次数（占比）：冻屏问题发生的频率，帮助判断问题严重程度。

* 影响设备数（占比）：受影响的设备数量，评估问题影响面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/7CUD6aV2QSu0WTVhgcceIQ/zh-cn_image_0000002838671759.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CE3D1B56241225412A3DB402E943D26CABA8AAB8CE500B33722A9CC381DC590)

**3、关键信息提取**

开发者在分析卡死问题时，需要重点关注问题详情页的以下信息：

* 卡死趋势图表

  在问题详情页下钻分析可设置筛选条件，查看冻屏在不同时间、不同版本、不同设备维度的发生频率。例如，某次版本更新后该类卡死量激增，通常表明新引入的问题。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/osSZeGmMQC2-6gW-tSAC3w/zh-cn_image_0000002810391810.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=3967164E4562D152893CB25B95D03A4C57338B66ECC24A9C91C1BDF95BA5366A)
* 环境上下文

  包括设备信息、系统版本、应用版本、前后台状态等，帮助判断卡死发生的具体环境。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/xCKYEZXKTxOs_dBW5j-E0Q/zh-cn_image_0000002838551759.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=63FE0CC258A22F1A92B38B4F8E60A72C11436B9314B231CD8CE8DB738B0910A1)
* 证据链

  证据链可查看堆栈信息，问题堆栈会有红色高亮显示，可查看问题发生的业务代码位置。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/j351T4jvQcWu1I6R48BLPA/zh-cn_image_0000002838551743.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=0704006437BDA7CA04C2B54522F23C20CFF181BA5A112C9DC740E123280103E0)

## APMS平台应用冻屏问题分析案例

### APMS 故障预警

可以在故障预警平台的告警规则页面创建告警。根据实际的业务情况，选择合适监控时段、监控频率、告警触发条件等，应用冻屏的指标类型是属于APP_FREEZE。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/0EvmIQ3RSsarULujdn4N4Q/zh-cn_image_0000002838551739.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DC52C5C79A550AED847E1F2849F1AD5DC66326FAE2F4384E3114B4B951202B3)

配置告警规则后，当应用触发冻屏事件，设备会上报故障信息。系统会开始收集后台数据，当满足告警触发条件后，会触发预警。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/WOLTh42wQ1C_QBgYqs_Sfw/zh-cn_image_0000002838671749.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=B824D8DED98043158199F7F53F4E4E00471CA9273A1D663518207961875DECCD)

收到预警后，可以点击查看进入故障指标页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/vblOJR3jSF-PedUXznJl6w/zh-cn_image_0000002838671763.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7AC48ED8538D5362EBB74BB85F19F855A427C16FCE0EAA839D23F2C83213746)

页面包含趋势分析、维度分布和问题列表。开发者可在界面上设置不同的筛选条件，对冻屏问题进行个性化分析。点击TOP问题列表中的"查看"，可进入详情页查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/P1Z2z0oFT8KQu7txphNXmQ/zh-cn_image_0000002810391814.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=33EDAC4C73937E897AC9F0C643A74E861622BAE425663FDCB03B87C59CAC6816)

开发者也可以直接点击故障分析页面，经过条件筛选后可查看具体的TOP问题列表，点击查看可进入问题详情页进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/oFBsXwgHTL-3TY6bKrF-6Q/zh-cn_image_0000002810391822.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=D73513C816464EC0911B581357D33B91E7B2B31B8A92905CB4E210C61210ED1E)

### 问题查看与聚类

**聚类规则说明**

平台根据以下规则进行问题聚类：

* 相同特征ID：将具有相同特征ID的问题聚合在一起。

* 相同函数名：同一函数发生的冻屏问题会被聚合在一起。

**TOP问题查看**

进入故障分析界面，筛选卡死问题范围：

在界面可以设置不同的筛选条件对卡死问题进行个性化分析。筛选条件设置完成后点击"查询"，即可查看指定时间范围和条件下的三类指标数据的变化趋势，包括冻屏率、冻屏次数、冻屏设备数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/pTq9cpE_Qp6A7lMLhlj_xA/zh-cn_image_0000002810551804.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3A96112ECBC541C65BAB12E2A7CF75B151B790BA6706214647101965E0744C3)

**TOP根因聚类**

完成筛选后，开发者可进一步查看TOP问题列表，在问题列表中，每个问题都是同一类问题的汇总。APMS平台会将具有相同特征ID的问题聚合成一条记录，并按照发生次数进行排序，开发者可高优处理TOP问题。点击"查看"进入问题详情页，近一步查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/IEzo83zXQX6d0_WRxrovyQ/zh-cn_image_0000002810391816.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E973830B3B2D139D2E8D522CFACD488A01FF0BD67FC9997C1C57988B14B75B5)

开发者也可以查看TOP耗时函数，APMS会根据函数名，将相同函数发生的问题聚类成一个记录，并按照故障出现次数进行排序，开发者可根据函数名排查自己的业务逻辑。点击"查看"进入问题详情页，近一步查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/LmNM4THtQiukUhonFmkCpg/zh-cn_image_0000002838551727.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=08501C24D142A2509CE5615B445193E5C26C0DA2FFEEEBB9A1EFE568701267C7)

### 根因定位与分析

**基础定位信息**

点击应用冻屏信息详情列表某个问题进入详情页后，APMS将提供以下核心分析信息，帮助开发者定位根因。

* 问题概要 **：** 展示问题的核心身份信息，包括问题特征ID、故障原因、故障模块，帮助开发者快速判断卡死的基本属性。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/lDsFbNfqRhewasQ1KXApjw/zh-cn_image_0000002838551749.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=0989F5F05ECBFDF8ECEEEF67AAE855B1199ABD1E5A035D0AA6C97A856B233774)
* 聚类数据：基于堆栈关键行和过滤条件，筛选同类故障并进行聚类，从而帮助开发者评估问题的影响范围与严重程度。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/eeR_S5vKRY2YUe8HlhoTRw/zh-cn_image_0000002810391832.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB04F6C218FDFFAE8D19AB43DBC9CCEEFF84A12205860FA66DF16E2CF0BC8636)
* 分析报告：提供问题发生时的完整上下文，包括环境信息（设备型号、系统版本、ROM 版本、前后台状态等）、堆栈信息、日志文件，并基于分析结果给出修复建议，辅助开发者高效完成问题排查与闭环。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/ZgHOo8SLTXOecN4NN5Hpwg/zh-cn_image_0000002838671761.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=06FE023B888B79F5E667C0B00943AF1366CA3CFE1AEA2CD46E42A16C2A41113E)
* 故障详情：可根据平台解析出的故障原因，参照修复建议定位代码问题，完成问题修复与验证。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/XNIHT_hOReOzmFbbzLHR6w/zh-cn_image_0000002810391796.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FBA4CDAA39175C51B1A621BCBA8701EEE3B001A132E95F4273FEE005B366B1B)
* 证据链：证据链会展示问题发生的堆栈并标出故障处，同时会说明问题根因的判断依据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/DxeyxYKlTLuvc1I-RYQNLQ/zh-cn_image_0000002838551761.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=83EF8A532658FDEF6B0BEC94EF2BF49965A8A8FE6775FE44018C97FD84B0BCF3)
* 现场数据：现场数据为开发者提供冻屏时刻的完整运行上下文（包含堆栈信息、页面导航轨迹、CPU信息、内存信息与热档位等），便于精准还原用户操作路径与触发场景。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/-YKtMVZhTw2te32YAltvKA/zh-cn_image_0000002838551765.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF578BD825F061D6F05B67168D694D48161C73AE6D267B10CC123B7282C6346E)
* 采样栈还原堆栈：通过上传SourceMap或.so符号表文件，可将混淆后的堆栈地址还原为可读的代码行号与函数名。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/JqAH74UlQVunaJ0EMoUaxg/zh-cn_image_0000002810551824.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D9D7709D47B8F09DB7668124239743BC26FC0B7BFDAE9C7D4C1376AB4E8A1C2)

**下钻分析**

下钻分析的核心逻辑是：从一个汇总的指标或表象问题出发，将其拆分为多个组成部分，然后挑出最关键的线索继续向下拆分。重复这一过程，直至定位到具体的根因。平台会根据聚类id或pathname（函数/so路径名称）进行聚类并筛选TOP应用版本，系统版本以及设备型号。开发者可根据此重点关注问题高发的版本及设备，更精确的定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/oCAf4EFGQ2unmYsivF3RGg/zh-cn_image_0000002838551753.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3D3401F067A63C2A5CBAC26F5021835429B519BDAA78ADB1F3101FBBC792DB0)

**AI分析**

平台提供了AI分析日志的功能，会解析问题堆栈，并给出问题根因以及修复建议，协助开发者处理问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/m_QWyEyEQku2b4Fg6e3gTw/zh-cn_image_0000002838551757.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C335BBE799A086507B3F83359C7025D42BBADC22FFB92A056DCBB770324B972)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/M42Mnz4ES32Y66QB_OYRYg/zh-cn_image_0000002838671769.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=19864941FEE913A5FEB520E36C819513D42276D4685FB36C10801BEC60EF8A3E)

### 修复建议与问题闭环

**修复建议**

故障详情页面会给到修复建议，开发者可以通过给出的建议优化代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/35MGZzzrThSICXnR2vTjfA/zh-cn_image_0000002810391812.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=95FFF1DC8CDA7A1DF8286DA3BD87C438500F9CB1A463ABA05A95ECEDCECA44B4)

**问题闭环**

1. 修改问题之后，可以在分析页面的问题列表中，将对应的问题处标记已修复，并关注新版本的冻屏数据。

2. 对比修复前后的问题发生率，确认修复是否有效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/O9O5qv-rTbixXMxj4hSzRg/zh-cn_image_0000002838551751.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=4131FBC274560D719963844669E732FC8F3FE87D87F1EA459622504518D63919)

**故障模式库**

故障模式库中会收录常见的应用冻屏事件，针对不同的冻屏事件提供最佳实践和修复方案，并且还会提供案例库、收录冻屏问题案例和解决过程。开发者可以根据故障匹配到对应的案例，更方便高效的优化问题。

## 基于Operation Analyzer平台分析

Operation Analyzer平台是指DevEco Studio的Operation Analyzer插件。在DevEco Studio上可以通过此插件查看到应用对应的故障数据，数据和APMS平台上一致。

### Operation Analyzer平台入口

打开DevEco Studio后，在左侧可看到Operation Analyzer图标，点击后选择应用，再点击应用冻屏即可查看该类故障数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/yjfwRvkkTPuFVqHpR-aWKw/zh-cn_image_0000002810391826.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=C26E7D58873316D2F4102F1D1DBB5290E8836E3DD6FE3DBB472E9121A2C32C36)

如果左侧没有出现Operation Analyzer平台图标，也可通过上方导航栏的视图窗口进入。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/9cj1qE-xTPakb_81Z_bU5Q/zh-cn_image_0000002838671773.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0B291F5E4BF125608E7B2F92BDC4C68620703EC6E5287B0678138CD1E41D0D7)

### 问题分析

**Operation Analyzer平台问题查看**

开发者可自定义筛选条件筛选需要查看的问题，可点击功能列表下具体的问题进一步查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/wJnpmPV1ThKKPvEJkIPOrg/zh-cn_image_0000002838551729.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=1273433C1B9FA4B84E89B45830C239B1CFE446EAF822B8690350B2E4E26CA1A0)

开发者也可以点击耗时函数列表，然后点击具体的耗时函数，进一步查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/3RKJqweWQWeIRIRsOJnQPg/zh-cn_image_0000002810391834.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=864E71CD397AEB41EFC268C49614E08AB6382012F5F7CF2019418AC09E5F7C81)

**Operation Analyzer平台问题详情**

平台的问题详情页同APMS平台功能相同，开发者可查看故障分析与修复建议排查问题。如果修复建议不能支撑解决问题，可近一步查看证据链、现场数据、采样栈日志进行具体分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/F5l8s3cnSLmcI006IKhMYg/zh-cn_image_0000002838551733.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5331B131B1CB38BC733E7F2D2E38EAF2FB873C813948BB66E0AAAC5F14C463E)

开发者也可以查看问题分布图表，定位问题高发的应用版本、设备型号与系统版本，辅助进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/rhvWCO7jQBqazP7-Z6QmxQ/zh-cn_image_0000002810551826.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=627C3F50BAC38182891891CBD4F69F36C48BA0A0D179BB0A62B01F34ED305745)

**Operation Analyzer关联离线符号表**

Operation Analyzer平台提供了堆栈还原的能力，可以通过上传符号表（.so/.map/.json文件）完成堆栈还原，辅助分析问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/S3HndlL7RwWHeFwJMseFwQ/zh-cn_image_0000002838671743.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=3306ACF245C776792B72F26AA62CF0338B0DF437CD18A38A850D9F791E12ED6F)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/JrVYqby9SIaRzsvNHStO2Q/zh-cn_image_0000002838671765.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDCCB7F951D60FBB9B4AAC337F2D687FF2090C725F3D30CE95B34F0AE39653AA)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/oFYVt7utSoKJbLhHrXX9ow/zh-cn_image_0000002810551812.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=D078CA7508726C7B26003AD49D31D45AA5D91C44F54EA1EA01E8F60A86B12FFD)

**Operation Analyzer关联代码**

堆栈还原后，Operation Analyzer平台可将故障处与项目代码相关联。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/uicZlF1ASE2-Y1P7z7w1Bg/zh-cn_image_0000002810551822.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=B773A3F8BD2A544B544CBE286912F48816688841FCD7366F00541D8649B2BECA)

点击故障处可跳转到源码中对应的代码行，可辅助开发者更高效的定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/vr1fqMx0QuKPsZETLlYahA/zh-cn_image_0000002838551723.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD569476503A7DF4132F78D4BD144DD3F392DBB585E783E298260A040450EC0C)

### 问题修复

Operation Analyzer平台会给出故障分析与修复建议，开发者可根据修复建议修复问题代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/GBbLTbp2QwmDHDeuM5JGLg/zh-cn_image_0000002810551828.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=9382B8090668ADA5D70E94D4D7E4715654B1B5F60A691197896ED65049F856EA)

