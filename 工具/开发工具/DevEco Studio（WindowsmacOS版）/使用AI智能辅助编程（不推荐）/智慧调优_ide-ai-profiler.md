# 智慧调优

DevEco Studio的Profiler工具中已集成智慧调优能力，支持通过自然语言交互，分析并解释当前实例或项目中存在的性能问题，帮助开发者快速定位影响性能的具体原因。

从DevEco Studio 6.0.0 Beta1版本开始，支持对Launch冷启动问题和Frame卡顿丢帧问题进行智慧调优分析。

从DevEco Studio 6.0.0 Beta3版本开始，支持对Allocation内存分配问题和Snapshot内存堆快照问题进行智慧调优分析。

从DevEco Studio 6.0.2 Beta1版本开始，增加了OOM内存溢出场景的分析能力，主要包括ArkUI组件、NAPI、闭包等内存问题场景。

从DevEco Studio 6.1.0 Beta1版本开始，增加了Snapshot对比场景的分析能力，主要包括监听事件、动画资源、泄漏次数分析等内存问题场景。

从DevEco Studio 6.1.0 Beta2版本开始，支持在智慧调优中使用和切换模型。

## 操作步骤

1. 首次使用请先根据界面提示完成CodeGenie授权登录。当前支持如下两种开启方式：

   **方式一：** 若Launch、Frame、Allocation、Snapshot模板已录制完成，点击**Session** 窗口中该条会话上的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/PDc2Z928RROnFmI1eSKfmA/zh-cn_image_0000002821742665.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=F36AC91560E2FA29B472B7A647C7E6F03D70D7D8CA3D670E90AC5F387261062B "单击放大")图标，即可开始智慧调优分析。录制方法具体请参考[性能问题定位：深度录制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/deep-recording)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/u7sTOPGCSraMjGna1_tyIg/zh-cn_image_0000002821742661.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6E38CBBDCF028ADF51D15B73E61242E0D027FED72B99928D786AE21056C2892)

   **方式二：** 切换至**Assistant** 窗口，点击**Create Session** 开始录制调优任务；或点击**Open File**按钮导入已有的调优数据文件，当前支持导入的文件类型包括.insight、.heapsnapshot、.rawheap。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/Wxbv5d3xRAKmzCi6373HWQ/zh-cn_image_0000002792862756.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=F46412AF8A2DD6F9BE8B61205A467DF16FD584EFFA5EDAF752BBACFD58701DFB)

2. 对于方式二，在**Assistant** 页面，点击**Create Session** 按钮，从**Launch** 、**Frame** 、**Snapshot** 、**Allocation**中选择一个分析模板。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/xNNLlzR3Q3aMf_r6LrQ7fA/zh-cn_image_0000002793022728.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=549961D57CC2AFE8DC19DA3730E022904FEC4DEC5C778902DFECEAC8011B6DE0)

   使用Snapshot模板对堆快照问题进行分析时，支持在对话框中选择单个Snapshot分析，或选择两个Snapshot进行对比分析。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/mg4mvM21Q2Op5IF0li1zjQ/zh-cn_image_0000002792862760.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AD08103DC91F673091B6AD68AC7D120E4F74192215EE90DD6432725B49FC468)

3. 以Allocation为例，录制新的调优任务或导入本地已有的调优数据模板文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/K5qaAycxRrWqsako3U9Jfg/zh-cn_image_0000002792862766.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBE5647DE61241FDF916F1F2DBA881592CC6637E37BDCAEDCB8DB4BF2314DB49)

4. 等待AI完成初步分析。左键点击高亮的泳道名称，点击**Analyze** 进一步分析该阶段的具体内存信息，点击**View Lane**在右侧查看具体的泳道信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/3IK8sH0tQRqtsTHdTwkc_w/zh-cn_image_0000002792862754.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=73DF650E11D036EC1AA10BFFE9C45273E5F321595AE6E9D744517F457C07D3F8)

5. 点击**Analyze**后，逐步深入挖掘当前异常场景，找到影响性能的可能原因。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/EGpbSNZGT6u_BG5a4OibGQ/zh-cn_image_0000002793022730.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8D80D471E7F2DCEEAD98D78F2EA083BB9D8F98D6D500DBB8AE491B480FB3382)

