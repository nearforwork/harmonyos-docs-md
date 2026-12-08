# CPU高负载分析

## 日志获取

对于CPU高负载问题的分析，需要在Profiler工具中启动Energy模板分析任务，并重现问题场景。

IDE工具中集成了CPU高负载故障的异常检测功能，操作步骤如下：

1. 点击Profiler工具，选择要分析的应用进程，创建一个Energy Session，按照复现路径操作应用，捕获大约15秒的信息。

2. 观察Energy Anomaly泳道，若标注为红色的异常则表示已识别到CPU高负载异常。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/WnDbfTCWTIG3ds-Mi8DfoQ/zh-cn_image_0000002800782340.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=C01849A1CE51A3E5131B4866355B5D8B780C108535D0362425656132AD432E87)
   > 说明
   >
   > CPU负载是3秒内的平均负载值。如果线程连续在大核最高频率下运行3秒，负载值将达到100%。当线程在不同的核心、不同的频率下运行，且运行时间不同时，将根据芯片的计算能力和运行时间进行相应的比例折算。
3. 点击下方中的三角形，可展开后直接查看当前函数执行的总时间比较长的函数，可接着分析函数执行时间长的原因。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/TbCafBGsRVGvIruDagnQNg/zh-cn_image_0000002829342199.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=963638738E89F895EE43984B98FFE81E956630C5C716D8D349C84ADBC51614FE)

## 分析思路

CPU高负载问题通常涉及以下三种情况：

1. GC线程负载高。需要通过Allocation和Snapshot模板来分析内存使用情况。

2. UI线程负载高。应通过Trace泳道分析是否存在冗余绘制及组件未复用等问题，主要结合应用主进程、render_service、RSUniRenderThre以及RSHardwareThread这些管线中的帧率、帧长和未送显情况进行详细分析。

3. 应用侧其他线程负载高。需要借助callstack泳道分析函数栈，排查应用的业务逻辑是否存在异常，是否频繁执行了长耗时任务，或因异常业务逻辑导致了无限循环。

针对上述情况进行详细分析和定位，确认根本原因后进行修复，随后观察功耗和发热情况是否满足性能要求。如不满足，则需重复上述分析和定位过程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/BAVZuuwQSMC5ckBe-Z_ZkQ/zh-cn_image_0000002829302143.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0C90EC95AAF0359F9AC3FBC08E8543BC3C3C328B51C71E39CC1BD1469107DAC)

## 分析步骤

### 案例一：应用侧某线程负载过高

某应用使用过程中，边刷视频边查看评论或推荐时，手机发烫严重，关闭应用后逐渐恢复正常。

1. 在Profiler工具中开启Energy模板分析任务并复现问题场景。

2. 观察CPU Core泳道找到运行时长占比比较高的线程，详细分析方法可参考：[CPU活动分析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-cpu)。

   选择CPU Core泳道，通过下方详情区可以看出应用进程占比时长较高。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/Bi3uG_wGSHafKkPj1XSmqg/zh-cn_image_0000002800942270.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=32FAAB52B4EC1BE4A780E032D82D57EE5E75FC04A0E65616E3D2E3767829264B)

   查看CPU频点情况，通过查看Frequency泳道发现CPU核的频点都很高，CPU调度非常频繁。

   Frequency子泳道：表示CPU频率，鼠标悬浮在Frequency泳道上，可以看到CPU的运行频率。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/2MrS4QAgR9ORBptwRu7Xgg/zh-cn_image_0000002800782342.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7FC4F3AEEE51FEC88115118B081D05BABFE39E511388D32E72CB6E8BD7D60A3)

   当所有CPU核频点都较高时，选择CPU Core泳道，查看CPU负载来源。通过详情区，可以看到CPU负载主要来源于应用侧的子线程（线程号55523）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/mlnSU2x-Tw2bjPvniw3vWg/zh-cn_image_0000002829342201.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9F212F88076058AE725A05BE99A648607EC60B263048F3E4F81FFF51B44D030)
3. 根据CPU高负载线程类型进行详细排查。本案例中，CPU负载主要来源于应用侧的子线程（线程号55523）。需要借助[点击完成时延分析](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-click-to-complete-delay-analysis)该线程执行的任务，结合函数栈排查业务逻辑是否存在异常。大多情况下都是由于该线程频繁执行长耗时任务或者无限循环逻辑导致的。

### 案例二：GC线程负载过高

某应用使用期间，屏幕发烫严重，壳温高达40摄氏度；结束应用后，温度自行恢复正常。

1. 在Profiler工具中开启Energy模板分析任务并复现问题场景。

2. 观察CPU Core泳道找到运行时长占比比较高的线程，详细分析方法可参考：[CPU活动分析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-cpu)。

   选择CPU Core泳道，通过下方详情区可以看出，应用进程占比时长较高。不同应用的应用进程名称不同，一般与应用包名一致。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/yoLe1oTwRquKOvf5cf_B7Q/zh-cn_image_0000002829302145.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=94167BBFE4A82B1D10ECE5883B341ABB9736F63D86F05BBE05FB3C04EC725EDD)

   查看CPU频点情况，通过查看Frequency泳道的CPU频率可以看出CPU部分核上频点很高，基本保持在最高频状态运行。即下图中的CPU10、CPU11，其对应的Frequency子泳道基本被填满。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/zYUYRQP-QpCujt2utuvDvw/zh-cn_image_0000002800942272.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BB2790B07B3D8997A9028880DDBA13DE114A2CFD88380CA49E232EEACCE70FF)

   当部分核频点较高时，选择CPU频点比较高的核对应的Slice子泳道，查看CPU负载来源。即CPU10与CPU11对应的Slice子泳道，通过详情区可以看到CPU负载主要来源于应用进程的OS_GC_Thread线程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/8iEXaxSHSS2hi0wCW7nvDg/zh-cn_image_0000002800782344.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=782820BCF97B798AFD955385C45EAD2B46648C6217A4BE275F998F0B69A8ACB8)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/1I8wR41cSouX5nRG7gwFQg/zh-cn_image_0000002829342203.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DE1CEC5B1B29B5D80204FFFFB9D34E98D4EED6C1376CDD5B66DA24023CF7150)
3. 根据CPU高负载线程类型进行详细排查。本案例中，CPU负载主要来源于应用进程的OS_GC_Thread线程。针对GC线程负载高的情况，需要借助Allocation和Snapshot模板具体分析内存使用情况。详细分析方法参考：[基础内存：Allocation分析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-allocations)和[内存泄漏：Snapshot分析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-snapshot)。

### 案例三：UI主线程负载过高

在某应用上进入直播页面进行观看，功耗超100mA，手机温度持续升高。

1. 在Profiler工具中开启Energy模板分析任务并复现问题场景。

2. 观察CPU Core泳道找到运行时长占比比较高的线程，详细分析方法可参考：[CPU活动分析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-cpu)。

   选择CPU Core泳道，通过下方详情区可以看出，应用进程占比时长较高。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/hF1outxWS7mWWH40RMQP5g/zh-cn_image_0000002829302147.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=9062524E68FB090C11B6B14BB5D1705F35D108133EAB2E9F1F1B26451049632A)

   查看CPU频点情况，通过查看Frequency泳道发现CPU部分核（CPU10、CPU11）的频点很高，且每个CPU核调度都非常频繁。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/GyEgSciWS6a1FV-TiHT2Tw/zh-cn_image_0000002800942274.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=283B76C965ECC4383544B7C11AEA510DC50454822362F221324AFA6D882B2BDC)

   选择CPU Core泳道，查看CPU负载来源。通过详情区，可以看到CPU负载主要来源于应用UI主线程（线程号43436，与应用进程号一致为主线程）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/Gh4QIqS0S4SO-5wa9kgIuw/zh-cn_image_0000002800782346.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=210EFCD34BEA3B897D96E06BDECAB6E4E2BF82A332CB6BE846438A1E41BC2CCB)
3. 根据CPU高负载线程类型进行详细排查。本案例中，CPU负载主要来源于应用UI主线程。需要分析UI主线程的Trace泳道判断是否存在冗余绘制及组件未复用等情况。

   找到UI主线程对应的Trace泳道（可以根据应用包名或上一步中的线程号查找）。选择对应的线程泳道，可以看到详情区包含了线程运行状态，选择Thread States，可以看出Running状态占比非常高。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/fk2oUslzTf2WdRU0OsFs5Q/zh-cn_image_0000002829342205.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=65E74C80150B9371FF13FCA39FDB01327C346E22218331B71665F54E8AA87A11)

   查看Slice List，检查是否存在冗余绘制及组件未复用等情况。选择Slice List，发现id为-1的Image一直在执行绘制任务，Occurrences达到了4万多次。然后借助ArkUI Inspector工具进行排查确认组件是否存在冗余绘制情况。关于ArkUI Inspector的使用可参考：[布局分析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-arkui-inspector)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/6lPbJ0zeTx2AkvG_QadAng/zh-cn_image_0000002829302149.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE13346F82D53F6EC4F45FF57850083E7EA474C04C701AEBD8525D0FF818908E)

