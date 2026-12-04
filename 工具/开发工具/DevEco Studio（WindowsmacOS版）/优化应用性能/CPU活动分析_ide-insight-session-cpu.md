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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/UC4Xit-pTnqv91fyxU3bZQ/zh-cn_image_0000002793023284.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=C66CE164DD8FB6BB171A0E04E08142A0623BC3DC30A094FF9B367F20D03C9262 "点击放大")

2. 将其展开，子泳道显示各CPU核心调度信息、各CPU核心频率信息以及各CPU核心使用率信息。

   > 说明
   >
   > 将鼠标悬浮在某时间片上时，能够置灰非同进程时间片，通过此方法可以确定时间片的关联性。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/bQ1Qj85tTPOAEgyuAMrWGA/zh-cn_image_0000002793023286.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DF77AD5ABD58DE11C550AF5E5F04F978D540F70949CDFF1DD8FF61695A49D28 "点击放大")

3. 指定时间片，查看统计信息。

   * 单击某个运行状态的时间片，可查询这个时间片的基本运行信息及调度时延信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/EN2nhrvmRgqqnG2lUi3-SA/zh-cn_image_0000002793023292.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E998E916A5E654CAD289CA9B5FAB9A242952D8A75546BEEC0200D5701AE9C40 "点击放大")

   * 框选多个时间片，则可查询多时间片的进程维度统计信息以及所有时间片的数据统计信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/7wbQWr73RSmn0o3EPyTU6Q/zh-cn_image_0000002792863332.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDFFB289AF9A953FF527630EA37D75116E66E6313F24C6BEF7E211B690C8E0BE "点击放大")

   * 开启"View Integrated Scheduling Chain"后，点击CPU时间片泳道的节点可以查看某一个CPU运行线程的完整唤醒调度链。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/wF2B7ynyRaCUWo7E7NMyGw/zh-cn_image_0000002821743237.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=74432A45E02B5082F28D24732C57CCFC616FDBB6FF0E003942466344CAC70FE6 "点击放大")

## 查询进程详情

单击工具控制栏中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/k3YRT41XSbaTscWgbptl-g/zh-cn_image_0000002821743241.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE88A5646F711D32FCF3CD9457DF9C886574A60E00FB1BF6D383F6FB4A5F5C9D "点击放大")按钮，可以设置是否为精简模式。精简模式下，trace数据量将大幅减少，主要采集当前进程、大桌面进程和render_service进程的trace数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/Gs15sHZqT-yRkErcB0VOnA/zh-cn_image_0000002792863322.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9ED5390A0D5FB446DCCF8691A553F96F057BA0230D6328271847D66AA7BB231 "点击放大")

进程泳道显示进程对各CPU核心的占用情况。展开进程泳道，显示进程下的线程列表以及线程的运行状态。

* 单击运行状态的时间片，显示线程在该片段的运行详情，包括起始时间、持续时长、运行状态、频率、线程优先级、所属进程、所属线程、上一运行状态、下一运行状态、唤醒线程，支持跳转到上个或者下个线程运行状态，支持跳转到唤醒线程状态等。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/a4LaXrFoSeCdrcxwjEml6Q/zh-cn_image_0000002821823241.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=3082218A2840B2729715C78CA208423EF0ECE80B4562CD165EE0F131B1193A74 "点击放大")

* 框选Thread泳道中多个运行状态的时间片，可查看此时间段内的不同运行状态的线程的统计信息，包括总耗时时长、最大耗时、最小耗时、平均耗时、处于当前状态的线程数量以及线程中的中载和重载数据统计。 说明
  >
  > 中载、重载数据每100ms做一次统计，24ms < Running时长 ≤ 48ms 记为中载，Running时长大于48ms记为重载。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/s_uLKFBQQwiNbypxv8Ok1g/zh-cn_image_0000002821823233.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F336C8D4B28C19568F848E2BBD6010C5D821AE5074245C7078E42E0D23A59F9 "点击放大")
* 框选应用进程Process主泳道，可查看此时间段内该进程下的线程并行度统计信息。并行度数据每100ms做一次统计，可以查看100ms内运行的总线程数量、各线程并行的总时间和并行度。点选某一行，可以查看对应线程编号和运行时间段。 说明
  >
  > 并行度（Parallelism）取值范围是[1,CPU核数]，数值越小代表并行度越低。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/907z9eD_R3q0czhPh06aCg/zh-cn_image_0000002793023288.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=85050349EBD28C9BE029459DA8D7042DE5FF1098619FDFAA6BC62CE73C66CE59 "点击放大")

## 查看Trace详情

当存在Trace任务时，可在对应的线程泳道查看到当前线程已触发的Trace任务层叠图。选择待查询的Trace。

* 点选泳道中的Trace片段，可查看单个Trace详情，包括名称、所属进程、所属线程、起始时间、持续时长、深度等。 说明
  > * 如果用户对线程进行了自定义打点，在此处亦可查看到对应的User Trace打点信息。
  > * 从所在线程名称可分辨当前Trace的类型，系统Trace对应的线程名称为"线程名+线程号"，User Trace对应的线程名称为"打点任务名"。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/wt02j2SqR9Wg7RGwWIP9sQ/zh-cn_image_0000002821823231.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD7AA1EA47B3BFF79CE443607AB906F39724968EAB181FB1CB0673CDE25CA46E "点击放大")
* 框选多个Trace片段，可查看到Trace统计信息列表，包括Trace名称、此类Trace的总耗时、单个Trace的平均耗时、以及该时间段内该类Trace的触发次数等。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/hfKMAmg1QaawPG30k6mIeg/zh-cn_image_0000002821743245.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=435030C698C38BD46F6887BD61F989622E00B16EA7188878C93D46830FC1C766 "点击放大")

