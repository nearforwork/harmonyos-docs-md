# extension调试

开发者可通过两种方式对[Extension Ability](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/extensionability-overview)生命周期函数进行调试。

* 应用安装到设备上后，通过等待调试方式进行调试。
* 修改运行调试配置项，指定当前运行或调试的Ability为Extension Ability。

## 等待调试方式

1. 参考[等待调试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-attach-to-process)对当前调试工程进行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/ZX2wY5aLTN2R8JszGkPOmw/zh-cn_image_0000002821743603.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=29F98BAFE1C963DA89870ADA952983600C8765F6BF2FADB2A2D03A70BDC5C577)

2. 在Extension Ability生命周期内设置断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/rCQelO2WRMmWVERCJwZpEw/zh-cn_image_0000002792863698.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=50A4204C64388B88AEFD21DB44171203086E5E92C336D66D90CBDEBB850F1E83)

3. 等待Extension Ability生命周期函数代码调用从而命中断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/ma6UknTUQrKd5jOcQzHidQ/zh-cn_image_0000002792863696.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=088FEEC461A1752039750A8F8F6C3774C393FBFAD8B2C678D6D5BA6EAD041221)

## 修改运行配置方式

1. 在运行调试窗口，运行配置项**Launch Options** 选择**Specified Ability**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/Bgf0DUJPR1iHFPSsaMyOyg/zh-cn_image_0000002821743609.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=78BFFD65504A9D2950D3464A5C982EFE8E6659493E9396493BACD998BD7A7AD2)

2. 选择需要进行调试的Extension Ability。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/NpqJvxoeTD61w8wjFmYEwg/zh-cn_image_0000002821743607.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB6A558B41467389867160E78366E562BC21ABBA1B121FB1598FB93D50C035BF)

3. 点击**OK** 保存配置后，点击调试按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/fXU_8dSLSE6-pCZ_BkFLZg/zh-cn_image_0000002792863706.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=7218C17FCF5A7F5DE4A9DE28ED5CE980B185C6B8E0C54E8E9B2D1B208093FD65)，启动调试即可命中 Extension Ability 中的生命周期函数断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/BrDCtKvETFiL0hV78ylS9Q/zh-cn_image_0000002792863702.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=481FB8A143B62751C0407C2854176CDC4EE256F1141181D2C40E14A2409BD537)

