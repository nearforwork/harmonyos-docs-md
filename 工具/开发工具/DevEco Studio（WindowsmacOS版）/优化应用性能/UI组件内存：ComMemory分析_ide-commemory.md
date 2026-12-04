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

1. 开始录制后观察**Memory** 泳道的内存使用情况，在需要定位的时刻单击任务左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/_BI5lPDZTN-sQcz_4U_JCw/zh-cn_image_0000002821822607.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=09043208A318160825BD16FF6218B88CAB160CFE6153D813A1FAA48D4A96336C "点击放大")启动一次快照，一次快照完成后会在**ArkUI Snapshot**泳道出现紫色区块。

   **Details** 区域显示当前快照的详细信息，点击**Open** ，将在[ArkUI Inspector](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-arkui-inspector)中打开相应的.arkli文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/scVdJBXHQCCAIQ6SYVvEjA/zh-cn_image_0000002821742611.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=D82930CF4DD0E53D489EAAF839F805BD2A507432DE2BD27F93A90A8D7A933955 "点击放大")

2. 在ArkUI Inspector中查看组件树。26.0.0版本新增Show Free-Node Components。

   默认勾选**Show Component Size** 和**Show Free-Node Components** ，Show Component Size显示各组件的内存占用情况，Show Free-Node Components显示游离组件（未在组件树上的组件）。点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/beAFpBaiTx2z3K2cBk_-wg/zh-cn_image_0000002821822611.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=487BCEB3BA93F26F42D09DF58B77529CA664B2F58BDD0A25259FF3A2F835ECAE "点击放大")，勾选**Show Recursive Size**，显示各组件为根的子树的内存占用情况。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/huBIcnR2QFCoBPX30_XBoQ/zh-cn_image_0000002821742623.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=50AD089C0C531282E67C1D669EEB365748BC8E1AD3765BFBE856344789481004)

3. 在ArkUI Inspector中查看组件的信息。

   * 在ArkUI Inspector的**Memory** >**Statistics** 中，查看组件的内存统计信息。
     * Current：当前组件ArkTS内存和Native内存的占用情况。
     * ArkTS：当前组件对应的ArkTS堆快照对象的[Retained Size](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-snapshot-basic-operations#li1323381634912)。
     * Native：当前组件新增占用的Native内存。
     * Subtree：当前组件及其子组件的Current内存之和。
     * nativeCount：当前组件存活的Native分配内存个数。
     * arktsCount：当前组件的ArkTS堆快照对象个数。
     * recursive：递归统计信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/LCRsmwIvTLyLByMxwQ0AwQ/zh-cn_image_0000002793022680.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF1D2633B0D5152862FD3FD263A48CBDD9227EAEFF67FCAF5F74A7A57B6501BC "点击放大")
   * 在ArkUI Inspector的**Memory** > **Details** 中，点击Details中任一项后，打开DevEco Profiler查看显示组件的详情。
     * ShowAllocationDetail：显示当前组件的Allocation详情。
     * ShowSnapshotDetail：显示当前组件的Snapshot详情，系统组件不显示该项。
     * ShowRecursiveAllocationDetail：显示当前组件及其子组件的Allocation详情。
     * ShowRecursiveSnapshotDetail：显示当前组件及其子组件的Snapshot详情。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/tkXQP81SS-KmQoUkBUtmzQ/zh-cn_image_0000002821742615.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B540D9DD3019521767B7F543EC32EF738A6F85D03C8344E503B46B98DEDF583 "点击放大")
   * 在ArkUI Inspector的**Memory** >**State** **s** 中，查看UI组件的状态变量内存。

     memory字段表示该状态变量在对应组件的ArkTS堆快照中的Retained Size，更多请参考[查看UI组件的状态变量](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-arkui-inspector#section19923158103412)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/ErvBQz0NSFi-dq1PPeuAGw/zh-cn_image_0000002793022672.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA077D522AB7F7B8A9AA040B8B254E7D7FF63CB8FE8A07E90389455155F53C57)

4. 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/IQ07XjwGRHCAH0o8rgYBzQ/zh-cn_image_0000002792862702.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=4807B164E2E797C8053EB52F579B285ABB13D92C0304DAE57FC9009964C2F2CF)可以将包含内存信息的组件树快照导出到本地。

## .arkli文件对比

从26.0.0版本开始，支持对比.arkli文件，通过对比快速定位异常增多的组件。

1. 开始录制后观察**Memory** 泳道的内存使用情况，在需要定位的时刻单击任务左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/GL-sGKwYT6qHsORbeTuTSw/zh-cn_image_0000002821822619.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=F567BCEFAAFCF6AF42242BD1B8B79E1BA6BEE68A04A7D030A451011F395BFC92 "点击放大")启动一次快照，一次快照完成后会在**ArkUI Snapshot**泳道出现紫色区块。

   **Details** 区域显示当前快照的详细信息，点击**Open** ，将在[ArkUI Inspector](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-arkui-inspector)中打开相应的.arkli文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/ejAy9AaBRSyhpKzSLtR6zg/zh-cn_image_0000002821822623.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=23EDF1610A2666D29F644024E6F49473DDBD8F63FFA30AD0A8EAEA032B8215A9 "点击放大")

2. 当前打开的.arkli文件作为base文件，在Component Tree下拉框选择的.arkli文件作为Target文件，查看两个.arkli文件的比较结果，从比较结果可查看：新增组件（绿色，如Column）、删除组件（红色，如NavBar）、游离组件（灰色，如JsView），及其子组件新增（绿色，如+1576）和删除个数（红色，如-8）。点击异常增多的组件，在右侧属性面板展示组件所在代码文件，点击可跳转至具体代码。

   > 说明
   >
   > Target文件需要先点击**Open**按钮在ArkUI Inspector中打开，否则在下拉框中选不到。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/909f2AH0T8Or_RSXoGazsw/zh-cn_image_0000002792862710.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFE1F035C4DABA4F58AF6363CBD01725DCEE60E841CC5B39BA504BD455046F4B)

