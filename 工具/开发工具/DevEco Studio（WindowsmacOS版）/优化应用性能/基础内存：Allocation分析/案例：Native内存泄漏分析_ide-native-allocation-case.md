# 案例：Native内存泄漏分析

本案例介绍如何判断应用存在Native内存泄漏。

[6.1.0(23) Beta1](https://developer.huawei.com/consumer/cn/doc/harmonyos-releases/overview-610#section174491130173414)以下版本，通过Native Allocation泳道找出Native内存泄漏的原因。

[6.1.0(23) Beta1](https://developer.huawei.com/consumer/cn/doc/harmonyos-releases/overview-610#section174491130173414)及以上版本，通过All Heap泳道找出Native内存泄漏的原因。

## 初步识别内存问题

1. 使用[实时监控功能](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/realtime-monitor)对应用的内存资源进行监控。正常操作应用，观察运行过程中Memory泳道的变化。

   当在一段时间内应用内存没有明显增加或者在内存上涨后又逐渐回落至正常水平，则基本可以排除应用存在内存问题；反之，在一段时间内不断上涨且无回落或者内存占用明显增长超出预期，那么则可初步判断应用可能存在内存问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/8_cLmOtoSVC08Lr29sISMA/zh-cn_image_0000002792862588.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=89529700FF4FA2417F0DDBE379645D362741E835A252E6B3F3620040AC4FC042 "点击放大")

2. 当从实时监控页面初步判断应用可能存在内存问题后，通过[深度录制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/deep-recording)抓取应用内存在问题场景下的详细数据，初步定界问题出现的位置。Memory泳道存在Allocation或Snapshot模板中，使用Allocation或Snapshot模板录制均可。
3. 以Allocation模板为例，创建模板后，将模板中的其余泳道去除勾选，仅录制Memory泳道的数据。

   > 说明
   >
   > 其余泳道会抓取内存分配、内存对象等数据，为避免额外开销和影响分析，建议先排除录制。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/VvUBwLuNTgCapprkUifj8A/zh-cn_image_0000002792862580.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=1AB97F04F412A276B09CCA604BC9724DC9291A64BC2665FCDF292E05954E1AEA)

4. 点击三角按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/lD6e5pz_SqSBwXPncUnluw/zh-cn_image_0000002821822489.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC2DA602DDF5441D6D63ACD1CD228CE2D7D25C97CA67A8AE779022CDF3D02A85 "点击放大")即开始录制。
5. 录制过程中，不断在问题场景操作应用功能，放大问题便于快速定界问题点。
6. 点击下图中方块按钮或者左侧停止按钮结束录制。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/qJCYA_pHQ-mbKBvRUaGqZA/zh-cn_image_0000002821742497.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=3993693DA4EF3E630D80EDD73E4DA9B3F83407E9B487C8BE83EE685CE04F5B87 "点击放大")

7. 录制完成后，展开Memory泳道，其中Native Heap表示Native内存，主要是应用使用到的一些涉及Native API所申请的内存以及开发者自己的Native代码所申请使用的堆内存（通常是C/C++），这部分内存需要开发者自行管理申请和释放。

   当Native Heap有明显的上涨，说明Native内存上可能存在内存泄漏，可以使用[Allocation模板](#section776643810160)进行下一步分析。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/XLabPVSCTciWnabvfXzmAQ/zh-cn_image_0000002793022552.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=00220CEF5E4D6856F1EF3DB3300CD704FAC432DE27C19467949FF9EF39DBA2D0 "点击放大")

## 使用Allocation模板分析Native内存问题（DevEco Studio 6.1.0 Beta1及以上版本）

### 录制模板数据

1. 连接设备后，点击应用选择框选择需要录制的应用，选择**Allocation**模板，点击Create Session或双击Allocation图标即可创建一个Allocation的录制模板。
2. 创建模板后，点击三角按钮即开始录制。

   > 说明
   >
   > 如果要分析启动内存，单击Allocation任务后的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/p44DF6GeR4CteGekSaZjnQ/zh-cn_image_0000002821822475.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FE35DD76CAD0A68F3479545122CC380034A285AF1F364A7FAE7FD74F6590735 "点击放大")按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/cm5nhLdIRMquUHfshuCxoQ/zh-cn_image_0000002821822471.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F9B4C650D5A75AD7B31E1734DC897F509B4BA14362352E5C6449082384076B2 "点击放大")

3. 操作应用复现问题场景，并在问题复现完成后，点击下图中方块按钮或者左侧停止按钮结束录制。

   > 说明
   >
   > 默认使用统计模式采集数据。该模式下工具的采集性能更好、负载更低。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/CQSmx3IvRRaxETBGKk3jKg/zh-cn_image_0000002821742485.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=2392EC48FA514930466CBD38600FE5747E0D130DF776A7E3DF5547B9018BEB6E "点击放大")

### 分析Native数据

1. 框选All Heap中的Native Heap子泳道。


2. 在下方详情区的"Statistics"页签中选择Created & Existing。

   * All Allocations：框选的时间段的所有分配内存信息。
   * Created & Existing：默认选中，在框选范围的起点之后分配的，且在框选范围的终点之前没有释放的内存数据。
   * Created & Released：在框选范围的起点之后分配的，且在框选范围的终点之前已经释放的内存数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/iBdNetIbTIaj1Af4Vy4N_Q/zh-cn_image_0000002793022542.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F883B5ED2D323E748B1C2652F7546394158E33033E3448E0E665D571E333C11 "点击放大")

3. 切换到"Call Trees"页签，该部分数据展示了详细的内存分配栈信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/BFhq2yrfRIy16D8X-h4hNw/zh-cn_image_0000002821742491.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=96AD16B204EB23F5208F11EC980352734007A11DD0ED1FD826E11479D14411D5 "点击放大")

4. 优先在内存分配栈信息中寻找与业务代码强相关的Symbol Name，即Category中为亮色。从上图中看，主要泄漏点在业务代码侧，需要结合业务代码进行分析。

   > 说明
   > * Category中亮色代表开发者调用栈，灰色代表系统调用栈。
   > * 栈帧中主要为Native栈，为便于开发者分析Native的函数热点，工具提供了符号导入的能力，若需要查看这部分信息，需要导入相应版本的带符号的so库（具体参考[离线符号解析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-data#section11376118192614)）。

## 使用Allocation模板分析Native内存问题（DevEco Studio 6.1.0 Beta1以下版本）

### 录制Allocation模板数据

1. 连接设备后，点击应用选择框选择需要录制的应用，选择**Allocation**模板，点击Create Session或双击Allocation图标即可创建一个Allocation的录制模板。
2. 创建模板后，点击三角按钮即开始录制。

   > 说明
   >
   > 如果要分析启动内存，单击Allocation任务后的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/ITj8nK1pSLCP3GT1J4MHOw/zh-cn_image_0000002792862570.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF11CC2FE9B2E6D83200ECE376095EDDB49EAC9693B4FCEA65AB700EA45E6ED5 "点击放大")按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/EmoQXPFGR-6-8mDF9QhNQA/zh-cn_image_0000002792862568.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=67585082056E4997924B95618001C5972A7664A3933D4B85E262DC0252B8DE0E "点击放大")

3. 操作应用复现问题场景，并在问题复现完成后，点击下图中方块按钮或者左侧停止按钮结束录制。

   > 说明
   >
   > 默认使用统计模式采集数据。该模式下工具的采集性能更好、负载更低。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/wyOsy8aNSRq4djiPAE_lLg/zh-cn_image_0000002792862576.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE0F9F9088DE7B9C9CF0A176ED2E646304536E0CFB1604EA0F3E5BC22108E42C "点击放大")

### 分析Native数据

1. 框选Native Allocation泳道或子泳道。两个子泳道All Heap和All Anonymous VM分别代表使用malloc和mmap函数分配的内存情况。


2. 在下方详情区的"Statistics"页签中选择Created & Existing。

   * All Allocations：框选的时间段的所有分配内存信息。
   * Created & Existing：在框选范围的起点之后分配的，且在框选范围的终点之前没有释放的内存数据。
   * Created & Released：在框选范围的起点之后分配的，且在框选范围的终点之前已经释放的内存数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/1euLK5zrS0ODSui_g9K4lg/zh-cn_image_0000002821742489.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B195DDCD62D0F16ECFFA243BE1B2B0876A185A650CB89CB2985D2105583FE7C "点击放大")

3. 切换到"Call Trees"页签，该部分数据展示了详细的内存分配栈信息，同样需要选择Created & Existing。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/Pao7fi94QOy4G7o2fu1uDQ/zh-cn_image_0000002792862582.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=756B0572170478B99975CE4A0B76B217CD3D60973FB108C12595039303775696 "点击放大")

4. 优先在内存分配栈信息中寻找与业务代码强相关的Symbol Name，即Category中为亮色。从上图中看，主要泄漏点在业务代码侧，需要结合业务代码进行分析。

   > 说明
   > * Category中亮色代表开发者调用栈，灰色代表系统调用栈。
   > * 栈帧中主要为 Native 栈，除了应用本身编译的一些so及带有部分接口信息的so信息外，其他系统库部分仅展示so库与函数偏移信息，若需要查看这部分信息，需要导入相应版本的带符号的 so 库（具体参考[离线符号解析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-data#section11376118192614)）。

更多高频泄漏场景和Native内存泄漏分析案例请参考[开发态快速定位Native泄漏](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-native-leak-in-develop)。

