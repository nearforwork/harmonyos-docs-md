# 开发态快速定位DMA泄漏

## 概述

在HarmonyOS中，DMA内存是指由DMA驱动分配的、支持多进程和多硬件之间共享访问的RAM内存（特别说明，DMA内存与ION内存是同一概念）。在HarmonyOS系统中，应用一般通过系统开放的ArkUI、图形和媒体的相关接口间接使用DMA内存。例如ArkUI中的XComponent、Image和Web组件，图形相关的ImageNative和NativeBuffer，AvCodec的编解码，图片的PixelMap接口等。当应用占用的DMA内存超过阈值时，即认为应用发生DMA内存泄漏。

本文将通过高频泄漏场景和DMA内存泄漏分析案例快速定位应用DMA泄漏的问题。

## 常见泄漏场景

应用通常通过系统提供的ArkUI、图形和媒体接口间接使用DMA内存（详见：[应用DMA内存泄漏故障模式说明](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-app-dmaleak-fault-mode)），常见场景包括：

* **Image控件泄漏或者缓存过多导致内存泄漏**

  应用程序中的Image控件未正确释放DMA内存，引发DMA内存泄漏，最终引发系统图像服务异常或应用崩溃。
* **ArkWeb控件泄漏导致内存泄漏**

  应用程序中的ArkWeb控件未正确管理ArkWeb控件的生命周期或缓存策略，引发DMA内存泄漏，最终引发系统异常或应用崩溃。
* **使用Surface的NDK接口分配内存未释放导致内存泄漏**

  应用程序中，Surface的NDK接口分配的DMA内存未释放，引发DMA内存泄漏，最终引发系统异常或应用崩溃。
* **XComponent组件泄漏或者缓存过多导致内存泄漏**

  应用程序中的XComponent组件未正确释放DMA内存，或组件缓存无限增长，引发DMA内存泄漏，最终引发系统异常或应用崩溃。
* **视频软硬编解码器API接口使用不当导致内存泄漏**

  应用程序中的视频软硬编解码器API接口使用不当导致视频解码/编码时分配的DMA内存未释放，引发DMA内存泄漏，最终引发系统异常或应用崩溃。

## 标准化排查流程

1. 复现与日志获取：使用DevEco Profiler的Allocation模板开启统计模式录制泄漏场景，重复3-5次操作疑似泄漏场景以复现问题。

2. 识别泄漏点：点击All Anonymous VM中的VM:ION子泳道，在下方详情Call Tree标签页中选择Created & Existing，查看内存占比较高的调用栈。

3. 分析调用栈：优先在调用栈信息中寻找占比较高且与业务代码强相关的Symbol Name，即Category中为亮色。根据调用栈分析相关代码（双击跳转源码），排查内存未释放原因。

4. 代码审查：结合调用栈，梳理相关代码中的内存持有逻辑，定位泄漏根因。

* 业务逻辑未发现异常：参考[附录：查看进程中DMA内存信息](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-dma-leak-in-develop#section53218913389)并结合DMA内存信息分析。

* 业务逻辑存在异常：修改相关代码。

1. 修复与验证：修改代码后，重复步骤1，确认内存曲线回归平稳。

标准化排查流程整体流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/0L1gfjSRR4eCbJr7JfE9ZQ/en-us_image_0000003600201830.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1BAF60CBA104A04536136B9946B546C54F55F383FF549CC50A7BFEC68411847)

## DMA内存泄漏分析案例

### 案例背景

**现象**：本案例中，通过反复操作复现问题场景，观察到应用Graph内存占用呈现"阶梯式持续增长"趋势。

**初步判断**：使用Allocation统计模式录制内存上涨过程，观察Memory泳道中的Graph曲线，呈现出典型的"阶梯式增长"，确认存在DMA内存泄漏。

* **Graph子泳道**：应用使用的DMA内存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/wqxNiP__REyukHjHso6IxQ/en-us_image_0000003600082342.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=843562364D6BD10ED670AB2F399D8A3251D225143818284867D3DFD9514F0161)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/B0R9Xz2kTPaxhLB50Y5EjA/en-us_image_0000003600142289.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=70B207A85AB10AF45EE415461D2D44EA6EFF71C392DAF31B7DC27F671B042643)

### 分析流程

1. **通过Allocation录制泄漏场景**

   1. 基于DevEco Studio Profiler插件的Allocation模板分析堆内存分配、释放的信息以及调用栈信息。这些信息中包括已释放内存和未释放内存。操作步骤如下：启动应用进程，选择Profiler工具 → 选择设备与应用进程 → 选择Allocation模板 → 创建Session → 配置录制选项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/7YQw7kHLTP6Ic07Ci-ro7A/en-us_image_0000003600201831.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=A02F73F55C84CC6BFD8885FE5BAA9EF2708FD59CA98A3FA4ECFD7482E91412B2)
   1. 开启统计模式，可以打开JS栈记录和异步栈记录开关。由于DMA内存的分配频率相比于NativeHeap的Malloc更低，因此可关闭Malloc采集，减少对DMA内存分析的影响。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/XgjR0p5PSNq2BJiCrNMjnA/en-us_image_0000003600082343.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDD9D40C61CCB812C4515C491740A1A37CC037DE1078D68A3BA48A97C92AFB3E)
   1. 点击按钮启动录制并复现问题场景。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/7yLPmEIyTfqLAr0BYwmrZA/en-us_image_0000003600142290.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F83EB8C77A57F5C9A9CD3F632412385F6F8D528DCB03F550C8CCC44E4B6D74F)
2. **查看DMA内存调用栈**

   1. 框选All Anonymous VM中的VM:ION子泳道。

   * VM:ION子泳道：用于显示DMA内存分配数据。

   1. 在下方详情区的"Statistics"页签中选择Created & Existing。

   * All Allocations：框选的时间段的所有分配内存信息。
   * Created & Existing：默认选中，在框选范围的起点之后分配的，且在框选范围的终点之前没有释放的内存数据。
   * Created & Released：在框选范围的起点之后分配的，且在框选范围的终点之前已经释放的内存数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/lSVsII6xSFWcEOoOgQf_tw/en-us_image_0000003600201832.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=87D7336672FDB6298AA22C3F1DEFE06DE6D498ED202E370E5550C4B7F6C67F82)
   1. 切换到"Call Trees"页签，该部分数据展示了详细的内存分配栈信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/KGIcECzFQ4-FkyarlegJaA/en-us_image_0000003600082344.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEA5F22FF26D6281AFD4CAD70F3D5568451014D90BF6A47123C83C0FBDBF9CB4)
3. **分析DMA内存调用栈**

   优先在内存分配栈信息中寻找占比较高且与业务代码强相关的Symbol Name，即Category中为亮色。根据调用栈分析相关代码（双击跳转源码），排查内存未释放原因。可以看到业务代码中缓存了PixelMap，但未调用release()方法释放内存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/kHjylwt_QbSNHY-qTr9uag/en-us_image_0000003600142291.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=56D371C576067FAFD9564613BB74A01373B83D7DB855C04761C121E59C44D820)

### 优化修复

1. 修改代码，增加image.PixelMap的release()方法释放内存。

2. 重新运行应用，再次使用Allocation录制内存分配栈。

3. 重复3-5次操作泄漏场景。

4. 验证结果：

   * 每次页面退出后，内存曲线回落至基线。
   * 泄漏问题已修复。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/x4fmybASSZiK8J6ztJ1jeA/en-us_image_0000003600201833.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9AC80E510D7B17D1F5F1A17740146AA2DE74439E64FA74F93EAFD97894C5AB3)

## 附录：查看进程中DMA内存信息

1. 查找进程pid。启动应用进程，选择Profiler工具 → 选择设备与应用进程，即可看到进程pid。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/Rzv8b8tbTCec6Yn0vZ0qQA/en-us_image_0000003600082345.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=843329E12654BE4F19320CFECAA1DF24815C14A935F71324A03B6768912C0EEF)

1. 获取到pid后，在终端中执行hdc shell，然后执行命令hidumper --mem pid --show-dmabuf（[查询进程内存](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hidumper#查询进程内存)）对比出现DMA泄漏前和DMA泄漏后的DMA内存数据。根据buf_name和leak_type排查相关组件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/ywOLnrRtQi26-rj5CTD-sA/en-us_image_0000003600142292.png?HW-CC-KV=V1&HW-CC-Date=20261225T101434Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0BF1BF18B9395277DAF21717971DC8CCC590D2D05F6DE1973757590CEABC56D)

获取指定pid的DMA内存详细信息，开发者可以根据DMA内存信息中的buf_name、leak_type等列定位可疑泄漏组件。

