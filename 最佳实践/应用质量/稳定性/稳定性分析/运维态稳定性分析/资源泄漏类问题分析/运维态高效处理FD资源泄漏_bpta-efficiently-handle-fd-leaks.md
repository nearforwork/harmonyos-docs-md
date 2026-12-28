# 运维态高效处理FD资源泄漏

> 说明
>
> 本文章依赖的应用质量管理服务（APMS）仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

## 概述

FD（全称：File Descriptor，文件描述符）资源泄漏是一种比较常见的泄漏类型，也是应用稳定性优化的重要问题。本文档主要介绍在运维态下如何通过应用质量管理（APMS）平台（[业务介绍](https://developer.huawei.com/consumer/cn/doc/doccenter-monitoring/agc-help-apms-introduction-0000002236333914)）进行FD资源泄漏的监控、分析、定位与修复整套处理方法。

## 运维态FD资源泄漏分析流程

### 标准化排查流程

**整体流程图**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/rxqVjbWdSK2GZ__Zq5YUVg/en-us_image_0000003600082410.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=9570569A4DB391D894E4938634598C6A02A14AB5DBE150CD2BC52650602EA0D0)

**排查步骤**

1. **故障预警配置：** 在APMS平台配置FD泄漏监控告警规则，设置监控时段、频率和触发条件。

2. **问题发现与筛选：** 通过故障预警或主动分析页面，筛选FD_LEAK类型的泄漏问题。

3. **关键信息提取：** 分析故障模块、发生次数、影响设备数等关键信息，定位高优问题。

4. **根因定位：** 通过证据链、持有链分布和现场数据，深入分析泄漏原因。

5. **修复与验证：** 根据修复建议优化代码，并验证修复效果，形成闭环。

### 指标监控与关键信息提取

**资源泄漏监控信息详情**

故障分析表格会将相同根因类型的故障聚类并排序。表格会展示故障模块、发生次数（占比）、影响设备数（占比）等关键信息，开发者可以通过发生占比和故障模块结合业务实际情况找出高优的问题，并在问题状态和优先级这一栏做出标记，优先解决高优先级的问题。

如下图所示，页面入口：故障分析->资源泄漏->资源泄漏信息详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/5PmhEPx1Q2yu2DbkFJMLHg/en-us_image_0000003600142357.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=29DA44DBC19EFDA959B903ADA787B3A07F34B51D15DB1259C59393957A068D10)

**关键指标说明**

* 问题特征ID：故障模块的哈希值，同类故障模块会聚类到一起。
* 故障模块：发生泄漏的模块或组件，用于定位问题范围。
* 发生次数（占比）：泄漏问题发生的频率，帮助判断问题严重程度。
* 影响设备数（占比）：受影响的设备数量，评估问题影响面。
* 最大泄漏数：单次泄漏的最大句柄数。

**故障详情页面介绍**

通过点击查看按钮，进入到故障详情页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/FpAsq0u5SdaD7KEMLBpf0Q/en-us_image_0000003600201899.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=00524420C676CB197F02BA003A5FF6D359639757C7D6307E788B82B9D26A003A)

故障详情页面可以通过证据链、现场数据、句柄栈信息进一步深入分析泄漏的原因。

**证据链**

证据链列表根据泄漏数量的大小排序，优先查看泄漏数量最大的句柄名称。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/5_c4Mi6NSd2X3d8B8WzvNA/en-us_image_0000003600082411.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=73AFD5E1373F848D7C11C50BA37544216A51DF033A69EA79CEC5696CF85EC7A1)

**现场数据**

现场数据展示了当前FD泄漏的Top10的句柄名称，可结合代码、日志分析对应的FD泄漏对象。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/XmFF4VOJTwSq_AZGxY_aHg/en-us_image_0000003600142358.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=7271D499EB6D31601B5578C99B87922E47A9E02F4CD69A6C0AEA679EBE8280E0)

**句柄栈信息**

句柄栈信息中可查看对应的堆栈信息，以及疑似泄漏点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/4uDqEBvITmmIiqG2hJdeRA/en-us_image_0000003600201900.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E37B2ED60FA9CBB013693EB13A239A66191ACC2D851DDFEE733BAE8BCD1A7E6)

## APMS平台FD泄漏分析案例

### 灰度任务创建

应用灰度特性是一种运维态功能，用于精准采集故障日志。开发者在端侧集成应用灰度采集功能（可参考：[应用灰度采集介绍](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hiretrieval-intro)）后，该应用可参与应用灰度活动。通过云端平台进行[灰度采集](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apms-gray-scale-collect-0000002619401669)，可圈选部分设备开启故障日志精准采集，帮助开发者快速定位故障。

### APMS故障预警

在故障预警平台的告警规则页面新建FD泄漏告警。根据实际的业务情况，选择合适监控时段、监控频率、告警触发条件以及其他告警指标，其中FD泄漏对应的指标类型为FD_LEAK。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/b-6xBYKnQbejrBCr99kKzg/en-us_image_0000003600082412.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9549460899C77E86DB694D882E5D15D883B73A32340836D587EE8E30220404D)

创建告警之后，后台会开始收集数据。当达到设置的告警阈值后，会触发故障预警。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/gfB0bjA6QNKnEow0anLDSw/en-us_image_0000003600142359.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=102341665A9F6B8309F311CFA32568771F9F8F04CA937459BFC3C7AE1E0F7543)

### 问题查看与聚类

**聚类规则说明**

FD资源泄漏聚类规则请参考[句柄泄漏聚类规则](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/resource-leak-guidelines#句柄泄漏聚类规则)。

**问题查看**

* **Top问题查看**

通过故障告警的指引，在故障分析页面筛选出FD_LEAK的泄漏类型。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/Akg6WWrLRwid2qHvYfrMbw/en-us_image_0000003600201901.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C2C7696D70F697CDB961ABB70A8D488107A6B01768B1E39FBE65B9D769891CC)

点击查看按钮，即可跳转到Top问题查看页签下的FD资源泄漏问题列表。

* **资源泄漏信息详情Top问题**

在左侧页面APMS菜单下的故障分析菜单中，在资源泄漏页签下选择泄漏类型为FD_LEAK，点击查询按钮，过滤出此应用的FD资源泄漏问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/T7nKpspmS6SFncu5qc21eQ/en-us_image_0000003600082413.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=317F5980C3962C05E838479B22142086C194F1FE6F5183BFFA636B99706451FA)

在资源泄漏信息详情中，可查看当前应用的FD资源泄漏情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/7wD5cr6ZT0ygoHEf6P8Mfw/en-us_image_0000003600142360.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=3216E39E683F56CB8B9ACCC65A2BA7BAC056CE35880A3215FF80AF8283EE0C1F)

### 根因定位与分析

过滤出FD资源泄漏故障列表后，点击查看按钮，进入到问题个例分析详情页，可查看当前故障的分析报告，包含故障发生时间、泄漏句柄、故障模块、版本信息以及修复建议等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/8zQNuOcSSr2Cb9tm-6qWmw/en-us_image_0000003600082411.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AC0D29651857C9C74432A4422975BBB15C16F230378EDB1420B5F872557C4AC)

**证据链分析**

证据链列表中按照泄漏数量倒序排序，将FD泄漏的句柄名称展示出来，开发者可根据泄漏数量较大的句柄名称，结合代码分析FD泄漏根因。同时提供了日志下载功能，便于进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/qKpTPQDVQ6212JjDv1wiYw/en-us_image_0000003600082411.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE1B3BA4354ED021EED245CE31FCC5B4219D16C1C13B6A0AB24158EC83D31830)

**现场数据分析**

现场数据页中，将展示Top10的泄漏句柄名称，开发者根据泄漏数量较大的句柄名称，并结合代码分析FD泄漏根因。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/FVVxtMMKSnqSg0LCKFaPDQ/en-us_image_0000003600142358.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DF23979F71E2E669CEF0ACF4B73F1717BD119AF9D5B39FDE44094D0DB5C5DEF)

**句柄栈信息分析**

句柄栈信息是发生FD泄漏故障并达到一定条件后，系统从堆栈中抓取的堆栈信息，存在一定的滞后性。开发者可参考堆栈中的疑似泄漏点，进行堆栈还原后，结合代码分析具体的FD泄漏根因，并进行修复。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/XNdvYu4ZTbS0T6glM8QD1w/en-us_image_0000003600201902.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2CBF9FC01554C7A299CB73102482174FDA2A3A73CE30C6517F90820CAB075DC)

**下钻分析**

下钻分析的核心逻辑是从一个汇总的指标或表象问题出发，将其拆分成多个组成部分，然后挑出最关键的线索继续向下拆分，不断重复这个过程，直到定位到具体的根因。平台会根据故障特征ID进行聚类并筛选Top应用版本，系统版本以及设备型号。开发者可根据此重点关注问题高发的版本及设备，更精确的定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/9nlvm4qJRDqLpN_QwIZcAg/en-us_image_0000003600082414.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BCC090246D7544D9F8E5AB0B81877C45F4438B033FBF767BAFE158F04553A97)

### 修复建议验证与闭环

**修复建议**

故障详情页面会提供修复建议，开发者可以通过给出的建议优化代码。

一般来说，开发者需要根据引用链尝试定位并断开应用侧的引用链路，释放对应的可疑泄漏对象。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/Sy7HOXbLRte9ywXqkUu8mQ/en-us_image_0000003600142361.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=75C33C65397CE1F977E24BAC75F47A7A1B4E614A3F02E28AC48727165DA4C684)

**问题修复与闭环**

* **问题修改**

开发者根据修改建议，在工程中释放FD泄漏对象。

* **问题标记**

优化之后，可以在分析页面对对应的FD泄漏对象标记。

* **应用发布**

应用发布之后，更新平台告警规则，并持续关注新版本的FD资源泄漏数据。对比修复前后的问题发生率，确认修复是否有效。

## 基于Operation Analyzer平台分析

Operation Analyzer平台是指DevEco Studio的Operation Analyzer插件，通过该插件查看到应用对应的故障数据，数据和APMS平台上一致，开发者使用该插件以相同的方式分析运维态的泄漏问题。

### Operation Analyzer平台入口

打开DevEco Studio后，在Tool Windows栏的Operation Analyzer进入平台，点击后根据包名选择应用，再点击资源泄漏（Resource Leak）即可查看该类故障相关数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/3KEw14K6Q8q5k6NYQzfa2g/en-us_image_0000003600201903.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCACC47E308EC7AABBB79E480B983B3FD8EB74A57BA5004DD792EBA5E074BDF7)

### 问题分析

**证据链分析**

证据链列表中按照泄漏数量排序，将FD泄漏的句柄名称展示出来，开发者可根据泄漏数量较大的句柄名称，结合代码分析FD泄漏根因。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/I3hCCaZmTRyugVSnYZi9KQ/en-us_image_0000003600082415.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8F1DE6CBE5CD4DEEECE19D65C3D5E2CF1B7C8DD4DBA9AFAA4316A4EDE0BB087)

**现场数据分析**

现场数据页面将展示Top10的泄漏句柄名称，开发者根据泄漏数量较大的句柄名称，并结合代码分析FD泄漏根因。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/Ikg8mXhSQ6COMpEicM8uBA/en-us_image_0000003600142362.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7C6EDD1EEDEC05E3A014301CA2D08D8E027CD1DCA750D87C86ED3E01725079F)

**句柄栈信息分析**

句柄栈信息中将抓取的堆栈信息中疑似泄漏点进行展示，开发者进行堆栈还原后，结合代码分析具体的FD泄漏根因，并进行修复。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/10XOdDa0QOS6W49VqieMcg/en-us_image_0000003600201904.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=2ED0B42BB166B53A8D73B0B85A7021DDCEFD769857B9F43FF3AE37B6F1E45F06)

