# UI组件内存：ComMemory分析

## 功能介绍

从DevEco Studio 6.1.1 Beta1版本开始，DevEco Profiler新增ComMemory模板，可以分析UI界面各组件内存的分配情况，帮助定位UI组件内存泄漏问题。

ComMemory模板支持的泳道包括：Memory、ArkUI Snapshot、ArkTS Snapshot、All Heap & Anonymous VM、All Heap、All Anonymous VM、System Resources、Graphic Memory。本文介绍ArkUI Snapshot泳道，其他泳道的详细信息请参考对应模板内容。

* Memory、All Heap & Anonymous VM、All Heap、All Anonymous VM、System Resources、Graphic Memory泳道的介绍请参考[基础内存：Allocation分析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-allocations)。
* ArkTS Snapshot泳道的介绍请参考[内存泄漏：Snapshot分析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-snapshot)。

> 说明
>
> 任务分析前，需创建ComMemory分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/deep-recording)，或在[会话区](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-session)选择**Open File**，导入历史数据。

## 查看组件树和组件信息

1. 开始录制后观察**Memory** 泳道的内存使用情况，在需要定位的时刻单击任务左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/DYKbzz48RMyOEBufejWKnQ/zh-cn_image_0000002821822607.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9A07AD7571091E688CC8168553FDCF72075AF276D65E42FC7E102497FEB35F0 "单击放大")启动一次快照，一次快照完成后会在**ArkUI Snapshot**泳道出现紫色区块。

   **Details** 区域显示当前快照的详细信息，点击**Open** ，将在[ArkUI Inspector](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-arkui-inspector)中打开相应的.arkli文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/h6JOoRbYS7WM0D4JWkpiyA/zh-cn_image_0000002821742611.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=9308F24C7F1787FBFD0A411F009C81BD1E455A572D0BC54C105984AFA9328D38 "单击放大")

2. 在ArkUI Inspector中查看组件树。26.0.0版本新增Show Free-Node Components。

   默认勾选**Show Component Size** 和**Show Free-Node Components** ，Show Component Size显示各组件的内存占用情况，Show Free-Node Components显示游离组件（未在组件树上的组件）。点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/ITvt3k9CQLik-8pLMGsc0g/zh-cn_image_0000002821822611.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBD4853EDDCB0B9FFFA937C8B2718284591D1F991901AF394ADCAA3C2C0A62D9 "单击放大")，勾选**Show Recursive Size**，显示各组件为根的子树的内存占用情况。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/S3GSr2AuTt2-vE7HKvlkGA/zh-cn_image_0000002821742623.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6FFA55664B6E575EF5095A2880DF0E0FC20ED18C113421C0A128D4FAF46E849)

3. 在ArkUI Inspector中查看组件的信息。

   * 在ArkUI Inspector的**Memory** >**Statistics** 中，查看组件的内存统计信息。
     * Current：当前组件ArkTS内存和Native内存的占用情况。
     * ArkTS：当前组件对应的ArkTS堆快照对象的[Retained Size](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-snapshot-basic-operations#li1323381634912)。
     * Native：当前组件新增占用的Native内存。
     * Subtree：当前组件及其子组件的Current内存之和。
     * nativeCount：当前组件存活的Native分配内存个数。
     * arktsCount：当前组件的ArkTS堆快照对象个数。
     * recursive：递归统计信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/SREv-cWfRyCmES1FSL0GQA/zh-cn_image_0000002793022680.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=D754B00764178271079136C9DC48CA382E058B06C15C7F65039A80DC9AAF2080 "单击放大")
   * 在ArkUI Inspector的**Memory** > **Details** 中，点击Details中任一项后，打开DevEco Profiler查看显示组件的详情。
     * ShowAllocationDetail：显示当前组件的Allocation详情。
     * ShowSnapshotDetail：显示当前组件的Snapshot详情，系统组件不显示该项。
     * ShowRecursiveAllocationDetail：显示当前组件及其子组件的Allocation详情。
     * ShowRecursiveSnapshotDetail：显示当前组件及其子组件的Snapshot详情。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/HlNwazk7R4CUneEqkNVxxw/zh-cn_image_0000002821742615.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=4904803CE942192153225A8AFEA19A36CFE4F633FD4BAD66A46AE5CEEE8225CF "单击放大")
   * 在ArkUI Inspector的**Memory** >**State** **s** 中，查看UI组件的状态变量内存。

     memory字段表示该状态变量在对应组件的ArkTS堆快照中的Retained Size，更多请参考[查看UI组件的状态变量](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-arkui-inspector#section19923158103412)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/GVQwivCVRNeHFO3NBs5P5g/zh-cn_image_0000002793022672.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D0204E83BEDE3EA082664A306F607D671A852E44FAA0419127A0A7416C9AFB8)

4. 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/xeFySH0uS7yIzz-uwPtmzA/zh-cn_image_0000002792862702.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=733ACD44EF4498534CAB8D8EF20C4164B8F113C1500F5493967BA5A6429A8516)可以将包含内存信息的组件树快照导出到本地。

## .arkli文件对比

从26.0.0版本开始，支持对比.arkli文件，通过对比快速定位异常增多的组件。

1. 开始录制后观察**Memory** 泳道的内存使用情况，在需要定位的时刻单击任务左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/K7GyQ8zbTsqly0zKcEkpxg/zh-cn_image_0000002821822619.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9F1DFD7689497BFAC47ED99C467883C47306DEA391D0175B068D74D5D661364 "单击放大")启动一次快照，一次快照完成后会在**ArkUI Snapshot**泳道出现紫色区块。

   **Details** 区域显示当前快照的详细信息，点击**Open** ，将在[ArkUI Inspector](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-arkui-inspector)中打开相应的.arkli文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/QkL0CuoxQ2S0wuaHrM5Pfg/zh-cn_image_0000002821822623.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=81A3155A9AECD636D649A5283FF4DE1D7EFD1AA1E60C58107D2820F0ED913F34 "单击放大")

2. 当前打开的.arkli文件作为base文件，在Component Tree下拉框选择的.arkli文件作为Target文件，查看两个.arkli文件的比较结果，从比较结果可查看：新增组件（绿色，如Column）、删除组件（红色，如NavBar）、游离组件（灰色，如JsView），及其子组件新增（绿色，如+1576）和删除个数（红色，如-8）。点击异常增多的组件，在右侧属性面板展示组件所在代码文件，点击可跳转至具体代码。

   > 说明
   >
   > Target文件需要先点击**Open**按钮在ArkUI Inspector中打开，否则在下拉框中选不到。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/9zOyFy_LSHSN_wLjAFkgyQ/zh-cn_image_0000002792862710.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BAA29323B70787F180138031B1D83A1661032A487DD6D7A3B05CF6DF11E516E)

