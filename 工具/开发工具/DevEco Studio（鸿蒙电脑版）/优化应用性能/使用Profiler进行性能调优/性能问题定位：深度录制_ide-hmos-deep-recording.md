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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/HD57C9SqSyi-R_jCnC4yzg/zh-cn_image_0000002838447179.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=B027F15EC355E26CD5371772FE1617DDCBB0FE2CD701886B033940495D13AF1B "单击放大")
4. 配置并确认会话环境，录制前单击任务区域启动录制按钮右侧下拉三角可以配置录制参数。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/yQr1C8k2Sk2LH3raR7phhQ/zh-cn_image_0000002838367169.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=12486B48BC184F1CEB6C7F09D26EF1809B4E71E41DE3DD9DC4C081A1F3E1DA04 "单击放大")

5. 启动录制，复现性能劣化场景。 单击任务窗口左上角的 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/bFZlclViT-u3G0jt9ZVpHg/zh-cn_image_0000002838367171.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D88E318726801B977819AE7A62DB0161641863F8B3FC78F155D0DD802AA3681 "单击放大")按钮启动录制，等待任务状态由**初始化** 变为**录制中**，在调优设备上操作应用，执行要验证的操作，复现设备性能问题。

   录制过程中整个DevEco Profiler不能再点击其他的模板进行操作，如果想录制其他模板，可以结束本次录制重新选择其他模板开始录制。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/kAajEYlZQ7qNZEFsU3NxfQ/zh-cn_image_0000002838447177.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=26EF128DBC1993983BC6FB15D04B7EEC62B7913E19627163E127F41CC1374889 "单击放大")
6. 录制场景结束，停止录制。 单击该任务的停止按钮 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/lhfqhQz1RV6K0FIjc5TcIg/zh-cn_image_0000002838367167.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F6DA5782AA7E0ED65230C80CE2E3D0D0DF3415843EA0347CE2A461169A717EE)，进入数据解析阶段，所有泳道任务状态由**录制中** 变为**解析** **中**，解析结束后右侧区域会显示具体调优内容。解析过程可能包含大量的数据，需要等待一段时间，请耐心等待解析完成。

