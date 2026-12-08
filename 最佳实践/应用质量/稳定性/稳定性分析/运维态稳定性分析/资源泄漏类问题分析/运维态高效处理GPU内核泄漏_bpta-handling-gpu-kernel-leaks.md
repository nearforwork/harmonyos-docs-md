# 运维态高效处理GPU内核泄漏

## 概述

GPU内核泄漏是常见的泄漏类型，也是应用稳定性优化的重点方向。本文档主要介绍在运维态下通过应用质量管理（APMS）（[业务介绍](https://developer.huawei.com/consumer/cn/doc/doccenter-monitoring/agc-help-apms-introduction-0000002236333914)）进行GPU内核泄漏的监控、分析、定位与修复的完整处理方法。

## 运维态GPU内核泄漏分析流程

### 标准化排查流程

**整体流程图**

整体排查流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/rdkUBwtcRtm4-PyxjvvvLg/zh-cn_image_0000002829205511.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B69C299954BA4428A9066FF433D3DBB0ECDD254B37E39DF2D940EE2B5B498C2 "单击放大")

**排查步骤**

1. [创建灰度任务](#section15567161021317)：在端侧集成应用灰度采集功能，通过云端平台发布应用灰度任务，圈选设备开启故障日志精准采集。
2. [APMS 故障预警](#section0763145018135)：在APMS平台配置内核泄漏监控告警规则，设置监控时段、频率和触发条件。
3. [问题查看与聚类](#section1182182471617)：通过APMS故障指标、APMS故障分析页面，可筛选GPU内核泄漏的问题，查看泄漏趋势图与TOP问题列表。
4. [根因定位与分析](#section161116262205)：通过分析故障模块、发生次数、影响设备数与最大泄漏数等关键信息，定位高优先级问题。查看问题详情，通过证据链与现场数据，深入分析泄漏原因。
5. [修复建议验证与闭环](#section1150784112617)：根据修复建议优化代码，并验证修复效果，形成闭环。

具体排查操作步骤可参考：[APMS平台GPU内核泄漏问题分析案例](#section9116152181116)。

### 指标监控与关键信息提取

**查找内核泄漏关键问题**

进入故障分析页面，单击资源泄漏，在泄漏类型处选择MEMORY_LEAK/GPU_LEAK，单击查询后再单击TOP问题即可查看GPU_LEAK类型的问题数据。开发者可选择问题状态为未解决或者处理中的问题进行处理。同时，开发者应关注如下指标，进一步分析问题。关键指标说明如下：

* 故障模块：发生GPU内核泄漏的模块或组件，用于定位问题范围
* 发生次数（占比）：GPU内核泄漏发生的次数及占比，帮助判断问题出现的概率
* 影响设备数（占比）：受影响的设备数量及占比，评估设备层面的影响
* 最大泄漏数：GPU内核泄漏的内存大小

如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/FywC7JTORPWF_BagbebYMA/zh-cn_image_0000002829085587.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=99CDFE36CF9DF67250F942609A9617EF1DC88DA912952198C220F00CFCD7D4C3 "单击放大")

TOP问题列表根据最大泄漏数进行排序，开发者可单击查看按钮进入故障详情页查看问题的详细信息，进一步分析问题。

**提取故障详情页关键信息**

进入故障详情页后，需要重点关注问题详情页的以下信息：

* 泄漏趋势图表 进入问题详情页后，单击下钻分析可设置筛选条件查看当前根因的GPU内核泄漏在不同时间、不同版本、不同设备维度的发生频率。例如，某次版本更新后该类泄漏量激增，可以提示新引入的问题。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/D4eS7nExTeeW0QWkNFJ7Bg/zh-cn_image_0000002829085595.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=030F87A043CB2DEA3FAC31BBE92D75F11315E9D79B159A61BBC9FF38197D74ED "单击放大")
* 分析报告 分析报告包括设备信息、系统版本、应用版本、ROM版本、前后台状态等，帮助开发者判断GPU内核泄漏发生的具体环境。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/K51M-u2sSjy5h_ObCwCzxA/zh-cn_image_0000002829205535.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5E4AC66DE1D0224FF5C9DB3D3D2A9E85D058982A299684E4AD5D16B58BB22BA "单击放大")
* 证据链 开发者可以通过单击证据链查看主泄漏堆块、主泄漏方法以及分配栈信息，其中疑似泄漏点会高亮标注，帮助快速定位泄漏信息。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/N1RzX_eARgqFbLOjiBMyqg/zh-cn_image_0000002800525704.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=823F2CE4D130B709CB9A3581EC696E62063F1CB23F0ACA91C5816730812F6582 "单击放大")
* 现场数据 单击现场数据可查看GPU内核泄漏的具体泄漏类型、图片大小、图片数据量以及总泄漏大小。开发者可结合证据链中的堆栈信息，对比图片数据分析泄漏原因，从而定位具体泄漏位置。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/qC4OT9IFS_aaHH5jE6a6Ew/zh-cn_image_0000002800685654.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=5901B08352D0EE7CF7C2545591F97A2A446D2AB8AC466D9EF871CC4750F06D48 "单击放大")
* 采样栈还原堆栈 通过上传.map或.so符号表文件，可将混淆后的堆栈地址还原为可读的代码行号与函数名。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/TAteDMIjSL6oRjDDejJLAg/zh-cn_image_0000002800525714.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=49052D53A1523CDCD7C9F69B54EE4DE6B0B5BA78274EED3B8A30F33E9DE77334 "单击放大")

## APMS平台GPU内核泄漏问题分析案例

### 创建灰度任务

应用灰度特性是一种运维态功能，用于精准采集故障日志。开发者在端侧集成[应用灰度采集介绍](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hiretrieval-intro)功能后，该应用可参与应用灰度活动。通过云端平台进行[灰度采集](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apms-gray-scale-collect-0000002619401669)，可圈选部分设备开启故障日志精准采集，帮助开发者快速定位故障。

### APMS 故障预警

1. **配置告警规则**

在故障预警平台的告警规则页面创建告警。根据实际业务情况，选择合适的监控时段、监控频率、告警触发条件等。平台将GPU_LEAK归属到MEMORY_LEAK，因此开发者在配置告警规则时指标类型需要选择MEMORY_LEAK。配置完告警规则后，平台才会触发告警。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/Sw4JCGvYQtWS7_HAUhdiGw/zh-cn_image_0000002800525726.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D872DAD0E425A16D0D47F63E65B61920754CBB8CBD87FC569D566BC126B5BC6 "单击放大")

2. **查看告警**

配置告警规则后，当应用触发MEMORY_LEAK事件后设备会进行上报故障信息。APMS平台会开始收集后台数据，当满足告警触发条件后，会触发预警。收到预警后，单击查看可进入故障指标页面。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/UVF4Ay5LQA-4C-2mTtUPrw/zh-cn_image_0000002829085577.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=5003D7A527616C8354FDCDF2349A9CEA9F2AA38F72F56BF4A564ADD9257CBD66 "单击放大")

3. **查看故障数据**

查看故障数据的方式有两种，分别是通过故障指标页查看故障数据和通过故障分析页查看故障数据。

* 通过故障指标页查看故障数据 故障指标页面包含了趋势分析、维度分布和TOP问题列表。开发者可以在界面选择GPU_LEAK泄漏类型并设置筛选条件，以过滤出GPU内核泄漏数据，从而进行个性化分析。TOP问题列表根据最大泄漏数进行排序，开发者可结合问题状态筛选需要优先处理的问题。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/opi2K0YTRM6e9iN3MIhSow/zh-cn_image_0000002800525708.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=747531690C7A50EEE8BF2BD68D31E93B299762A7E4110E8826E39B975E3E26CC "单击放大")
* 通过故障分析页查看故障数据 开发者也可以直接单击故障分析页面，经过条件筛选后可查看具体的TOP问题列表。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/9HrFSrURTI-h9wre8WGpFw/zh-cn_image_0000002800685662.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=27F65EF822295D9721A4D558AA431CC3BA7F8F1779D5F47F447D827A4E45A102 "单击放大")

### 问题查看与聚类

**聚类规则说明**

相同特征ID：平台会将GPU内核泄漏的数据根据相同故障模块聚合成一条记录，生成问题特征ID。

**TOP问题查看**

筛选GPU内核泄漏问题范围：在界面可以设置不同的筛选条件对GPU内核泄漏问题进行个性化分析。筛选条件设置完成后单击"查询"，即可查看指定时间范围和条件下的三类指标数据的变化趋势，包括泄漏率、泄漏次数、泄漏设备数。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/Cy00BisWRaqqS0KoL9mMZQ/zh-cn_image_0000002800685672.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=41022D259798FA7F1D650E0748E5E3438B45378D704F417CEF22FAD4E8E117AF "单击放大")

**TOP根因聚类**

完成筛选后，开发者可进一步查看TOP问题列表，在问题列表中，每个问题都是同一类问题的汇总。APMS平台会将具有相同特征ID的问题聚合成一个，并按照发生次数进行排序，开发者可高优先级处理TOP问题。单击"查看"进入问题详情页，进一步查看问题详情。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/6n2lOvXKRyqZuSye1EpBDA/zh-cn_image_0000002829085579.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=69D60569D73FB768653D199E84C2DB01669014CEF1306F84D5FB844890E983BD "单击放大")

### 根因定位与分析

单击资源泄漏信息详情列表某个问题进入详情页后，开发者可按照如下步骤定位问题根因。

**基础定位信息分析**

1. 查看问题概要：问题概要会展示问题的核心身份信息，包括问题特征ID、故障原因、故障模块，帮助开发者快速判断GPU内核泄漏的基本属性。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/iLtsG5Q-TqyqYnDtLgSkhw/zh-cn_image_0000002800685678.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=B298F346146ECA01A01F3A40B87AC0316867905BB6EB10EB4B9ADD8341695035 "单击放大")

2. 查看分析报告：分析报告会提供问题发生时的完整上下文，包括环境信息（设备型号、系统版本、ROM版本、前后台状态等）、堆栈信息、日志文件，并基于分析结果给出修复建议，辅助开发者高效完成问题排查与闭环。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/Echetso_SXa2la2KPaX9RQ/zh-cn_image_0000002829205527.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=074303A9B9021FD2CFCD0E6BD9817D1E7D4EAC1138CE4478C36727E4806E11FA "单击放大")

3. 查看故障详情：开发者可根据平台给出的修复建议定位代码问题，完成问题修复。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/etkez0r1Sryw8hEtKiPQGQ/zh-cn_image_0000002829085567.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=11D3F0DE017C838F595DD56C93DBD1E5B9794BDD9EDC4228B25DD8C9F34A8255 "单击放大")

4. 查看证据链：开发者可以通过证据链查看主泄漏堆块、主泄漏方法以及分配栈信息，其中疑似泄漏点会高亮标注。开发者可结合分配栈中的方法信息定位到业务代码中的泄漏处。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/dG97pW49TqWifcMTMwQD9A/zh-cn_image_0000002829085581.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=F662BDA0B69B01D24674AB04460CC83AA46A0DA14C7239D83619EABB1B182A14 "单击放大")

5. 查看现场数据：现场数据展示了GPU内核泄漏的具体泄漏类型、图片大小、图片数据量以及总泄漏大小。开发者可结合证据链中的堆栈信息，对比图片数据分析泄漏原因，从而定位具体泄漏位置。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/jTYwfYlCRPSjttOipmphUw/zh-cn_image_0000002800525730.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=396AC7B5099D77D19E2AA623B307AF673E28257561D758DED18BEDA763710F35 "单击放大")

6. 查看采样栈信息：通过上传SourceMap或.so符号表文件，可将混淆后的堆栈地址还原为可读的代码行号与函数名。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/zLix6Sr5RBGWXgeyynreHA/zh-cn_image_0000002800685664.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF24B9C4A7EB22308BB00A93E1A9C96B36832A12DBD49ED71D7C62A4303BE001 "单击放大")

**下钻分析**

下钻分析的核心逻辑是从一个汇总的指标或表象问题出发，将其拆分成多个组成部分。然后筛选出最关键的线索继续向下拆分，不断重复这个过程，直到定位到具体的根因。平台会根据故障特征ID进行聚类并筛选TOP应用版本、系统版本以及设备型号。开发者可根据此重点关注问题高发的版本及设备，更精确地定位问题。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/-ApKlUInRnmUKiu5ZftMcw/zh-cn_image_0000002800685650.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3B04A71CBF75AABCF381169496FFE777B12F3335334BC8B48D37CDEA9B97316 "单击放大")

### 修复建议验证与闭环

**修复建议**

故障详情页面会给到修复建议，开发者可以通过给出的建议优化代码。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/bMqX4GGnQQ6XBygF5YZdSg/zh-cn_image_0000002800685668.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=45A97519F4EEE1369C70075A221BB00A2B73D8AFE31E211BDEC34419ED68561E "单击放大")

**修复建议与闭环**

1. 修改问题之后，可以在分析页面的问题列表中，将对应的问题处标记已修改，并关注新版本的GPU内核泄漏数据。
2. 应用发布后，可在故障分析页面筛选新版本数据和旧版本数据，对比修复前后的泄漏率，确认修复是否有效。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/pmvUPgnxQDyFRLGB187abg/zh-cn_image_0000002829085589.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB031F99AEE650AF9A59B1D5E8E0E0747943FBF2E23A71847FB6F7186478DA89 "单击放大")

## 基于Operation Analyzer平台分析

Operation Analyzer平台是指DevEco Studio的Operation Analyzer插件。在DevEco Studio上可以通过此插件查看到应用对应的故障数据，数据和APMS平台上一致。

**Operation Analyzer平台入口**

打开DevEco Studio后，在左侧可看到Operation Analyzer图标，单击后选择应用，再单击资源泄漏，查看GPU_LEAK类型的数据。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/Mabgfl2aRqavP37EWwpQyw/zh-cn_image_0000002829205529.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D9280C3551861318CD864AEB9A1BE31CE975DC31CFC357F55B4C4E9A0E29AE1 "单击放大")

如果左侧没有出现Operation Analyzer平台图标，也可通过上方导航栏的视图窗口进入。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/9U1nRaPeR1GZI3ojf-z0Pw/zh-cn_image_0000002829205517.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=78DC603B61C24968295402138BD0A479C4C5297191523305159B0272FED96453 "单击放大")

**问题分析**

* Operation Analyzer平台问题查看

开发者可自定义筛选条件，筛选需要查看的问题，单击TOP Issues，选择下方类型为GPU_LEAK的数据，单击即可查看当前GPU内核泄漏问题的详细信息。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/s7sDJYZzSgOKXYdoZ2_Avw/zh-cn_image_0000002829085585.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FE66866A494AC8F15B1F5074DE10A2911760BE7958AFE9AE6ABC20BA50DFCFA "单击放大")

平台的问题详情页同APMS平台功能相同，开发者可参考修复建议进行修复。如果修复建议不能支撑解决，可进一步查看证据链、现场数据进行具体分析。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/6TMhpDH_RXieK3pBH7M1kg/zh-cn_image_0000002800525728.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF6B1399E78911612429397BD3D1B3119F958BD80487BCBEFE69DC7F86994815 "单击放大")

开发者也可以查看问题分布图表，定位问题高发的应用版本、设备型号与系统版本，辅助进一步分析。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/ocv8o1n1RQ2OUf4h1G-XmQ/zh-cn_image_0000002829205541.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E04D654A57604B869838555C82E5EF5EFD646A5D15E5BBDE828ACF43F00AE68 "单击放大")

* Operation Analyzer关联离线符号表

Operation Analyzer平台提供了堆栈还原的能力，可以通过上传符号表（.so/.map/.json文件）完成堆栈还原，辅助分析问题。

选择本地符号表，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/OMAHVshtQBekPtBmAzuSXg/zh-cn_image_0000002829085571.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=F736C68F42CA5FD483E02D8AE0218839E2ABA57E368AD5909AC8D5CC7467BEFC "单击放大")

完成堆栈还原，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/y6MZdGj1ToWUIDjUsm75-Q/zh-cn_image_0000002800525710.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FE1A5FBE88C7B6376CAF12BF22AFBAE1EDCCAC6DBACA221D90EE296500E94CD "单击放大")

* Operation Analyzer关联代码

堆栈还原后，Operation Analyzer平台可将故障处与项目代码相关联，单击故障处可跳转到对应源码中，可辅助开发者更高效地定位问题。

关联项目代码，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/ce9getGeT_WlvkeO6X54MA/zh-cn_image_0000002800685660.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF7009E0ABBEB5D796289665CDE9DCD7F61B6B8AD8EC5FD9B255A2B0B38B171F "单击放大")

关联效果确认，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/THbcSh0JS5KopOujCcXsjg/zh-cn_image_0000002800525732.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=57BD7913BE44CEA576EEFF26F6BC51528227495BCD7DA9D0AC74105D89AA7482 "单击放大")

**问题修复**

Operation Analyzer平台会给出故障分析与修复建议，开发者可根据修复建议修复问题代码。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/_B_0cV5eSaae7RB-bOnT0w/zh-cn_image_0000002829085593.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=61D7A49EF66FBAE2A6A0DE54322F22FB8CAF02FC84135C345CE9BF718F5E0ACB "单击放大")

