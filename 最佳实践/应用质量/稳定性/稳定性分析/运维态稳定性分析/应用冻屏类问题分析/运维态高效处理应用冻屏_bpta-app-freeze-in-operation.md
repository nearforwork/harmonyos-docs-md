# 运维态高效处理应用冻屏

> 说明
>
> 本文章依赖的应用质量管理服务（APMS）仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

## 概述

应用冻屏是影响应用性能的重要问题。本文介绍在运维态下如何通过APMS（Application Performance Management Service，应用质量管理）平台（详见[业务介绍](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apms-0000002235870062)）对应用冻屏事件进行标准化排查、分析、定位和修复的闭环流程。

## 运维态应用冻屏分析流程

### 标准化排查流程

排查流程如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/thaIqUEVTX-sEpSehFdxiA/en-us_image_0000003600201920.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=6946650CB6881DB96E4B3C7576211BDAC84A8E625ADEED70B764AAFD28BA7880)

**排查步骤**

1. 在APMS平台配置应用冻屏监控告警规则，按需设置监控时段、采集频率及告警触发条件。

2. 依托APMS故障指标与故障分析页面，筛选冻屏类问题，查看冻屏趋势、TOP问题列表及TOP耗时函数。

3. 分析故障所属模块、发生频次、受影响设备量等核心指标，识别高优先级问题；进入问题详情页，结合AI分析结论、证据链、现场上下文及采样栈日志，深入分析冻屏根因。

4. 参考修复建议完成代码优化，验证修复效果，实现问题闭环管理。

### 指标监控与关键信息提取

**应用冻屏监控信息详情**

在故障分析页面中，开发者可查看应用的TOP问题列表，结合业务场景对问题进行描述，标记优先级与问题状态，优先处理未修复的高优先级问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/1MFnPtTsSiqY7JHuXfLBXw/en-us_image_0000003600082432.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBB4E2614E60CD5105AFC7B91EC3C372690C2A112BB7CF7A0221B5A1A9C739C6 "Click to enlarge")

页面也展示应用的TOP耗时函数，开发者可重点关注问题高发的函数并结合业务优先级进行修改优化。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/gxK7H6F6RxK23Zr5vO1Aqw/en-us_image_0000003600142379.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FBDFDA784C8EC32545543829CBE6BF1158FF1A1C697BE48CC71FF3E51641C7A "Click to enlarge")

**关键指标说明**

* 故障模块：发生冻屏的模块或组件，用于定位问题范围。

* 发生次数（占比）：冻屏问题发生的频率，帮助判断问题严重程度。

* 影响设备数（占比）：受影响的设备数量，评估问题影响面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/v55v5gCDQYqCsfx6pWXvrg/en-us_image_0000003600201921.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=97A364E3DED93EF583C15053B90D8FFAF07BC56889FF816DF821919F1B594C78 "Click to enlarge")

**关键信息提取**

开发者在分析冻屏问题时，需要重点关注问题详情页的以下信息。

* 冻屏趋势图表：在问题详情页下钻分析可设置筛选条件，查看冻屏在不同时间、不同版本、不同设备维度的发生频率。例如，某次版本更新后该类冻屏量激增，通常表明新引入的问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/byL3l1Z2S4eHsXjjJNiZDg/en-us_image_0000003600082433.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4D173857D6E9D1823DCF35A03EB059DA563C5BDCF8F34917A474F0752863875 "Click to enlarge")

* 环境上下文：包括设备信息、系统版本、应用版本、前后台状态等，帮助判断冻屏发生的具体环境。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/LSnFYKswS82hTXueHLK9vA/en-us_image_0000003600142380.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=106E26B76D094A6305F984917FB61FBD3D4AB570C3673CDEEBB2B8D0CFE95366 "Click to enlarge")

* 证据链：证据链可查看堆栈信息，问题堆栈会有红色高亮显示，可查看问题发生的业务代码位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/B2pci2qDSzCmj5X9hmI_zg/en-us_image_0000003600201922.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CB27B48BEE69BA26D4118EF7CF8EF68E4C8B5ECEF129D2FE3CCEE1955132D74 "Click to enlarge")

## APMS平台应用冻屏问题分析案例

### APMS故障预警

可以在APMS平台的告警规则页面创建告警。根据实际的业务情况，选择合适监控时段、监控频率、告警触发条件等，应用冻屏的指标类型为APP_FREEZE。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/qLQtAiXyRVWGym8u8PkSqw/en-us_image_0000003600082434.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED6A369DB9A72B1BF44BFA102B9B9430E9F4FA9AD6C9EC29492AD36AFE6D89B0 "Click to enlarge")

配置告警规则后，当应用触发冻屏事件，设备会上报故障信息。APMS平台会开始收集后台数据，当满足告警触发条件后，APMS平台会触发预警。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/8SHbz92mTqSOsbzui5r7RA/en-us_image_0000003600142381.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=B73E03D89F6407FD066D1E8CA29AF725F8E24A0BC581C6350F6D5903F17D2DB8 "Click to enlarge")

收到预警后，可以单击"查看"进入故障指标页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/1YiuG5_XR7S-X10a4FCd7A/en-us_image_0000003600201923.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=391051FE812BBD2FE6DD53817F13054AB6B27D5B6DD656C629D74768EA643C15 "Click to enlarge")

页面包含趋势分析、维度分布和问题列表。开发者可在界面上设置不同的筛选条件，对冻屏问题进行个性化分析。单击TOP问题列表中的"查看"，可进入详情页查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/zhgvbkzlTZi0iFu2jCVcaQ/en-us_image_0000003600082435.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D0CC22C1EEFB909DC49D11097C4DD70C72C9A98F03232BC565583E6B1D0E26B "Click to enlarge")

开发者也可以直接单击故障分析页面，经过条件筛选后可查看具体的TOP问题列表，单击"查看"可进入问题详情页进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/sXZeHzhGToqFFU_qAfCHKg/en-us_image_0000003600142382.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DFBEA429A9A3958CBA9AEBA0E1C796EB394632F8E421B5A290DCBBF076C6C7C "Click to enlarge")

### 问题查看与聚类

**聚类规则说明**

平台根据以下规则进行问题聚类。

* 相同特征ID：将具有相同特征ID的问题聚合在一起。

* 相同函数名：平台将同一函数发生的冻屏问题聚合在一起。

**TOP问题查看**

进入故障分析页面，可以设置不同的筛选条件对冻屏问题进行个性化分析。筛选条件设置完成后单击"查询"，即可查看指定时间范围和条件下的三类指标数据的变化趋势，包括冻屏率、冻屏次数、冻屏设备数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/M2BfihwkTo2l2PWCL9fT4Q/en-us_image_0000003600201924.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=F86C67DC249AC62E9C1987F2C279AE8221C509E9D0C0A38D5F055DC88AAB29EE "Click to enlarge")

**TOP根因聚类**

完成筛选后，开发者可进一步查看TOP问题列表。在问题列表中，每个问题都是同一类问题的汇总。APMS平台会将具有相同特征ID的问题聚合成一条记录，并按照发生次数进行排序，开发者可高优先级处理TOP问题。单击"查看"进入问题详情页，进一步查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/3s7X9WQWSqy2SQdVglzImA/en-us_image_0000003600082436.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=3856793BC99FF5E38620033C9814575CE5069820F68B7C24BA37C2EBF503BFFD "Click to enlarge")

开发者也可以查看TOP耗时函数。APMS会根据函数名，将相同函数发生的问题聚类成一个记录，并按照故障出现次数进行排序，开发者可根据函数名排查业务逻辑。单击"查看"进入问题详情页，进一步查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/prPcdYQMTiKpHN2vfQV6gA/en-us_image_0000003600142383.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBC5CE3D29699ABA89D69ED1344B3D9DF6557E2D9E55EE32D4610F662D19CB1E "Click to enlarge")

### 根因定位与分析

**基础定位信息**

单击应用冻屏信息详情列表某个问题进入详情页后，APMS将提供以下核心分析信息，帮助开发者定位根因。

* 问题概要：展示问题的核心身份信息，包括问题特征ID、故障原因、故障模块，帮助开发者快速判断冻屏的基本属性。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/hv83Y7zOSV6nSRa_54FcvA/en-us_image_0000003600201925.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB39E7783DFA34169F0DAF3D35F0105B55244BEAB53B8B82FB80F3C5FFBEBCEA "Click to enlarge")

* 聚类数据：基于堆栈关键行和过滤条件，筛选同类故障并进行聚类，从而帮助开发者评估问题的影响范围与严重程度。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/lf1viv6yTiqmkhAXaK2cIQ/en-us_image_0000003600082437.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA28F75A30D769CFC2ACF56E7A26640FC60A53C189A71A6FC5998B92DE459410 "Click to enlarge")

* 分析报告：提供问题发生时的完整上下文，包括环境信息（设备型号、系统版本、ROM版本、前后台状态等）、堆栈信息和日志文件。平台基于分析结果给出修复建议，辅助开发者高效完成问题排查与闭环。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/7qLbCmOsT5GR4J3jZbeUtA/en-us_image_0000003600142384.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=A12EA07EBC7211E990D3812D5AA3FCE02BE847E9D9CCBAC4009607342CE952A4 "Click to enlarge")

* 故障详情：可根据平台解析出的故障原因，参照修复建议定位代码问题，完成问题修复与验证。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/VljQoz8nSDyR-myI4wt7ng/en-us_image_0000003600201926.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9FADB46D1F39289E5FC305D75941C68A007903890A91F8545256312A6B54774 "Click to enlarge")

* 证据链：证据链会展示问题发生的堆栈并标出故障处，同时会说明问题根因的判断依据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/ucfek1FpRwiydQ12dhHwNg/en-us_image_0000003600082438.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8F71050B115918089B315A3ABE7272491D3387C97B573AD90C576FEA195B402 "Click to enlarge")

* 现场数据：现场数据为开发者提供冻屏时刻的完整运行上下文（包含堆栈信息、页面导航轨迹、CPU信息、内存信息与热档位等），便于精准还原用户操作路径与触发场景。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/S9yeO9XfTjK3SxnZsba6WQ/en-us_image_0000003600142385.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=B81D00F883FB4977608999E4E63714B4B1C717EC2E7F53BF2E4E1E415F8CA620 "Click to enlarge")

* 采样栈日志：通过上传符号表文件（.so/.map/.json），可将混淆后的堆栈地址还原为可读的代码行号与函数名。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/uyXIlLKAT1mCYd7fBmuHPg/en-us_image_0000003600201927.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0E6A5E6832908EB0B936B2A806D0C4FE1E13E9792CC14B0CF6244206832E7BC "Click to enlarge")

**下钻分析**

下钻分析的核心逻辑是：从一个汇总的指标或表象问题出发，将其拆分为多个组成部分；然后挑出最关键的线索继续向下拆分。重复这一过程，直至定位到具体的根因。平台会根据聚类ID或pathname（函数/so路径名称）进行聚类并筛选TOP应用版本、系统版本以及设备型号。开发者可根据此重点关注问题高发的版本及设备，定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/L9oVKQbrQ7mdhaFvJ89M6w/en-us_image_0000003600082439.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA82405CF2AC54AD28C4245BBFC487B8958B583C18B0F99CD992C427B2F6B3B6 "Click to enlarge")

**AI分析**

平台提供了AI分析日志的功能，会解析问题堆栈，并给出问题根因以及修复建议，协助开发者处理问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/rKaAmGMkS86we71UZ4YGBw/en-us_image_0000003600142386.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=5879B73292424DF3950F751511BBB902B73E24A0AB967A514A03773700CDD90C "Click to enlarge")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/Ssl_ZnFJR7OHuPSDgLAC-Q/en-us_image_0000003600201928.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=EEA390CF914F0783306A752B917D15D20BBB80E62508E246DD688B7A7D40E16F "Click to enlarge")

### 修复建议与问题闭环

**修复建议**

故障详情页面会提供修复建议，开发者可以参考建议内容优化代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/--DwCmbMSPaI1hLuZMtSOQ/en-us_image_0000003600082440.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=42AFC935BF8D739016DC4DC9A5C1CD3EC8912C773A0CA4F70AA67F9E45F9DAA1 "Click to enlarge")

**问题闭环**

1. 修改问题之后，可以在分析页面的问题列表中，将对应的问题标记为已修复，并关注新版本的冻屏数据。

2. 对比修复前后的问题发生率，确认修复是否有效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/q6ZFN8DoTz-gvrOaHxtatA/en-us_image_0000003600142387.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A9590092C7287B81F975F911198FD324CBC5B433D734A1F0B7BD70CC4A81C80 "Click to enlarge")

**故障模式库**

故障模式库收录常见的应用冻屏事件，针对不同的冻屏事件提供最佳实践和修复方案；同时提供案例库收录冻屏问题案例和解决过程。开发者可以根据故障匹配到对应的案例，优化问题。

## 基于Operation Analyzer平台分析

Operation Analyzer平台是指DevEco Studio的Operation Analyzer插件。在DevEco Studio上可以通过此插件查看到应用对应的故障数据，数据和APMS平台一致。

### Operation Analyzer平台入口

打开DevEco Studio后，在左侧可看到Operation Analyzer图标，单击后选择应用，再单击应用冻屏即可查看该类故障数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/3njJ0uL6TFOn9mfGcXz9Eg/en-us_image_0000003600201929.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA13A83191614788F702BB380AC5833D0488FC7AEE4841C8E1CF1C417E889C26 "Click to enlarge")

如果左侧没有出现Operation Analyzer平台图标，也可通过上方导航栏的视图窗口进入。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/nk9Hvk7ZSiWRaaVGtIDFqg/en-us_image_0000003600082441.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=B66929E23D22E7A68C9AB6418F47B71278A56C8B410E35F0D5A3609CD324E750 "Click to enlarge")

### 问题分析

**Operation Analyzer平台问题查看**

开发者可自定义筛选条件筛选需要查看的问题，可单击问题列表中具体的问题进一步查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/cxdLsmG9R_eIpC6pFUGfnQ/en-us_image_0000003600142388.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=437971DC5120AC8AFD7CCE3EAE1F462A17A7E95A6266C28D33BDC8D29B7724EB "Click to enlarge")

开发者也可以单击耗时函数列表，然后单击具体的耗时函数，进一步查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/4Nqj_M5oQ0-AvC0_vNyC4A/en-us_image_0000003600201930.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=419613EBF8D1D2B1B2FAAF1AE8C619710AE1A9139F9215FFBDED5CE1E118A47F "Click to enlarge")

**Operation Analyzer平台问题详情**

平台的问题详情页同APMS平台功能相同，开发者可查看故障分析与修复建议排查问题。如果修复建议不足以解决问题，可进一步查看证据链、现场数据、采样栈日志进行具体分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/kCh1UJLVQT2uM2Nkmd_a5A/en-us_image_0000003600082442.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=51F3996829C103B9C7A1D231AD57973F58D81A1BFC87A8D4ED86F82EBC88F105 "Click to enlarge")

开发者也可以查看问题分布图表，定位问题高发的应用版本、设备型号与系统版本，辅助进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/ZLQ2z1XbSfSJ64PfTKoXzw/en-us_image_0000003600142389.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BE6A3194D48CD8E60049180BA21DC276EA67037EC594A76F78948757E6C84C6 "Click to enlarge")

**Operation Analyzer关联离线符号表**

Operation Analyzer平台提供了堆栈还原的能力，可以通过上传符号表文件（.so/.map/.json）完成堆栈还原，辅助分析问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/r07LBqYORO2r3FN9HAfMfQ/en-us_image_0000003600201931.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=030EE1F0E57A5CD10CE4ACBC10CAB5205318BD0810447339D3AC19FB79E4D269 "Click to enlarge")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/Ad7bPvH4Tp-QWV-I0YSF0Q/en-us_image_0000003600082443.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=956E8305E037FDC24DE53A53B790DD3794FB3B8FFF5BDC218534D9598E240A9F "Click to enlarge")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/VnspYzHIRgimFXaEk1DLkA/en-us_image_0000003600142390.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=7688CDDEEBBCB0B93BA0A272142D09268804DB28026BB276F863EF9BC5BDC9C2 "Click to enlarge")

**Operation Analyzer关联代码**

堆栈还原后，Operation Analyzer平台可将故障处与项目代码相关联。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/AZMJM9P9Ta6REuzWTb2NLw/en-us_image_0000003600201932.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF535E688D389927E488E7C5BF9969EBAEA2C44D32BE2A73FDBA39B2BADD9006 "Click to enlarge")

单击故障处可跳转到源码中对应的代码行，可辅助开发者定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/S55sHJM4TJu-A76DovsE2A/en-us_image_0000003600082444.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAC8C11BE3ED02D2922723A7F9FB7686B184F472A5BF41B0DD3765B57EFA6C3A "Click to enlarge")

### 问题修复

Operation Analyzer平台会给出故障分析与修复建议，开发者可根据修复建议修复问题代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/HhF-hXXBSu68Xaib3FpRdw/en-us_image_0000003600142391.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=A40383D446205F07184F0E2983C324F0E7307376483BB32A8BDA5858D4ED24B6 "Click to enlarge")

## 基于DevEco Code平台分析

### DevEco Code平台

DevEco Code支持通过npm包管理器进行分发，开发者可以在系统命令窗口或PowerShell中全局安装后，独立调用相关命令。同时，DevEco Code也支持在DevEco Studio的集成终端中直接使用，开发者无需额外配置即可在DevEco Studio终端调用相关命令。

DevEco Code平台的下载与安装方法请参见[快速入门](https://developer.huawei.com/consumer/cn/doc/doccenter-deveco-studio/ide-deveco-code-install)。

### 案例分析

**开发者定位流程**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/CWFS-kJIShKwi2cSsE-qlg/en-us_image_0000003600201933.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD3D53772346CFFBB3CC9B5341CEAE0A6C2E6C5E0384E46F8A48E58F86E19102)

**启动与登录**

在源码工程目录下打开DevEco Code并且登录。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/TDLmuaoqSpKcCFGm2AD2SQ/en-us_image_0000003600082445.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=86AEDCC7E95F49237176899F23AD034B4CF00148345B90DF89049340405767D2)

**关联DevEco Studio**

在输入框中输入DevEco Studio的安装路径进行绑定。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/erVepCwsTa-kA2V7xcHH4A/en-us_image_0000003600142392.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A9A829E86DC51681EA30A6B98F8593B66CEB88DA2851CBDFC425BFC8CD26E45)

**获取冻屏日志文件**

从APMS平台的故障详情页面下载冻屏日志文件，这里以APP_FREEZE日志为例，或者通过[示例代码](#示例代码)工程触发一个APP_FREEZE日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/CoWXNbxeQXmrQrxmGWITdA/en-us_image_0000003600201934.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=3220E75ED3F5C663DBBA93991B3F9A93195BF2876AC1D8E75614655DE5779CA3)

**下发提示词**

在输入框中输入提示词：/analyze 帮我分析一个APP_FREEZE问题，日志文件路径为（APP_FREEZE日志文件的路径）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/0irXLfngRXeUiKI4kL2ooA/en-us_image_0000003600082446.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=0269E7EB4EA5734229C10EFE6CAF6DCC4C89A479EEAD515CE08CD8C6FD0D523C)

**分析结果**

DevEco Code可对日志内容进行分析，输出判别结果、问题根因、分析依据、问题代码行、修复建议，并生成HTML报告文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/6j_ii2mCRMyfERV2bXXFBw/en-us_image_0000003600142393.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=A259899A9D74E3578F18AF2403ADDCBC447ABD2D2F3467A4D8DE612E3BDDFA27)

**HTML报告文件**

这份HTML报告是DevEco Code生成的APP_FREEZE分析报告，主要包含故障基本信息、根因分析、三级根因定位、采样栈热点函数分析、根因模块、修复建议。报告支持锚点跳转与打印。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/bOVj5gEuQ2qVDwSKgTyXcg/en-us_image_0000003600201935.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1BF46E1945587DD58754F7B97AB28D021B950B754FEFDF851B0024136FA7D09)

**执行修复**

开发者可查看故障分析信息，确认后在输入框中输入提示词：请修复。DevEco Code将自动完成问题修复和验证，并输出结果说明。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/OIi5o1osQbqv4CZGTuS7Bw/en-us_image_0000003600082447.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0C94D5B97A6F1CEB5E1C99B2DF45EC7B12C2A1BF9C0FE7F5FF55CD625F34076)

### 示例代码

[AppFreeze问题分析](https://gitcode.com/HarmonyOS_Samples/BestPracticeSnippets/tree/master/AppFreezeCorruption)

