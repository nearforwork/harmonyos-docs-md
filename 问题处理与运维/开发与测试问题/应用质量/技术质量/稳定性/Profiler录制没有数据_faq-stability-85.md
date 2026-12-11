# Profiler录制没有数据

## 问题现象

通过Profiler进行应用性能分析的时候，录制的性能数据有缺失。

## 背景知识

DevEco Profiler：集成在DevEco Studio中的性能调优工具，提供场景化的性能调优功能体验，可以检测应用的性能指标、录制Trace信息，通过分析Trace数据能够发现代码中的性能瓶颈，进而优化性能，详细内容可参考[使用Profiler进行性能调优](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-introduction)。

## 解决方案

* 使用Profiler中的Snapshot、Allocation模板进行内存分析时，Native Heap泳道没有数据。 检查是否开启了asan，如果开启会导致Profiler无法采集Native数据，参考[文档](https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/faqs-profiler-5)关闭asan开关。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/fzMF7056R6qLPCMRbH_A2Q/zh-cn_image_0000002628554918.png?HW-CC-KV=V1&HW-CC-Date=20261211T092735Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AAA328D2A76AA6F6468AE32775AB124AD8043A628EA4A89A38769683AE6076C "点击放大")

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/YaOag_uUR4a6vpyZiflm1Q/zh-cn_image_0000002628395016.png?HW-CC-KV=V1&HW-CC-Date=20261211T092735Z&HW-CC-Expire=31536000000&HW-CC-Sign=4047378A4CBA3F9A4F8A615D71D55D1DD4EFABA879E1E6F311DF9ABEC81833C3 "点击放大")
* 使用Profiler中的Network模板，Network Traffic泳道中没有数据。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/PdEzIItRS86Tn1Iw7vtugw/zh-cn_image_0000002658914235.png?HW-CC-KV=V1&HW-CC-Date=20261211T092735Z&HW-CC-Expire=31536000000&HW-CC-Sign=3706B0C44DA16DB5875BF485EBD8F4B44468F237D82E9F72A63B0AF22DC5C778 "点击放大")

  检查是否使用了非request类型接口，当前Network模板任务仅支持对Network kit接口中request类型接口进行录制和调优，参考[文档](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-network)设置。
* 使用Profiler中的Snapshot模板时，当DevEco Studio配置项内存设置较小时，会导致快照录制不出来。按如下步骤进行配置调整：
  1. 在工具栏中选择"Help > Edit Custom VM Options..."，打开配置文件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/w9AsED1mQLKmf9lp16D6Ow/zh-cn_image_0000002658794285.png?HW-CC-KV=V1&HW-CC-Date=20261211T092735Z&HW-CC-Expire=31536000000&HW-CC-Sign=C504E22F262DBFAFA20CD795FCE2B82382426D9A1BCE0C29EB9C9BA94027432F "点击放大")

  2. 根据实际需求调整"-Xmx"参数后的值。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/XIth36fVSk6C6zuiJ8V6Sw/zh-cn_image_0000002628554924.png?HW-CC-KV=V1&HW-CC-Date=20261211T092735Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D07BFD7405C8623FF8AEB538BFE4C0AA68D118368CD6ADCD36655DD49752125 "点击放大")

* 如果是mac电脑，在使用Profiler分析性能时，缺少数据，可以执行/usr/sbin/softwareupdate --install-rosetta --agree-to-license命令来尝试修复。

