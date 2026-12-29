# 性能问题定位：深度录制

## 功能介绍

开发者可针对不同的性能问题场景选择不同模式的分析任务，对应用/元服务进行深度分析。当前支持以下调优场景：

* Allocation：主要用于应用/元服务内存资源占用情况的分析，可深度采集内存相关数据，直观呈现不同分类的内存趋势，提供内存实例分配的调用栈记录，深入分析内存问题。
* Time：主要用于改进函数执行效率的分析，深度录制函数调用栈及每帧耗时等相关运行数据，并完整展现ArkTS到Native的跨语言调用栈，支撑Native API典型问题分析。
* Frame：主要用于深度分析应用/元服务的卡顿丢帧原因。

## 启动深度录制

可以通过实时监控（Realtime Monitor）检测各项资源使用情况，识别并界定潜在的性能瓶颈及热点区域后启动深度录制；也可以直接启动深度录制。

1. [使用本地真机](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-run-device)完成设备连接，并启动您想要监测的应用。
2. [打开DevEco Profiler](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-profiler-layout)。
3. 选择待调优的设备、应用或进程，以及选择要创建的场景调优分析任务类型后，点击右下角**立即开始** 录制，或点击**打开文件** ，导入历史数据。

   录制时若设备不止有一个主进程，还存在Extension或者Render进程，那么您需要再手动选择一个您想要监控的进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/ganDIJgsRb66HnitRLCNcQ/zh-cn_image_0000002838447179.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E7B8FA2228BC24E6B685394CC24A19979EA8065E33A7943E408BB2223988FC0 "单击放大")
4. 配置并确认会话环境，录制前单击任务区域启动录制按钮右侧下拉三角可以配置录制参数。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/2r02K-iERRG5Ze-3UwVs1g/zh-cn_image_0000002838367169.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD14EFA3EF069E3E37EB8271AFFEED807EE0C7A8F2B9BE8DD6994AE4215AED6E "单击放大")

5. 启动录制，复现性能劣化场景。 单击任务窗口左上角的 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/tBBGsql0R0WxI4iGmLW9PA/zh-cn_image_0000002838367171.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=83C1509BEA89A2101E7692E1F3B5795EBFFB9BFB9BC53EE886318A4D5075EC85 "单击放大")按钮启动录制，等待任务状态由**初始化** 变为**录制中**，在调优设备上操作应用，执行要验证的操作，复现设备性能问题。

   录制过程中整个DevEco Profiler不能再点击其他的模板进行操作，如果想录制其他模板，可以结束本次录制重新选择其他模板开始录制。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/D5UqnwhgRba0uvxrbLDizQ/zh-cn_image_0000002838447177.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=70DF61B42810FF14BA166C303B230DB385096F2669A02253A8473360AFAA2250 "单击放大")
6. 录制场景结束，停止录制。 单击该任务的停止按钮 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/8tnu40h_QNmeRYK7u6luzQ/zh-cn_image_0000002838367167.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=7372B905EB439C334D629BD22004F2276EDA4EE2F0573872B11861CCFE572479)，进入数据解析阶段，所有泳道任务状态由**录制中** 变为**解析** **中**，解析结束后右侧区域会显示具体调优内容。解析过程可能包含大量的数据，需要等待一段时间，请耐心等待解析完成。

