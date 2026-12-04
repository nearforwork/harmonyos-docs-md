# 基础耗时分析：Time分析

## 功能介绍

开发应用或元服务过程中，如果遇到卡顿、加载耗时等性能问题，开发者通常会关注相关函数执行的耗时情况。DevEco Profiler提供的Time场景分析任务，可在应用/元服务运行时，展示热点区域内基于CPU和进程耗时分析的调用栈情况。

Time模板支持的泳道包括：User Trace、Callstack。

## 函数耗时分析及优化

在设备连接完成后，可按照如下方法查看耗时分析结果：

1. 构建应用前请参考模块级[build-profile.json5文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-build-profile)，增加strip字段并赋值为false，不移除当前模块.so文件中的符号表、调试信息。采集函数栈解析符号需要附带符号表信息，无符号表信息可能采集不到函数名称，因此请按照下图进行配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/XtXjZ35sTYO799iroCND_w/zh-cn_image_0000002820681039.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=F172C0A983C78FF4CCB60D8AA54664D53B6509B1827C81D13BC22874FD80D7B1)
2. 创建Time任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-deep-recording)，或在会话区点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/yTeRQOgkSVKY4RDudmEdrw/zh-cn_image_0000002791841100.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCE00F37E048E6C673E1F94409299D02357F8D5B07DFE67F50EB91724C0FC052)图标，导入历史数据。在录制前单击录制按钮旁![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/NW2jLqinTxiAVJMpRa_u0A/zh-cn_image_0000002792001070.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=000B1838B1BFBF49EBBC8F06A671818801541CF0E72F1A266EA4FA1CEA687718)按钮，点击**录制设置** 指定要录制的泳道。
   * **User Trace**：用户自定义打点泳道，基于时间轴展示当前时段内用户使用hiTraceMeter接口自定义的打点任务的具体运行情况。
   * **Callstack** ：ArkTS和Native混合函数调用泳道。基于时间轴展示各线程的CPU使用率，以及在一段时间内的混合调用栈。调用栈类型会分为开发者或系统的ArkTS以及Native代码两类。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。

     Callstack基于采样模式采集数据，默认采样间隔是500微秒。耗时小于500微秒的函数，Details区域时间相关数据可能存在误差，可通过录制过程中多次触发该函数，根据其耗时百分比判断是否为热点函数。

   > 说明
   > * 将鼠标置于泳道任意位置，可查看到对应时间点的CPU使用率。
   > * 单击任意泳道名称后方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/DmHsSIbISOWG19t0NiHVAw/zh-cn_image_0000002791841096.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=2346F01C0ABD558992CEFB6F3875822EBFBBD18D86964E980E5A59216562F18E "点击放大")可将其置顶。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/9sD5MXdJQJCQ9pPMfK-nzQ/zh-cn_image_0000002820721041.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2554A835CFBA5876D70013E7E0B1847566659922376966F4F95E92CDDD27791 "点击放大")
3. 在**Callstack** 子泳道上长按鼠标左键并拖拽，框选要展示分析的时间段。**Details** 区域会显示所选时间段内的函数栈耗时分布情况，**Heaviest Stack** 区域会展示出**Details** 区域选择节点所处的耗时最长的完整调用栈。函数栈耗时分布有两种展现方式：调用树（默认展示方式）、火焰图。
   * 在调用树中，"Weight"字段表示当前函数的总执行时间，"Self"字段表示函数自身的执行时间，两者之差为当前函数所调用的子函数执行时间之和，"Average Duration"字段表示函数自身的平均执行时间，"Category"字段表示函数调用类型。
   * 打开页面上方的**火焰图** 开关，函数调用栈将以火焰图的形式展示。其中，横轴表示函数的执行时长，纵轴表示调用栈的深度。 说明
     > * 火焰图条块支持搜索，搜索结果不匹配的条块会被置灰。
     > * "Ctrl+鼠标滚轮"的操作，或单击该区域右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/gbC1vW_uSHWS-xgrLqkMUQ/zh-cn_image_0000002820721027.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=003C5F76C152536B3F52434D5DC57A313F4F2F16FD0EA1E2775E358B0F27942B "点击放大")、![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/JqXLpdApSeeVgE9mwmtnCQ/zh-cn_image_0000002820721035.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FC364FE827AAD1357E05AAE7C175F47573CC3560F673E54D0FB7B2FFA1307B9 "点击放大")可放大和缩小火焰图的时间轴比例，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/D45qSCxeSBK9ic60AjjjCw/zh-cn_image_0000002791841104.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=A780E4ACDA625183D12951B3D57EC40A6227CFD8A51A3C733FD36F79426CDBAB "点击放大")可恢复时间轴比例为初始状态。
     > * "Shift+鼠标滚轮"的操作可左右横向调整可视区间，单独操作滚轮可上下纵向调整可视区间。
     > * 选中节点，单击该区域右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/rHnlG0XaTA6QE8mEa0q8UQ/zh-cn_image_0000002792001064.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=2580D6BB9627CFB3EC27AAFEE0B80B0E1A7CBB86C9703957E68A8B705F00C44C "点击放大")，点击添加面包屑。添加面包屑后，该节点成为根节点，耗时占比为100%，子节点的耗时占比相对于该节点重新计算。
     > * 在火焰图中选中任一节点，使用"Alt+左键"可将该节点左置底并将其占比放大到100%，其上从属节点按同比例放大显示。该快捷操作同样适用于列表方式，用于将指定节点置顶并截取所属下级节点。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/w60HF2SFR7uDdkFe9GS86g/zh-cn_image_0000002820681041.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CBB6895E1E75FEFFEF5AE15F04E714861857484F0DFCB695267CF0FED60D1F6 "点击放大")
4. 在**Callstack** 泳道上长按鼠标左键并拖拽，框选要展示分析的时间段。
   * **Summary**列表展示框选时段内，所有Native线程的CPU占用率的峰值、谷值、平均值。
   * **Callstack** 列表展示框选时段内，所有Native线程的函数热点。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/V3ws0nXLSryswmvWTo6CFA/zh-cn_image_0000002791841092.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1C7F8E16F00CF053D8E633355FA368AE53E529FAD9CB545F358CCB45B0354A1 "点击放大")


   * 悬浮到节点，显示以此节点为根按钮，点击添加面包屑。添加面包屑后，该节点成为根节点，耗时占比为100%，子节点的耗时占比相对于该节点重新计算。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/sFd98juFQkq2OcWzuk2OBw/zh-cn_image_0000002820681023.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C90E31070891E19B74B95ACC71706C3CED07F283239C5C3ED90BE795AD87869 "点击放大")

## 离线符号分析

DevEco Profiler提供离线符号解析能力，基于携带符号表信息的so库进行分析，可把符号地址解析为具体函数名称，便于定位函数位置。

对于有so库路径和偏移地址的采样数据，如图所示，通过导入对应的携带符号表信息的so库进行解析，补充release so库中缺失的符号表信息（包括系统so库，用户自编译的so库，三方库）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/7FU27xK0R_eWTYjHZuq6Hw/zh-cn_image_0000002791841098.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBC7F083B56258F0351A89E7985840C1A4A0FE69429FCA01E71833B436504F8F "点击放大")

您可以通过点击工具栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/zZTeuwtnTIScWVjlzD7Y9A/zh-cn_image_0000002792001062.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=A85BA50234A1E1BFC6E1E665BAB4A2DE7BDB7B2CA802060A8E356E30EFADE6AD "点击放大")按钮，导入包含debug信息的so库。
> 说明
>
> * 离线导入携带符号表信息的so库，需要严格保证与release版本的so库保持同一优化等级（如-O1, -O2, -O3等）。可以在CMakeLists.txt文件中查看或配置编译优化等级。
> * 离线导入携带符号表信息的so库，需要尽可能与release版本的so库编译选项保持一致，防止so库起始地址不一致，影响解析正确性。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/4O-3ibCrRB6Nt5om6d2ZTw/zh-cn_image_0000002820681027.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B063A98A6B6F51B927F53BD36EF70B7790572A93A7B1B46EA178E85E8A3D2C0 "点击放大")

## 查询自定义打点信息

相较于异步调度，DevEco Profiler当前基于采样分析的Time任务更善于分析同步性能问题。如开发者需要分析异步调度延时等问题，可先在ArkTS代码中进行自定义打点，当元服务/应用在Time分析过程中触发打点后，DevEco Profiler会将这些打点的Trace数据解析后，以任务方块形式呈现在"User Trace"泳道中。

单击**User Trace** 泳道的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/tGbxcbZuTWCwaH9fpvLcwA/zh-cn_image_0000002820681035.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D026F696FE1569500381C1366DAE0DFA25674DE7C3CC59BE5FDE211A4254919 "点击放大")图标下拉列表，可以设置子泳道是按照Task Name维度还是Thread ID维度显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/WrldK_40TnuEvsEGQjR3-A/zh-cn_image_0000002791841090.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3EE72E491913E1D7EEC018D4835F352E5D3E2B2A15B3A718281CB24DC2919AD "点击放大")

在**User Trace**子泳道上长按鼠标左键并拖拽，框选要展示分析的时间段，获取该时间段内的用户打点信息。

* **Statistics**页签：显示当前任务泳道在所选时间段内的打点任务统计信息，包括任务的名称、同一任务执行的次数、平均持续时长、最长持续时间和最短持续时间。通过这些统计信息，开发者可直观地了解打点任务的执行频率、持续时间偏差等，方便定位。
* **User Trace**页签：将所选时间段内的所有任务都一一列举出来，包括任务的名称、ID、起始/结束时间、持续时长等。

单击**User Trace** 子泳道中的任意一个任务块，**Details**区域将展示该任务块的详细信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/ETpuUxwqQkGDXrehF_Vu_A/zh-cn_image_0000002820681031.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD6B3D7BE6F5AAE6B40EBC6D7F63AFE051A8C93A006F48BBF2DBF49E0F747924 "点击放大")

