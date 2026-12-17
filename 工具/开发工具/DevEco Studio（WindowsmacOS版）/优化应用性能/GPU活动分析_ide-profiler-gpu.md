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

   GPU分析任务支持在录制前单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/-YJvqViZQSmraLYJwfX1sw/zh-cn_image_0000002792862856.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8D8071E4341C4B4C2980501E5E55AA673CAC3CE0A3B1DD46B745EFC30869CF1 "单击放大")指定要录制的泳道。单击工具控制栏中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/fwI7AsqtQdSPGYAtK160AQ/zh-cn_image_0000002821742765.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3A82159F123F48E063C3B2E14DAD4B07CE05F08488243C76ADFBCE3533FA1E4 "单击放大")按钮，可以设置采样时间间隔（Sampling Interval），可设置范围为1ms~1000ms，默认为10ms。

2. **Counters**泳道显示当前设备GPU的使用率。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/r6bhJbhxTYa_4XPBdbTI6w/zh-cn_image_0000002821822767.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=D999DA5027AF47D0ACFF89AE0A6F7B19336877FF517E70FF91EAD75986FF18D6 "单击放大")

3. 将**Counters** 泳道展开，**子泳道** 显示GPU各项活动信息，包括counters_gather、GPU执行命令的频率、GPU执行命令的持续时间等。除counters_gather外，其他子泳道信息可参考[GPU Counters](https://developer.huawei.com/consumer/cn/doc/Tools-Guides/gpu-counters-0000001886127538)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/7nuPL4MOSDGTUymiGsenbg/zh-cn_image_0000002821742767.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2258F8C95FA43CC56E965DE9BE5D009CB365AF46A4AA60BADA64002264A94C6 "单击放大")

4. **counters_gather**子泳道显示线程对各CPU核心的占用情况。单击运行状态的时间片段，显示线程在该时间片段的起始时间、持续时长、运行状态、频率、线程优先级、所属进程、所属线程、上一运行状态、下一运行状态，并且支持跳转到上个或者下个线程运行状态。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/FPITCpajR6SY883VSolN0A/zh-cn_image_0000002792862860.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBFFD95F44DCDAD65CEF0525DC9C05E3843D1DEE47103560669B7F5F613E85D5 "单击放大")

5. 框选**counters_gather**子泳道，可查看此时间段内的统计信息，包括线程状态统计信息、CPU单线程使用情况、线程中的中载重载数据统计。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/_g5EmEscR2aT2RWUKgLWEQ/zh-cn_image_0000002792862862.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC0E0D286E6B6D5B3E92F74D1EEDC661422600258B26EA135F590EF2B54F519E "单击放大")

