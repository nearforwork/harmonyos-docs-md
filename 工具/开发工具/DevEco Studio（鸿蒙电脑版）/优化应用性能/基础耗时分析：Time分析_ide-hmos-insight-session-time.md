# 基础耗时分析：Time分析

## 功能介绍

开发应用或元服务过程中，如果遇到卡顿、加载耗时等性能问题，开发者通常会关注相关函数执行的耗时情况。DevEco Profiler提供的Time场景分析任务，可在应用/元服务运行时，展示热点区域内基于CPU和进程耗时分析的调用栈情况。

Time模板支持的泳道包括：User Trace、ArkTS Callstack、Callstack。

## 函数耗时分析及优化

在设备连接完成后，可按照如下方法查看耗时分析结果：

1. 构建应用前请参考模块级[build-profile.json5文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-build-profile)，增加strip字段并赋值为false，不移除当前模块.so文件中的符号表、调试信息。采集函数栈解析符号需要附带符号表信息，无符号表信息可能采集不到函数名称，因此请按照下图进行配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/_YPppwv6TmiMYS8NJ_nb5g/zh-cn_image_0000002838366939.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E040DC1E5A1D4CAA65A3C6E2D402D79BBAA088C71BF6107F157F3AECC306821)
2. 创建Time任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-deep-recording)，或在会话区点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/zhePVispR_CHejA9SbKRMg/zh-cn_image_0000002810327006.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA6FA23C7EDC765C15A437D70FAEB3DCDABF7077325AF796CAC9DA129F1C5813)图标，导入历史数据。在录制前单击录制按钮旁![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/5orYnv6ESNGUo69jY2AgCg/zh-cn_image_0000002810167022.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C4442549C84D30E531A670E51D7D3713FA4734A4D90154727B4D70F7AA5A2D9)按钮，点击**录制设置** 指定要录制的泳道。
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
   > * 单击任意泳道名称后方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/o7dTfW-3RmmKrrrZBeoofA/zh-cn_image_0000002810167020.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF12EBD8EC1C5D91E7E0A369B64A86B50BAC6FDFE52D4472826B5C57AC608370 "单击放大")可将其置顶。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/pGEogJKCSfuIxs8l3Hb2Qg/zh-cn_image_0000002838446943.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=C39532F091A3A8D2E51A8E253FB9652F6830FC09AF0984F2988375694CDDE8E0 "单击放大")
3. 在**ArkTS Callstack** **泳道** 和**ArkTS Callstack** **子泳道** 上长按鼠标左键并拖拽，框选要分析的时间段。**Details** 区域会显示所选时间段内的函数栈耗时分布情况，**Heaviest Stack** 区域会展示出Details区域选择节点所处的耗时最长的完整调用栈。函数栈耗时分布有三种展现方式：调用树（默认展示方式）、火焰图、冰锥图。
   * 在调用树中，"Weight"字段表示当前函数的总执行时间，"Self"字段表示函数自身的执行时间，两者之差为当前函数所调用的子函数执行时间之和，"Average Duration"字段表示函数自身的平均执行时间，"Category"字段表示函数调用类型。
   * 打开页面上方的**火焰图** 开关，函数调用栈将以火焰图的形式展示，横轴表示函数的执行时长，纵轴表示调用栈的深度。 说明
     > * 火焰图条块支持搜索，搜索结果不匹配的条块会被置灰。
     > * "Ctrl+鼠标滚轮"的操作，或单击该区域右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/9wBHjLOSSO2WLzennW2tCQ/zh-cn_image_0000002838446939.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=24573B86FFC557DA17DD4CE72E70A74F69F60E327F444A5C6F2C25556FC661FB)、![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/Fp7fU2JNTniXrVNLm8HK_Q/zh-cn_image_0000002810167012.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=754DD0C50D36CDCCE6430FA0EDB281D98C790C91867A120D872AB5F882365990)可放大和缩小火焰图的时间轴比例，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/rcCyca2nQXyyNQGIvaT0ZA/zh-cn_image_0000002810167008.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=35816B86B30AF7009DA582E57F5AA8ED905687DAA1A57DBE76B844A262BCB151)可恢复时间轴比例为初始状态。
     > * "Shift+鼠标滚轮"的操作可左右横向调整可视区间，单独操作滚轮可上下纵向调整可视区间。
     > * 选中节点，单击该区域右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/RtrT-Az8ScWrJ0oYGYapFA/zh-cn_image_0000002838446941.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=457155DBA2F687C1079AD99CE87A2ADF1982BD181417C59C17BB4194608474A0 "单击放大")，点击添加面包屑。添加面包屑后，该节点成为根节点，耗时占比为100%，子节点的耗时占比相对于该节点重新计算。
     > * 在火焰图中选中任一节点，使用"Alt+鼠标左键"可将该节点左置底并将其占比放大到100%，其上从属节点按同比例放大显示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/4CncIrsnSliwctO7wKKLdA/zh-cn_image_0000002838446955.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=09A400583F1979DF07C079DEF4A29CA12C6CF1B954BD738BDAA6149BE0940AD1 "单击放大")


   * 在ArkTS Callstack子泳道或Callstack子泳道上点击**Unfold CallStack** 按钮，可以在泳道图区域将函数调用栈以冰锥图的形式展示，调用栈的先后顺序与实际调用时序保持一致。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/iEje2EQFQ6OTqmbWzECKGw/zh-cn_image_0000002838366929.jpg?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3C7AC067C525A667F7AE0F2FDD60E5FD6A656DC24EECF13B141554280F14687 "单击放大")
4. 在**Callstack** 泳道上长按鼠标左键并拖拽，框选要展示分析的时间段。
   * **Summary**列表展示框选时段内，所有Native线程的CPU占用率的峰值、谷值、平均值。
   * **Callstack** 列表展示框选时段内，所有Native线程的函数热点。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/GdiRcglMTfyMe3P4yukklQ/zh-cn_image_0000002810326998.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=3739927874BA4AAA59462521CD0619D0C0EA0F0EB62174665474C609D27A01F7 "单击放大")


   * 悬浮到节点，显示以此节点为根按钮，点击添加面包屑。添加面包屑后，该节点成为根节点，耗时占比为100%，子节点的耗时占比相对于该节点重新计算。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/YbSSvIKzREqErGq69A6UJg/zh-cn_image_0000002810167014.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=505679BC4C9E3FA043FE3D51FAED220C735B6D0863FB50B724A083A488B266BD "单击放大")

5. 在**Callstack** 子泳道上长按鼠标左键并拖拽，框选要展示分析的时间段。
   * **Top Down** 页签显示所选时间段内的函数栈耗时分布情况，**Heaviest Stack**区域会展示出Details区域选择节点所处的耗时最长的完整调用栈。
   * **Bottom UP**页签显示函数列表，展开任一函数节点可查看其调用方及每个调用方的耗时。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/qlDckTRrRESgJTl-_jBp-w/zh-cn_image_0000002810167010.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=29C6599AFD7F90A67E723F6311A4B77984B42C457DA03CCCD3E3FEE405BC66F7 "单击放大")

## 多实例函数热点分析

在应用开发过程中，可能存在一些耗时操作，则需要引入Worker线程或者TaskPool任务池来协同处理。这些线程也可能会像主线程一样存在性能问题，所以需要同时对这些子线程进行性能调优。其中，主线程以及每一个Work线程或者TaskPool工作线程，都会对应一个方舟实例，通过连接这些方舟实例，开启性能采样，从而可以获取更全面的采样信息。

* **ArkTS Callstack**父泳道内可以看到被选择进程的CPU使用率，框选后展示此时段内录制到的所有方舟实例的函数调用栈信息。
* **ArkTS Callstack**子泳道框选后展示此时段内录制到的该方舟实例的函数调用栈信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/aOxxgWJAT-2_ko6czZHlpQ/zh-cn_image_0000002810167016.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=E67B4FA9CB10D1D09974D343B0B2774A5ACA76F378D9A73D47CF232128A64592 "单击放大")

## 离线符号分析

DevEco Profiler提供离线符号解析能力，基于携带符号表信息的so库进行分析，可把符号地址解析为具体函数名称，便于定位函数位置。

对于有so库路径和偏移地址的采样数据，如图所示，通过导入对应的携带符号表信息的so库进行解析，补充release so库中缺失的符号表信息（包括系统so库，用户自编译的so库，三方库）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/wpmadbbvSK-nri6vzvFMZA/zh-cn_image_0000002838366931.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB8E0AA0E362CFA6EEB381BC93DDDCC50E1FAF8A5559467761C3619646ECF61D "单击放大")

您可以通过点击工具栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/7YjtTw0xRvGNlw9I_ZZo1g/zh-cn_image_0000002838446949.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6F3F4B09E726F20512D55C224678631332CEFB986ADC0798120E87560BE759A "单击放大")按钮，导入包含debug信息的so库。
> 说明
>
> * 离线导入携带符号表信息的so库，需要严格保证与release版本的so库保持同一优化等级（如-O1, -O2, -O3等）。可以在CMakeLists.txt文件中查看或配置编译优化等级。
> * 离线导入携带符号表信息的so库，需要尽可能与release版本的so库编译选项保持一致，防止so库起始地址不一致，影响解析正确性。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/ZMZON6SBTgK3X4xO9unFyQ/zh-cn_image_0000002838446953.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B5AA184698BB04A338D37BE6DFA76E7FC7637585483A2BCC3E253EA213A124D "单击放大")

## 查询自定义打点信息

相较于异步调度，DevEco Profiler当前基于采样分析的Time任务更善于分析同步性能问题。如开发者需要分析异步调度延时等问题，可先在ArkTS代码中进行自定义打点，当元服务/应用在Time分析过程中触发打点后，DevEco Profiler会将这些打点的Trace数据解析后，以任务方块形式呈现在"User Trace"泳道中。

单击**User Trace** 泳道的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/W_e3wO7BQkCyqmwd6jMSAA/zh-cn_image_0000002810327000.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=E000AB1AAF59BF4BB657CDB6530FB75F112DC82C2DCA1888C82E5A24B6B89D55 "单击放大")图标下拉列表，可以设置子泳道是按照Task Name维度还是Thread ID维度显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/9ghCeyi1RPaN0PwO7WqGVw/zh-cn_image_0000002810327002.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=53591DC51BC924FF21A9756B0DF4B1F5083839C6208CD320C792F517E92A907C "单击放大")

在**User Trace**子泳道上长按鼠标左键并拖拽，框选要展示分析的时间段，获取该时间段内的用户打点信息。

* **Statistics**页签：显示当前任务泳道在所选时间段内的打点任务统计信息，包括任务的名称、同一任务执行的次数、平均持续时长、最长持续时间和最短持续时间。通过这些统计信息，开发者可直观地了解打点任务的执行频率、持续时间偏差等，方便定位。
* **User Trace**页签：将所选时间段内的所有任务都一一列举出来，包括任务的名称、ID、起始/结束时间、持续时长等。

单击**User Trace** 子泳道中的任意一个任务块，**Details**区域将展示该任务块的详细信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/BRS1giwiTf2vtnGywwjaxQ/zh-cn_image_0000002810167024.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=D76492960EB253EA35D27D0D69A950A39CA331BC9C12235FA5BBE1E50DFA043D "单击放大")

