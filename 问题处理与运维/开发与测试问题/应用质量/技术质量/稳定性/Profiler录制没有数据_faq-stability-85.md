# Profiler录制没有数据

## 问题现象

通过Profiler进行应用性能分析的时候，录制的性能数据有缺失。

## 背景知识

DevEco Profiler：集成在DevEco Studio中的性能调优工具，提供场景化的性能调优功能体验，可以检测应用的性能指标、录制Trace信息，通过分析Trace数据能够发现代码中的性能瓶颈，进而优化性能，详细内容可参考[使用Profiler进行性能调优](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-introduction)。

## 解决方案

* 使用Profiler中的Snapshot、Allocation模板进行内存分析时，Native Heap泳道没有数据。 检查是否开启了asan，如果开启会导致Profiler无法采集Native数据，参考[文档](https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/faqs-profiler-5)关闭asan开关。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/fzMF7056R6qLPCMRbH_A2Q/zh-cn_image_0000002628554918.png?HW-CC-KV=V1&HW-CC-Date=20261230T011907Z&HW-CC-Expire=31536000000&HW-CC-Sign=A02B6FC6237A59276679991A73268D3307977E2C75216DA2FB6BAE59E7BD4923 "点击放大")

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/YaOag_uUR4a6vpyZiflm1Q/zh-cn_image_0000002628395016.png?HW-CC-KV=V1&HW-CC-Date=20261230T011907Z&HW-CC-Expire=31536000000&HW-CC-Sign=D29B8CFB1158DF08AC655F0911F3C9A05A9CFBAB0A5A73D3DA2993795A6AA069 "点击放大")
* 使用Profiler中的Network模板，Network Traffic泳道中没有数据。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/PdEzIItRS86Tn1Iw7vtugw/zh-cn_image_0000002658914235.png?HW-CC-KV=V1&HW-CC-Date=20261230T011907Z&HW-CC-Expire=31536000000&HW-CC-Sign=95FBFDB95BAF781AA95B2627CA1C1EA2555832208E238679ED45B17D32DC1E93 "点击放大")

  检查是否使用了非request类型接口，当前Network模板任务仅支持对Network kit接口中request类型接口进行录制和调优，参考[文档](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-network)设置。
* 使用Profiler中的Snapshot模板时，当DevEco Studio配置项内存设置较小时，会导致快照录制不出来。按如下步骤进行配置调整：
  1. 在工具栏中选择"Help > Edit Custom VM Options..."，打开配置文件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/w9AsED1mQLKmf9lp16D6Ow/zh-cn_image_0000002658794285.png?HW-CC-KV=V1&HW-CC-Date=20261230T011907Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D9C8658E0575D9314AD0EB3200EB28267445A8A3CC3AFC3D7048288AA0CF69C "点击放大")

  2. 根据实际需求调整"-Xmx"参数后的值。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/XIth36fVSk6C6zuiJ8V6Sw/zh-cn_image_0000002628554924.png?HW-CC-KV=V1&HW-CC-Date=20261230T011907Z&HW-CC-Expire=31536000000&HW-CC-Sign=9741F0964DC04B049A17AA494B23281D5BA5750EF5D4114686CD1AEDC5B61146 "点击放大")

* 如果是mac电脑，在使用Profiler分析性能时，缺少数据，可以执行/usr/sbin/softwareupdate --install-rosetta --agree-to-license命令来尝试修复。

