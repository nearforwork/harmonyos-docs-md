# 运维态高效处理应用冻屏

## 概述

应用冻屏是应用性能优化的重要问题，本文介绍在运维态下如何通过应用质量管理（APMS）平台（[业务介绍](https://developer.huawei.com/consumer/cn/doc/doccenter-monitoring/agc-help-apms-introduction-0000002236333914)）对应用冻屏事件进行标准化排查、分析、定位和修复的闭环流程。

## 运维态应用冻屏分析流程

### 标准化排查流程

排查流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/9TtevsSBQkSh5wnzB3B29Q/zh-cn_image_0000002835662665.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=1ED05CD54DBA8303DE0DBB6F08C3CCCCD90BF91BB55EDAF8802BFACB7EF0A965)

**排查步骤**

1. 在APMS平台配置应用冻屏监控告警规则，设置监控时段、频率和触发条件。

2. 通过APMS故障指标、APMS故障分析页面，可筛选冻屏类型问题，查看冻屏趋势、TOP问题列表与TOP耗时函数。

3. 分析故障模块、发生次数、影响设备数等关键信息，定位高优问题。查看问题详情，通过AI分析、证据链、现场数据、采样栈数据，深入分析冻屏原因。

4. 根据修复建议优化代码，并验证修复效果，形成闭环。

### 指标监控与关键信息提取

**1、应用冻屏监控信息详情**

在故障分析页面中，开发者可查看应用的TOP问题列表，结合业务对问题进行描述，标记优先级与问题状态，优先处理未修复的高优先级问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/4o9ayUb_RzeYSHiVtwQ2SQ/zh-cn_image_0000002835942667.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=438759AF575275F546C133A5A6E3EF425E6636AB1064CBB99723454CBE3C15D4)

页面也展示应用的TOP耗时函数，开发者可重点关注问题高发的函数并结合业务优先级进行修改优化。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/Utru7wPPT1SjPlPo69OQ3Q/zh-cn_image_0000002807502674.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCFB062A268AAA0D42D4936EBD1C3708443FF92E266B5E4DEB94A5A1ABDD76FB)

**2、关键指标说明**

* 故障模块：发生冻屏的模块或组件，用于定位问题范围。

* 发生次数（占比）：冻屏问题发生的频率，帮助判断问题严重程度。

* 影响设备数（占比）：受影响的设备数量，评估问题影响面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/H775ci47TVqtSpc8eMA6Cg/zh-cn_image_0000002807782666.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=6060CCE6F69F2FE11037BD6DCC1EABF458DDB2001255B60ECEC34CA11F77D994)

**3、关键信息提取**

开发者在分析卡死问题时，需要重点关注问题详情页的以下信息：

* 卡死趋势图表

  在问题详情页下钻分析可设置筛选条件，查看冻屏在不同时间、不同版本、不同设备维度的发生频率。例如，某次版本更新后该类卡死量激增，通常表明新引入的问题。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/oT5tr-ThQIm0YcdRUmKRxQ/zh-cn_image_0000002835662667.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB65F7E5EFF9CCE6BFECB3E4B3F8A2C174746026846F98AE0A71BAE0A0DA6764)
* 环境上下文

  包括设备信息、系统版本、应用版本、前后台状态等，帮助判断卡死发生的具体环境。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/5cUm_JMfQmCw0TrCqLJ1lA/zh-cn_image_0000002835942669.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A451DEA1E3CDBF83240B6D46523A06D957A5FAD7B4A67531B2285FFF8025AEB)
* 证据链

  证据链可查看堆栈信息，问题堆栈会有红色高亮显示，可查看问题发生的业务代码位置。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/1XS1PE-EQFmF0_Ht_2OvFg/zh-cn_image_0000002807502676.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=85F36AC203545546530499B1B35420DEEFEE7ACBAD380F2F768B86C8A54C485E)

## APMS平台应用冻屏问题分析案例

### APMS 故障预警

可以在故障预警平台的告警规则页面创建告警。根据实际的业务情况，选择合适监控时段、监控频率、告警触发条件等，应用冻屏的指标类型是属于APP_FREEZE。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/qljMroaaSTm6zxC-zDzr8Q/zh-cn_image_0000002807782668.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DDF79A7DF56B076E591693281347484F424FA7F7C4C7933E826203B384EF682)

配置告警规则后，当应用触发冻屏事件，设备会上报故障信息。系统会开始收集后台数据，当满足告警触发条件后，会触发预警。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/Lta_Nd8OTkuVxDYOaM7t8w/zh-cn_image_0000002835662669.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D4BD6154F0AE146D3FB586813E89C17045336287C0CDEB40950F7E459829895)

收到预警后，可以点击查看进入故障指标页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/_fgOBebkRSqPk75VZoChKg/zh-cn_image_0000002835942671.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=94D01CA377A0207646E0FF85506A5193138F894508014155C4AF2CB128CE3117)

页面包含趋势分析、维度分布和问题列表。开发者可在界面上设置不同的筛选条件，对冻屏问题进行个性化分析。点击TOP问题列表中的"查看"，可进入详情页查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/AyiRIX69Q-yrFuwlL6ep7A/zh-cn_image_0000002807502678.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=F619C890938BE6A9B3EDD7E08494598B70CEB7F36D9EFC8324D3E6D5C676A342)

开发者也可以直接点击故障分析页面，经过条件筛选后可查看具体的TOP问题列表，点击查看可进入问题详情页进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/orZt1O2PS8mzyY70TL0qOA/zh-cn_image_0000002807782670.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF7C03C70F41DF625A997C14EE48082E9528A9A391E95A0AD6BA95F22B41DC45)

### 问题查看与聚类

**聚类规则说明**

平台根据以下规则进行问题聚类：

* 相同特征ID：将具有相同特征ID的问题聚合在一起。

* 相同函数名：同一函数发生的冻屏问题会被聚合在一起。

**TOP问题查看**

进入故障分析界面，筛选卡死问题范围：

在界面可以设置不同的筛选条件对卡死问题进行个性化分析。筛选条件设置完成后点击"查询"，即可查看指定时间范围和条件下的三类指标数据的变化趋势，包括冻屏率、冻屏次数、冻屏设备数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/fgXlde-GR_qxKYf0M-nYvA/zh-cn_image_0000002835662671.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC0E0F3F4A6413AD0724DF20F7ECB457F1FBA970B9AB41684C07DF558F56DF72)

**TOP根因聚类**

完成筛选后，开发者可进一步查看TOP问题列表，在问题列表中，每个问题都是同一类问题的汇总。APMS平台会将具有相同特征ID的问题聚合成一条记录，并按照发生次数进行排序，开发者可高优处理TOP问题。点击"查看"进入问题详情页，近一步查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/pLG8HzYjTe2EfEIjwUkZ3g/zh-cn_image_0000002835942673.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=636FA0FE34C06BCFC7F73D61A5447FF7C1DE77FCCAA19F2E6832F87931C9D9BF)

开发者也可以查看TOP耗时函数，APMS会根据函数名，将相同函数发生的问题聚类成一个记录，并按照故障出现次数进行排序，开发者可根据函数名排查自己的业务逻辑。点击"查看"进入问题详情页，近一步查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/Ll0bm0FIR2-u4vqX1v22dg/zh-cn_image_0000002807502680.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=817B84387E45B4093813176DA9F30DD7600CFA15FAE41125C945FF56D36CC936)

### 根因定位与分析

**基础定位信息**

点击应用冻屏信息详情列表某个问题进入详情页后，APMS将提供以下核心分析信息，帮助开发者定位根因。

* 问题概要 **：** 展示问题的核心身份信息，包括问题特征ID、故障原因、故障模块，帮助开发者快速判断卡死的基本属性。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/Rj44XmPCTAWyvL5CE7ammw/zh-cn_image_0000002807782672.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=64502A4FFF795AE0B2CF1DC3B1E940AC7DBA1303C867F84337B05580163D0799)
* 聚类数据：基于堆栈关键行和过滤条件，筛选同类故障并进行聚类，从而帮助开发者评估问题的影响范围与严重程度。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/EULNCktuSkagCgQBuWSM6w/zh-cn_image_0000002835662673.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=4520D0EE3E2DF7533451BAA03B54D82D1CA0BFE97C05DC7D6160475CF2475C7E)
* 分析报告：提供问题发生时的完整上下文，包括环境信息（设备型号、系统版本、ROM 版本、前后台状态等）、堆栈信息、日志文件，并基于分析结果给出修复建议，辅助开发者高效完成问题排查与闭环。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/4pIx00ldQhWXULKUpgmajw/zh-cn_image_0000002835942675.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D92972833F1F5559207CD8245A0CDC199DF0839AE8DA261113518C57531C826)
* 故障详情：可根据平台解析出的故障原因，参照修复建议定位代码问题，完成问题修复与验证。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/3ykkdN6NTzOCM_PFGCkNUw/zh-cn_image_0000002807502682.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=516BC0CB1EB16D33F1400C59915279DE944CC4306A0BC7824F53BD1E20CB32EE)
* 证据链：证据链会展示问题发生的堆栈并标出故障处，同时会说明问题根因的判断依据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/qUKzgUcuSfi0hhMtXjMhOQ/zh-cn_image_0000002807782674.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DF856BCC084B1FD1407776A53E9FE9B2D62A7C459FA205DD9F77148F9C5FBAD)
* 现场数据：现场数据为开发者提供冻屏时刻的完整运行上下文（包含堆栈信息、页面导航轨迹、CPU信息、内存信息与热档位等），便于精准还原用户操作路径与触发场景。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/YLmWrP-OTMens4XublvTsA/zh-cn_image_0000002835662675.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB6C0F46A7672913D436A1E6D1F7504221DCAE94049E30A186F50DD9D2645452)
* 采样栈还原堆栈：通过上传SourceMap或.so符号表文件，可将混淆后的堆栈地址还原为可读的代码行号与函数名。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/HbC_XD7VQ1qOelYLo8JRUQ/zh-cn_image_0000002835942677.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D146B7B03E4C45DADC3DBE64B4C19D2EDAE8C21040FB1BEDA3D834D1B3B680C)

**下钻分析**

下钻分析的核心逻辑是：从一个汇总的指标或表象问题出发，将其拆分为多个组成部分，然后挑出最关键的线索继续向下拆分。重复这一过程，直至定位到具体的根因。平台会根据聚类id或pathname（函数/so路径名称）进行聚类并筛选TOP应用版本，系统版本以及设备型号。开发者可根据此重点关注问题高发的版本及设备，更精确的定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/pjasNeHrQ1GVpo5qzC8-jg/zh-cn_image_0000002807502684.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=776A0F7A6501EABFC7C328424AAD868B48A1501803EA871B94D6B2F233A4E0F6)

**AI分析**

平台提供了AI分析日志的功能，会解析问题堆栈，并给出问题根因以及修复建议，协助开发者处理问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/RQ48Gs-9RZO1fMMS_c9QdQ/zh-cn_image_0000002807782676.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=700533A9F1EB9F542D1C50403DB87AE03EAC04A3914C6FFE5EC9570FFEF3FB57)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/O7TELvr2Qu2YXL05fiMsIg/zh-cn_image_0000002835662677.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=033A461148C5B0EEB6DB5FAB8836D71271B1A58F3C769F5124ED664C53540242)

### 修复建议与问题闭环

**修复建议**

故障详情页面会给到修复建议，开发者可以通过给出的建议优化代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/OCJh9yzRTBu6yEFXRqKA5g/zh-cn_image_0000002835942679.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B3D9490F5FEEA6E04845E2BFFC23403A388D01306C651CA62F333E8518D3375)

**问题闭环**

1. 修改问题之后，可以在分析页面的问题列表中，将对应的问题处标记已修复，并关注新版本的冻屏数据。

2. 对比修复前后的问题发生率，确认修复是否有效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/FgrrfyCFSRSrIi3IJ69dOg/zh-cn_image_0000002807502686.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE56915C886B450EEC23C1F2742B2E9A50D643E289843D59D3E26F1EB6B9B7AA)

**故障模式库**

故障模式库中会收录常见的应用冻屏事件，针对不同的冻屏事件提供最佳实践和修复方案，并且还会提供案例库、收录冻屏问题案例和解决过程。开发者可以根据故障匹配到对应的案例，更方便高效的优化问题。

## 基于Operation Analyzer平台分析

Operation Analyzer平台是指DevEco Studio的Operation Analyzer插件。在DevEco Studio上可以通过此插件查看到应用对应的故障数据，数据和APMS平台上一致。

### Operation Analyzer平台入口

打开DevEco Studio后，在左侧可看到Operation Analyzer图标，点击后选择应用，再点击应用冻屏即可查看该类故障数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/MpCBAjgaRreoSxw_PjCa_w/zh-cn_image_0000002807782678.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC726604E44AD886887EEA8FCF031B4A3B1CF14DE23E3F92AAE34AC3465AEC72)

如果左侧没有出现Operation Analyzer平台图标，也可通过上方导航栏的视图窗口进入。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/lUwzss9lRTuDjjvIF95VhA/zh-cn_image_0000002835662679.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CC514DFABC1BFA8FE4F9416ABEE09703649FE0A4C0DFF89E8C1B59F0FF99491)

### 问题分析

**Operation Analyzer平台问题查看**

开发者可自定义筛选条件筛选需要查看的问题，可点击功能列表下具体的问题进一步查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/Qd3e8-DYSJiw9bE65AS4DA/zh-cn_image_0000002835942681.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA9384CBB4B56EDA9C7612341F9AFEF16AE44A7C7BB8F2FA86E63CD5C27DDFC7)

开发者也可以点击耗时函数列表，然后点击具体的耗时函数，进一步查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/8a6eQG_aSaCTz9Ps3zhCjg/zh-cn_image_0000002807502688.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=00EF7A08B2A1345708922742E434255536EFBC301564FC7190CB67D1A59ECCCF)

**Operation Analyzer平台问题详情**

平台的问题详情页同APMS平台功能相同，开发者可查看故障分析与修复建议排查问题。如果修复建议不能支撑解决问题，可近一步查看证据链、现场数据、采样栈日志进行具体分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/ZeZDFDicQ1-3xuRVxhHQNA/zh-cn_image_0000002807782680.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FD3A51CA84A2E979705DCB1A860DBDD0DEDCB642EC83398B7718C2D1964396C)

开发者也可以查看问题分布图表，定位问题高发的应用版本、设备型号与系统版本，辅助进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/TAmhE8oeT4qHGzR4DZF8Dw/zh-cn_image_0000002835662681.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=81A2624C277535AEA84F2CCBA282F8EE22040A9F6CFC81ED56FB87765F0B3F3F)

**Operation Analyzer关联离线符号表**

Operation Analyzer平台提供了堆栈还原的能力，可以通过上传符号表（.so/.map/.json文件）完成堆栈还原，辅助分析问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/_bhNl08MTbmXpIk679WPcw/zh-cn_image_0000002835942683.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=1AB19D2DBF139DE2623F7E2EE0BFF41C182E2CB8009E9A122CB06F3CF9036817)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/CGxHhYF_QtG4rcuNvTpaTw/zh-cn_image_0000002807502690.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AB781F4070BA6A48B7D824572B06A9189BBEF107DA9C0DAD413A751CFCE0294)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/8TjfLq1DSz2TXjR8DasVaQ/zh-cn_image_0000002807782682.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D64C2DB757F3ABCC64255D352FE416DA1EDE9EC5F0DC6E1493AB0962177EEF4)

**Operation Analyzer关联代码**

堆栈还原后，Operation Analyzer平台可将故障处与项目代码相关联。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/lLH5vdYbQzOUNjgwRAVXYA/zh-cn_image_0000002835662683.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=A65C3B33120EB2F31EF897204C4C7085A4C33F9073B93747F0E2B066AF026C0C)

点击故障处可跳转到源码中对应的代码行，可辅助开发者更高效的定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/rS_OY-eoS720vgp8leA_kQ/zh-cn_image_0000002835942685.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=96467504F3B1E7F9A977A48A95B2F2F8D6079DF04082C0313E9416981A72F226)

### 问题修复

Operation Analyzer平台会给出故障分析与修复建议，开发者可根据修复建议修复问题代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/oaqRoa_7TyegLwPHafDggA/zh-cn_image_0000002807502692.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C92321707A2E478B3C30CC942D0C93E4DE2B26DED84106711CC2368B861A0FE)

