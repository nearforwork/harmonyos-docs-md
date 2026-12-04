# Profiler录制没有数据

## 问题现象

通过Profiler进行应用性能分析的时候，录制的性能数据有缺失。

## 背景知识

DevEco Profiler：集成在DevEco Studio中的性能调优工具，提供场景化的性能调优功能体验，可以检测应用的性能指标、录制Trace信息，通过分析Trace数据能够发现代码中的性能瓶颈，进而优化性能，详细内容可参考[使用Profiler进行性能调优](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-introduction)。

## 解决方案

* 使用Profiler中的Snapshot、Allocation模板进行内存分析时，Native Heap泳道没有数据。 检查是否开启了asan，如果开启会导致Profiler无法采集Native数据，参考[文档](https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/faqs-profiler-5)关闭asan开关。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/fzMF7056R6qLPCMRbH_A2Q/zh-cn_image_0000002628554918.png?HW-CC-KV=V1&HW-CC-Date=20261125T081907Z&HW-CC-Expire=31536000000&HW-CC-Sign=14B5B85D08BF5EF6CD31AA322BEBF35F4DAC99E519DE16B894722F6CF7CE240E "点击放大")

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/YaOag_uUR4a6vpyZiflm1Q/zh-cn_image_0000002628395016.png?HW-CC-KV=V1&HW-CC-Date=20261125T081907Z&HW-CC-Expire=31536000000&HW-CC-Sign=322822D2AC315E0B6379798A4A42D8DA725FCA06204CC36F8FCDEA624644213B "点击放大")
* 使用Profiler中的Network模板，Network Traffic泳道中没有数据。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/PdEzIItRS86Tn1Iw7vtugw/zh-cn_image_0000002658914235.png?HW-CC-KV=V1&HW-CC-Date=20261125T081907Z&HW-CC-Expire=31536000000&HW-CC-Sign=C31332468DD6D040BA6742CDB3CE330583E299D8CB0D42C70F93227C6BCD81C3 "点击放大")

  检查是否使用了非request类型接口，当前Network模板任务仅支持对Network kit接口中request类型接口进行录制和调优，参考[文档](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-network)设置。
* 使用Profiler中的Snapshot模板时，当DevEco Studio配置项内存设置较小时，会导致快照录制不出来。按如下步骤进行配置调整：
  1. 在工具栏中选择"Help > Edit Custom VM Options..."，打开配置文件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/w9AsED1mQLKmf9lp16D6Ow/zh-cn_image_0000002658794285.png?HW-CC-KV=V1&HW-CC-Date=20261125T081907Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6382E2F43BF909BD381FCAC329E88E0344C2E04893C340E1E8AD764707D2222 "点击放大")

  2. 根据实际需求调整"-Xmx"参数后的值。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/XIth36fVSk6C6zuiJ8V6Sw/zh-cn_image_0000002628554924.png?HW-CC-KV=V1&HW-CC-Date=20261125T081907Z&HW-CC-Expire=31536000000&HW-CC-Sign=97050C156E0D672818EC98DF6984994F213CBCE0A1C043728E29631E5029473F "点击放大")

* 如果是mac电脑，在使用Profiler分析性能时，缺少数据，可以执行/usr/sbin/softwareupdate --install-rosetta --agree-to-license命令来尝试修复。

