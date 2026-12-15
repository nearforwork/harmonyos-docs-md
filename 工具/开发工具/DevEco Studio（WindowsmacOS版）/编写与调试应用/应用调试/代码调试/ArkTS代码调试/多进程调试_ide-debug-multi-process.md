# 多进程调试

部分设备上，UIAbility支持以独立进程的方式运行并调试，详细请参考[动态指定进程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/isolation-process-development-guideline#动态指定进程)，可按照以下步骤对UIAbility进行调试。

## 编译构建配置

1. 新建一个Ability，该Ability继承AbilityStage，作为独立进程的入口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/Eh5lkADiSdmrcn9C8BYJjQ/zh-cn_image_0000002821742625.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=B37F40343311A135829B08B13DBEC2DABD764EDF419B1E001B1A7363AA99CEA6)

2. 右键ets目录，新建其它需要作为独立进程启动的UIAbility。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/MWV7c9uoSNibbegA_kLOsA/zh-cn_image_0000002792862712.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D657E0B87D1F620A64F35D1DE7BC9E6A7C79CD1FEF5D349241CD2A67909122C "单击放大")

3. 修改module.json5配置文件，增加独立进程入口及isolationProcess配置项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/5d0KNNY4Toye_fCIB0IW3g/zh-cn_image_0000002793022676.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EB55AB1FEF631EB5230E85CD7676A829D20DC749FB975BA1EBB0589B52AC135)

## 调试

1. 编写跳转UIAbility的代码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/5vrftqhmRjGJp-oJqsQfzg/zh-cn_image_0000002821742619.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A431F4B92DC75BF170504B30998A7EC448B798B11340723DCACC89ED446F3A3)

2. 在跳转的UIAbility中或独立进程入口处设置断点，启动调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/pAYMuVznTkOVji-NL-wmIw/zh-cn_image_0000002793022682.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCB0656E93F405F90506A16F1E031A56F5F6F3F397297AE591F8E5F5B74FA420)

   跳转到以独立进程启动的UIAbility时将会新启动一个调试会话窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/edptcXP7SoGY3As06EQ3Dg/zh-cn_image_0000002821822615.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5CA3123F47ACBB8776E1627906CFC36D2D8BEA0A86D8C5322BFE69512E330E8)

