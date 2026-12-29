# 智慧调优

DevEco Studio的Profiler工具中已集成智慧调优能力，支持通过自然语言交互，分析并解释当前实例或项目中存在的性能问题，帮助开发者快速定位影响性能的具体原因。

从DevEco Studio 6.0.0 Beta1版本开始，支持对Launch冷启动问题和Frame卡顿丢帧问题进行智慧调优分析。

从DevEco Studio 6.0.0 Beta3版本开始，支持对Allocation内存分配问题和Snapshot内存堆快照问题进行智慧调优分析。

从DevEco Studio 6.0.2 Beta1版本开始，增加了OOM内存溢出场景的分析能力，主要包括ArkUI组件、NAPI、闭包等内存问题场景。

从DevEco Studio 6.1.0 Beta1版本开始，增加了Snapshot对比场景的分析能力，主要包括监听事件、动画资源、泄漏次数分析等内存问题场景。

从DevEco Studio 6.1.0 Beta2版本开始，支持在智慧调优中使用和切换模型。

## 操作步骤

1. 首次使用请先根据界面提示完成CodeGenie授权登录。当前支持如下两种开启方式：

   **方式一：** 若Launch、Frame、Allocation、Snapshot模板已录制完成，点击**Session** 窗口中该条会话上的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/zrkH_03NQSiheD5KXxp_Aw/zh-cn_image_0000002821742665.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3D49F0D61EE6E9803FA8FF3720B7AA93737DE70F1748A919E1FE60627E82F82 "单击放大")图标，即可开始智慧调优分析。录制方法具体请参考[性能问题定位：深度录制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/deep-recording)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/op_PPkO1Qwme93BxKSglMQ/zh-cn_image_0000002821742661.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1E47C510E6C1C994369B9751A35CDF46285DB4E9E2AB0F76BC9AE2E19B364A6)

   **方式二：** 切换至**Assistant** 窗口，点击**Create Session** 开始录制调优任务；或点击**Open File**按钮导入已有的调优数据文件，当前支持导入的文件类型包括.insight、.heapsnapshot、.rawheap。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/FyCo95unTE-YJXQxkWr7ZA/zh-cn_image_0000002792862756.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2118A2534760D5B0047ED29F1C49D2B5A1F3E1A54978FF09AC810727128CEE6)

2. 对于方式二，在**Assistant** 页面，点击**Create Session** 按钮，从**Launch** 、**Frame** 、**Snapshot** 、**Allocation**中选择一个分析模板。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/CxefCmhoS725MOUVBY-MRg/zh-cn_image_0000002793022728.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=8263923CC4DA7A757FEAC2FA321BA566A819BC913C2EC5406C08B75371143632)

   使用Snapshot模板对堆快照问题进行分析时，支持在对话框中选择单个Snapshot分析，或选择两个Snapshot进行对比分析。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/gTGYXUHxTtqwweNhI4J6Bg/zh-cn_image_0000002792862760.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9C2BCAE3A4A4E6A6F659E3DDC4C6D570428C18D71D1EC3CAC2AF676102C91C4)

3. 以Allocation为例，录制新的调优任务或导入本地已有的调优数据模板文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/RewOB2T4QHSws9Y7ze09jw/zh-cn_image_0000002792862766.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=28E5635351BFFDE525680631493A02C543B2D76F918BCDB891FBFA008B105219)

4. 等待AI完成初步分析。左键点击高亮的泳道名称，点击**Analyze** 进一步分析该阶段的具体内存信息，点击**View Lane**在右侧查看具体的泳道信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/lGPyE_j0RuyuHCqGX7XAQQ/zh-cn_image_0000002792862754.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=133918ABD07A11ADBB4C97EBECAA0B3D9C2C785F7CCDEE864D5AB2231EF0C800)

5. 点击**Analyze**后，逐步深入挖掘当前异常场景，找到影响性能的可能原因。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/QzKHCy9XR5SYld26V_pUog/zh-cn_image_0000002793022730.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BEA3568C9218CB3BCEEE5F6874FF8082012A7663D6ABD427FDF3DDDDD2353B7)

