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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/l9ThOhWLSeGMv2zhkDewag/zh-cn_image_0000002835662719.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE8CC40E31DAA64BAB98F4C62390A4B8559EDE16E0D86CCF6E736C9E19484704)

## DMA内存泄漏分析案例

### 案例背景

**现象**：本案例中，通过反复操作复现问题场景，观察到应用Graph内存占用呈现"阶梯式持续增长"趋势。

**初步判断**：使用Allocation统计模式录制内存上涨过程，观察Memory泳道中的Graph曲线，呈现出典型的"阶梯式增长"，确认存在DMA内存泄漏。

* **Graph子泳道**：应用使用的DMA内存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/pxDuaJ9iQ9KIlvK0I3BwhQ/zh-cn_image_0000002835942721.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=E902C5C6F2D8AF96CCBA61A42C918FCC2BD18D0FFC7B62EF8DE8D27683456E8E)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/3T8AdpdLS8KSWF2SAsqv0w/zh-cn_image_0000002807502728.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=176256EFB7269474981E9052D9A07D7DDD33B79EE6CC6B52F9DA36888B082491)

### 分析流程

1. **通过Allocation录制泄漏场景**

   1. 基于DevEco Studio Profiler插件的Allocation模板分析堆内存分配、释放的信息以及调用栈信息。这些信息中包括已释放内存和未释放内存。操作步骤如下：启动应用进程，选择Profiler工具 → 选择设备与应用进程 → 选择Allocation模板 → 创建Session → 配置录制选项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/jQ1Xi2RwRq-jSmfhc59Lgg/zh-cn_image_0000002807782720.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9E10519AE96B6C4571274A680807604006C44FD461D658C6022F4836644D710)
   1. 开启统计模式，可以打开JS栈记录和异步栈记录开关。由于DMA内存的分配频率相比于NativeHeap的Malloc更低，因此可关闭Malloc采集，减少对DMA内存分析的影响。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/RyE1Lo_MSsyrh3hXBb_nKQ/zh-cn_image_0000002835662721.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=402055AF41B33CB04F340594E22B68C9280EC60BBC7A4F247164CC565D5C3FEE)
   1. 点击按钮启动录制并复现问题场景。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/984PsBCLTCOi3jVZ7BW0Sg/zh-cn_image_0000002835942723.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=D25E542471D74713CC2642D4949F6D5017B090B8B0DD7F65ED4D9A13FF07FD85)
2. **查看DMA内存调用栈**

   1. 框选All Anonymous VM中的VM:ION子泳道。

   * VM:ION子泳道：用于显示DMA内存分配数据。

   1. 在下方详情区的"Statistics"页签中选择Created & Existing。

   * All Allocations：框选的时间段的所有分配内存信息。
   * Created & Existing：默认选中，在框选范围的起点之后分配的，且在框选范围的终点之前没有释放的内存数据。
   * Created & Released：在框选范围的起点之后分配的，且在框选范围的终点之前已经释放的内存数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/Z942DXZzTImU9mL6lPp2gw/zh-cn_image_0000002807502730.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=19198CC321F50D2E0D5F73C73855EEFAF4F339F17D5E0CFD636F2EFAFED84C11)
   1. 切换到"Call Trees"页签，该部分数据展示了详细的内存分配栈信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/goeGvbQ5QyKXl0zFPVZEJA/zh-cn_image_0000002807782722.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4724E41417F2E8DD4C115057A36E2B92DD6BA8F62293E4C1F644A24A3E2D1E1)
3. **分析DMA内存调用栈**

   优先在内存分配栈信息中寻找占比较高且与业务代码强相关的Symbol Name，即Category中为亮色。根据调用栈分析相关代码（双击跳转源码），排查内存未释放原因。可以看到业务代码中缓存了PixelMap，但未调用release()方法释放内存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/hkm9K6CoSX2TRD5afJ6tEw/zh-cn_image_0000002835662723.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=80736E794C1F8F80D3B2041205613117003625B58C7D50BB1F47E7BD8E38740C)

### 优化修复

1. 修改代码，增加image.PixelMap的release()方法释放内存。

2. 重新运行应用，再次使用Allocation录制内存分配栈。

3. 重复3-5次操作泄漏场景。

4. 验证结果：

   * 每次页面退出后，内存曲线回落至基线。
   * 泄漏问题已修复。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/E85sepSFQYCWdOwhGjn49g/zh-cn_image_0000002835942725.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=9515D37F62CC4EBDC6E4332D26391A3465DA715ABB6081D743F874E4AF749806)

## 附录：查看进程中DMA内存信息

1. 查找进程pid。启动应用进程，选择Profiler工具 → 选择设备与应用进程，即可看到进程pid。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/eTs5e2_lRsWJVRB5o1LAuQ/zh-cn_image_0000002807502732.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=ADF4A8F9DD2B704EB21ED6BA9FCAEC226F46D7DF2CB224620C4A8148AF4A4381)

1. 获取到pid后，在终端中执行hdc shell，然后执行命令hidumper --mem pid --show-dmabuf（[查询进程内存](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hidumper#查询进程内存)）对比出现DMA泄漏前和DMA泄漏后的DMA内存数据。根据buf_name和leak_type排查相关组件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/Ohb4VY_pRseYK_f-oAfTtA/zh-cn_image_0000002807782724.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=156D736638329305237661D35D75FD8991E5E3761D0BDDF3237437F73BEA8C04)

获取指定pid的DMA内存详细信息，开发者可以根据DMA内存信息中的buf_name、leak_type等列定位可疑泄漏组件。

