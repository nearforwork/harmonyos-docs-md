# 智慧调优

DevEco Studio的Profiler工具中已集成智慧调优能力，支持通过自然语言交互，分析并解释当前实例或项目中存在的性能问题，帮助开发者快速定位影响性能的具体原因。

从DevEco Studio 6.0.0 Beta1版本开始，支持对Launch冷启动问题和Frame卡顿丢帧问题进行智慧调优分析。

从DevEco Studio 6.0.0 Beta3版本开始，支持对Allocation内存分配问题和Snapshot内存堆快照问题进行智慧调优分析。

从DevEco Studio 6.0.2 Beta1版本开始，增加了OOM内存溢出场景的分析能力，主要包括ArkUI组件、NAPI、闭包等内存问题场景。

从DevEco Studio 6.1.0 Beta1版本开始，增加了Snapshot对比场景的分析能力，主要包括监听事件、动画资源、泄漏次数分析等内存问题场景。

从DevEco Studio 6.1.0 Beta2版本开始，支持在智慧调优中使用和切换模型。

## 操作步骤

1. 首次使用请先根据界面提示完成CodeGenie授权登录。当前支持如下两种开启方式：

   **方式一：** 若Launch、Frame、Allocation、Snapshot模板已录制完成，点击**Session** 窗口中该条会话上的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/XNMMHDDGRH2jcVqD8i6lMw/zh-cn_image_0000002838591231.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E89560182548742EE801A3F0DD571DC4D41BD55C2CFD8DE66938814AB5FB458 "单击放大")图标，即可开始智慧调优分析。录制方法具体请参考[性能问题定位：深度录制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/deep-recording)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/tijSMxGMR169i5vwPwk-LA/zh-cn_image_0000002810431314.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=6ACBCEF2C512D4C956550E8036BC0494E379C90451DC40F3976F32E4A3E92A25)

   **方式二：** 切换至**Assistant** 窗口，点击**Create Session** 开始录制调优任务；或点击**Open File**按钮导入已有的调优数据文件，当前支持导入的文件类型包括.insight、.heapsnapshot、.rawheap。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/sa8mBZYGRIC5rLNWdn3Ptw/zh-cn_image_0000002810431322.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=65A5BF1C5FE8E56BA6F876DD1FA02FD93E6F9A2DE594B011DE82309347212654)

2. 对于方式二，在**Assistant** 页面，点击**Create Session** 按钮，从**Launch** 、**Frame** 、**Snapshot** 、**Allocation**中选择一个分析模板。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/QRANhonbTO-phGaMDZaFIA/zh-cn_image_0000002810431320.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=43CA21CDF5DAEC0CFD056475DF676B75D1B82854CC01A09F643EBC21DC62FF23)

   使用Snapshot模板对堆快照问题进行分析时，支持在对话框中选择单个Snapshot分析，或选择两个Snapshot进行对比分析。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/sudKILAuRrOE_zCYr2tLxw/zh-cn_image_0000002810431316.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=4653BCC5FC442EF91941CF17BAC9F8D12AB13BFA98F95DE955C0B026271CC7D8)

3. 以Allocation为例，录制新的调优任务或导入本地已有的调优数据模板文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/lHb1lkO4Q82RxYVFvabGQQ/zh-cn_image_0000002838591239.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=E89183877A540BA76250584ACEE56F128529D41AA93A7AD8AFD6C8DBD4326209)

4. 等待AI完成初步分析。左键点击高亮的泳道名称，点击**Analyze** 进一步分析该阶段的具体内存信息，点击**View Lane**在右侧查看具体的泳道信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/KCdOGVDtSs6_YE8eNxiCpA/zh-cn_image_0000002838591233.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=C13B4F9C7BEF269C822B1930B42D64F444AFD54724ECAB7F8134F6C3A1CD7A3A)

5. 点击**Analyze**后，逐步深入挖掘当前异常场景，找到影响性能的可能原因。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/PAjgNpG7QUiOxaZT1e7CmQ/zh-cn_image_0000002838591227.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC5D29109F567282DA3A98CC2E8B1F250D0089F3576E65CCD30CE9EF92EE75C8)

