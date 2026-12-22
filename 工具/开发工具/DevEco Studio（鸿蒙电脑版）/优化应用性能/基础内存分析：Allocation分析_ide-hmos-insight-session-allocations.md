# 基础内存分析：Allocation分析

应用在开发过程中，可能因API使用错误、变量未及时释放、异常频繁创建/释放内存等情况引发各种内存问题。

DevEco Profiler提供了基础的Allocation内存场景分析功能。通过使用Allocation来分析应用或元服务在运行时的内存分配及使用情况，识别和定位内存泄漏、内存抖动以及内存溢出等问题，对应用或元服务的内存使用进行优化。

Allocation模板支持的泳道包括：Memory、Native Allocation。
> 说明
>
> 任务分析前，需创建Allocation分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-deep-recording)，或在[会话区](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-profiler-session)点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/h0e_R-C5QlSnuvANAltbZw/zh-cn_image_0000002838446987.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=D04746CB6D49E5B4A0C68E2A1D0059855F2B1E4EDA2650CE84B73F2465D6E16A)图标，导入历史数据。

* **[内存分析介绍](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-insight-session-allocations-memory)**   
* **[内存分析数据筛选](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-insight-session-allocations-data-filtering)**   
