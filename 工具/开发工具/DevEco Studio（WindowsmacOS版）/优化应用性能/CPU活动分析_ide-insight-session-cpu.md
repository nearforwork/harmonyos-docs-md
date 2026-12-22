# CPU活动分析

## 功能介绍

开发者可使用DevEco Profiler的CPU场景调优分析，在应用或元服务运行时，实时显示CPU使用率和线程的运行状态，了解指定时间段内的CPU资源消耗情况，查看系统的关键打点（例如图形系统打点、应用服务框架打点等），进行更具针对性的优化。

CPU模板支持的泳道包括：Energy、CPU Core、Process。本文介绍CPU Core、Process泳道，Energy泳道的详细信息请参考[能耗诊断：Energy分析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-energy)。
> 说明
>
> 任务分析前，需创建CPU分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/deep-recording)，或在[会话区](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-session)选择**Open File**，导入历史数据。

## 查看各CPU使用情况

1. **CPU Core** 泳道显示当前选择调优应用或元服务的CPU的使用率，在泳道右侧**options**下拉列表中选择显示内容：

   * Slice and Frequency：每个子泳道包含时间片和频率两部分，时间片显示占用该CPU核心的进程、线程。
   * Usage and Frequency：每个子泳道包含CPU核心使用率和频率两部分。

   框选主泳道，可对所选时间段内的CPU使用情况进行汇总统计，可查询多时间片的进程维度统计信息、线程维度状态统计信息、线程状态统计信息、状态分类统计信息，以及所有时间片的数据统计信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/UYryHBz-RcqDsBj9yo3owA/zh-cn_image_0000002810432040.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C811D41303BABE509353551370D80BD068396B40E23A4EF4660C5BC1F00D1BC "单击放大")

2. 将其展开，子泳道显示各CPU核心调度信息、各CPU核心频率信息以及各CPU核心使用率信息。

   > 说明
   >
   > 将鼠标悬浮在某时间片上时，能够置灰非同进程时间片，通过此方法可以确定时间片的关联性。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/gUrTZXTtR3C7gAF5yorQ7w/zh-cn_image_0000002838591955.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=28E8167F8F33578A68709F2FE6AE13E627264B239A9F0EE456AF001EFE59003C "单击放大")

3. 指定时间片，查看统计信息。

   * 单击某个运行状态的时间片，可查询这个时间片的基本运行信息及调度时延信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/5FtJCk0lQFGSZsABFKlEHw/zh-cn_image_0000002810592040.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=E14DC7737C6B42AEED731936200F9DD055903A10710638CC50A14775BB606DAA "单击放大")

   * 框选多个时间片，则可查询多时间片的进程维度统计信息以及所有时间片的数据统计信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/tuD4E9FyTkeTE0_CIpckvQ/zh-cn_image_0000002810592032.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=03C412B7C6A141C582DCA11B8ED67A431DD3DE96BBCDB6CE44C21F435607F183 "单击放大")

   * 开启"View Integrated Scheduling Chain"后，点击CPU时间片泳道的节点可以查看某一个CPU运行线程的完整唤醒调度链。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/XODwnPOFQayma3kgpVQT4Q/zh-cn_image_0000002838591951.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A40B73DE0675FDCAB6DBD88C96298824D4727B4354BB2B1A7BBCAFF0296AE44 "单击放大")

## 查询进程详情

单击工具控制栏中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/qygXxzQkTd228RH3AfM9RA/zh-cn_image_0000002810432042.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D88BAD22C255226E49BC2BB573A75AE881223168F46DD5C3E477BE6A5E43372 "单击放大")按钮，可以设置是否为精简模式。精简模式下，trace数据量将大幅减少，主要采集当前进程、大桌面进程和render_service进程的trace数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/YIHNXYs5SPSzX1DCbgVuhg/zh-cn_image_0000002838591949.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9CD56E0C10F52CD037E1DF01DFCEB01F2589B4C4BBE750E25DF1857D2994945 "单击放大")

进程泳道显示进程对各CPU核心的占用情况。展开进程泳道，显示进程下的线程列表以及线程的运行状态。

* 单击运行状态的时间片，显示线程在该片段的运行详情，包括起始时间、持续时长、运行状态、频率、线程优先级、所属进程、所属线程、上一运行状态、下一运行状态、唤醒线程，支持跳转到上个或者下个线程运行状态，支持跳转到唤醒线程状态等。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/DBoVdc6wR3WqaPWRkKJjww/zh-cn_image_0000002838591953.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=85C568919DC67A2A353363B2B2309A8C9A95F14DB18B207EF17242F8D34B6159 "单击放大")

* 框选Thread泳道中多个运行状态的时间片，可查看此时间段内的不同运行状态的线程的统计信息，包括总耗时时长、最大耗时、最小耗时、平均耗时、处于当前状态的线程数量以及线程中的中载和重载数据统计。 说明
  >
  > 中载、重载数据每100ms做一次统计，24ms < Running时长 ≤ 48ms 记为中载，Running时长大于48ms记为重载。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/bMASYMSASK-POKoUv-gBHg/zh-cn_image_0000002838711965.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D3DC21DDD9352FA5B5BDFB1412DDB34615C5140FA9079F667D6C0765F973647 "单击放大")
* 框选应用进程Process主泳道，可查看此时间段内该进程下的线程并行度统计信息。并行度数据每100ms做一次统计，可以查看100ms内运行的总线程数量、各线程并行的总时间和并行度。点选某一行，可以查看对应线程编号和运行时间段。 说明
  >
  > 并行度（Parallelism）取值范围是[1,CPU核数]，数值越小代表并行度越低。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/_FMid5XxQzumpZoWniagTg/zh-cn_image_0000002810432036.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=4985B7D20EDAA0CBE91E2AC30CB96C177836F09D9B6009ECDB399D05CB29CFD8 "单击放大")

## 查看Trace详情

当存在Trace任务时，可在对应的线程泳道查看到当前线程已触发的Trace任务层叠图。选择待查询的Trace。

* 点选泳道中的Trace片段，可查看单个Trace详情，包括名称、所属进程、所属线程、起始时间、持续时长、深度等。 说明
  > * 如果用户对线程进行了自定义打点，在此处亦可查看到对应的User Trace打点信息。
  > * 从所在线程名称可分辨当前Trace的类型，系统Trace对应的线程名称为"线程名+线程号"，User Trace对应的线程名称为"打点任务名"。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/YPp1kuMPQiODOhcqVZC6-g/zh-cn_image_0000002810432038.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=906285C4F0009E0AE08A58903B3447193BA68C4E8E192923E4FF533FD0FE66DE "单击放大")
* 框选多个Trace片段，可查看到Trace统计信息列表，包括Trace名称、此类Trace的总耗时、单个Trace的平均耗时、以及该时间段内该类Trace的触发次数等。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/UiFjxy0wRXWTwIL3S4YS9A/zh-cn_image_0000002810432034.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AE1641649E9AA568033E2D6344613AACC25D8CC2238ABF0020DD8234F2FEC4F "单击放大")

