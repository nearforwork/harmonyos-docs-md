# 智慧调优

DevEco Studio的Profiler工具中已集成智慧调优能力，支持通过自然语言交互，分析并解释当前实例或项目中存在的性能问题，帮助开发者快速定位影响性能的具体原因。

从DevEco Studio 6.0.0 Beta1版本开始，支持对Launch冷启动问题和Frame卡顿丢帧问题进行智慧调优分析。

从DevEco Studio 6.0.0 Beta3版本开始，支持对Allocation内存分配问题和Snapshot内存堆快照问题进行智慧调优分析。

从DevEco Studio 6.0.2 Beta1版本开始，增加了OOM内存溢出场景的分析能力，主要包括ArkUI组件、NAPI、闭包等内存问题场景。

从DevEco Studio 6.1.0 Beta1版本开始，增加了Snapshot对比场景的分析能力，主要包括监听事件、动画资源、泄漏次数分析等内存问题场景。

从DevEco Studio 6.1.0 Beta2版本开始，支持在智慧调优中使用和切换模型。

## 操作步骤

1. 首次使用请先根据界面提示完成CodeGenie授权登录。当前支持如下两种开启方式：

   **方式一：** 若Launch、Frame、Allocation、Snapshot模板已录制完成，点击**Session** 窗口中该条会话上的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/JntjR-mGRLmDW03Iuo0ARg/zh-cn_image_0000002821742665.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3B213A97E10E92B58E2D7CCE229ADB4B59CE56A3CFAF2B30F522E5024C84A3E "单击放大")图标，即可开始智慧调优分析。录制方法具体请参考[性能问题定位：深度录制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/deep-recording)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/WRghB33rTQeOqFlpHSdS3g/zh-cn_image_0000002821742661.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F949E144A635026B0AB7EF98AD8CC7D1DC3AF06703024A2AB993E1DCED7AC06)

   **方式二：** 切换至**Assistant** 窗口，点击**Create Session** 开始录制调优任务；或点击**Open File**按钮导入已有的调优数据文件，当前支持导入的文件类型包括.insight、.heapsnapshot、.rawheap。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/YeOawMycTPqswn5TqtWUGg/zh-cn_image_0000002792862756.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE9AD28BAA1B03DBA8A211E7B280A6F5B13458A858D21A18EF9754841334D608)

2. 对于方式二，在**Assistant** 页面，点击**Create Session** 按钮，从**Launch** 、**Frame** 、**Snapshot** 、**Allocation**中选择一个分析模板。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/X9dW8CSRQVG0CJ1v3boGUA/zh-cn_image_0000002793022728.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=0ED1103E72F3CB17E0D64DC0A6E473D770AE642EC2B8CF52AF2706172F77748A)

   使用Snapshot模板对堆快照问题进行分析时，支持在对话框中选择单个Snapshot分析，或选择两个Snapshot进行对比分析。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/ropBUrMgTHGiCfHNNnLq5w/zh-cn_image_0000002792862760.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=098D2D7A19A9EA0E124474052676F2BA4BCD248E26DB243580817C687FE7C79D)

3. 以Allocation为例，录制新的调优任务或导入本地已有的调优数据模板文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/BvHrkgqXR7Sk4sU26vwUYQ/zh-cn_image_0000002792862766.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=B284758F5B261607598B2350238417C9133309421E6BBD1E2F6A6501DF90D659)

4. 等待AI完成初步分析。左键点击高亮的泳道名称，点击**Analyze** 进一步分析该阶段的具体内存信息，点击**View Lane**在右侧查看具体的泳道信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/V4CowZf8QS6AZwt_rx3Pww/zh-cn_image_0000002792862754.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=54B17E61180FB979F0A0054042120A050741F7403E9B37F0B7DA44C6DF3D6C56)

5. 点击**Analyze**后，逐步深入挖掘当前异常场景，找到影响性能的可能原因。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/ME62LNZXT1yzcM8Wl67CWQ/zh-cn_image_0000002793022730.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F4571BE38CFF39D3E4AA9AFC01F7F1343903420E2AC8E42B4BFACC6C82CF407)

