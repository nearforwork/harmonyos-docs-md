# extension调试

开发者可通过两种方式对[Extension Ability](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/extensionability-overview)生命周期函数进行调试。

* 应用安装到设备上后，通过等待调试方式进行调试。
* 修改运行调试配置项，指定当前运行或调试的Ability为Extension Ability。

## 等待调试方式

1. 参考[等待调试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-attach-to-process)对当前调试工程进行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/Wyaoo5SOT52yTqLRGO2LYw/zh-cn_image_0000002821743603.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=E85CE483D76A1332EC6A1718E41B7F210716DB4323B1411518D1FC73088B33A3)

2. 在Extension Ability生命周期内设置断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/zyOOCWe1TmSXzs8P7lXNTw/zh-cn_image_0000002792863698.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=26EE9BB5DC9A88E35922042F9174691CC243236471D8ECA3C86BC826748DEC1A)

3. 等待Extension Ability生命周期函数代码调用从而命中断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/FLT7Bet1QZ2Y-Vipk_pBug/zh-cn_image_0000002792863696.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF50A5F887ED67B1BA6B0DC25588E964CE11167427E84065860FBBFF21A29E4B)

## 修改运行配置方式

1. 在运行调试窗口，运行配置项**Launch Options** 选择**Specified Ability**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/p7rBIlwqQN-j4JRhpbSdaw/zh-cn_image_0000002821743609.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD26B8336D09A00DD381AB939BEFDDCBF2A74C7312482C6B760BE73176B6C676)

2. 选择需要进行调试的Extension Ability。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/8ZPOJ0OyRUmZr8ZIePa6cA/zh-cn_image_0000002821743607.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=44E1F707B29810D5C54F5D9DD1D68D933F3CBDCCBD77933D79214CED8FB302B2)

3. 点击**OK** 保存配置后，点击调试按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/vLny4oqnQy6GGAmFHXVqWQ/zh-cn_image_0000002792863706.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C9975A54DA36C7CA4799A6674EA7F628C86C92381495E288F6570BA365BB8A5)，启动调试即可命中 Extension Ability 中的生命周期函数断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/c77rg9UWQziSCjkNtuk6Tw/zh-cn_image_0000002792863702.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AE6B9A7BB4348E1F30ADF4A7ED6168064B6D56AEF322E7228AC529B627F4EFC)

