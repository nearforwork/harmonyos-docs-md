# 界面布局

您可以通过如下三种方式打开Profiler：
> 说明
>
> * DevEco Profiler工具支持[使用USB连接方式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-run-device#section171436512424)或[使用无线连接方式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-run-device#section9315596477)的真机设备进行调优分析，不支持模拟器调优。
> * macOS 12及以上系统版本支持使用DevEco Profiler工具。

* 在DevEco Studio顶部菜单栏中选择"View -> Tool Windows -> Profiler"。
* 在DevEco Studio底部/左侧的工具栏中单击"Profiler"。
* 使用"Ctrl+Shift+A"（macOS中为双击"Shift"）打开搜索功能，搜索"Profiler"。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/ocR5IGdCRNGP1S0w6f7q2w/zh-cn_image_0000002838711959.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E0E9104F8266228626548F62116F0AD61F69CF8D53AD05C8FF28AA1AA28A85E "单击放大")

DevEco Profiler工具的界面分为两大区域：

①[会话区](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-session)：负责调优会话的管理。会话区提供了性能实时监控工具Realtime Monitor来帮助开发者先明确问题场景，完成问题的发现和初步定界。开发者可以在会话区选择待调优的设备、应用及当前应用进程，当前已创建的调优分析任务将在下方以列表的形式展示。

每个会话是一份独立完整的性能数据单位，是由开发者通过一次录制得到的，同一个会话中的各种数据经过工具的处理可以互相关联，而不同会话间的数据，由于来自不同时间段的录制，不会具备关联关系。实时监控本质上也是一种会话，是由实时监控这个场景模板创建的。录制会话时需要注意，确保场景复现完整后再结束该次会话的录制。

同时会话区提供Frame、Launch等一系列场景化分析任务类型，帮助开发者有针对性的采集并展示更多更详细的数据，这些数据将会还原对应场景下的应用运行状况。

②[数据区](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-data)：负责性能数据的可视化呈现。包含工具控制栏、时间轴、泳道区域、详情区域，通过不同泳道展示，直观展示调优详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/_EfSL8wzTa-m1vShTDd1Hg/zh-cn_image_0000002810592028.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=5892D83754D90FC796F317C7877370E001CBEF2891C4776B8131C0D924F8A6E3 "单击放大")

