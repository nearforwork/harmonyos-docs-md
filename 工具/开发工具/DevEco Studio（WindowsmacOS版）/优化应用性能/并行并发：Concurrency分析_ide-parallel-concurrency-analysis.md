# 并行并发：Concurrency分析

## 功能介绍

[任务池（TaskPool）](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-taskpool)是为应用程序提供一个多线程的运行环境，降低整体资源的消耗和提高系统的整体性能，且您无需关心线程实例的生命周期。您可以使用任务池API创建后台任务（Task），并对所创建的任务进行如任务执行、任务取消的操作。

DevEco Profiler提供的Concurrency场景分析能力，帮助开发者针对并行并发场景，录制并行并发关键数据，分析Task的生命周期、吞吐量、耗时等性能问题。Concurrency模板支持展示ArkTS异步接口、NAPI异步接口、TaskPool、FFRT并发模型相关信息。

Concurrency模板支持的泳道包括：FFRT、TaskPool、Async NAPI、Async ArkTS、ArkTS Callstack、Callstack、Process。本文介绍FFRT、TaskPool、Async NAPI、Async ArkTS泳道，其他泳道的详细信息请参考对应模板内容。

* ArkTS Callstack、Callstack泳道的介绍请参考[基础耗时：Time分析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-time)。
* Process泳道的介绍请参考[CPU活动分析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-cpu)。

> 说明
>
> 任务分析前，需创建Concurrency分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/deep-recording)，或在[会话区](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-session)选择**Open File**，导入历史数据。

## 查看Task统计信息

1. 选择展开某个泳道，可以用options下拉框筛选不同进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/_eQ2_zxNTEWq3_zFxwS5Iw/zh-cn_image_0000002821823699.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D8BC82F44A816EE9E0066060482D95E935551BBC813DF65A9B0CC3DA46E1231 "单击放大")

2. 框选子泳道中某段时间范围，详情区会出现该时段内，泳道对应执行状态下，并行并发任务的统计信息。
3. 点击Task Name的跳转按钮可跳转到对应的Task泳道。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/cIqAHVaxQqSKmqZkBmMhlQ/zh-cn_image_0000002793023746.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3209354F2960FC9FBB6D3FE5F66FCCA2C12BF8F9AE0A31FEB0739C97E41167A "单击放大")

## 查看某一个Task的所有状态

1. 选择展开某个泳道，可以用options下拉框筛选不同进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/AFMYB3CESKmt7sBuVy7vVg/zh-cn_image_0000002793023742.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CF9C24B3DDAB8953D719A019CB51A4C86077FB3F97B1E6F36D27BA9175C7FFB)

2. 框选子泳道中某段时间范围，可以看到该Task在框选时间范围内的任务状态。
3. 点击Task Name的跳转按钮可跳转到对应线程的泳道，可查看在该Task执行时间范围内，trace文件的打点信息，反映的是线程该时段内的函数执行情况。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/me8ZOp-mTWSipx4W5V4_bQ/zh-cn_image_0000002821743687.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED64D971565CFDCBCD7EE5AAEAA72E962E944EB74B66DCAAE453D7B5BDE969F3 "单击放大")

4. 展开**Async ArkTS**泳道，可单独查看ArkTS异步调用任务详情。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/KzYa0v5dTYer1woQ1nVVag/zh-cn_image_0000002793023748.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6CF1A3F4DF70D3B7D31EE898B5DEFBBD08643372A5EE700812201BCC6D2A81D "单击放大")

5. 展开**Async NAPI**泳道，单独查看NAPI异步调用任务详情。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/x2rYkrbhSP6NduCbt2Lbqw/zh-cn_image_0000002821823697.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=14F12F1313B5675551C88F11D43BAD8AF0EC9BB67673BD00A3D9AA8F5C1624F6 "单击放大")

## 查看Task的某个状态

点击Task子泳道的某个执行节点，**Details**详情区里会出现task在该状态下的详细信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/l9mC9L8dTOmWhvD3ApEGyA/zh-cn_image_0000002821823695.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA5D337857EDF6AC2E3CA6245816BA9289FCC73B2D742843E28FD63CB26B44E8 "单击放大")

