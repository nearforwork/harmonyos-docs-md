# 运维态高效处理应用崩溃

## 概述

应用崩溃是应用性能优化的重要问题，本文介绍在运维态下如何通过APMS平台（详见[业务介绍](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apms-0000002235870062)）对应用崩溃事件进行标准化排查、分析、定位和修复的闭环流程。

## 运维态应用崩溃分析流程

### 标准化排查流程

排查流程如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/CQkVzFa2QNSkSNBEmnvD2Q/zh-cn_image_0000002835662641.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDD914FE45EC5CEDB14926568D7C5B5A21D1A0CE63EDF80661237CA6EFE86123)

**排查步骤**

1. 在APMS平台配置应用崩溃监控告警规则，按需设置监控时段、采集频率及告警触发条件。

2. 依托APMS故障指标与故障分析页面，筛选崩溃类问题，查看崩溃趋势、TOP问题清单及TOP耗时函数。

3. 分析故障所属模块、发生频次、受影响设备量等核心指标，识别高优先级问题；进入问题详情页，结合AI分析结论、证据链、现场上下文及采样栈数据，深挖崩溃根因。

4. 参考修复建议完成代码优化，验证修复效果，实现问题闭环管理。

### 指标监控与关键信息提取

**故障分析页面总览**

进入故障分析页面，设置不同的筛选条件对崩溃问题进行个性化分析。筛选条件设置完成后单击"查询"，即可查看指定时间范围和条件下三类指标数据的变化趋势，包括崩溃率、崩溃次数、崩溃设备数。（可按照提示步骤1、2、3操作）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/NexRl2dtTVKYomlbrnuPmw/zh-cn_image_0000002835942643.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D4CAC89F5982255D5278B6402F6270AC28B219076C878FE6BCEDD008FFDB898)

**关键指标说明**

* 故障模块：发生崩溃的模块或组件，用于定位问题范围。

* 发生次数（占比）：崩溃问题发生的频率，帮助判断问题严重程度。

* 影响设备数（占比）：受影响的设备数量，评估问题影响面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/3fdSV3akSHmchBh_F8v6YA/zh-cn_image_0000002807502650.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A7F5D04769E233259C8EA0DF6287D5150F940BECC2BE231A1C32BA248CA4283)

## APMS平台应用崩溃问题分析案例

### APMS故障预警

**告警总览**

单击告警总览列表可展示指定时间段内的所有告警概览，单击"查看"可查看该告警的详细信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/X23IgT9qTuCYfNejsVw6hQ/zh-cn_image_0000002807782642.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=88082408B67136288F426FFFF25A8DCE8EA62FEC0BF4C727BBA5A365C7D1BD94)

**告警规则配置**

单击"告警规则配置"，开发者可以根据需要进行配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/LRqOaDFhQbus1P_UuoSj3g/zh-cn_image_0000002835662643.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD33F3B3754A7289F96143F734BC47847294D63E42E53F95A4D123E1736E7697)

### 问题查看与聚类

在问题列表中，每个问题都是同一类问题的汇总。APMS基于堆栈关键行进行准确的同类异常汇聚，将具有相同或相似崩溃堆栈的异常报告自动聚合成一个问题。

**聚类规则**

* 相同根因类型：将具有相同故障根因的问题聚合在一起。

* 相同故障模块：将同一模块的崩溃问题归类。

**TOP问题查看**

进入故障分析页面，筛选崩溃问题状态，设置不同的筛选条件（如问题定界、崩溃类型、故障模块、发生次数、影响设备数等）对崩溃问题进行个性化分析。筛选条件设置完成后即可查看指定时间范围和条件下的三类指标数据的变化趋势，包括崩溃率、崩溃次数、崩溃设备数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/d7EbQSL2T5OzRTZNd3ZquQ/zh-cn_image_0000002835942645.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=164F70B567B4B81DA38E09DE0197E5B560E14DABB1C67BB1C3C70EFD1045B570)

### 根因定位与分析

**基础定位信息**

* 故障分析页面总览

  单击问题列表中的某个问题进入详情页后，APMS将提供以下核心分析信息：错误类型、故障模块、故障详情、堆栈信息、现场数据、符号表等，帮助开发者快速判断崩溃的基本属性和高效定位根因。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/RPi778KxQammL8MD2uPo4A/zh-cn_image_0000002807502652.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB1008F3664C1CF8D6F2EAD829CDCDD234208BED658139D5DC3682C2046A9BC8)
* 聚类数据

  基于堆栈关键行和过滤筛选跳转聚类同类故障，帮助开发者评估问题的影响范围与严重程度。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/cW7yZnAHSpWCOp_8I63V5g/zh-cn_image_0000002807782644.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=F519ECA1ADF445C7FD377E15D9E328CB19D30B1B280FA2394A234F8CABEA52B8)

**AI分析**

平台提供了AI分析日志的功能，会解析问题堆栈，并给出问题根因以及修复建议，协助开发者处理问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/fousXGDlSWOMeRuwHfcp-Q/zh-cn_image_0000002835662645.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=96E8F537A989E9212DDD3601627F5DB07B49DFDB1668AEB5025AC80D1F8F761B)

**下钻分析**

下钻分析（Drill-down）是一种从汇总的宏观数据出发，沿着特定维度层次逐步深入到更详细、更细颗粒度的数据层面，以探究数据变化原因、定位业务问题的分析方法。核心逻辑是将一个汇总的指标或表象问题，拆分成多个组成部分，然后挑出最关键的线索继续向下拆分，不断重复这个过程，直到定位到具体的根因。平台会根据聚类ID或pathname（函数/so路径名称）进行聚类并筛选TOP应用版本、系统版本以及设备型号。开发者可据此重点关注问题高发的版本及设备，更精确地定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/pkIx6eHDRk-dfNbmMJdJCw/zh-cn_image_0000002835942647.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D24C5EB9302ED9C2653876981A21994CABD7D1A3DAF98594A1E0F6755932FB9)

### 修复建议验证与闭环

**分析报告**

提供问题发生时的完整上下文，包括环境信息（设备型号、系统版本、应用版本、前后台状态等）、堆栈信息、日志文件，并基于分析结果给出修复建议，辅助开发者高效完成问题排查与闭环。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/5_9soQQiRCqq91UnYeYUQw/zh-cn_image_0000002807502654.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=3723F921E1692C525DA3F69D61DCDF0A05649610797B5E0586F124014018BB8B)

**修复建议**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/TcX35SJZRjOUHLHmzgwjSQ/zh-cn_image_0000002807782646.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2FE4F1F08F8E9DEC0ECBC75D2610759F154886BFB86E811BC9F0EDE5C1D59E8)

**故障模式库**

故障模式库收录常见的应用崩溃事件，针对不同的崩溃事件提供最佳实践和修复方案，并提供案例库收录崩溃问题案例和解决过程。开发者可以根据故障匹配到对应的案例，更高效地优化问题。

## 基于Operation Analyzer平台分析

Operation Analyzer平台是指DevEco Studio的Operation Analyzer插件。在DevEco Studio上可以通过此插件查看到应用对应的故障数据，数据和APMS平台一致，开发者在DevEco Studio上也可以使用相同的方式分析运维态的崩溃问题。

### Operation Analyzer平台入口

打开DevEco Studio后，在左侧可看到Operation Analyzer图标，单击后选择应用，再单击应用崩溃即可查看该类故障数据，具体操作如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/QGFNZy4WTK2h-2_D9rbQvw/zh-cn_image_0000002835662647.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=06E6FE492B2C31C93092D7A7D2C339DC125FDAE22B5F1B336DDCA575D2DB3AE8)

如果左侧没有出现Operation Analyzer平台图标，也可通过上方导航栏的视图窗口进入。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/2AXLzWpCQgu8-Qer5hR_Gw/zh-cn_image_0000002835942649.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BADAD073463E0A537CC832C4207130EC36C68FBBC4ED90DD51FF16E3BB2818C)

### 问题分析

**Operation Analyzer平台问题查看**

开发者可自定义筛选条件筛选需要查看的问题，可单击列表下具体的问题进一步查看问题详情。基本的操作步骤如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/nE2KhgxrTKmJCwZL-DMk-w/zh-cn_image_0000002807502656.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DE85F585188BE100097D688C1C4205A0F4DCB2A76A550DDB012682E5637F51F)

**Operation Analyzer平台问题详情**

平台的问题详情页同APMS平台功能相同，开发者可查看故障分析与修复建议排查问题。如果修复建议不能支撑解决问题，可进一步查看堆栈信息、现场数据、符号表进行具体分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/PtfCibuFSX6XalxxLWbYAw/zh-cn_image_0000002807782648.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB907C3EB9FC0522FF188F9766EF678EF6695F42C44714DB2CCAAB9FD3459FB8)

开发者也可以查看问题分布图表，定位问题高发的应用版本、设备型号与系统版本，辅助进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/0WNONZfgQCGDektLTXdLJA/zh-cn_image_0000002835662649.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=3376DEED7D2D8EDECC51F5664AD79BC0128D17767635B9B19A76C3C33E67DE60)

**Operation Analyzer关联离线符号表**

Operation Analyzer平台提供了堆栈还原的能力，上传符号表（.so/.map/.json文件）完成堆栈还原（已有符号表则不需要上传），辅助分析问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/hWJzudFORHKEIw_Zf7PTPQ/zh-cn_image_0000002835942651.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=519A44627D9BCC9E6668CC1B382F63CF8FAC5F852E4D42E9FC84ADE01FD98728)

上传符号表步骤如下。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/LcUj50UNS9uYCVI9UCjeag/zh-cn_image_0000002807502658.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=3073B0DBE63C354CE6BDB62FD541A9CAC312BF3FDC23AFB45ABD15E6E14EC384)

**Operation Analyzer关联代码**

堆栈还原后，Operation Analyzer平台可将故障处与项目代码相关联，单击故障处可跳转到对应源码中，可辅助开发者更高效地定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/AHAahlj1QbC6-DN32KAJGA/zh-cn_image_0000002807782650.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A8AC4D850B074163F11E91F826610799DB1B988496FB1CF57D7821A222462CF)

查看故障处源码步骤如图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/rtHZUSCIQ6aTcAZNLsu4LQ/zh-cn_image_0000002835662651.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BDD4D5FF4E63159D7552D7393D0605D5A18B3933F2457B3CDBE08515BF7CF15)

### 问题修复

Operation Analyzer平台会给出故障分析与修复建议，开发者可根据修复建议修复问题代码（Best Practices为问题定位指导链接）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/PfX0o6BwQ7uPY1hrkGURwQ/zh-cn_image_0000002835942653.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=E36E21A232B5427FFC78DDACBF58A77A96DB4F5EDA463E40F17921246B68F125)

## 基于DevEco Code平台分析

### DevEco Code平台

DevEco Code支持通过npm包管理器进行分发，开发者可以在系统命令窗口或PowerShell中全局安装后，独立调用相关命令，灵活性高。同时，DevEco Code也支持在DevEco Studio的集成终端中直接使用，开发者无需额外配置即可在DevEco Studio终端调用相关命令，操作便捷。

开发者可通过以下链接完成DevEco Code平台的[下载与安装](https://developer.huawei.com/consumer/cn/doc/doccenter-deveco-studio/ide-deveco-code-install)。

### 案例分析

**开发者定位流程**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/grStC1O_SZC3W3I_WfI60Q/zh-cn_image_0000002807502660.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=4834442D35035B149909A7FD099E5C571237C2C19A2B465E87005716C7A9FC9D)

**启动与登录**

在源码工程目录下打开DevEco Code并且登录。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/BHCobFToQNe3v5xtz72IZA/zh-cn_image_0000002807782652.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9B1F51A4B6E5E53DA447C0B6E6E66818BB3BD33FC27C2D9548633312DCD0EC1)

**关联DevEco Studio**

在输入框中输入DevEco Studio的安装路径进行绑定。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/wtjZQJhfQmG_8rc6MxcOUg/zh-cn_image_0000002835662653.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=46E12D9C7BC6C094839CF51A8784FD3F396A233E77BA44EAFF4ACB7942F7D80A)

**获取崩溃日志文件**

从APMS平台的故障详情页面下载崩溃日志文件，这里以CppCrash日志为例，或者通过[示例代码](#示例代码)工程触发一个CppCrash日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/lMx81-iOQBmZrEwaY5fcwA/zh-cn_image_0000002835942655.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B16A62953DD26E72FC9AA5344424382DC72A8A2C593AEC8A2AF6D66C0BBE83D)

**下发提示词**

在输入框中输入提示词：/analyze 帮我分析一个CppCrash问题，日志文件路径为（CppCrash日志文件的路径）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/4vWHeTEOQ76CgXN-d9GXRA/zh-cn_image_0000002807502662.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B6E374F3D7CED67B5A5B59C324CF2D4B4E42C90347FF471C413337886837EA1)

**分析结果**

DevEco Code可对日志内容进行分析，输出判别结果、问题根因、分析依据、问题代码行、修复建议，并生成HTML报告文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/coP2jBJMRUeFFwq0qRO6Dw/zh-cn_image_0000002807782654.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F29EABA83479B447F0E5DE509C1052DE463CE4D5959E26D4B705ACB41656E89)

**HTML报告文件**

这份HTML报告是DevEco Code生成的CppCrash分析报告，主要包含故障基本信息、根因分析、三级根因定位、证据链、根本原因、根因模块、修复建议。正文包含故障信息、分析证据、根因判定及代码级修复建议，支持锚点跳转与打印。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/ic_5Mtx-QaK1SezZ6uZOpQ/zh-cn_image_0000002835662655.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=63E6E4A8B777646CF33DF9B03779DB6059FAFB0561B07A2C9890F4495E9B5E01)

**执行修复**

开发者可查看故障分析信息，确认后在输入框中输入提示词：请修复。DevEco Code将自动完成问题修复和验证，并输出结果说明。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/N8bQKRe1SN29oLbAbI1wow/zh-cn_image_0000002835942657.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=1803299F1DA54DA21A32935B8EE48D6BBA26E99866F7BC931848D109198C0A97)

### 示例代码

[内存越界（踩内存）分析](https://gitcode.com/HarmonyOS_Samples/BestPracticeSnippets/tree/master/AppCrash)

