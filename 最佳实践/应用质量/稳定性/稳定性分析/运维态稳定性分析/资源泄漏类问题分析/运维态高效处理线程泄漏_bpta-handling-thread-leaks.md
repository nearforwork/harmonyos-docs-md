# 运维态高效处理线程泄漏

## 概述

线程泄漏是指程序在运行过程中，动态创建了线程，但没能正确释放或终止这些线程，导致线程数量持续增长。每个线程会占用一个线程栈，线程泄漏会导致内存泄漏。如果线程持续占用CPU，还会使CPU资源耗尽，最终导致应用前台闪退或系统查杀后台应用。本文主要介绍在运维态下如何通过应用质量管理（APMS）平台（[业务介绍](https://developer.huawei.com/consumer/cn/doc/doccenter-monitoring/agc-help-apms-introduction-0000002236333914)）进行线程泄漏的监控、分析、定位与修复整套处理方法。

## 运维态线程泄漏分析流程

### 标准化排查流程

排查流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/3gcHa4pGRoO4ngDUK9jmng/zh-cn_image_0000002729540781.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=30DA2538EB185E753E1F1FB80AAF5AD538BF5C7DFCBB2D6F1253910377537B7F "点击放大")

**排查步骤**

**1.故障预警配置**：在APMS平台配置线程泄漏监控告警规则，设置监控时段、频率和触发条件。

**2.问题发现与筛选**：通过故障预警或主动分析页面，筛选THREAD_LEAK类型的泄漏问题。

**3.关键信息提取**：分析故障模块、发生次数、影响设备数等关键信息，定位高优先级的问题。

**4.根因定位**：通过证据链、现场数据和创建线程调用栈，深入分析泄漏原因。

**5.修复与验证**：根据修复建议优化代码，并验证修复效果，形成闭环。

### 指标监控与关键信息提取

**资源泄漏监控信息详情**

故障分析表格会将相同根因类型的故障聚类并排序。表格会展示故障模块、发生次数（占比）、影响设备数（占比）等关键信息，开发者可以通过发生占比和故障模块结合业务实际情况找出高优的问题，并在问题状态和优先级这一栏做出标记，优先解决高优先级的问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/8lJoxdmvQr2QSCyxMMJQuA/zh-cn_image_0000002699661556.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=478B7C7FAF2E7A18748208E6CE5AFCD4445AE3914EB3E95F31968D686F770574 "点击放大")

**关键指标说明**

* **问题特征ID**：按照故障模块信息生成的哈希值。
* **故障模块**：发生泄漏的模块或组件，用于定位问题范围。
* **发生次数（占比）**：泄漏问题发生的频率，帮助判断问题严重程度。
* **影响设备数（占比）**：受影响的设备数量，评估问题影响面。
* **最大泄漏数**：单次泄漏的最大线程数量。

**故障详情页关键信息提取**

故障详情页如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/eB1h2wCARb-XuH5-D0Mwjg/zh-cn_image_0000002729420829.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5A184E984798A362887E29D10BA32CD33B2F2173241DD9BFC7196E92D838060 "点击放大")

**证据链**

证据链列表包含以下诊断依据：

* Top 10泄漏线程：按泄漏数量从高到低排序；
* Top 10线程故障模块信息：按线程名称和堆栈聚合，展示对应调用栈帧，按调用频次排序；
* Profiler：呈现线程创建时的原始调用栈；

综合上述信息，将线程名、故障栈、创建栈与业务代码关联分析，可系统性地追溯线程泄漏的根本原因。

证据链列表界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/7PMudChyRLSjPa3aYhxmPA/zh-cn_image_0000002699821464.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=F16CB2F191ABCDFCBEC37BA17EB795C126F30E137C52E09ADC952AFBA6124A92 "点击放大")

**现场数据**

现场数据展示的是线程泄漏时线程内的调用栈，并按同名线程数量的大小排列。疑似泄漏点为数量最多的线程中最后调用的应用栈帧或非公共系统栈帧。非公共系统栈帧指系统框架层中非公共实现的函数调用帧，区别于无分析价值的公共系统基础栈帧。开发者可根据疑似泄漏点分析线程未退出的原因。

现场数据页面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/Q8lPYa8RQjuk3gjsM8lQ0g/zh-cn_image_0000002729540783.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=210F54D9056D4BD4BC594BE963FDCB6C2445D44DCDFDBCC5BE2EF8DC25E40B9A "点击放大")

**创建线程调用栈信息**

创建线程调用栈信息中可查看创建线程的详细调用栈，通过分析泄漏线程创建时的调用栈信息，并关联业务代码进行综合诊断，可有效锁定导致泄漏的具体线程及其创建逻辑。

创建线程调用栈信息页面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/NWePY880SmijMFaaqWkfUQ/zh-cn_image_0000002699661558.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=840E5CD05F6C95FDA713AE8AD0AB33B1FF0DE546777C83508AADB1B0929B8297 "点击放大")

## APMS平台线程泄漏分析案例

### APMS故障预警

可以在故障预警平台的故障告警页面新建告警。根据实际的业务情况，选择合适监控时段、监控频率、告警触发条件以及其他告警指标，其中线程泄漏对应的指标类型为THREAD_LEAK（线程泄漏）。

故障预警配置界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/ZHtt3ZbdTcKzEEqPTYIgwg/zh-cn_image_0000002729420831.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=681208653E859C23D44CF9ED709630D1273B496854D71DD7A771D9D5939A1E14 "点击放大")

创建告警之后，故障触发后台会开始收集数据。当泄漏达到告警阈值后，会触发故障预警。

故障预警通知如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/e5U2HRbAROKOsBSr19o8Hw/zh-cn_image_0000002699821466.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EC403DE343B2833F4957918A004C4CDC35E8F8F74D88F5187092B0FEA30BCC0 "点击放大")

### 问题查看与聚类

**聚类规则说明**

聚类规则请参考[线程泄漏聚类规则](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/resource-leak-guidelines#线程泄漏聚类规则)。

**Top问题查看**

在左侧页面APMS菜单下的故障分析菜单中，在资源泄漏页签下选择泄漏类型为THREAD_LEAK，单击查询按钮过滤出此应用的线程泄漏问题。

线程泄漏查询界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/AXF6dXt1TBygeGR288VD3Q/zh-cn_image_0000002729540785.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=F61FDBCEEC2C526313D99BE4BC66EC0D3AB19F0D45061CB470521559B7B7199E "点击放大")

在资源泄漏信息详情中，可查看当前应用的线程泄漏情况。

资源泄漏信息详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/rXieB2rCQziupqj3tEsHrw/zh-cn_image_0000002699661560.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5F355BCA603AC176146B8BE7491DF042261304331B2A342D59C0770BB0CF7C4 "点击放大")

### 根因定位与分析

**证据链分析**

证据链列表汇总了线程泄漏详情。开发者可依据泄漏线程、堆栈及优化建议，定位并修复问题代码。

经分析，本次泄漏核心为线程example.test（泄漏数量1002），关联模块libentry.so及方法LibuvAsyncStartLeakTask()应作为排查重点。

证据链详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/JnbwNOmpRve3RXcHHDsyWA/zh-cn_image_0000002729420833.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEDBA678E1BDC58EBF914940D9BC19857E4EF421EDBC57624069DFB3829400E2 "点击放大")

**现场数据分析**

现场数据按照线程名称和线程堆栈进行聚类并按线程数量的大小排序，进行堆栈还原（上传符号表将异常堆栈解析成源码对应的堆栈）后，开发者可根据疑似泄漏点定位到具体的代码行并结合代码分析线程未退出的原因。

现场数据详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/aE_F8pcpSDmLIEi0eo0_Zw/zh-cn_image_0000002699821468.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=28EDAB6286D6ACAC1FDE28EFF223FC08BA9C329618615792190485690EAC8D93 "点击放大")

**创建线程调用栈信息分析**

创建线程调用栈信息是应用发生线程泄漏故障后，系统抓取创建线程的详细堆栈信息。开发者可参考泄漏堆栈，进行堆栈还原后，结合代码分析具体的线程泄漏根因，并进行修复。

创建线程调用栈信息详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/GyTTI6d2TWO3jT8SseOYYw/zh-cn_image_0000002729540787.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=81F6F2F086298F2EFB9FBBFA702DB3BDF927E17D1123E980F2E43E187D185E04 "点击放大")

**下钻分析**

下钻分析的核心逻辑是从一个汇总的指标或表象问题出发，将其拆分成多个组成部分，然后挑出最关键的线索继续向下拆分，不断重复这个过程，直到定位到具体的根因。平台会根据故障特征ID进行聚类并筛选TOP应用版本，系统版本以及设备型号。开发者可根据此重点关注问题高发的版本及设备，更精确的定位问题。

下钻分析界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/7nmyL1VwRzOqVQso05EJSQ/zh-cn_image_0000002699661562.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D924A3736B8180D19168996CAEB5EE101CD79D9DCE630E6D2E8F4376A8244C3 "点击放大")

### 修复建议验证与闭环

**修复建议**

故障详情页面会提供修复建议，开发者可以通过给出的建议优化代码。

修复建议界面如下所示：

**应用发布**

应用发布之后，更新平台告警规则，并持续关注新版本的线程泄漏数据。对比修复前后的问题发生率，确认修复是否有效。

## 基于Operation Analyzer平台分析

Operation Analyzer平台是指DevEco Studio的Operation Analyzer插件。在DevEco Studio上可以通过此插件查看到应用对应的故障数据，数据和APMS平台上一致，开发者在IDE上也可以使用相同的方式分析运维态的泄漏问题。

### Operation Analyzer平台入口

打开DevEco Studio后，在Tool Windows栏的Operation Analyzer进入平台，单击后根据包名选择应用，再单击资源泄漏（Resource Leak）即可查看该类故障相关数据。

Operation Analyzer平台界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/TQKS7iS5TeuifaqTRv3U9Q/zh-cn_image_0000002729420835.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=1618FD3FF0D1763195CB0CA0941544D7AFA0FBF648B4ACF7F86FBF6753C45EA2 "点击放大")

### 问题分析

**分析证据链**

证据链列表汇总了线程泄漏详情。开发者可依据泄漏线程、故障模块及Profiler信息，定位并修复问题代码。

Operation Analyzer证据链界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/-gHQe9JIQhOrp_q82c9sPw/zh-cn_image_0000002699821470.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CD23235A9F8299BAF793DD99D7E2A1495065465E73AB75E19CD02AC6D315E21 "点击放大")

**分析现场数据**

现场数据按照线程名称和线程堆栈进行聚类，并按线程数量的大小排序，优先查看线程数量最多的线程堆栈。

现场数据界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/cCAV9evXRwKasAzgpIhCOg/zh-cn_image_0000002729540789.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3C59DF187E8132A66B4ABFCD0D391176B1F17705ED1E755E3C32F053AA17CD2 "点击放大")

**分析创建线程调用栈**

创建线程调用栈信息是应用发生线程泄漏故障并达到一定条件后，系统抓取的堆栈信息，存在一定的滞后性。开发者可参考泄漏堆栈，进行堆栈还原后，结合代码分析具体的线程泄漏根因。

创建线程调用栈界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/sEaplqxlTs6fPs47sofmEw/zh-cn_image_0000002699661564.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=36A311CEE33F4E46E588CE41B71B082895467AC0147CF32305925202FE5EC5DC "点击放大")

**Operation Analyzer关联离线符号表**

Operation Analyzer平台提供了堆栈还原的能力，可以通过上传符号表（.so/.map/.json文件）完成堆栈还原（已有符号表则不需要上传），辅助分析问题。

关联离线符号表界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/icKaVm7rRbervFcRVw1ryw/zh-cn_image_0000002729420837.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=C82DB276A91DC6079D88799CDC5473FB26801C1D48E9B6184668927E96A77319 "点击放大")

上传符号表界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/_yefj6IdTuic4D_Qw6k-Dw/zh-cn_image_0000002699821472.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB2FA9B41A365CF73342A2E43EC4C60AD759677FB19C08D8014375890A9ED1ED "点击放大")

**Operation Analyzer关联代码**

堆栈还原后，Operation Analyzer平台可将故障处与项目代码相关联，单击故障处可跳转到对应源码中，可辅助开发者更高效的定位问题。

关联代码界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/m_vO9TR7SCiBaDYatybOhg/zh-cn_image_0000002729540791.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=5030DF426E43567E34919167AD40A9C78A6286E7F49C3846B6DB5E47EEE80780 "点击放大")

查看故障处源码步骤如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/81Bx53tOTvGgDnUedW5cbQ/zh-cn_image_0000002699661568.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=417A008102A55DC24C0A78DE24EC640B26EAAFD2BED1535D7A38D71F0205258C "点击放大")

### 问题修复

Operation Analyzer平台会给出故障分析与修复建议，开发者可根据修复建议修复问题代码。

问题修复界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/XfM3IE7OTSSVMumiY8ZlwA/zh-cn_image_0000002729420841.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=C10CAEBBF46BF7D28D747EAFE7332A64ECC639815E67A42300C2E24CE94B6E09 "点击放大")

