# extension调试

开发者可通过两种方式对[Extension Ability](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/extensionability-overview)生命周期函数进行调试。

* 应用安装到设备上后，通过等待调试方式进行调试。
* 修改运行调试配置项，指定当前运行或调试的Ability为Extension Ability。

## 等待调试方式

1. 参考[等待调试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-attach-to-process)对当前调试工程进行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/EARpQ6THTLOvP-xTaj3ssw/zh-cn_image_0000002821743603.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B0CC3C8367989BF136E5F070005F99B9C5569FBA7B1D9AFD1441A0A42EA9CD7)

2. 在Extension Ability生命周期内设置断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/WTV2tB7bRzmIaQ0QYyX4HA/zh-cn_image_0000002792863698.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D42D044B61864199358B2FB4D7A972B319BCD60BC347230614EE03A7D244C3F)

3. 等待Extension Ability生命周期函数代码调用从而命中断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/GfZpMVncR9uxdjqdvfs2yw/zh-cn_image_0000002792863696.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F6A10BD5AB964DCC97E7EA7E1CB0C2ECB24FCE384B3CA164B1DA2D6B44F1647)

## 修改运行配置方式

1. 在运行调试窗口，运行配置项**Launch Options** 选择**Specified Ability**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/cc0oLRoNQAS-Tu84c1hfRg/zh-cn_image_0000002821743609.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6A1C623640B31FEF72FEF9739B3FFFE49D1D3661C2EA2F2D0F0CDAEF5C4A09F)

2. 选择需要进行调试的Extension Ability。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/8VLien4MRLGZ6HT4RtL0_g/zh-cn_image_0000002821743607.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=29E134692CB3A720EDD76C9C0F9B479B93662F63DD6D067872C7DF2FB7D713C7)

3. 点击**OK** 保存配置后，点击调试按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/8B31zJpyThapNXGZ2bAEzg/zh-cn_image_0000002792863706.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=57683EEC71013F23CA1BDBED24EB8FD3091746068F56A8DF86CF157CB44B8B05)，启动调试即可命中 Extension Ability 中的生命周期函数断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/lmQlZB6zToO4nGtWruKjAw/zh-cn_image_0000002792863702.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE58F90260BE8CF2E332B53F0951E1983A6C550BB3AE6931324072525017137B)

