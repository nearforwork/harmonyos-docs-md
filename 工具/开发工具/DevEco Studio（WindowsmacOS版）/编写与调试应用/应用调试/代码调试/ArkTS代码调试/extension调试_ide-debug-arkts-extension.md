# extension调试

开发者可通过两种方式对[Extension Ability](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/extensionability-overview)生命周期函数进行调试。

* 应用安装到设备上后，通过等待调试方式进行调试。
* 修改运行调试配置项，指定当前运行或调试的Ability为Extension Ability。

## 等待调试方式

1. 参考[等待调试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-attach-to-process)对当前调试工程进行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/63vVYZFFQcyfNiPjPRTRzw/zh-cn_image_0000002810432282.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=E775DD23D48AEFD29B9F3FC30BC41AEF9642750B83D2CC3F00E4F0E1DFB5126C)

2. 在Extension Ability生命周期内设置断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/gNSN6yM7RoKTygO8u3DERA/zh-cn_image_0000002810592276.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=E137ADC9BF004AD6A65ACF471EA0CF67516F07927B2B4EF65B453A61BFE29E7D)

3. 等待Extension Ability生命周期函数代码调用从而命中断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/C8NduxKNSHqElqqVykJ5mg/zh-cn_image_0000002838592193.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BDDEDB201054BC0544AB0168FEC53B0FF21B2A9F7D7911B7C1BBFB233EB536D)

## 修改运行配置方式

1. 在运行调试窗口，运行配置项**Launch Options** 选择**Specified Ability**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/8Gb5qLjuQm2QrEpUDYgdWw/zh-cn_image_0000002810592278.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=E77F4E036CE5CC3826D35FB4756F10EC32463059D5F34C0B95D9B1133F9728DA)

2. 选择需要进行调试的Extension Ability。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/AIJl7BaXRfWTd3OBI9aabg/zh-cn_image_0000002810592280.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=61072593A294DFBA16B6784EF0E65EE212F266BD76CC0F0AEB9F3F28AF17D978)

3. 点击**OK** 保存配置后，点击调试按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/EZm4y6c4R6OOlWbgKADOkA/zh-cn_image_0000002838712211.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EEA5D41F52CB52A729458C796089751764EC6B77A148FDB6E0D983C6BF3561B)，启动调试即可命中 Extension Ability 中的生命周期函数断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/E46blVglQhu-HJsS7T-4fA/zh-cn_image_0000002838712213.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B3C9DDC6A9CCC99A77CC00E09107B3A32857ED176B75833D757AECC938E1E33)

