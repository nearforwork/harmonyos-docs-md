# 运维态高效处理应用冻屏

## 概述

应用冻屏是应用性能优化的重要问题，本文介绍在运维态下如何通过应用质量管理（APMS）平台（[业务介绍](https://developer.huawei.com/consumer/cn/doc/doccenter-monitoring/agc-help-apms-introduction-0000002236333914)）对应用冻屏事件进行标准化排查、分析、定位和修复的闭环流程。

## 运维态应用冻屏分析流程

### 标准化排查流程

排查流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/CQdY958mS6mWiAhAWK6WGg/zh-cn_image_0000002829086063.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1C8B283D0568E6008EA13A5935CFAF5E89F6E3C0ABBB3C49440A1BFB7BC6D4E "单击放大")

**排查步骤**

1. 在APMS平台配置应用冻屏监控告警规则，设置监控时段、频率和触发条件。
2. 通过APMS故障指标、APMS故障分析页面，可筛选冻屏类型问题，查看冻屏趋势、TOP问题列表与TOP耗时函数。
3. 分析故障模块、发生次数、影响设备数等关键信息，定位高优问题。查看问题详情，通过AI分析、证据链、现场数据、采样栈数据，深入分析冻屏原因。
4. 根据修复建议优化代码，并验证修复效果，形成闭环。

### 指标监控与关键信息提取

**1、应用冻屏监控信息详情**

在故障分析页面中，开发者可查看应用的TOP问题列表，结合业务对问题进行描述，标记优先级与问题状态，优先处理未修复的高优先级问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/VU5fF0ZvS4mALF69Xx94Fw/zh-cn_image_0000002800526176.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2D53BF6202BEF2EA8E2CF8CB8C758D12848A97447E26F247BC9A3C54AD36D3A "单击放大")

页面也展示应用的TOP耗时函数，开发者可重点关注问题高发的函数并结合业务优先级进行修改优化。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/hkbkWdBXQ9Wx-1UsPHGkBg/zh-cn_image_0000002829086081.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE9EFA3B0F7F549EB977B4773A4ED61BF39BD0A26ACB0B797BF1D989BCDE0191 "单击放大")

**2、关键指标说明**

* 故障模块：发生冻屏的模块或组件，用于定位问题范围。
* 发生次数（占比）：冻屏问题发生的频率，帮助判断问题严重程度。
* 影响设备数（占比）：受影响的设备数量，评估问题影响面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/ztplE5p7R3iGE4PdDgf-8w/zh-cn_image_0000002800686132.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AFCA72C5BE94E4D7B160337F54A14E79B96E8BD65A98E2D1C756D7A47256B39 "单击放大")

**3、关键信息提取**

开发者在分析冻屏问题时，需要重点关注问题详情页的以下信息：

* 冻屏趋势图表 在问题详情页下钻分析可设置筛选条件，查看冻屏在不同时间、不同版本、不同设备维度的发生频率。例如，某次版本更新后该类冻屏量激增，通常表明新引入的问题。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/NJPnad_4TKGrnHKoww3Atg/zh-cn_image_0000002829206003.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=17D13A5E8496A8A5CA602442306A62AE7E103782030431D7BF38DD0BB9D97A92 "单击放大")
* 环境上下文 包括设备信息、系统版本、应用版本、前后台状态等，帮助判断冻屏发生的具体环境。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/BRYkBlxeT66EyhcChdNvpQ/zh-cn_image_0000002800526180.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=49CB2C74FDD12A33D7B87B19CE4EE1F9074918E49906E2755CF7F7BC3088471B "单击放大")
* 证据链 证据链可查看堆栈信息，问题堆栈会有红色高亮显示，可查看问题发生的业务代码位置。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/RWW3pUyMRtCTDld3Sh7Djw/zh-cn_image_0000002800686152.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC19D8E6D72D6979960F6D98DD9EBB3254BB4DBB7EA5457D642BBF0C881601CB "单击放大")

## APMS平台应用冻屏问题分析案例

### APMS故障预警

可以在故障预警平台的告警规则页面创建告警。根据实际的业务情况，选择合适监控时段、监控频率、告警触发条件等，应用冻屏的指标类型是属于APP_FREEZE。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/6Mga4GslQp-9gscO4iXPWw/zh-cn_image_0000002800526186.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=22B12223E10D58A0F66DB1DD5518B52A62C49E102FDEA98C54F6EA6F1AECB3D9 "单击放大")

配置告警规则后，当应用触发冻屏事件，设备会上报故障信息。系统会开始收集后台数据，当满足告警触发条件后，会触发预警。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/aOSNYf8cT42jefzJ4N8IOg/zh-cn_image_0000002829086065.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=F235A255961476C38F0077BB4461766772C35BF6B961FC5E006D1F563F39C2A8 "单击放大")

收到预警后，可以点击查看进入故障指标页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/Aqv0iTePRsizOR8daSiO5w/zh-cn_image_0000002800686124.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=D179D5DAE08B1F905EEFB04DEE865343495F05A58445BECF5E61F23DCC9F27EA "单击放大")

页面包含趋势分析、维度分布和问题列表。开发者可在界面上设置不同的筛选条件，对冻屏问题进行个性化分析。点击TOP问题列表中的"查看"，可进入详情页查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/-T_-7dQ1S3u2jZmCljcPjQ/zh-cn_image_0000002800526190.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=2624D37E3ACB465D5DDC644C535B513B9CB7E766593AB26207B4912AAFB8A123 "单击放大")

开发者也可以直接点击故障分析页面，经过条件筛选后可查看具体的TOP问题列表，点击查看可进入问题详情页进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/QBbWtViJSNmuAA0bDV6Qtw/zh-cn_image_0000002800686150.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D391E9528E9675E9F2C865CB65CE773234BCA3B2791D9E70D36A4230C528439 "单击放大")

### 问题查看与聚类

**聚类规则说明**

平台根据以下规则进行问题聚类：

* 相同特征ID：将具有相同特征ID的问题聚合在一起。
* 相同函数名：同一函数发生的冻屏问题会被聚合在一起。

**TOP问题查看**

进入故障分析界面，筛选冻屏问题范围：

在界面可以设置不同的筛选条件对冻屏问题进行个性化分析。筛选条件设置完成后点击"查询"，即可查看指定时间范围和条件下的三类指标数据的变化趋势，包括冻屏率、冻屏次数、冻屏设备数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/c0M5GzW-TB2NEMui9vPCpQ/zh-cn_image_0000002800686146.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=940303829F15B452C3DDDE7A7EF736F2D1ED9B07DC64A6C6574C44F37630237E "单击放大")

**TOP根因聚类**

完成筛选后，开发者可进一步查看TOP问题列表，在问题列表中，每个问题都是同一类问题的汇总。APMS平台会将具有相同特征ID的问题聚合成一条记录，并按照发生次数进行排序，开发者可高优处理TOP问题。点击"查看"进入问题详情页，进一步查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/-Z92BYDkSrGYbTp3ttxmWQ/zh-cn_image_0000002829086053.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAB85176D7DDA5249351B03EF48EE0BCF74FA6FE4475360913C05F4027A6E672 "单击放大")

开发者也可以查看TOP耗时函数，APMS会根据函数名，将相同函数发生的问题聚类成一个记录，并按照故障出现次数进行排序，开发者可根据函数名排查自己的业务逻辑。点击"查看"进入问题详情页，进一步查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/pJh35dRMQ6yrpomfEq7gug/zh-cn_image_0000002829206001.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1F2E8C6F3EFD878AFB306A82F2451E60E13D433C88CA6BD64B8522506C5624B "单击放大")

### 根因定位与分析

**基础定位信息**

点击应用冻屏信息详情列表某个问题进入详情页后，APMS将提供以下核心分析信息，帮助开发者定位根因。

* 问题概要：展示问题的核心身份信息，包括问题特征ID、故障原因、故障模块，帮助开发者快速判断冻屏的基本属性。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/pwvUPq5YR5mDah9Nflmojg/zh-cn_image_0000002800526202.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=0333089025C6A9236D4148574ED3262E1A836B28A75342A2C84E74A0C9494090 "单击放大")

* 聚类数据：基于堆栈关键行和过滤条件，筛选同类故障并进行聚类，从而帮助开发者评估问题的影响范围与严重程度。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/PQv8zFeNQgSyFU6EGPCehw/zh-cn_image_0000002829206015.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=5702680D9A0083F18B4C55515328CEE72F00C8B58E1618938CE92B9F6B70A4F1 "单击放大")

* 分析报告：提供问题发生时的完整上下文，包括环境信息（设备型号、系统版本、ROM 版本、前后台状态等）、堆栈信息、日志文件，并基于分析结果给出修复建议，辅助开发者高效完成问题排查与闭环。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/48q6vZFsTBSe-TK3sGnZsw/zh-cn_image_0000002800526200.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=78289B03ED861861D32A76B8BC5EBC6BD5E1832194B62465F9048248E9E6688A "单击放大")

* 故障详情：可根据平台解析出的故障原因，参照修复建议定位代码问题，完成问题修复与验证。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/O5GF3ZCMRAyyoGmcLE1wOg/zh-cn_image_0000002800526188.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=75C4C9BD33E45B721355323A96BFEB0DFBF06F3C9627182BD17949A5CECC9E3A "单击放大")

* 证据链：证据链会展示问题发生的堆栈并标出故障处，同时会说明问题根因的判断依据。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/Hz58LZPqT7eHMWeMYS7s_Q/zh-cn_image_0000002800526204.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EA7B266010A6A923003E4EF6D15D6FDC9ACA0F420CDB39A32409C79C86E67CB "单击放大")

* 现场数据：现场数据为开发者提供冻屏时刻的完整运行上下文（包含堆栈信息、页面导航轨迹、CPU信息、内存信息与热档位等），便于精准还原用户操作路径与触发场景。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/00XPQQdZTMyFyIf5jbm6Ig/zh-cn_image_0000002800686160.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A207D4E7D0393E63FE2986CA238CD9E726A716C2BDDFE496ECA972C2BD1A5E2 "单击放大")

* 采样栈还原堆栈：通过上传SourceMap或.so符号表文件，可将混淆后的堆栈地址还原为可读的代码行号与函数名。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/VmJMvePPS9u4xSWl3JVZyQ/zh-cn_image_0000002829086067.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=714B1A61C413C28ACBFE45891F5496B861128A5ACD168493F3AA07D9CCD52CB5 "单击放大")

**下钻分析**

下钻分析的核心逻辑是：从一个汇总的指标或表象问题出发，将其拆分为多个组成部分，然后挑出最关键的线索继续向下拆分。重复这一过程，直至定位到具体的根因。平台会根据聚类id或pathname（函数/so路径名称）进行聚类并筛选TOP应用版本、系统版本以及设备型号。开发者可根据此重点关注问题高发的版本及设备，更精确的定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/OKEUt2GBRUOYoCUtQavV2g/zh-cn_image_0000002829205997.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C368929C31845F224A8F15485F7341605CA754C5928FECB00EDF5B5D611B1D7 "单击放大")

**AI分析**

平台提供了AI分析日志的功能，会解析问题堆栈，并给出问题根因以及修复建议，协助开发者处理问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/Rm0NUqMNTk6VhPaPz3fIpQ/zh-cn_image_0000002800526206.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6352C4EE68BCC0C51A32CAAEFDFEFD51258127ADD0EC9A9005881B987360F47 "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/8KMJpvr9RPCUNYYgn4WjAw/zh-cn_image_0000002800526210.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D3EF016B82DCA7D79031FF880C7FDED6B352A61191152A7633E1889CCF4AA70 "单击放大")

### 修复建议与问题闭环

**修复建议**

故障详情页面会给到修复建议，开发者可以通过给出的建议优化代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/EbMto5fBRp-fW5tOQn1bTw/zh-cn_image_0000002800686148.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=47902BC2C8039B7209D503D3FA55DDDE2EFFF4C08E4DE25F945CE9F8B60E7F2A "单击放大")

**问题闭环**

1. 修改问题之后，可以在分析页面的问题列表中，将对应的问题处标记已修复，并关注新版本的冻屏数据。
2. 对比修复前后的问题发生率，确认修复是否有效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/ouqy2wt2Qkigvoc9g-yEvw/zh-cn_image_0000002829205993.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=991A50991DE124B2D25AC55EB1069228ED425D831A398479DEA7DAF8BCD3D9B2 "单击放大")

**故障模式库**

故障模式库中会收录常见的应用冻屏事件，针对不同的冻屏事件提供最佳实践和修复方案，并提供案例库，收录冻屏问题案例和解决过程。开发者可以根据故障匹配到对应的案例，更方便高效的优化问题。

## 基于Operation Analyzer平台分析

Operation Analyzer平台是指DevEco Studio的Operation Analyzer插件。在DevEco Studio上可以通过此插件查看到应用对应的故障数据，数据和APMS平台上一致。

### Operation Analyzer平台入口

打开DevEco Studio后，在左侧可看到Operation Analyzer图标，点击后选择应用，再点击应用冻屏即可查看该类故障数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/1LRGgE_BRMa0pRDD9i5E1A/zh-cn_image_0000002800526174.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF5BAAC0A27D814EFAF7E2DE55CA1185EFDAB4FCD5416995CCE02D8A609AFD46 "单击放大")

如果左侧没有出现Operation Analyzer平台图标，也可通过上方导航栏的视图窗口进入。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/iKaqXzcRScqNTHQzWJ7Z0g/zh-cn_image_0000002800686164.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD7F7DCA32EADAA276A8B87C6E5599CED8DEBDEFC634650C98B951FCB91E18B3 "单击放大")

### 问题分析

**Operation Analyzer平台问题查看**

开发者可自定义筛选条件来筛选需要查看的问题，可点击功能列表下具体的问题进一步查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/NoMNlIS8TeSyrNLIu9IFMg/zh-cn_image_0000002800686154.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=A87280D1D9EC04EA473FEB17CF2BB0D5B3C2D109320AD413395CDF1762DC7218 "单击放大")

开发者也可以点击耗时函数列表，然后点击具体的耗时函数，进一步查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/4kP4gkG9RS6qJ4MqgpbSTg/zh-cn_image_0000002800526208.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=06EDB9DDFC3235DADA8306F064D34E16E5ECDED1707C9A10C90DD209CFA61C71 "单击放大")

**Operation Analyzer平台问题详情**

平台的问题详情页同APMS平台功能相同，开发者可查看故障分析与修复建议排查问题。如果修复建议不能支撑解决问题，可进一步查看证据链、现场数据、采样栈日志进行具体分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/UjJNRV0rSbmfRvmqd5cqtA/zh-cn_image_0000002829205985.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=819C9B52EE67516DBCC5BDC0647C4A65C17A7B3C6C626409051B2961AEDB9918 "单击放大")

开发者也可以查看问题分布图表，定位问题高发的应用版本、设备型号与系统版本，辅助进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/iaeFIoVpRBGV3D5ooglMjQ/zh-cn_image_0000002800526194.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CDDB47872BDEEE5642F451ECDD677C7DAEA68B821DB7ABD5C932AE62D3A0E23 "单击放大")

**Operation Analyzer关联离线符号表**

Operation Analyzer平台提供了堆栈还原的能力，可以通过上传符号表（.so/.map/.json文件）完成堆栈还原，辅助分析问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/dEvrgfAfQVSdcSx7umCFEA/zh-cn_image_0000002829206021.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=86B519F13FD62FC41AABA0950779BACF547A69FE1335676F769D81F5C03C3AF5 "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/hlJxrUqQRn-Ie-BQ57cc9A/zh-cn_image_0000002829206017.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=02E1A6A7E6574AC6933DF49D2A8761791110FAD0ECD2E8D5900A069BA560330A "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/cp7aqh5gTCWrgF21JlKwpA/zh-cn_image_0000002829086047.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=F58B9959B53160477EA9B16720DFF88800643D79986CEB08DA2BA874038A972E "单击放大")

**Operation Analyzer关联代码**

堆栈还原后，Operation Analyzer平台可将故障处与项目代码相关联。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/jSi2SyxdTr-wKbE-qvGnNw/zh-cn_image_0000002800526192.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=56CB9EBC28D68339328D63D7F8F333D7CC06B2E749599B5F146A0538A91A806F "单击放大")

点击故障处可跳转到源码中对应的代码行，可辅助开发者更高效的定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/TlWPw8h-REORvhCypc5L-A/zh-cn_image_0000002829205987.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=882804EFB6D9A3A1F5872C6A6E1E5B05A8E19028167A7398BF329B4C1FB06BEC "单击放大")

### 问题修复

Operation Analyzer平台会给出故障分析与修复建议，开发者可根据修复建议修复问题代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/6fQ_m6f7TdWHoTH9DTT9TQ/zh-cn_image_0000002829086073.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=E01C6C333A67EB9B279A8AEC8431B4C842F2E19323CA7324EC9B27D3DFCD0871 "单击放大")

