# 应用前台CPU高负载

## 问题现象

一些应用程序会在前台长时间工作运行，比如视频直播类应用长时间播放视频，金融理财类应用不断更新显示的数据，会使设备CPU持续在高频下工作，存在CPU高负载问题。

## 背景知识

* DevEco Profiler目前是集成在DevEco Studio中的性能调优工具，提供场景化的性能调优功能体验，目前版本提供六大特性解决快速定界、效率提升、内存分析、内核分析和卡顿分析相关问题，帮助应用开发者定位到问题代码，更多详细介绍可查看[使用Profiler进行性能调优](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-introduction)。

  DevEco Profiler提供[实时监控](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/realtime-monitor)（Realtime Monitor）能力，该能力提供全方位的设备资源监测，覆盖系统事件、异常报告、CPU占用、内存占用、实时帧率、GPU使用率、温度、电流、能耗以及网络流量消耗等多个维度的数据，可以帮助识别性能瓶颈，定界问题所在。
* Trace文件是一种用于追踪应用程序在运行时的性能和行为的文件，它是通过调用系统提供的Trace类的方法来记录应用程序的操作。通过Trace文件能够分析应用程序运行时各阶段的耗时情况，查看Trace文件可使用[Smartperf](https://gitcode.com/openharmony/developtools_smartperf_host/blob/master/smartperf_host/README_zh.md)。
* 火焰图是一种用于可视化程序性能分析的工具，其以直观的图形界面，将复杂的函数调用关系和执行时间分布清晰地展示出来。在分析功耗问题中常常借助火焰图来找到应用运行中比重较大的部分，确定问题分析的方向。 Smartperf的[Hiperf](https://gitcode.com/openharmony/developtools_smartperf_host/blob/master/smartperf_host/ide/src/doc/md/quickstart_hiperf.md)工具包含了火焰图功能。

## 问题定位

1. 使用DevEco Profiler实时检测工具(Realtime Monitor)查看运行应用一段时间后的在CPU上的运行占比以及设备温度，如果手机温度在持续上升达到发热、应用进程运行在CPU运行占比较高，如下图所示，则存在功耗问题。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/G4ibmwPeSFuxDhJc6CxV1A/zh-cn_image_0000002628316224.png?HW-CC-KV=V1&HW-CC-Date=20261230T011906Z&HW-CC-Expire=31536000000&HW-CC-Sign=313BF41F838269AE75836A33B5CE1B93D786FE049933CB38C1FD19335D2A6306 "点击放大")

2. 使用Smartperf的Hiperf工具抓取该过程的火焰图数据，通过Hiperf的火焰图功能查看运行占比较高的线程是应用子线程还是渲染相关的线程，展开Hiperf泳道，框选前面两个泳道，下方会以运行频率从高到低来显示各个进程的情况。
   * 如果运行占比较高的线程为应用的子线程，则会看到如下图所示的情况，在运行占比最高的应用进程7139中，子线程7394运行占比最多。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/L4_A0c9GRESR4j9CrNvGsg/zh-cn_image_0000002658675461.png?HW-CC-KV=V1&HW-CC-Date=20261230T011906Z&HW-CC-Expire=31536000000&HW-CC-Sign=84958F8717B7C904579F8C8657B326BA5A49AF02DDB664FBA707E7065F5D8144 "点击放大")

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/FCL0Ws6vS4e714vSC596ow/zh-cn_image_0000002658555519.png?HW-CC-KV=V1&HW-CC-Date=20261230T011906Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB465C4F5D446748842BBB5868842BF2106298E65A8DF7EB3406EE3BE95FC876 "点击放大")

     a.在应用线程中该子线程的泳道，框选运行状态，查看该线程主要运行在什么CPU上，如果在CPU10和CPU11（大核）上，则确定是由于该线程长时间运行导致功耗问题。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/soAUbD4DQe2m3hLCsO7EYA/zh-cn_image_0000002628476140.png?HW-CC-KV=V1&HW-CC-Date=20261230T011906Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E5BB6441CD5181FC9A27950B69E51C3B56AFEAF97B2092A7691EF6BA7DA0C7A "点击放大")

     b.通过Perf Profile来查看该线程的调用栈，耗时集中在执行什么函数上。从下图中可以看到uv_run运行时间最长，堆栈中涉及到了libuv.so库，该库基于事件驱动来实现异步I/O，适用于网络编程和文件系统操作。应用通常使用该库访问云侧查询数据，因此需要排查应用侧业务处理逻辑是否合理，是否存在死循环，任务是否过多。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/sn-DUOaVQq2itV2gvjfsCw/zh-cn_image_0000002628316228.png?HW-CC-KV=V1&HW-CC-Date=20261230T011906Z&HW-CC-Expire=31536000000&HW-CC-Sign=D62849EE0395514A26A7488C6B79CD2C15BDA5AD17F5DE592C20C4D36459CBD9 "点击放大")
   * 如果运行占比较高的线程为绘制、渲染相关的线程，如下图所示，渲染服务进程render_service和应用进程29187运行占比最高。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/x1Ddr1fsTmCATqGRxBbqOQ/zh-cn_image_0000002658675465.png?HW-CC-KV=V1&HW-CC-Date=20261230T011906Z&HW-CC-Expire=31536000000&HW-CC-Sign=F85EE96D8C21D4CC11BE269EA881DC828203B6CE046307D81A73BC7382D1F55D "点击放大")

     a.点击/system/bin/render_service(1466)查看render_service的子线程运行占比，可看到RSUniRenderThread线程和主线程占比最高。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/K_LrvqO8Qb6G_-y7Yusl7A/zh-cn_image_0000002658555523.png?HW-CC-KV=V1&HW-CC-Date=20261230T011906Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A0053AD4D0793FDB0922FB024F08F367C86BC3561F4AA76DD2C06DE2617D113 "点击放大")

     b.点击应用进程29187查看应用的子线程运行占比，可看到主线程运行占比最高。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/8iv4DynoQJS6vYkLsbWFqw/zh-cn_image_0000002628476142.png?HW-CC-KV=V1&HW-CC-Date=20261230T011906Z&HW-CC-Expire=31536000000&HW-CC-Sign=312C1AEB3EA84172561072C329FA647A31EABC624A1C87320D29E5A2DFC86917 "点击放大")

     c.在Trace中框选应用主线程泳道，在下方搜索框输入anima、FrameNode来确认是否有动画、组件绘制的情况，如果存在动画、组件多次绘制的情况，使用ArkUI Inspector工具查看执行动画、进行多次绘制的组件是什么，是否显示在屏幕上，如果不存在屏幕上则存在动画空跑、冗余绘制的情况，会导致功耗问题。

     如在下图中可以看到应用主线程有执行动画，同时组件Canvas（id为1441）、Image（id为338、284、516）有多次绘制。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/wjh1k59-SxugogcMS3zb3g/zh-cn_image_0000002628316230.png?HW-CC-KV=V1&HW-CC-Date=20261230T011906Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F9990CBAD274348053AA3D7DDF1FD4DFAC4F318B89174A2B463FC724804C7D7 "点击放大")

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/g1JxqwweSLevBiyndAE9cQ/zh-cn_image_0000002658675467.png?HW-CC-KV=V1&HW-CC-Date=20261230T011906Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9DB19724B7D8A181BAC8D6D3D861312B881C6136CB4AFEE01A0B84FB05115E5 "点击放大")

     d.使用ArkUI Inspector工具来查看绘制的组件，可以看到组件Canvas未显示在屏幕上，而Image组件显示在屏幕上。Image显示组件在屏幕上，有执行动画，属于正常的业务流程，而Canvas组件未显示在屏幕上，存在冗余绘制的问题。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/XXn3OkiNTBiyY7yaWqsnRQ/zh-cn_image_0000002658555525.png?HW-CC-KV=V1&HW-CC-Date=20261230T011906Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B58022A076113F5610284B0DB08E8525CE257823AD06E537B60ACA6146BF424 "点击放大")

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/QEKu6IM9RNKF2DZlRkPJkw/zh-cn_image_0000002628476144.png?HW-CC-KV=V1&HW-CC-Date=20261230T011906Z&HW-CC-Expire=31536000000&HW-CC-Sign=896955B7171E3A73DDF892ECD25FEC39D538EBFDD40DA7F3096B21A0A0DB27D6 "点击放大")

## 分析结论

1. 应用子线程处理任务较多，长时间在大核CPU上运行，导致功耗问题。
2. 应用组件冗余绘制、动画空跑，使主线程长时间在大核CPU上运行，导致功耗问题。

## 修改建议

1. 优化应用子线程处理逻辑，减少处理任务。
2. 应用组件存在冗余绘制问题时，可优化成不显示时停止绘制，避免冗余绘制。

