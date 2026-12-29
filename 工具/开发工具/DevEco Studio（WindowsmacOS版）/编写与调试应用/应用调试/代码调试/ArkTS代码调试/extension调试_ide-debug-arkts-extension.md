# extension调试

开发者可通过两种方式对[Extension Ability](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/extensionability-overview)生命周期函数进行调试。

* 应用安装到设备上后，通过等待调试方式进行调试。
* 修改运行调试配置项，指定当前运行或调试的Ability为Extension Ability。

## 等待调试方式

1. 参考[等待调试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-attach-to-process)对当前调试工程进行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/9h6S0tVzRvm0EHTcQVyT8A/zh-cn_image_0000002821743603.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AB7A336F67C65224A753A946E574063CD20C4B0A929061CC33506D2F908B77C)

2. 在Extension Ability生命周期内设置断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/aVVWAALiTimRwcMVOgbXKQ/zh-cn_image_0000002792863698.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A1ECC27AB293B2FE30975679CF534C83712A92B1CA2EBFEDF4AE6B822DC25D9)

3. 等待Extension Ability生命周期函数代码调用从而命中断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/SycRM7yzTKKblw03nOYrOQ/zh-cn_image_0000002792863696.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=B98D2AE2B0223D9E0AF80F9D0926064CFC6C054BDA2A3B3194737A8812BFC53F)

## 修改运行配置方式

1. 在运行调试窗口，运行配置项**Launch Options** 选择**Specified Ability**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/SqQB26bsSSuKNhjhnEYhLg/zh-cn_image_0000002821743609.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=8201966BBC032118111ECD00B9B0384DFF1C485329F5DBB29D3C83622E909366)

2. 选择需要进行调试的Extension Ability。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/Xg3JBmsdSaGJa5o9NSwOTg/zh-cn_image_0000002821743607.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9A339FBFC7041E7E3761158507BDF1B33CDFF70C0F5F0C801DB5705EADD33E6)

3. 点击**OK** 保存配置后，点击调试按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/6FVFqGmsR6uxi2YYTuQdjQ/zh-cn_image_0000002792863706.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=59CDB5DEB8FCCC38234E71832A498FF3EB0684AF136136A0483A8AB9DD59AB09)，启动调试即可命中 Extension Ability 中的生命周期函数断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/YQ7wMRNpRe2uG_JrjPktlg/zh-cn_image_0000002792863702.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=F98037D8536CDF1398284E91669F966CF03360E8D7DA2F2CDB8C827D25020898)

