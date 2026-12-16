# 运维态高效处理GPU内核泄漏

## 概述

GPU内核泄漏是常见的泄漏类型，也是应用稳定性优化的重点方向。本文档主要介绍在运维态下通过应用质量管理（APMS）（[业务介绍](https://developer.huawei.com/consumer/cn/doc/doccenter-monitoring/agc-help-apms-introduction-0000002236333914)）进行GPU内核泄漏的监控、分析、定位与修复的完整处理方法。

## 运维态GPU内核泄漏分析流程

### 标准化排查流程

**整体流程图**

整体排查流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/VaObgQ-wS_GQn39RPnVLSg/zh-cn_image_0000002835942771.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAE4382AD90C9317134477B87D808DEEBB8DB0E78C103E7CF9ACA01100D930AE)

**排查步骤**

1. [创建灰度任务](#创建灰度任务)：在端侧集成应用灰度采集功能，通过云端平台发布应用灰度任务，圈选设备开启故障日志精准采集。

2. [APMS 故障预警](#apms-故障预警)：在APMS平台配置内核泄漏监控告警规则，设置监控时段、频率和触发条件。

3. [问题查看与聚类](#问题查看与聚类)：通过APMS故障指标、APMS故障分析页面，可筛选GPU内核泄漏的问题，查看泄漏趋势图与TOP问题列表。

4. [根因定位与分析](#根因定位与分析)：通过分析故障模块、发生次数、影响设备数与最大泄漏数等关键信息，定位高优先级问题。查看问题详情，通过证据链与现场数据，深入分析泄漏原因。

5. [修复建议验证与闭环](#修复建议验证与闭环)：根据修复建议优化代码，并验证修复效果，形成闭环。

具体排查操作步骤可参考：[APMS平台GPU内核泄漏问题分析案例](#apms平台gpu内核泄漏问题分析案例)。

### 指标监控与关键信息提取

**查找内核泄漏关键问题**

进入故障分析页面，单击资源泄漏，在泄漏类型处选择MEMORY_LEAK/GPU_LEAK，单击查询后再单击TOP问题即可查看GPU_LEAK类型的问题数据。开发者可选择问题状态为未解决或者处理中的问题进行处理。同时，开发者应关注如下指标，进一步分析问题。关键指标说明如下：

* 故障模块：发生GPU内核泄漏的模块或组件，用于定位问题范围

* 发生次数（占比）：GPU内核泄漏发生的次数及占比，帮助判断问题出现的概率

* 影响设备数（占比）：受影响的设备数量及占比，评估设备层面的影响

* 最大泄漏数：GPU内核泄漏的内存大小

如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/SpgSIPz0QrG1dytQX95KZA/zh-cn_image_0000002807502778.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DC72F60A69A7227D085A8D62F8D6C74426841D8E92201A8279C15BB895DC8A4)

TOP问题列表根据最大泄漏数进行排序，开发者可单击查看按钮进入故障详情页查看问题的详细信息，进一步分析问题。

**提取故障详情页关键信息**

进入故障详情页后，需要重点关注问题详情页的以下信息：

* 泄漏趋势图表

  进入问题详情页后，单击下钻分析可设置筛选条件查看当前根因的GPU内核泄漏在不同时间、不同版本、不同设备维度的发生频率。例如，某次版本更新后该类泄漏量激增，可以提示新引入的问题。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/KEhFCcFOSgaj2FgFNmTxKg/zh-cn_image_0000002807782770.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3C7FC18596BA7AC00DBD62E1BE5E68BEC684982FE2FEA21A4853AB308DC9C08)
* 分析报告

  分析报告包括设备信息、系统版本、应用版本、ROM版本、前后台状态等，帮助开发者判断GPU内核泄漏发生的具体环境。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/R4nPJUZ1QZOFUaua4jFjVQ/zh-cn_image_0000002835662771.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=B28E8B56E26226D3263315F42825C0A09E0635ED0FB0D9220B218F5CD72EF39B)
* 证据链

  开发者可以通过单击证据链查看主泄漏堆块、主泄漏方法以及分配栈信息，其中疑似泄漏点会高亮标注，帮助快速定位泄漏信息。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/cHBWo4s0TDyjmoF0HnbqYQ/zh-cn_image_0000002835942773.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB6BD13894CBA3634613DC75DBB9C897D275F8B0CAA15A92B90D0CBCD8CAC750)
* 现场数据

  单击现场数据可查看GPU内核泄漏的具体泄漏类型、图片大小、图片数据量以及总泄漏大小。开发者可结合证据链中的堆栈信息，对比图片数据分析泄漏原因，从而定位具体泄漏位置。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/pfzCdkXAQ8KKQHc08dr2PA/zh-cn_image_0000002807502780.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=8728309F6159D8AEC24C6BE72252CB0C3D6172DC40BD6E0BC59293D1744A513A)
* 采样栈还原堆栈

  通过上传.map或.so符号表文件，可将混淆后的堆栈地址还原为可读的代码行号与函数名。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/cVBTSU0gQlKHLZOhMCcJ2w/zh-cn_image_0000002807782772.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=87EAF4FCEA4AF8AD121AD3FF20FF5E8B997CD326A8C72A335A2D302C69BF8399)

## APMS平台GPU内核泄漏问题分析案例

### 创建灰度任务

应用灰度特性是一种运维态功能，用于精准采集故障日志。开发者在端侧集成[应用灰度采集介绍](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hiretrieval-intro)功能后，该应用可参与应用灰度活动。通过云端平台进行[灰度采集](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apms-gray-scale-collect-0000002619401669)，可圈选部分设备开启故障日志精准采集，帮助开发者快速定位故障。

### APMS 故障预警

**1. 配置告警规则**

在故障预警平台的告警规则页面创建告警。根据实际业务情况，选择合适的监控时段、监控频率、告警触发条件等。平台将GPU_LEAK归属到MEMORY_LEAK，因此开发者在配置告警规则时指标类型需要选择MEMORY_LEAK。配置完告警规则后，平台才会触发告警。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/sp3ZrdEMQvK3q5rYru9d2A/zh-cn_image_0000002835662773.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=25253DF800539AEF3192F62035A0DEB6EDF81354CC4529B9890EC19470302E37)

**2. 查看告警**

配置告警规则后，当应用触发MEMORY_LEAK事件后设备会进行上报故障信息。APMS平台会开始收集后台数据，当满足告警触发条件后，会触发预警。收到预警后，单击查看可进入故障指标页面。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/5mDqrDlqSAifGtLcwSyDBw/zh-cn_image_0000002835942775.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=C19D8C499941B67BE8547E39EF0871B9D95E71D827825BFCE7DA2F5B9CA68683)

**3. 查看故障数据**

查看故障数据的方式有两种，分别是通过故障指标页查看故障数据和通过故障分析页查看故障数据。

* 通过故障指标页查看故障数据

  故障指标页面包含了趋势分析、维度分布和TOP问题列表。开发者可以在界面选择GPU_LEAK泄漏类型并设置筛选条件，以过滤出GPU内核泄漏数据，从而进行个性化分析。TOP问题列表根据最大泄漏数进行排序，开发者可结合问题状态筛选需要优先处理的问题。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/qCw5Ym13SIqg95o2IIrRfQ/zh-cn_image_0000002807502782.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B73977E8730ED3FC6CB763F9F17A4E2A9048380DB94B699CA7F670129E4E9EB)
* 通过故障分析页查看故障数据

  开发者也可以直接单击故障分析页面，经过条件筛选后可查看具体的TOP问题列表。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/1mKa2a4USoC34WrBRD6ONg/zh-cn_image_0000002807782774.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=057643CD483A5641B9854374193EBB1E30F3843BEC6493F233D90E8EB47C3B47)

### 问题查看与聚类

**聚类规则说明**

相同特征ID：平台会将GPU内核泄漏的数据根据相同故障模块聚合成一条记录，生成问题特征ID。

**TOP问题查看**

筛选GPU内核泄漏问题范围：在界面可以设置不同的筛选条件对GPU内核泄漏问题进行个性化分析。筛选条件设置完成后单击"查询"，即可查看指定时间范围和条件下的三类指标数据的变化趋势，包括泄漏率、泄漏次数、泄漏设备数。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/OXzG_K7xTM6JL6bGWZ6UOQ/zh-cn_image_0000002835662775.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=9792C83FEDED31D8BFAA09886B53C357DD6D793C31E60DEEA714DC16E272F3BC)

**TOP根因聚类**

完成筛选后，开发者可进一步查看TOP问题列表，在问题列表中，每个问题都是同一类问题的汇总。APMS平台会将具有相同特征ID的问题聚合成一个，并按照发生次数进行排序，开发者可高优先级处理TOP问题。单击"查看"进入问题详情页，进一步查看问题详情。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/7nkVEKqdS82i1LXibuJIWg/zh-cn_image_0000002835942777.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F2571A6F7DD85E5F345412003F65E6DCFB3ADE7628C8B397DC819ABFAC08057)

### 根因定位与分析

单击资源泄漏信息详情列表某个问题进入详情页后，开发者可按照如下步骤定位问题根因。

**基础定位信息分析**

1. 查看问题概要：问题概要会展示问题的核心身份信息，包括问题特征ID、故障原因、故障模块，帮助开发者快速判断GPU内核泄漏的基本属性。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/WkQFBvw9QKmLCkemh30Gbg/zh-cn_image_0000002807502784.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=610D2F1C6391BAC2D938098F7873C32CC355A53CA9A6DD4EA7C756D7888B161E)

1. 查看分析报告：分析报告会提供问题发生时的完整上下文，包括环境信息（设备型号、系统版本、ROM版本、前后台状态等）、堆栈信息、日志文件，并基于分析结果给出修复建议，辅助开发者高效完成问题排查与闭环。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/mGgE59_XRnCjmBKJTtzyQA/zh-cn_image_0000002807782776.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC1C688E08040B092FAE2A1A1CD82D29B0F85F6F26473AF9DFE46983DE709B07)

1. 查看故障详情：开发者可根据平台给出的修复建议定位代码问题，完成问题修复。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/8ppz6ZUIRz-gTQco5fHZqg/zh-cn_image_0000002835662777.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=030A23FF84D27300B6771127169975CC63B2C00544D8FBEC6F83EE58B20A2341)

1. 查看证据链：开发者可以通过证据链查看主泄漏堆块、主泄漏方法以及分配栈信息，其中疑似泄漏点会高亮标注。开发者可结合分配栈中的方法信息定位到业务代码中的泄漏处。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/WsUiTxHDSJCpoEu3oSXatw/zh-cn_image_0000002835942779.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=3028D34B6BD8AF24EE7B3489E39D425D89E3DC6BE73D140E5B6D201163466856)

1. 查看现场数据：现场数据展示了GPU内核泄漏的具体泄漏类型、图片大小、图片数据量以及总泄漏大小。开发者可结合证据链中的堆栈信息，对比图片数据分析泄漏原因，从而定位具体泄漏位置。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/i1NMm6YARb-b2kSUycbxXA/zh-cn_image_0000002807502786.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=A210793EC71F32AC9C3FAE68DD7E3BD01E37790FC96D2A24501620436422E1FE)

1. 查看采样栈信息：通过上传SourceMap或.so符号表文件，可将混淆后的堆栈地址还原为可读的代码行号与函数名。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/hXkijmeMTR-KVvwUGb9_CQ/zh-cn_image_0000002807782778.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A081A4F5112D12DB9277ACD3B37C720B1845FFA5479559526A09BEBD7DF3E8E)

**下钻分析**

下钻分析的核心逻辑是从一个汇总的指标或表象问题出发，将其拆分成多个组成部分。然后筛选出最关键的线索继续向下拆分，不断重复这个过程，直到定位到具体的根因。平台会根据故障特征ID进行聚类并筛选TOP应用版本、系统版本以及设备型号。开发者可根据此重点关注问题高发的版本及设备，更精确地定位问题。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/S0gTOZwxSsyXRrmE4SGtSQ/zh-cn_image_0000002835662779.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F06B2CA18019A9B7EC830A798C3F6A1B583065AB99EEE12FB9BDB8B1DA9DEA1)

### 修复建议验证与闭环

**修复建议**

故障详情页面会给到修复建议，开发者可以通过给出的建议优化代码。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/m74CX-bNRye6CuXxz-N7oQ/zh-cn_image_0000002835942781.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=897F6062A77A5B806D1128D740E212E20104F47232CF3EE6C1C0D1F9F607CB75)

**修复建议与闭环**

1. 修改问题之后，可以在分析页面的问题列表中，将对应的问题处标记已修改，并关注新版本的GPU内核泄漏数据。

2. 应用发布后，可在故障分析页面筛选新版本数据和旧版本数据，对比修复前后的泄漏率，确认修复是否有效。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/DPs2bTyJQByO-hE06FH2cA/zh-cn_image_0000002807502788.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CC59CB0F32F8FD0C9E490695CABADD4877DA879E1EC6293DB938AC3CEAC8112)

## 基于Operation Analyzer平台分析

Operation Analyzer平台是指DevEco Studio的Operation Analyzer插件。在DevEco Studio上可以通过此插件查看到应用对应的故障数据，数据和APMS平台上一致。

**Operation Analyzer平台入口**

打开DevEco Studio后，在左侧可看到Operation Analyzer图标，单击后选择应用，再单击资源泄漏，查看GPU_LEAK类型的数据。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/FqbJsjf1SE2Tl6WPJeCk3w/zh-cn_image_0000002807782780.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BB4D288D574A3E8F02D33B5941BA93995E7B59BCAE3A46E05CC34BF875B9FF5)

如果左侧没有出现Operation Analyzer平台图标，也可通过上方导航栏的视图窗口进入。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/uUGdQkZmSLmwYPzWx-OxJw/zh-cn_image_0000002835662781.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D615BA42070AE01B5C9CEDAC527F25370E9DF1E135A5E7FF7BC22EA00941CB1)

**问题分析**

* Operation Analyzer平台问题查看

开发者可自定义筛选条件，筛选需要查看的问题，单击TOP Issues，选择下方类型为GPU_LEAK的数据，单击即可查看当前GPU内核泄漏问题的详细信息。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/eQ8I3ZgFRaGKmJalhi1LpQ/zh-cn_image_0000002835942783.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=181DFBACA92E691C9B66C5088DB2ED78A14880C7414401D950CBCD82FE3701E8)

平台的问题详情页同APMS平台功能相同，开发者可参考修复建议进行修复。如果修复建议不能支撑解决，可进一步查看证据链、现场数据进行具体分析。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/Mer49J2_Rg2l81adO4YnjA/zh-cn_image_0000002807502790.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF37C1DDAEB76EBE435E4D99B8EDA225261CE089AB35C1929A5D299C3E0B0CA7)

开发者也可以查看问题分布图表，定位问题高发的应用版本、设备型号与系统版本，辅助进一步分析。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/3zAmxwiJSf6mNSA3Zhck9w/zh-cn_image_0000002807782782.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E422B32AEB2073700267E042C518C63923F5A3FF571C64BC0456B3CA61059CD)

* Operation Analyzer关联离线符号表

Operation Analyzer平台提供了堆栈还原的能力，可以通过上传符号表（.so/.map/.json文件）完成堆栈还原，辅助分析问题。

选择本地符号表，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/Eu32MYlESAeLB3MzQoDFvw/zh-cn_image_0000002835662783.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=0791A85B029677E43BAFCE53C73009C989F445A9421464D54F25428B76E72909)

完成堆栈还原，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/2mg4YNHIQ9q-RjChXVfnKg/zh-cn_image_0000002835942785.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=2627B12B65068FFF32D44FD85E790ED139095F517043646ED7E8EA7A276B74F8)

* Operation Analyzer关联代码

堆栈还原后，Operation Analyzer平台可将故障处与项目代码相关联，单击故障处可跳转到对应源码中，可辅助开发者更高效地定位问题。

关联项目代码，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/NZkvCfYOSuiPLhFPAL8pRg/zh-cn_image_0000002807502792.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=29FD3B8ACEAFB20E042ACA233BE88AED0D7B68C29F8A6A63F2D12B6948A76F2F)

关联效果确认，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/bfKssKPfRryHPxMpC3b-8Q/zh-cn_image_0000002807782784.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=9433F5650701DBAF3A1FC844E0C99857C1DF906A225A9637AD66C8896C6AA4D9)

**问题修复**

Operation Analyzer平台会给出故障分析与修复建议，开发者可根据修复建议修复问题代码。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/PvVuXFbhROClDSHM8le88g/zh-cn_image_0000002835662785.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=6085EF36795D309A8BD81BC0FDEC4ADA660A5CCBD91E7D350F31C60798116971)

