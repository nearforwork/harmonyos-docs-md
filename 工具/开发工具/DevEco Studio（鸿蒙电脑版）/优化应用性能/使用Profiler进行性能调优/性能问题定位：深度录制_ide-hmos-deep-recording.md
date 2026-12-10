# 性能问题定位：深度录制

## 功能介绍

开发者可针对不同的性能问题场景选择不同模式的分析任务，对应用/元服务进行深度分析。当前支持以下调优场景：

* Allocation：主要用于应用/元服务内存资源占用情况的分析，可深度采集内存相关数据，直观呈现不同分类的内存趋势，提供内存实例分配的调用栈记录，深入分析内存问题。
* Time：主要用于改进函数执行效率的分析，深度录制函数调用栈及每帧耗时等相关运行数据，并完整展现ArkTS到Native的跨语言调用栈，支撑Native API典型问题分析。
* Frame：主要用于深度分析应用/元服务的卡顿丢帧原因。

## 启动深度录制

可以通过实时监控（Realtime Monitor）检测各项资源使用情况，识别并界定潜在的性能瓶颈及热点区域后启动深度录制；也可以直接启动深度录制。

1. [使用USB连接方式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-run-device)完成设备连接，并启动您想要监测的应用。
2. 通过如下两种方式打开Profiler： 方式一：在鸿蒙电脑DevEco Studio图标上右键，选择**调优**，打开DevEco Profiler。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/2w8J28pESESiJY8TrRxaPw/zh-cn_image_0000002827191213.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BD0AAAA05047FDD30EEBCF53951698EB328286017AE45EDFC8820E556997585 "单击放大")

   方式二：打开DevEco Studio后，在菜单栏点击**运行** > **调优**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/5aZskLs9RAi7FbaNwHcqQA/zh-cn_image_0000002798591372.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=685CFE31EA808E499E8A359D531C334DB8DC62F31E543047428AC2E4267C5EDC "单击放大")
3. 选择待调优的设备、应用或进程，以及选择实时监控的模板后，点击右下角**立即开始** 录制，或点击**打开文件** ，导入历史数据。

   录制时若设备不止有一个主进程，还存在Extension或者Render进程，那么您需要再手动选择一个您想要监控的进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/VN_r9Ww6QgWONM6nr1rp_A/zh-cn_image_0000002827031265.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=937451811446791ACFA839D6054BC77443DDDD8F39635EB69DACF8894C7C4823 "单击放大")
4. 配置并确认会话环境，录制前单击任务区域启动录制按钮右侧下拉三角可以配置录制参数。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/h5NHKGM3Sv6mhTMbdNusAw/zh-cn_image_0000002798751290.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEDD83BD8607C345ED48AB89F93626A7589132E7CEDF643AACEFB4E664F71DD4 "单击放大")

5. 启动录制，复现性能劣化场景。 单击任务窗口左上角的 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/Gb7_DoX2Q_Cy_kwI6NNMSw/zh-cn_image_0000002798751286.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF9BAD99C7DEF22A13E75B20A5B0C2571A6855CF1BDC39D683DA2B9CD1D00ABF)按钮启动录制，等待任务状态由**初始化** 变为**录制中**，在调优设备上操作应用，执行要验证的操作，复现设备性能问题。

   录制过程中整个DevEco Profiler不能再点击其他的模板进行操作，如果想录制其他模板，可以结束本次录制重新选择其他模板开始录制。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/v3loEKsgQgCikxNq4XfhcA/zh-cn_image_0000002798591374.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8C2E6FE0DE02157E0E0D2ABBAEFD5AE938EDA4B61CD690B17E1C2698FF4D2B6 "单击放大")
6. 录制场景结束，停止录制。 单击该任务的停止按钮 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/EWQ8xAFlQNCgWkqnMqjWaA/zh-cn_image_0000002827031267.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=BADE81B425A12CCAF3DE5DCF5261E660A97CDE327562987C19245E90D268B76C)，进入数据解析阶段，所有泳道任务状态由**录制中** 变为**解析** **中**，解析结束后右侧区域会显示具体调优内容。解析过程可能包含大量的数据，需要等待一段时间，请耐心等待解析完成。

