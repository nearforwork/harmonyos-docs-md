# 运维态高效处理Native泄漏

> 说明
>
> 本文章依赖的应用质量管理服务（APMS）仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

## 概述

Native内存泄漏是一种常见的泄漏类型。本文档主要介绍在运维态下如何利用应用质量管理（APMS）平台（[业务介绍](https://developer.huawei.com/consumer/cn/doc/doccenter-monitoring/agc-help-apms-introduction-0000002236333914)）完成Native内存泄漏的监控、分析、定位及修复全流程。

## 运维态Native泄漏分析流程

### 标准化排查流程

排查流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/COtQe57QQRWBIb2ryOTXvA/en-us_image_0000003600142335.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=C14BAB9583B096D2C99A0E985656690509AB0F106A9740EA31F5AFADF54C1CA7)

**排查步骤**

1. APMS故障预警配置：在APMS平台配置Native泄漏监控告警规则，设置监控时段、频率和触发条件。

2. 问题查看与聚类：通过故障预警或主动分析页面，筛选PSS_MEMORY和RSS_LEAK类型的泄漏问题，查看Native泄漏趋势与TOP问题列表。

3. 根因定位与分析：分析故障模块、发生次数、影响设备数等关键信息，定位高优先级问题。查看问题详情，通过证据链、分配栈信息和符号表还原堆栈，深入分析泄漏原因。

4. 修复与验证闭环：根据修复建议优化代码，并验证修复效果，形成闭环。

具体排查操作步骤可参考：[APMS平台Native泄漏分析案例](#apms平台native泄漏分析案例)。

### 指标监控与关键信息提取

**Native泄漏监控信息详情**

在故障分析页面中，APMS基于堆栈关键行对同类异常进行精准汇聚，将具有相同泄漏根因和主泄漏方法的异常报告自动聚合成同一类问题，并按照发生占比排序。开发者可查看应用的TOP问题列表，结合业务对问题进行描述，标记优先级与问题状态，高优先处理未修复的高优先级问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/DTgivZ1XSreePxLOWRiPxA/en-us_image_0000003600201877.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=3680D86CA4A6878E36F603B75B7E5AA90C4A817FC4F910D34B3ED09C602C1B6F)

**关键指标说明**

* 故障模块：发生泄漏的模块或组件，用于定位问题范围。

* 发生次数（占比）：泄漏问题发生的频率，帮助判断问题严重程度。

* 影响设备数（占比）：受影响的设备数量，评估问题影响面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/eEKbausEToSdLI5pl6RTNw/en-us_image_0000003600082389.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB18C459B124881BE0CC03022C93676CB5D6E969DA8E57E42F09ECED7D655CDD)

**故障详情页关键信息提取**

故障详情页面可以通过证据链和堆栈信息进一步分析泄漏的原因。

* 证据链

  根据泄漏堆块的分配内存大小区分主次泄漏堆块。展示主次可疑泄漏方法详情以及对应的修复建议。排查优先从主泄漏堆块切入，核查主泄漏方法是否存在异常。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/F1nDLWk7RDWS2jn1bLdCdw/en-us_image_0000003600142336.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB02CED3DCC6BFD650F33766BA24EF400F6905A6D42F17FEEE8079BD00DA7829)
* 分配栈信息

  展示当前选中的泄漏堆块和泄漏方法对应的堆栈信息。通过堆栈分配详情、堆栈树分配和火焰树三种不同的形式展现，以便开发者更直观更便捷地查看分配栈信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/0tCypLJ8Q4Gl8Zf6ZUrgWA/en-us_image_0000003600201878.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=45FCD595A26DB39955BA77B2DA5842C408654173CDA395A4E7CF419695A702B7)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/ztS13C57QoW6nmt_c_m6Lw/en-us_image_0000003600082390.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D84D7BB6B097B26B2E200F4BF801835BD7F8092DAF205A3FF5B0CBF4C7C44A9)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/GYdE2GxQRQup-8doQI8Lzg/en-us_image_0000003600142337.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=F510740ECC32D72ADAB041E73FCFCA88D9C9353A5B100C96C7A65C4AB99449F6)
* 还原堆栈（符号表上传）

  通过上传SourceMap或.so符号表文件，可将混淆后的堆栈地址还原为可读的代码行号与函数名。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/jGNVm7hETdCS5_n_mtXpFw/en-us_image_0000003600201879.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=374702040A790707E568F96B50B6B8FF674F41E78C4B1F5583B3FFBDA42B0A2F)

## APMS平台Native泄漏分析案例

### 灰度任务创建

应用灰度特性是一种运维态功能，用于精准采集故障日志。开发者在端侧集成[应用灰度采集](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hiretrieval-intro)功能后，该应用可参与应用灰度活动。通过云端平台进行[灰度采集](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apms-gray-scale-collect-0000002619401669)，可圈选部分设备开启故障日志精准采集，帮助开发者快速定位故障。

### APMS故障预警

可以在故障预警平台的告警规则页面，新建告警任务。结合实际业务场景，选择合适的监控时段、监控频率、告警触发条件及其他告警指标，其中Native泄漏对应的指标类型为MEMORY_LEAK。

建议配置以下告警规则：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/uy6nO60UQyKfuqhVLFHJUw/en-us_image_0000003600082391.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAD4CC40F990664996AD1E721E045593A37907F1070A2A926F6700A401F25C48)

配置告警规则后，当应用触发Native泄漏事件，设备会上报故障信息。系统开始收集后台数据，满足告警触发条件后，系统将发出预警。可参照下图步骤查看故障告警：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/2RT3xAS1TMif7qopYdvFkA/en-us_image_0000003600142338.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7B6BCB17B9CDA83EB41C4B6010DFC67B13A728E7CED69D89D221FDA0BC637BB)

收到预警后，可点击"查看"进入故障指标页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/RMPNfTXiR7maV2E2J0-89Q/en-us_image_0000003600201880.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=B804A009D880913A071035FE758853F1825447C6EAC588C50B519F7E3EDFEB59)

故障指标页面包含趋势分析、维度分布和TOP问题列表。开发者可以在界面设置不同的筛选条件对冻屏问题进行个性化分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/2jS6psJSQzqpuU8b75TaHg/en-us_image_0000003600082392.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=29CAC4FDE93AB1BD721F0761DDE69C21FC5CCD7BF6B9860D599C90FB69FCD724)

点击TOP问题列表中的查看，可以进入问题详情页查看问题详情，进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/z3-aBFFHQ7KASNizgOnCZw/en-us_image_0000003600142339.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2C8AE22E7A8B9F26B38354EE88234C0683547B410B1BD15C1F9BE002F72AC42)

开发者也可直接点击故障分析页面，通过条件筛选查看具体的TOP问题列表，点击查询按钮进入问题详情页进行进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/-iC5fEyPT6WbhGC1JZydnA/en-us_image_0000003600201881.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=D25D2A69D7918C2A81154EE5FB4A176D1399C06A0E4E8A2DC23EAE6B518D3703)

### 问题查看与聚类

**聚类规则说明**

平台根据以下规则进行问题聚类：

* 相同特征ID：将具有相同特征ID的问题聚合在一起。

**TOP根因聚类**

在问题列表中，每个问题都是同一类问题的汇总。APMS基于堆栈关键行进行准确的同类异常汇聚，将具有相同或相似泄漏堆栈的异常报告自动聚合成一个问题。开发者可点击"查看"进入问题详情页查看详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/lKMovpuKR0G4IBz0YglfgQ/en-us_image_0000003600082393.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CBE5BDACBAA280A6432C30C8781C496D75A7E23C58BBCF599E4FBF9FE000DDA)

### 根因定位与分析

**基础信息定位**

点击问题列表中的某个问题进入详情页后，APMS 将提供以下核心分析信息，帮助开发者高效定位根因。

问题概要：展示问题的核心身份信息，包括故障类型、故障模块，帮助开发者快速判断崩溃的基本属性。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/YCVh1EaaQcS1F1XKYNOm9w/en-us_image_0000003600142340.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BA9C41CEDE59125E2E2FFA761E2C54904D6B79556D648D6C548CFFAEF9B52CF)

聚类数据：基于堆栈关键行和过滤筛选跳转聚类同类故障，帮助开发者评估问题的影响范围与严重程度。

分析报告：提供问题发生时的完整上下文，包括环境信息（设备型号、系统版本、ROM版本、前后台状态等）、堆栈信息、日志文件，并基于分析结果给出修复建议，辅助开发者高效完成问题排查与闭环。此处demo展示的故障模块是leak_thread。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/oCYrXc6ESr-cpqv0JPQHGA/en-us_image_0000003600201882.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=F72310361E50B36BAA8C7CC8CF3B698008BE1AB1728C339BCC69B6E7F7C3614B)

**证据链分析**

证据链展示主泄漏和次泄漏具体方法位置。开发者可根据平台解析出的泄漏堆栈和故障原因，参照优化建议定位问题代码，完成修复与验证。

根据故障详情分析得出：可以看出规格为4096B的堆块为核心泄漏堆块，libanon.so为核心泄漏库，leak_thread为核心泄漏方法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/N0z2s02zSHaS7Zdhoclz7g/en-us_image_0000003600082394.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEC93DB19921ED36998BFFA6673D9182367534049A93DE812ADD7D30F31E774E)

堆栈信息分析：三种形式（堆栈分配详情、堆栈树分配和火焰树）用于查看方法调用关系和疑似泄漏故障处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/iKGswZWoQeWIq7OuRIJaIQ/en-us_image_0000003600142341.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF13D8AFEF5C1E4B13B498E87325237E46F8E5178DD36039DC63CD41707DFFF7)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/lKPmQUWXSoeCcmG4ZqKQmA/en-us_image_0000003600201883.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B96813B910636A1E7FCF2856F49E0A3B79CC12D1454083B533626B7615CDF43)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/8yVB479pTzO7W5SEivOXYA/en-us_image_0000003600082395.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CDA07382A392A59EB358AF909546F4A9D9F4F11373323CEA10886A714F966E6)

**下钻分析**

下钻分析的核心逻辑是从一个汇总的指标或表象问题出发，将其拆分成多个组成部分，然后挑出最关键的线索继续向下拆分，不断重复这个过程，直到定位到具体的根因。平台会根据故障特征ID进行聚类并筛选TOP应用版本、系统版本以及设备型号。开发者可根据此重点关注问题高发的版本及设备，更精确的定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/aIUskx_6Rn-tGL8gD240OQ/en-us_image_0000003600142342.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=B793734017124299E82C3C33C7ABAA27761B3FBD54856CE73D85700A3C2EBA88)

### 修复与验证闭环

**修复建议**

故障详情页面会提供修复建议，开发者可根据建议优化代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/dSeOYqhRSACSHhZpRwj-jA/en-us_image_0000003600201884.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=812E4DEC00DCCBDBA2CC1B49402E43582A36C7EF8DA38A95B731CFC8CEACD93F)

**修复建议与闭环**

1. 修改问题之后，可以在分析页面对应的泄漏对象标记已修改，并关注新版本的崩溃数据。

2. 对比修复前后的问题发生率，确认修复是否有效。

**故障模式库**

故障模式库中会收录常见的Native泄漏事件，针对不同的Native泄漏事件提供最佳实践和修复方案，并且还会提供案例库、收录Native泄漏问题案例和解决过程。开发者可以根据故障匹配到对应的案例，更方便高效的优化问题。

## 基于Operation Analyzer平台分析

Operation Analyzer是DevEco Studio的插件，通过该插件可查看应用故障数据，数据与APMS平台一致。

### Operation Analyzer平台入口

打开DevEco Studio后，在左侧可看到Operation Analyzer图标，点击后选择应用，再点击资源泄漏即可查看该类故障数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/LlblZm_eTVqgMhcIQlEWiQ/en-us_image_0000003600082396.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD0DACC8E6D44BC93E687F1B22135F24F0ABF67BE473230B629FE7D00E722C0A)

### 问题分析

**Operation Analyzer平台问题查看**

开发者可自定义筛选条件筛选需要查看的问题，可点击功能列表下具体的问题进一步查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/xerM5GFRQEGJVQTe8uYbtQ/en-us_image_0000003600142343.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=62DC7737BA02599FF206BF61ABCCCD3B131FF532FE9B02CC3295BD19698C2246)

**Operation Analyzer平台问题详情**

平台的问题详情页同APMS平台功能相同，开发者可查看故障分析与修复建议排查问题。如果修复建议不能支撑解决问题，可进一步查看证据链、现场数据进行具体分析，符号表页签支持上传符号表，还原堆栈信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/13XCnbW6SAWEcp6e8KFuwA/en-us_image_0000003600201885.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=4476F553F96597F86C13E41966F1A1D45787AC6D8384C188D26EF43972073A8B)

开发者也可以查看问题分布图表，定位问题高发的应用版本、设备型号与系统版本，辅助进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/pqOEKllQT3OQijnMnZn_EA/en-us_image_0000003600082397.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=102966DA7609C1C6D4EBBC23DBF2D7FE1D4B6984D5F012E19DB6725CA341B3BD)

**Operation Analyzer关联离线符号表**

Operation Analyzer平台提供了堆栈还原的能力，可以通过上传符号表（.so/.map/.json文件）完成堆栈还原，辅助分析问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/0g3thY5QSciAiynWk6pwkA/en-us_image_0000003600142344.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=65F873153787958BC4977186E16BE5667FB34B966F61B17340CAC1C3CA26D7B8)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/KGjw4R0IRdiM-6DP3ifmQw/en-us_image_0000003600201886.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=7324F3D87894E3DB2B592A68633E0A878F1F39ACCFC9C5E8B481A46BE587CF0A)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/1dbABUbDTJKI8XSINmK-QQ/en-us_image_0000003600082398.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=56FDAF94091EE888B0824C0421588E838879967CC7804E9CF951735FF0E34E8B)

**Operation Analyzer关联代码**

堆栈还原后，Operation Analyzer平台可将故障处与项目代码相关联，点击故障处可跳转到对应源码中，可辅助开发者更高效的定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/yeYtLU2kQOKVrXEMRNW4fQ/en-us_image_0000003600142345.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=1091B5DB08E4BBF5776E3862C0E14004DFB77E8742965D0805F42893EF81056D)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/i2BF9A8MRHCVe1Y5G-cKvQ/en-us_image_0000003600201887.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E575B468BB468BD5EC0A6E22F2470C8D96E475F7E1F64B29C587F635090A102)

### 问题修复

Operation Analyzer平台会给出泄漏堆块、泄漏函数与修复建议，开发者可根据修复建议修复问题代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/KuAKWEozTh6NNrIIDQ0xJw/en-us_image_0000003600082399.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=8012D100E051F7B248F9FE4347A33FEADB483EF088C4BCC903D82035870F0B95)

