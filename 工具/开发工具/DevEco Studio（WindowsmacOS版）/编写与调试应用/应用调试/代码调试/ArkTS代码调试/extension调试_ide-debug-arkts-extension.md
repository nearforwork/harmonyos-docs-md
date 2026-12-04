# extension调试

开发者可通过两种方式对[Extension Ability](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/extensionability-overview)生命周期函数进行调试。

* 应用安装到设备上后，通过等待调试方式进行调试。
* 修改运行调试配置项，指定当前运行或调试的Ability为Extension Ability。

## 等待调试方式

1. 参考[等待调试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-attach-to-process)对当前调试工程进行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/zpDMJr1hR0qLmex0NBvTVg/zh-cn_image_0000002821743603.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF3CCB21A49A80E4CDE9AD810F51ACCCCD41F54087FF4D17292E3C06F59F843C)

2. 在Extension Ability生命周期内设置断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/_xu9tRsFSam64dj-zEwg_w/zh-cn_image_0000002792863698.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEE32E132AD640477CB5B13648ABCDA24A266BBBAD1770C35BBDF1AA3476E100)

3. 等待Extension Ability生命周期函数代码调用从而命中断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/jJxVkC3GRnSiYP6sstGsEw/zh-cn_image_0000002792863696.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FCAB8C07B301ECEDDA5E724BC1FC3E6AE25E5F355940E7F6D5ECBC8C8B8FD4A)

## 修改运行配置方式

1. 在运行调试窗口，运行配置项**Launch Options** 选择**Specified Ability**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/qvo8T-x9Ta-8lbh_eI3pxg/zh-cn_image_0000002821743609.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=06E6FA65856D5FE8E20992CD6EE520B19644D9040CD332086FFF530CBC0AC901)

2. 选择需要进行调试的Extension Ability。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/hFTMJj3qRWe90Cp-zuCQ0Q/zh-cn_image_0000002821743607.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C167863962373524CC7134A7C6629B73549C73AAABD6186215A7EA7563BF7DC)

3. 点击**OK** 保存配置后，点击调试按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/5Z4XmmWPSq6VG17Y1hfyVQ/zh-cn_image_0000002792863706.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B969348BBAF637E9C0A2DB486AF2C13DF0FB624F136CAC06C02E55AA99AFE15)，启动调试即可命中 Extension Ability 中的生命周期函数断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/PAI0BBi8SZ6_meU6L2MaHw/zh-cn_image_0000002792863702.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D7326D16440B9F165D12DC83F5E8DB5F5B7320C852A10B7ACC58325FC40C8D9)

