# extension调试

开发者可通过两种方式对[Extension Ability](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/extensionability-overview)生命周期函数进行调试。

* 应用安装到设备上后，通过等待调试方式进行调试。
* 修改运行调试配置项，指定当前运行或调试的Ability为Extension Ability。

## 等待调试方式

1. 参考[等待调试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-attach-to-process)对当前调试工程进行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/l5McED4wTA2Ds0frdpmt-Q/zh-cn_image_0000002821743603.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2840C1ECADD6C720FF6C76BB2F99CF63DF7ED7001768F840613FBFB6EB92CDD)

2. 在Extension Ability生命周期内设置断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/bGnz92DFRQ6HZcdwFFyy5A/zh-cn_image_0000002792863698.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9703836E50AA9714A24C638BFA022E1D9FB6373D1A67C75CEA23BE23146DFEA)

3. 等待Extension Ability生命周期函数代码调用从而命中断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/DLKulTT4TvmB7BXNb_EGaQ/zh-cn_image_0000002792863696.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=EED7FE8F7777AAEDF774E9507C43F8DDBC997B0F1291E25B08A2FDDB9A6767A7)

## 修改运行配置方式

1. 在运行调试窗口，运行配置项**Launch Options** 选择**Specified Ability**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/P4TcAQocSC2EbM0OleWG8A/zh-cn_image_0000002821743609.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=8356A911D22C2C328C1692FBA7B74D79B91DF5CD0FD4224E1EB2F4DF01193F0C)

2. 选择需要进行调试的Extension Ability。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/Cm7XgoLMSsuvbnp8eRB6QQ/zh-cn_image_0000002821743607.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=F395BB813B30720287E885504F02BE5A8301772609DE56FE54FB7F901165BE05)

3. 点击**OK** 保存配置后，点击调试按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/9_7VdTJrSOy2tgWoojjnAQ/zh-cn_image_0000002792863706.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=24B54D3D9777411ECBFF826663A33EDE92EBA6B508D13A3A9B685CAF88DAC747)，启动调试即可命中 Extension Ability 中的生命周期函数断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/LGyBPFEXQiCmYdfTEi9e5A/zh-cn_image_0000002792863702.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=8926E44CB69C154E7A529E6674288AC2A039C734BC64D49CB7242C55EA8C5852)

