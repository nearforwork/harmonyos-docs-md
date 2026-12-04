# 智慧调优

DevEco Studio的Profiler工具中已集成智慧调优能力，支持通过自然语言交互，分析并解释当前实例或项目中存在的性能问题，帮助开发者快速定位影响性能的具体原因。

从DevEco Studio 6.0.0 Beta1版本开始，支持对Launch冷启动问题和Frame卡顿丢帧问题进行智慧调优分析。

从DevEco Studio 6.0.0 Beta3版本开始，支持对Allocation内存分配问题和Snapshot内存堆快照问题进行智慧调优分析。

从DevEco Studio 6.0.2 Beta1版本开始，增加了OOM内存溢出场景的分析能力，主要包括ArkUI组件、NAPI、闭包等内存问题场景。

从DevEco Studio 6.1.0 Beta1版本开始，增加了Snapshot对比场景的分析能力，主要包括监听事件、动画资源、泄漏次数分析等内存问题场景。

从DevEco Studio 6.1.0 Beta2版本开始，支持在智慧调优中使用和切换模型。

## 操作步骤

1. 首次使用请先根据界面提示完成CodeGenie授权登录。当前支持如下两种开启方式：

   **方式一：** 若Launch、Frame、Allocation、Snapshot模板已录制完成，点击**Session** 窗口中该条会话上的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/oauQ1iXqQve4qSZDHRzJrQ/zh-cn_image_0000002821742665.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=9058FA02767CAA192AAD0A93DD7F29DBFD6B38535E7D5C1890536423B5A2EE9B "点击放大")图标，即可开始智慧调优分析。录制方法具体请参考[性能问题定位：深度录制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/deep-recording)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/b16v3DKWSo61-ihc69TUOA/zh-cn_image_0000002821742661.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDE760CAA8DF186048ADD1AE3FB068BD52F78BF9BF761C706A1E5D7A7E05ABB1)

   **方式二：** 切换至**Assistant** 窗口，点击**Create Session** 开始录制调优任务；或点击**Open File**按钮导入已有的调优数据文件，当前支持导入的文件类型包括.insight、.heapsnapshot、.rawheap。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/CdS8ymAhQICwJto0O_UNxg/zh-cn_image_0000002792862756.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=66E8CCC2F5C2C095DE388187D7737ACC362958259ADFA4FC3D24B4112055B52A)

2. 对于方式二，在**Assistant** 页面，点击**Create Session** 按钮，从**Launch** 、**Frame** 、**Snapshot** 、**Allocation**中选择一个分析模板。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/sT3BpGc3TuSvEzxEFioevA/zh-cn_image_0000002793022728.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=0033E6528F42BDE73E6FA99ACEDE8715CA87E1AD8502EE3AA51891601FF96D81)

   使用Snapshot模板对堆快照问题进行分析时，支持在对话框中选择单个Snapshot分析，或选择两个Snapshot进行对比分析。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/jcD1T45oRRCWyKJV-rXH2A/zh-cn_image_0000002792862760.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=8122BA73EF1366039DA821F9BCF69347333CADFD2369C88C01813E3E38D6F106)

3. 以Allocation为例，录制新的调优任务或导入本地已有的调优数据模板文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/7F86yJHDSTuNmcMJGf1JRg/zh-cn_image_0000002792862766.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=7133CF3FF28C4EE6F319730E7B7056557D91F29930CDD812349EA8D8D4BB34CD)

4. 等待AI完成初步分析。左键点击高亮的泳道名称，点击**Analyze** 进一步分析该阶段的具体内存信息，点击**View Lane**在右侧查看具体的泳道信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/VrIEaT1WSTO_ruwD0Nc0KQ/zh-cn_image_0000002792862754.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=66C5E0F98397E183C26D7A598764EEFDD58DCAE73D769A19417BF7993BEE6262)

5. 点击**Analyze**后，逐步深入挖掘当前异常场景，找到影响性能的可能原因。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/BHBaNwOPTfKijTXHlZC9pA/zh-cn_image_0000002793022730.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=A62EA020398B5AC5C4ADB8E23B9B4D99921BD11406E104D501D2828534272D5A)

