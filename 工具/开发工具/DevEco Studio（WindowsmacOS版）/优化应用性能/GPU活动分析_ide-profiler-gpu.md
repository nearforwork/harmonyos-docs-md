# GPU活动分析

## 功能介绍

从DevEco Studio 6.0.0 Beta3版本开始，DevEco Profiler提供GPU模板展示不同GPU硬件模块利用率的详细信息，这些信息可用于识别GPU利用率低、执行图形和计算工作负载性能瓶颈的根本原因。

GPU模板支持的泳道包括：Counters、ArkTS Callstack、Callstack、CPU Core、Process。本文介绍Counters泳道，其他泳道的详细信息请参考对应模板内容。

* ArkTS Callstack、Callstack泳道的介绍请参考[基础耗时：Time分析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-time)。
* CPU Core、Process泳道的介绍请参考[CPU活动分析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-cpu)。

## 约束与限制

* 该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。
* 仅支持Phone设备。

## 操作步骤

1. 创建GPU分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/deep-recording)。

   GPU分析任务支持在录制前单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/0LVVPNKcQY6nHJCnfKKbdw/zh-cn_image_0000002792862856.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBCAA9823D7668831E4CBDB3F064DAE4A6FEC880C42580E14036762871B2C19C "点击放大")指定要录制的泳道。单击工具控制栏中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/6zVVCx9aQYaiZkFfGfhdcg/zh-cn_image_0000002821742765.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=51B433981697E0412B7F7D2B3F0CB6C6BC55E2D2E09B500403E75AD3B80E9ECF "点击放大")按钮，可以设置采样时间间隔（Sampling Interval），可设置范围为1ms~1000ms，默认为10ms。

2. **Counters**泳道显示当前设备GPU的使用率。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/u5TR4qPOTPCfxLgnI3GLiA/zh-cn_image_0000002821822767.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=54806A085978237458759306CF41006B620D64C9EE11350043AB0DDE42B59531 "点击放大")

3. 将**Counters** 泳道展开，**子泳道** 显示GPU各项活动信息，包括counters_gather、GPU执行命令的频率、GPU执行命令的持续时间等。除counters_gather外，其他子泳道信息可参考[GPU Counters](https://developer.huawei.com/consumer/cn/doc/Tools-Guides/gpu-counters-0000001886127538)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/-DAtY8ZoQuupDCuJ50FSaA/zh-cn_image_0000002821742767.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4663D6AFE3C5C7D878CB3ACDB63F3D270308D8E2E15C161A0FC53848ADEE8C8 "点击放大")

4. **counters_gather**子泳道显示线程对各CPU核心的占用情况。单击运行状态的时间片段，显示线程在该时间片段的起始时间、持续时长、运行状态、频率、线程优先级、所属进程、所属线程、上一运行状态、下一运行状态，并且支持跳转到上个或者下个线程运行状态。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/9gmyb3jATN6hK2trTmlXZw/zh-cn_image_0000002792862860.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA8DB576A5E36B267294EBDCFC0683F4C1F31506D9CB3719E3A299D3F77F9DB5 "点击放大")

5. 框选**counters_gather**子泳道，可查看此时间段内的统计信息，包括线程状态统计信息、CPU单线程使用情况、线程中的中载重载数据统计。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/UnYvvjXmTViZy31BZi70Fg/zh-cn_image_0000002792862862.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=4202A899AF2D9ABDA9D06B9EB8D1B55D9AF729732F1FA68D8952181884B2CD7E "点击放大")

