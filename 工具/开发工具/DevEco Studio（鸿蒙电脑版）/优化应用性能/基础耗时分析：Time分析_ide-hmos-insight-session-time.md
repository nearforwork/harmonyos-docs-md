# 基础耗时分析：Time分析

## 功能介绍

开发应用或元服务过程中，如果遇到卡顿、加载耗时等性能问题，开发者通常会关注相关函数执行的耗时情况。DevEco Profiler提供的Time场景分析任务，可在应用/元服务运行时，展示热点区域内基于CPU和进程耗时分析的调用栈情况。

Time模板支持的泳道包括：User Trace、ArkTS Callstack、Callstack。

## 函数耗时分析及优化

在设备连接完成后，可按照如下方法查看耗时分析结果：

1. 构建应用前请参考模块级[build-profile.json5文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-build-profile)，增加strip字段并赋值为false，不移除当前模块.so文件中的符号表、调试信息。采集函数栈解析符号需要附带符号表信息，无符号表信息可能采集不到函数名称，因此请按照下图进行配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/YuUPbNPbRkO7VzTg5wYmRQ/zh-cn_image_0000002838366939.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=90C15586703B373991D81D401AC6425255F720D57BA063A35A8122701B1B1D83)
2. 创建Time任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-deep-recording)，或在会话区点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/a2Y2Ki2KQkOXuqWOCQSv0g/zh-cn_image_0000002810327006.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=203D5C67E7589F6AD81F079B2A533F6792C42053819DF4AAADD52A2D55409E48)图标，导入历史数据。在录制前单击录制按钮旁![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/cYFrjIkpRTaUtBrxkJdNnQ/zh-cn_image_0000002810167022.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=93DFD9BF670BAF6E2E201AB2A356E9A3058B4F91FE52CA81E93E1F0413C9423B)按钮，点击**录制设置** 指定要录制的泳道。
   * **User Trace**：用户自定义打点泳道，基于时间轴展示当前时段内用户使用hiTraceMeter接口自定义的打点任务的具体运行情况。
   * **ArkTS Callstack** ：方舟运行时函数调用泳道，基于时间轴展示CPU使用率和虚拟机的执行状态，以及当前调用栈名称和调用类型。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。

     调用栈分类从语言层面分为ArkTS、NAPI以及Native，从归属层面分为开发者代码以及系统代码。从这两个方面可以将调用栈类型归类如下：
     * ArkTS：程序正在执行ArkTS代码；
     * NAPI：程序正在执行的NAPI代码；
     * Native：程序正在执行的Native代码； 其中每一个类型的亮色和灰色分别代表开发者和系统的代码。

   * **Callstack** ：ArkTS和Native混合函数调用泳道。基于时间轴展示各线程的CPU使用率，以及在一段时间内的混合调用栈。调用栈类型会分为开发者或系统的ArkTS以及Native代码两类。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。

     Callstack基于采样模式采集数据，默认采样间隔是500微秒。耗时小于500微秒的函数，Details区域时间相关数据可能存在误差，可通过录制过程中多次触发该函数，根据其耗时百分比判断是否为热点函数。

   > 说明
   > * 将鼠标置于泳道任意位置，可查看到对应时间点的CPU使用率。
   > * 单击任意泳道名称后方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/zLJptJ2VT8-7RTHF0xWkhA/zh-cn_image_0000002810167020.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=47C66AE57F6677D5AEEFE588B28A4B051744B9FCBEFBF30AEF394ECEB695AF0F "单击放大")可将其置顶。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/QkbHUaPDTmSZ5zL_WuTWuw/zh-cn_image_0000002838446943.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BFB5EA213BAEDE0286D95943794962B2475F46BB4E93F8EB515D1045E2547C6 "单击放大")
3. 在**ArkTS Callstack** **泳道** 和**ArkTS Callstack** **子泳道** 上长按鼠标左键并拖拽，框选要分析的时间段。**Details** 区域会显示所选时间段内的函数栈耗时分布情况，**Heaviest Stack** 区域会展示出Details区域选择节点所处的耗时最长的完整调用栈。函数栈耗时分布有三种展现方式：调用树（默认展示方式）、火焰图、冰锥图。
   * 在调用树中，"Weight"字段表示当前函数的总执行时间，"Self"字段表示函数自身的执行时间，两者之差为当前函数所调用的子函数执行时间之和，"Average Duration"字段表示函数自身的平均执行时间，"Category"字段表示函数调用类型。
   * 打开页面上方的**火焰图** 开关，函数调用栈将以火焰图的形式展示，横轴表示函数的执行时长，纵轴表示调用栈的深度。 说明
     > * 火焰图条块支持搜索，搜索结果不匹配的条块会被置灰。
     > * "Ctrl+鼠标滚轮"的操作，或单击该区域右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/elby--trRBCzA3YrPeC0cw/zh-cn_image_0000002838446939.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=129DBE4A2A9EF3ECDE5666D1FA05E53EBAB70E252996FE617758B396D0914319)、![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/sXvcrdXRRIC2ncsHQEqp-A/zh-cn_image_0000002810167012.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF002EC995CF3882BBDAFFA61BB1ADA12360FA39F67DE23A998E01D1D904FD77)可放大和缩小火焰图的时间轴比例，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/oLHXW4LOQiGv6hbOulhxYQ/zh-cn_image_0000002810167008.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=75735EC81230C5D1527F85E59F2225BBC5FEEF0F4B86295409366A00F4944731)可恢复时间轴比例为初始状态。
     > * "Shift+鼠标滚轮"的操作可左右横向调整可视区间，单独操作滚轮可上下纵向调整可视区间。
     > * 选中节点，单击该区域右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/UH7LtVlwS_K6hjFoT7NSdg/zh-cn_image_0000002838446941.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=1048315BA9C9CB3E67C3643C8376BC481D92FECA916D84F540DDED66A34721E0 "单击放大")，点击添加面包屑。添加面包屑后，该节点成为根节点，耗时占比为100%，子节点的耗时占比相对于该节点重新计算。
     > * 在火焰图中选中任一节点，使用"Alt+鼠标左键"可将该节点左置底并将其占比放大到100%，其上从属节点按同比例放大显示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/tZVqkuvySN60vpSC6U-c7w/zh-cn_image_0000002838446955.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=C979208972FF86E703E9FF5A8E6DF687B98A602F5B3E3D7D238F1C05A9B50F17 "单击放大")


   * 在ArkTS Callstack子泳道或Callstack子泳道上点击**Unfold CallStack** 按钮，可以在泳道图区域将函数调用栈以冰锥图的形式展示，调用栈的先后顺序与实际调用时序保持一致。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/fDBfPZh8RwCZHawY3QsG_g/zh-cn_image_0000002838366929.jpg?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFF19695F2ECD0CDDFCBA0CD44256C44B590D843C6D7F874FE6D3A5C1E63EDAB "单击放大")
4. 在**Callstack** 泳道上长按鼠标左键并拖拽，框选要展示分析的时间段。
   * **Summary**列表展示框选时段内，所有Native线程的CPU占用率的峰值、谷值、平均值。
   * **Callstack** 列表展示框选时段内，所有Native线程的函数热点。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/Zoumbr8yQZGdvQtj4EW9LQ/zh-cn_image_0000002810326998.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=72E3D57B6E4EE733F7840772F6DE08880F25BDAD581BEAA7290A5D6209EE4AFD "单击放大")


   * 悬浮到节点，显示以此节点为根按钮，点击添加面包屑。添加面包屑后，该节点成为根节点，耗时占比为100%，子节点的耗时占比相对于该节点重新计算。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/RiIlE4jmRxihsFlSDVxnYw/zh-cn_image_0000002810167014.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FAD16117971C8EC2269553CFF7D33A0E6D6158916B54CB4BCAAC8398EBF9600 "单击放大")

5. 在**Callstack** 子泳道上长按鼠标左键并拖拽，框选要展示分析的时间段。
   * **Top Down** 页签显示所选时间段内的函数栈耗时分布情况，**Heaviest Stack**区域会展示出Details区域选择节点所处的耗时最长的完整调用栈。
   * **Bottom UP**页签显示函数列表，展开任一函数节点可查看其调用方及每个调用方的耗时。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/BRO7dJkaTBmkEPQ-rZBH2w/zh-cn_image_0000002810167010.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9E021D711296AE11F0DDD23202AE6422DF34F65A1CFD6AC48D4642F7B7CE1EC "单击放大")

## 多实例函数热点分析

在应用开发过程中，可能存在一些耗时操作，则需要引入Worker线程或者TaskPool任务池来协同处理。这些线程也可能会像主线程一样存在性能问题，所以需要同时对这些子线程进行性能调优。其中，主线程以及每一个Work线程或者TaskPool工作线程，都会对应一个方舟实例，通过连接这些方舟实例，开启性能采样，从而可以获取更全面的采样信息。

* **ArkTS Callstack**父泳道内可以看到被选择进程的CPU使用率，框选后展示此时段内录制到的所有方舟实例的函数调用栈信息。
* **ArkTS Callstack**子泳道框选后展示此时段内录制到的该方舟实例的函数调用栈信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/Vlc7yK0YQOe8tynJLyx9kw/zh-cn_image_0000002810167016.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD2E945B16DA7A4D58FE744E2AE3D4876BEC03A588564327F0704AE32C195B17 "单击放大")

## 离线符号分析

DevEco Profiler提供离线符号解析能力，基于携带符号表信息的so库进行分析，可把符号地址解析为具体函数名称，便于定位函数位置。

对于有so库路径和偏移地址的采样数据，如图所示，通过导入对应的携带符号表信息的so库进行解析，补充release so库中缺失的符号表信息（包括系统so库，用户自编译的so库，三方库）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/LfbYiyC1RraEW3PXUyXrWQ/zh-cn_image_0000002838366931.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=17B78CF7EE53B5E730E43B8616A6F915D0E85A6FA1BCDFAD5A2E08FBC1D7BFFD "单击放大")

您可以通过点击工具栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/oBX2WujkQiKUHxbORHv2gw/zh-cn_image_0000002838446949.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=2981DA4D28CFA14C3539D2D71828591D206C9862D2795DB5BEACE1740D1FB6DB "单击放大")按钮，导入包含debug信息的so库。
> 说明
>
> * 离线导入携带符号表信息的so库，需要严格保证与release版本的so库保持同一优化等级（如-O1, -O2, -O3等）。可以在CMakeLists.txt文件中查看或配置编译优化等级。
> * 离线导入携带符号表信息的so库，需要尽可能与release版本的so库编译选项保持一致，防止so库起始地址不一致，影响解析正确性。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/c7r58DBSQGi0IMm8YibPQA/zh-cn_image_0000002838446953.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1DA3FEF4EA581C2187C772694396191A9B8F5BF99D3252FDFEC2FDDC8AB325D "单击放大")

## 查询自定义打点信息

相较于异步调度，DevEco Profiler当前基于采样分析的Time任务更善于分析同步性能问题。如开发者需要分析异步调度延时等问题，可先在ArkTS代码中进行自定义打点，当元服务/应用在Time分析过程中触发打点后，DevEco Profiler会将这些打点的Trace数据解析后，以任务方块形式呈现在"User Trace"泳道中。

单击**User Trace** 泳道的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/aRO9BD7LTFuyhpAg7AhD0A/zh-cn_image_0000002810327000.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6605DF2C42397332CC688F1BD8FE164149FD3C39C57920344919BAE9644F422 "单击放大")图标下拉列表，可以设置子泳道是按照Task Name维度还是Thread ID维度显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/tbaGLaDTSIiMpC3QCYqiCg/zh-cn_image_0000002810327002.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=568AF81BF6AF80E7137138F4F351C9A9DC400125C861895E0314851B7143CCA9 "单击放大")

在**User Trace**子泳道上长按鼠标左键并拖拽，框选要展示分析的时间段，获取该时间段内的用户打点信息。

* **Statistics**页签：显示当前任务泳道在所选时间段内的打点任务统计信息，包括任务的名称、同一任务执行的次数、平均持续时长、最长持续时间和最短持续时间。通过这些统计信息，开发者可直观地了解打点任务的执行频率、持续时间偏差等，方便定位。
* **User Trace**页签：将所选时间段内的所有任务都一一列举出来，包括任务的名称、ID、起始/结束时间、持续时长等。

单击**User Trace** 子泳道中的任意一个任务块，**Details**区域将展示该任务块的详细信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/IOCRtD6aTJacA2XgyIql6Q/zh-cn_image_0000002810167024.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5A4D6742CEFDFEA177C1B63863560B855BA4A0812A71DFFC18E3842B354E624 "单击放大")

