# 运维态高效处理线程泄漏

## 概述

线程泄漏是指程序在运行过程中，动态创建了线程，但没能正确释放或终止这些线程，导致线程数量持续增长。每个线程会占用一个线程栈，线程泄漏会导致内存泄漏。如果线程持续占用CPU，还会使CPU资源耗尽，最终导致应用前台闪退或系统查杀后台应用。本文主要介绍在运维态下如何通过应用质量管理（APMS）平台（[业务介绍](https://developer.huawei.com/consumer/cn/doc/doccenter-monitoring/agc-help-apms-introduction-0000002236333914)）进行线程泄漏的监控、分析、定位与修复整套处理方法。

## 运维态线程泄漏分析流程

### 标准化排查流程

排查流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/pakIIyKxRMKv0DYsZvi4eg/zh-cn_image_0000002810551460.png?HW-CC-KV=V1&HW-CC-Date=20261218T073837Z&HW-CC-Expire=31536000000&HW-CC-Sign=48010A0F6AD1BAF9F53E9425F80D661C2FA0E250F1D56E48C7C5783E81DAF6B9)

**排查步骤**

**1.故障预警配置**：在APMS平台配置线程泄漏监控告警规则，设置监控时段、频率和触发条件。

**2.问题发现与筛选**：通过故障预警或主动分析页面，筛选THREAD_LEAK类型的泄漏问题。

**3.关键信息提取**：分析故障模块、发生次数、影响设备数等关键信息，定位高优先级的问题。

**4.根因定位**：通过证据链、现场数据和创建线程调用栈，深入分析泄漏原因。

**5.修复与验证**：根据修复建议优化代码，并验证修复效果，形成闭环。

### 指标监控与关键信息提取

**资源泄漏监控信息详情**

故障分析表格会将相同根因类型的故障聚类并排序。表格会展示故障模块、发生次数（占比）、影响设备数（占比）等关键信息，开发者可以通过发生占比和故障模块结合业务实际情况找出高优的问题，并在问题状态和优先级这一栏做出标记，优先解决高优先级的问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/LnPrqgkATm-3YVg6Wy8WUQ/zh-cn_image_0000002810391444.png?HW-CC-KV=V1&HW-CC-Date=20261218T073837Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E6EE0592F12197A837489C62678EED43F0575BD6694057C09D0F504BC7A8526)

**关键指标说明**

* **问题特征ID**：按照故障模块信息生成的哈希值。
* **故障模块**：发生泄漏的模块或组件，用于定位问题范围。
* **发生次数（占比）**：泄漏问题发生的频率，帮助判断问题严重程度。
* **影响设备数（占比）**：受影响的设备数量，评估问题影响面。
* **最大泄漏数**：单次泄漏的最大线程数量。

**故障详情页关键信息提取**

故障详情页如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/2b4i9knzTauug6BJvJhaEA/zh-cn_image_0000002810551456.png?HW-CC-KV=V1&HW-CC-Date=20261218T073837Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D02949DECE8E04B61DFEA67408DDDDB4756C2391CD68C015EAC21D17A495E05)

**证据链**

证据链列表包含以下诊断依据：

* Top 10泄漏线程：按泄漏数量从高到低排序；
* Top 10线程故障模块信息：按线程名称和堆栈聚合，展示对应调用栈帧，按调用频次排序；
* Profiler：呈现线程创建时的原始调用栈；

综合上述信息，将线程名、故障栈、创建栈与业务代码关联分析，可系统性地追溯线程泄漏的根本原因。

证据链列表界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/PvZeYxKdRoeKzzHw86rWBw/zh-cn_image_0000002810551450.png?HW-CC-KV=V1&HW-CC-Date=20261218T073837Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F63977712F47582F3C985FB1944CA3CB7C941208FA234BBE5319C4CDCE05E6D)

**现场数据**

现场数据展示的是线程泄漏时线程内的调用栈，并按同名线程数量的大小排列。疑似泄漏点为数量最多的线程中最后调用的应用栈帧或非公共系统栈帧。非公共系统栈帧指系统框架层中非公共实现的函数调用帧，区别于无分析价值的公共系统基础栈帧。开发者可根据疑似泄漏点分析线程未退出的原因。

现场数据页面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/YfGQhPClSKmRpOjs27WWlg/zh-cn_image_0000002838551377.png?HW-CC-KV=V1&HW-CC-Date=20261218T073837Z&HW-CC-Expire=31536000000&HW-CC-Sign=D64B034F8E7920A2EB7607CE0746D4DDAC0E46BB4F4B0B47CD3799DEDDA65992)

**创建线程调用栈信息**

创建线程调用栈信息中可查看创建线程的详细调用栈，通过分析泄漏线程创建时的调用栈信息，并关联业务代码进行综合诊断，可有效锁定导致泄漏的具体线程及其创建逻辑。

创建线程调用栈信息页面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/ppYAt6gZRwaTyX5MLhhl_Q/zh-cn_image_0000002810391442.png?HW-CC-KV=V1&HW-CC-Date=20261218T073837Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD28C7DD41EF2806911898C9E81A3CCE65648B0CB18B28AD88965F41A8619B9A)

## APMS平台线程泄漏分析案例

### APMS故障预警

可以在故障预警平台的故障告警页面新建告警。根据实际的业务情况，选择合适监控时段、监控频率、告警触发条件以及其他告警指标，其中线程泄漏对应的指标类型为THREAD_LEAK（线程泄漏）。

故障预警配置界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/a1OlLjnWRhakUXMkVAYkdA/zh-cn_image_0000002810391446.png?HW-CC-KV=V1&HW-CC-Date=20261218T073837Z&HW-CC-Expire=31536000000&HW-CC-Sign=81D82ED4F3F3B928D5BF99977682D5561C3BD80E611EE2CA2C2A8EA00A91A989)

创建告警之后，故障触发后台会开始收集数据。当泄漏达到告警阈值后，会触发故障预警。

故障预警通知如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/Hicj_4ysTNGn5h5R8rVL2w/zh-cn_image_0000002838671387.png?HW-CC-KV=V1&HW-CC-Date=20261218T073837Z&HW-CC-Expire=31536000000&HW-CC-Sign=1544029A8B690107A545F41A1A24877D9C7EAAF47E199D0634A8B9B5BEADF0F7)

### 问题查看与聚类

**聚类规则说明**

聚类规则请参考[线程泄漏聚类规则](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/resource-leak-guidelines#线程泄漏聚类规则)。

**Top问题查看**

在左侧页面APMS菜单下的故障分析菜单中，在资源泄漏页签下选择泄漏类型为THREAD_LEAK，单击查询按钮过滤出此应用的线程泄漏问题。

线程泄漏查询界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/GxmP4fBQQY-H-wmZ5tLXlw/zh-cn_image_0000002810391432.png?HW-CC-KV=V1&HW-CC-Date=20261218T073837Z&HW-CC-Expire=31536000000&HW-CC-Sign=2737779EDD99B762953D1AF25AD2425B98A77ED0DF41D1225B0BC32405B50494)

在资源泄漏信息详情中，可查看当前应用的线程泄漏情况。

资源泄漏信息详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/VJmhW6ULRWiVzVtH1hLx3g/zh-cn_image_0000002838551381.png?HW-CC-KV=V1&HW-CC-Date=20261218T073837Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC5A179635070E3201005388EE74524BBD269A17BA7934AB456C2CA386F3C040)

### 根因定位与分析

**证据链分析**

证据链列表汇总了线程泄漏详情。开发者可依据泄漏线程、堆栈及优化建议，定位并修复问题代码。

经分析，本次泄漏核心为线程example.test（泄漏数量1002），关联模块libentry.so及方法LibuvAsyncStartLeakTask()应作为排查重点。

证据链详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/CiOpKf9GTw2XLH5hDKOWUA/zh-cn_image_0000002810391440.png?HW-CC-KV=V1&HW-CC-Date=20261218T073837Z&HW-CC-Expire=31536000000&HW-CC-Sign=B95BF399BEEB029A9CB8F9D2EA98381D0E126D3DDC3CB38E6C51C38AC50DAC9D)

**现场数据分析**

现场数据按照线程名称和线程堆栈进行聚类并按线程数量的大小排序，进行堆栈还原（上传符号表将异常堆栈解析成源码对应的堆栈）后，开发者可根据疑似泄漏点定位到具体的代码行并结合代码分析线程未退出的原因。

现场数据详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/XLIjHhgNSNafWUMayx6gaw/zh-cn_image_0000002810391428.png?HW-CC-KV=V1&HW-CC-Date=20261218T073837Z&HW-CC-Expire=31536000000&HW-CC-Sign=221FCDD53105E3BB97E35B75B210FFA73F162BCE8143336DD7FCA762A8B9B5FA)

**创建线程调用栈信息分析**

创建线程调用栈信息是应用发生线程泄漏故障后，系统抓取创建线程的详细堆栈信息。开发者可参考泄漏堆栈，进行堆栈还原后，结合代码分析具体的线程泄漏根因，并进行修复。

创建线程调用栈信息详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/_MmddhJuTui2h9J3eN7sbg/zh-cn_image_0000002810551438.png?HW-CC-KV=V1&HW-CC-Date=20261218T073837Z&HW-CC-Expire=31536000000&HW-CC-Sign=27D84CC5AD0C32C1B8704705CF17E76BEB5B7D49E2B5A402D77E1010BCDB6300)

**下钻分析**

下钻分析的核心逻辑是从一个汇总的指标或表象问题出发，将其拆分成多个组成部分，然后挑出最关键的线索继续向下拆分，不断重复这个过程，直到定位到具体的根因。平台会根据故障特征ID进行聚类并筛选TOP应用版本，系统版本以及设备型号。开发者可根据此重点关注问题高发的版本及设备，更精确的定位问题。

下钻分析界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/T6qNPC7dTRKfPL3x8qY7vA/zh-cn_image_0000002810391450.png?HW-CC-KV=V1&HW-CC-Date=20261218T073837Z&HW-CC-Expire=31536000000&HW-CC-Sign=370F8A0D1D61E994E9767470B5E1EBA758EED44FC7D5E7A56E449F8F225E633C)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/7eLUIGKbRhKVWUdvV8tgtA/zh-cn_image_0000002810391438.png?HW-CC-KV=V1&HW-CC-Date=20261218T073837Z&HW-CC-Expire=31536000000&HW-CC-Sign=E524DF7833496CE74303B89778C4165000804548CFFB4793BE878FD09CE1C964)

### 问题分析

**分析证据链**

证据链列表汇总了线程泄漏详情。开发者可依据泄漏线程、故障模块及Profiler信息，定位并修复问题代码。

Operation Analyzer证据链界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/lZFoMYycQIu0RV0AxJ1FPg/zh-cn_image_0000002838671391.png?HW-CC-KV=V1&HW-CC-Date=20261218T073837Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B4BE50307E3C7C124AE0BB05AEE9D8CB2B1A925DE7CD0E08B6EBBABF0F3C42C)

**分析现场数据**

现场数据按照线程名称和线程堆栈进行聚类，并按线程数量的大小排序，优先查看线程数量最多的线程堆栈。

现场数据界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/T1efnmY2Tl6yO2E2VHHaUg/zh-cn_image_0000002838551357.png?HW-CC-KV=V1&HW-CC-Date=20261218T073837Z&HW-CC-Expire=31536000000&HW-CC-Sign=F87AEDBF8A05FA80F4A899FF0FC464E289587A6023102A0C0D6CE3A1E3383B95)

**分析创建线程调用栈**

创建线程调用栈信息是应用发生线程泄漏故障并达到一定条件后，系统抓取的堆栈信息，存在一定的滞后性。开发者可参考泄漏堆栈，进行堆栈还原后，结合代码分析具体的线程泄漏根因。

创建线程调用栈界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/tYwHU6PuT0mSeVSn2BG--g/zh-cn_image_0000002810551444.png?HW-CC-KV=V1&HW-CC-Date=20261218T073837Z&HW-CC-Expire=31536000000&HW-CC-Sign=38DD70879B7053469D6A76EE5939BD79A2A420ED216D6F3C00E84F131D36D023)

**Operation Analyzer关联离线符号表**

Operation Analyzer平台提供了堆栈还原的能力，可以通过上传符号表（.so/.map/.json文件）完成堆栈还原（已有符号表则不需要上传），辅助分析问题。

关联离线符号表界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/c1BzkrBqS0-p5IKHxjfodA/zh-cn_image_0000002838551363.png?HW-CC-KV=V1&HW-CC-Date=20261218T073837Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E6C1A4C9BA7F59B15D36D54D3345BBBA566D49A9C1F5A21F24B515A4ABF0B49)

上传符号表界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/cU_o7THzS8OV1RphEqFWag/zh-cn_image_0000002810391454.png?HW-CC-KV=V1&HW-CC-Date=20261218T073837Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9FFFCAC7897686A4DEB9AB8033AC4EDE3DF74A87F387506556164A88A2F3674)

**Operation Analyzer关联代码**

堆栈还原后，Operation Analyzer平台可将故障处与项目代码相关联，单击故障处可跳转到对应源码中，可辅助开发者更高效的定位问题。

关联代码界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/EN5ztxLeTz-_cpSlVbmhQA/zh-cn_image_0000002838551355.png?HW-CC-KV=V1&HW-CC-Date=20261218T073837Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1373C2ADF0270FA792EA18C8BD99A0D6B46089A0A3684F28D5AEF023FD484DA)

查看故障处源码步骤如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/UjJoWIY3QSuziUTcpoCkwg/zh-cn_image_0000002838671373.png?HW-CC-KV=V1&HW-CC-Date=20261218T073837Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CECBC30DC2F32B9C9FF73DE356C4CC7FB4AD19894595776E43E751DD4FE7EF6)

### 问题修复

Operation Analyzer平台会给出故障分析与修复建议，开发者可根据修复建议修复问题代码。

问题修复界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/k9fdwHuzRFejKPaatdGXBQ/zh-cn_image_0000002838671395.png?HW-CC-KV=V1&HW-CC-Date=20261218T073837Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F3B1FC56A1560E4C592E9245F88835EF350C087E21D6F7EEB08F5C9A1BE87D9)

