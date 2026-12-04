# 运维态高效处理应用崩溃

## 概述

应用崩溃是应用性能优化的重要问题，本文介绍在运维态下如何通过应用质量管理（APMS）平台（[业务介绍](https://developer.huawei.com/consumer/cn/doc/doccenter-monitoring/agc-help-apms-introduction-0000002236333914)）对应用崩溃事件进行标准化排查、分析、定位和修复的闭环流程。

## 运维态应用崩溃分析流程

### 标准化排查流程

排查流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/gBQG8IFfQj2Eipqk2m-2jw/zh-cn_image_0000002644931502.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=1AACB273F1EFCAC2033BAC3F2C83DEEAD2EB2E9B441D7A67CE285D33156F1CF6 "点击放大")

**排查步骤**

1. 在APMS平台配置应用崩溃监控告警规则，设置监控时段、频率和触发条件。
2. 通过故障预警或故障指标页面，筛选崩溃问题。
3. 分析发生次数、影响设备数等关键信息，定位TOP问题。
4. 通过堆栈深入分析崩溃原因。
5. 根据修复建议优化代码，并验证修复效果，形成闭环。

### 指标监控与关键信息提取

**故障分析页面总览**

进入故障分析界面，设置不同的筛选条件对崩溃问题进行个性化分析。筛选条件设置完成后点击"查询"，即可查看指定时间范围和条件下三类指标数据的变化趋势，包括崩溃率、崩溃次数、崩溃设备数。（可按照提示步骤1、2、3操作）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/RJyg7H1vR9S-lyaXXH2PtQ/zh-cn_image_0000002675091209.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=E71988C3F1EB595C09A74A076E49CC52729B26FB3F80079D20AE72BBCCDABA27 "点击放大")

**关键信息提取**

在异常分析区域界面，也可以设置不同的筛选条件查看指定时间范围和条件下的三类指标数据，包括崩溃率、崩溃次数、崩溃设备数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/ay-SemKoT7qrlLqPgKqR4w/zh-cn_image_0000002675011367.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5D79DA7D5B2CE4E836DBE3DA8E37011EAFF4D8AAFD57141E1C7E95BC60E6BD5 "点击放大")

**关键指标说明**

* 故障模块：发生崩溃的模块或组件，用于定位问题范围。
* 发生次数（占比）：崩溃问题发生的频率，帮助判断问题严重程度。
* 影响设备数（占比）：受影响的设备数量，评估问题影响面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/WT4zj87WSfKJ79f8OLO9gQ/zh-cn_image_0000002645091416.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA9513B31FBF7874157F0F6E51029662E920FE9286E7CEA45043C15AC3176BCE "点击放大")

## APMS平台应用崩溃问题分析案例

### APMS故障预警

**告警总览**

点击告警总览列表可展示指定时间段内的所有告警概览，点击"查看"可查看该告警的详细信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/MTfP2VygSmaGjEhd7n5siQ/zh-cn_image_0000002644931504.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=D54106B3A7C1962489B489A576E846E1DD3C58ECFCB8873AA4868D024209AF44 "点击放大")

**告警规则配置**

点击告警规则配置，开发者可以根据需要进行告警规则配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/1uyzx4MbQuypaAKp2IvtIQ/zh-cn_image_0000002675112215.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B783E06C94E71A9A6E6A4902424D450D6DBA1051779A1FCAA2EB6833E160DAE)

### 问题查看与聚类

在问题列表中，每个问题都是同一类问题的汇总。APMS基于堆栈关键行进行准确的同类异常汇聚，将具有相同或相似崩溃堆栈的异常报告自动聚合成一个问题。

**聚类规则**

* 相同根因类型：将具有相同故障根因的问题聚合在一起。
* 相同故障模块：同一模块的崩溃问题会被归类。

**TOP问题查看**

进入故障分析界面，筛选崩溃问题状态，设置不同的筛选条件（如问题定界、崩溃类型、故障模块、发生次数、影响设备数等）对崩溃问题进行个性化分析。筛选条件设置完成后即可查看指定时间范围和条件下的三类指标数据的变化趋势，包括崩溃率、崩溃次数、崩溃设备数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/aYA4SCauT1al7SZGze54tw/zh-cn_image_0000002675011369.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B184FDD02646600A86214B91287484B036299E4D20208327892BCB1FF9447A0 "点击放大")

### 根因定位与分析

**基础定位信息**

* 故障分析页面总览 点击问题列表中的某个问题进入详情页后，APMS将提供以下核心分析信息：错误类型、故障模块、故障详情、堆栈信息、现场数据、符号表等，帮助开发者快速判断崩溃的基本属性和高效定位根因。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/JaO4fVb4R0GKCCyu9eB7hQ/zh-cn_image_0000002645091418.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E09D8645A184FA30E3831C0014C2A8F137B75AC6CD39DCFC01B65AED5020705 "点击放大")
* 聚类数据 基于堆栈关键行和过滤筛选跳转聚类同类故障，帮助开发者评估问题的影响范围与严重程度。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/hWEJtVJvQVqDjSnGlp-DDg/zh-cn_image_0000002644931506.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1F08363D711F5410EEDBFD2751F3C356E679FE56AC30AA647495950CEA96814 "点击放大")

**AI分析**

平台提供了AI分析日志的功能，会解析问题堆栈，并给出问题根因以及修复建议，协助开发者处理问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/GLPSCIzHQ_-oxC7IXQqXFA/zh-cn_image_0000002675091213.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=63375B50F9376BBCFC1D82C57008CB25C7AD982F9F7FD6C7CDBA2A67E5ED4927 "点击放大")

**下钻分析**

下钻分析（Drill-down）是一种从汇总的宏观数据出发，沿着特定维度层次逐步深入到更详细、更细颗粒度的数据层面，以探究数据变化原因、定位业务问题的分析方法。核心逻辑是将一个汇总的指标或表象问题，拆分成多个组成部分，然后挑出最关键的线索继续向下拆分，不断重复这个过程，直到定位到具体的根因。平台会根据聚类id或pathname（函数/so路径名称）进行聚类并筛选TOP应用版本、系统版本以及设备型号。开发者可据此重点关注问题高发的版本及设备，更精确的定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/bMuGNPcgSK20EIHCLFQO6w/zh-cn_image_0000002675011371.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA1DD2AB7FFF073B3B7A99EE1F6CC6A1D240B31CF0DD07F536CFCE3663A2A405 "点击放大")

### 修复建议验证与闭环

**分析报告**

提供问题发生时的完整上下文，包括环境信息（设备型号、系统版本、应用版本、前后台状态等）、堆栈信息、日志文件，并基于分析结果给出修复建议，辅助开发者高效完成问题排查与闭环。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/crtY3CDCSiaiwWcD2PxVBQ/zh-cn_image_0000002645091420.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4F02A181C0192CC7203683B85910C2C7F2759ECAF12DF934A8BBFB9F37135E5 "点击放大")

**修复建议**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/Gzb6ubJtSk2udCTcVyFZtw/zh-cn_image_0000002644931508.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=B818776F901C3DB91260C8C08DD258EAD849450402F93B9B25525C3A1DDC4836 "点击放大")

**故障模式库**

故障模式库中会收录常见的应用崩溃事件，针对不同的崩溃事件提供最佳实践和修复方案，并提供案例库，收录崩溃问题案例和解决过程。开发者可以根据故障匹配到对应的案例，更方便高效的优化问题。

## 基于Operation Analyzer平台分析

Operation Analyzer平台是指DevEco Studio的Operation Analyzer 插件。在DevEco Studio上可以通过此插件查看到应用对应的故障数据，数据和APMS平台上一致，开发者在DevEco Studio上也可以使用相同的方式分析运维态的崩溃问题。

### Operation Analyzer平台入口

打开DevEco Studio后，在左侧可看到Operation Analyzer图标，点击后选择应用，再点击应用崩溃即可查看该类故障数据，具体操作如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/2Hzq4P5qSsm1Y3-J3mPl3A/zh-cn_image_0000002675091215.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=B166BC1819BBD1D9F3956CD53B6ADF3441633EB75C063DF2AB4678E89CD51FA3 "点击放大")

如果左侧没有出现Operation Analyzer平台图标，也可通过上方导航栏的视图窗口进入。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/yWbSV5lxQH2MhTcdFqgHSw/zh-cn_image_0000002675011375.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CE24E6FBDF8AA1B7D76A144F66EF4BD86431FFAAFD414C26B19DE2F3EED7DDF "点击放大")

### 问题分析

**Operation Analyzer平台问题查看**

开发者可自定义筛选条件筛选需要查看的问题，可点击列表下具体的问题进一步查看问题详情。基本的操作步骤如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/gUor8zN4SBSHU09quEMVyg/zh-cn_image_0000002645091422.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD52A395784EC63398F9664112675351370E46F2863E421A54FC337194617863 "点击放大")

**Operation Analyzer平台问题详情**

平台的问题详情页同APMS平台功能相同，开发者可查看故障分析与修复建议排查问题。如果修复建议不能支撑解决问题，可进一步查看堆栈信息、上下文数据、符号表进行具体分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/g3ofRlHPQ3evJJKU7tmC6A/zh-cn_image_0000002644931510.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D09FBF3E47D1A48B51E70A2BE1154B383BC3525B383A76BB241567A5F9E489E "点击放大")

开发者也可以查看问题分布图表，定位问题高发的应用版本、设备型号与系统版本，辅助进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/F5imTxaKSwSROoUj_uknqQ/zh-cn_image_0000002675091217.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=5837557BB074EB7A506CB7AC712C30186714911D4499E1B5C60FB6BA8F517372 "点击放大")

**Operation Analyzer关联离线符号表**

Operation Analyzer平台提供了堆栈还原（通过符号表将堆栈地址转换为可读的函数名和行号）的能力，可以通过上传符号表（.so/.map/.json文件）完成堆栈还原（已有符号表则不需要上传），辅助分析问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/-Rku3An7Tk2fNcGlix1b5A/zh-cn_image_0000002675011377.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=14C3852DA5D452EC515723C865E9FBD3C9925C1B9285DFBF252438BCB9503431 "点击放大")

上传符号表步骤如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/TFQ-p_vDRwyFIfOTAeMWrw/zh-cn_image_0000002645091424.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=B331F208A618735C055F55AE561BFDCF881065E315D0C62118C67C457D807085 "点击放大")

**Operation Analyzer关联代码**

堆栈还原后，Operation Analyzer平台可将故障处与项目代码相关联，点击故障处可跳转到对应源码中，可辅助开发者更高效的定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/DwRLjYCGQpSfqBIGvXuq-w/zh-cn_image_0000002644931512.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=267199F86DD64627582C685DDD76034526754B3975A8196DF9B4EE9F587D5049 "点击放大")

查看故障处源码步骤如图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/uu6YCptDSHit74JuvYLEmQ/zh-cn_image_0000002675091221.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=587A1C1A34469B635F7EA008C30453DE4B4E3BE3524D1917C0A9305917C83498 "点击放大")

### 问题修复

Operation Analyzer平台会给出故障分析与修复建议，开发者可根据修复建议修复问题代码（Best Practices为问题定位指导链接）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/RsrHrwiZRc2nLTku1aGugQ/zh-cn_image_0000002675011379.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=93FE740406DCD643B62FDE9B248A55A8E4D8E349DDE9D0CFD4D3E5C43B57B5F7 "点击放大")

