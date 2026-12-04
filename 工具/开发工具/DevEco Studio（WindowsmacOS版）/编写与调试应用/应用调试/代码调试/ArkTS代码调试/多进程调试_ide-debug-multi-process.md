# 多进程调试

部分设备上，UIAbility支持以独立进程的方式运行并调试，详细请参考[动态指定进程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/isolation-process-development-guideline#动态指定进程)，可按照以下步骤对UIAbility进行调试。

## 编译构建配置

1. 新建一个Ability，该Ability继承AbilityStage，作为独立进程的入口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/ZgifYlTGR8GUaEnmsKCgJA/zh-cn_image_0000002821742625.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7D9E909DECF5D9552D748905F201EF13CAEC234E3EE9D7538896C6FEF0A3F73)

2. 右键ets目录，新建其它需要作为独立进程启动的UIAbility。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/JrC8aYH0QdSEyzTjeM6F4g/zh-cn_image_0000002792862712.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEF0A1D28921C71546A427D297DEC3A0DDC6BC692D93A834422AA7540047ED17 "点击放大")

3. 修改module.json5配置文件，增加独立进程入口及isolationProcess配置项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/xE3FL7E3SCeqMPeQ8n3PKA/zh-cn_image_0000002793022676.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=C41C8DC5DA9AFE8DBCFAB7E6AA844EDB392ED78E3A32766796C958E80296EC4E)

## 调试

1. 编写跳转UIAbility的代码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/xyJkINqRRviS2PX44wWdFA/zh-cn_image_0000002821742619.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAE204558736269EC275D84ECCB4116DC9CDF09DD38785644503BF9D0B7152E3)

2. 在跳转的UIAbility中或独立进程入口处设置断点，启动调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/wVMDcj3mR6azzRD4zqbJnw/zh-cn_image_0000002793022682.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F8D5591B6E3D3896FC295539DAC495444A9FB5F1C8ACF3B40C216707840D5AC)

   跳转到以独立进程启动的UIAbility时将会新启动一个调试会话窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/fN9SpAEuQ--227LHwUjKkQ/zh-cn_image_0000002821822615.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C326FD9DC003A3B32688EF0EF34F2FBFDB329471D18F233687A73E4E7925F74)

