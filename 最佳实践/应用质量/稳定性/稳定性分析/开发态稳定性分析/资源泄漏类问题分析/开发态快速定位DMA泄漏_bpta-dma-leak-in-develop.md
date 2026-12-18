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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/Tq1NAz56RJOOPlkx4r1edQ/zh-cn_image_0000002810552514.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=0610A5C2254BB14CC39FAC9D4EBCFA208ED7899BFD71176CE37E48FB787C8F42)

## DMA内存泄漏分析案例

### 案例背景

**现象**：本案例中，通过反复操作复现问题场景，观察到应用Graph内存占用呈现"阶梯式持续增长"趋势。

**初步判断**：使用Allocation统计模式录制内存上涨过程，观察Memory泳道中的Graph曲线，呈现出典型的"阶梯式增长"，确认存在DMA内存泄漏。

* **Graph子泳道**：应用使用的DMA内存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/-ev1YDQYTUKP3P_niDRzwA/zh-cn_image_0000002838672457.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=421C1127291C20116B8EECCF1D41F6F5CE20D184DAC8F3CBDF195DAD2CFFA62A)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/A5aB0jzPT0-bo9LlU7lB-g/zh-cn_image_0000002838672443.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7AA1B3D0186B4CC643151B04FA6175AE25EB6D8967C99A236A4E3D13F9F8FF0)

### 分析流程

1. **通过Allocation录制泄漏场景**

   1. 基于DevEco Studio Profiler插件的Allocation模板分析堆内存分配、释放的信息以及调用栈信息。这些信息中包括已释放内存和未释放内存。操作步骤如下：启动应用进程，选择Profiler工具 → 选择设备与应用进程 → 选择Allocation模板 → 创建Session → 配置录制选项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/92J-W5iRRLu_BpLjGi4W_g/zh-cn_image_0000002810552524.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=021259A989710F2740B267FF35E3B9EE8AA17F5C1C207792282BC3411F443153)
   1. 开启统计模式，可以打开JS栈记录和异步栈记录开关。由于DMA内存的分配频率相比于NativeHeap的Malloc更低，因此可关闭Malloc采集，减少对DMA内存分析的影响。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/1rVdBqxjREaONDl7vYLjTw/zh-cn_image_0000002810552518.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=162ECC79432604BF1A24DFFB39E1553DBC7B710F96BB6B7699644F221FF21C07)
   1. 点击按钮启动录制并复现问题场景。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/623rIIUVThSD4jHKypbmnw/zh-cn_image_0000002810392510.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC18A67F904E5318F1A3E622F4571FEFB572567BC81A984235E0BA0D0493B900)
2. **查看DMA内存调用栈**

   1. 框选All Anonymous VM中的VM:ION子泳道。

   * VM:ION子泳道：用于显示DMA内存分配数据。

   1. 在下方详情区的"Statistics"页签中选择Created & Existing。

   * All Allocations：框选的时间段的所有分配内存信息。
   * Created & Existing：默认选中，在框选范围的起点之后分配的，且在框选范围的终点之前没有释放的内存数据。
   * Created & Released：在框选范围的起点之后分配的，且在框选范围的终点之前已经释放的内存数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/v_8e4hDjTf2gMs2QRhGkfg/zh-cn_image_0000002810552516.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=46C33DD0E926D251730EF75F34230ED60BB7FD52E5DEBCDAD5F71D6247CE8B4E)
   1. 切换到"Call Trees"页签，该部分数据展示了详细的内存分配栈信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/HkpiL6qJRaeXgRHDdixmLQ/zh-cn_image_0000002838672447.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=C45BB33F91E5CC8C19A32062C0177850FA8E1AD103C8A62CB71E1CBDC0019630)
3. **分析DMA内存调用栈**

   优先在内存分配栈信息中寻找占比较高且与业务代码强相关的Symbol Name，即Category中为亮色。根据调用栈分析相关代码（双击跳转源码），排查内存未释放原因。可以看到业务代码中缓存了PixelMap，但未调用release()方法释放内存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/CYRw1BSISqaZyfaRMUpsxw/zh-cn_image_0000002838672451.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=5873C95C0558D309E1C08D3910B360D52F792920E76705A485D6CCAA5001E43B)

### 优化修复

1. 修改代码，增加image.PixelMap的release()方法释放内存。

2. 重新运行应用，再次使用Allocation录制内存分配栈。

3. 重复3-5次操作泄漏场景。

4. 验证结果：

   * 每次页面退出后，内存曲线回落至基线。
   * 泄漏问题已修复。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/cTGJlNIFRdaB1-VxAfK1bw/zh-cn_image_0000002810552520.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=324886DEC0188B7D317892EA7A5E903BD4AA95AFE02E1DDE037C593881CB6608)

## 附录：查看进程中DMA内存信息

1. 查找进程pid。启动应用进程，选择Profiler工具 → 选择设备与应用进程，即可看到进程pid。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/mxjOOo7pRtW2XDR7p0EuuQ/zh-cn_image_0000002838552443.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=93F5AAD8CEE6BF043E02A575DF74E27C958EC920A288339BA793F23ACAA9C09C)

1. 获取到pid后，在终端中执行hdc shell，然后执行命令hidumper --mem pid --show-dmabuf（[查询进程内存](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hidumper#查询进程内存)）对比出现DMA泄漏前和DMA泄漏后的DMA内存数据。根据buf_name和leak_type排查相关组件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/zdaq95q0SC285sCN487Png/zh-cn_image_0000002838672445.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=4469BE5409644E93685F9911118091F278CF1DD1C401A7A3128D453170729607)

获取指定pid的DMA内存详细信息，开发者可以根据DMA内存信息中的buf_name、leak_type等列定位可疑泄漏组件。

