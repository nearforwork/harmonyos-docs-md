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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/5QszB9noQ3Wiq72c9yUcwg/zh-cn_image_0000002820721163.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=1ACB4CE924357A9E13B78EF1CF1E6856E55B9584424DC98EE11F13AE0B8A69B1 "点击放大")

   方式二：打开DevEco Studio后，在菜单栏点击**运行** > **调优**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/fbLVWj3JSFWNCa3hys3-0A/zh-cn_image_0000002820681157.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=551AB24D315145D43755E84F099FCDE7DBF3F8C0EBAE91B1931635299AAD8AC9 "点击放大")
3. 选择待调优的设备、应用或进程，以及选择实时监控的模板后，点击右下角**立即开始** 录制，或点击**打开文件** ，导入历史数据。

   录制时若设备不止有一个主进程，还存在Extension或者Render进程，那么您需要再手动选择一个您想要监控的进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/_RlsRzktR2CBalFA1-SFVw/zh-cn_image_0000002820721165.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=581E098A58556A0651BBC7C49A2869A9980A0BE8613572DAA90E48E16E295855 "点击放大")
4. 配置并确认会话环境，录制前单击任务区域启动录制按钮右侧下拉三角可以配置录制参数。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/pe3vaMCaR7CDlBEB6eyixA/zh-cn_image_0000002792001198.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8E8FB5F874610AA8BE36C4EC26F77DEA016F9496EE0285A64D241B7639C8D97 "点击放大")

5. 启动录制，复现性能劣化场景。 单击任务窗口左上角的 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/umrva4cQSa-jldtnJD5jcQ/zh-cn_image_0000002820721167.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=CEEACC8969CBDC9EAAD2B57B9460FF52025E15A02662322D852681562A5B412B)按钮启动录制，等待任务状态由**初始化** 变为**录制中**，在调优设备上操作应用，执行要验证的操作，复现设备性能问题。

   录制过程中整个DevEco Profiler不能再点击其他的模板进行操作，如果想录制其他模板，可以结束本次录制重新选择其他模板开始录制。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/re61Fpy_RLKyMCI6A0M7FA/zh-cn_image_0000002792001196.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=842F9967D9E4216E9BF61A335EB664A088C4670CEA66EF9134030427E42864FD "点击放大")
6. 录制场景结束，停止录制。 单击该任务的停止按钮 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/nyhTzdKvRTOilbrwBQS0rg/zh-cn_image_0000002792001200.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=48CA767FAF4BB520C6A1DFAD9F62107EF3E8622ED96F16FF9D59E1AA70169442)，进入数据解析阶段，所有泳道任务状态由**录制中** 变为**解析** **中**，解析结束后右侧区域会显示具体调优内容。解析过程可能包含大量的数据，需要等待一段时间，请耐心等待解析完成。

