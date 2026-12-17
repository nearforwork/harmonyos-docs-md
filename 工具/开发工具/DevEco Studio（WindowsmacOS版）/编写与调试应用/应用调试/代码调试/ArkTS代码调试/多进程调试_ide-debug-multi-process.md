# 多进程调试

部分设备上，UIAbility支持以独立进程的方式运行并调试，详细请参考[动态指定进程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/isolation-process-development-guideline#动态指定进程)，可按照以下步骤对UIAbility进行调试。

## 编译构建配置

1. 新建一个Ability，该Ability继承AbilityStage，作为独立进程的入口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/dFvc5cPFSIKm_oFV3O92EA/zh-cn_image_0000002821742625.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=89B124821DCE1EF23007DA06854ABBCAB039B4AA6E0CB33B1998129A60912E4A)

2. 右键ets目录，新建其它需要作为独立进程启动的UIAbility。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/DrdzMIDOQZKkQ5-gAO3Y9Q/zh-cn_image_0000002792862712.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=350068CE0F4165E35D14DA1AABEC1084A1B5192265B99BF6FF3CF276F3E6788D "单击放大")

3. 修改module.json5配置文件，增加独立进程入口及isolationProcess配置项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/NAZcTOa7Q8ubx41lTjw0ww/zh-cn_image_0000002793022676.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=962B517183719604BEDE0556B9B6AEABD932D17ACF8F5AEE7791CD0ED73271A8)

## 调试

1. 编写跳转UIAbility的代码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/vKNMcJrESSu_eYdR6uu4UQ/zh-cn_image_0000002821742619.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBE6988A84697247E1CD1D1E2AC7DEA94F3BAEE0E341E1C470890DEF651D0FA2)

2. 在跳转的UIAbility中或独立进程入口处设置断点，启动调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/8F_SH_2fR8mUbcJ7v98u4A/zh-cn_image_0000002793022682.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D40D4C8BA58BAF7C798BB51929833135AA88C77828DC80BD62EC96733DFF3CE)

   跳转到以独立进程启动的UIAbility时将会新启动一个调试会话窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/ejVlWa-RREisnI2Vw5WwLQ/zh-cn_image_0000002821822615.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECF2FF869B86783A14AE5331900431CB728C1CD8D768362398E5F07857596965)

