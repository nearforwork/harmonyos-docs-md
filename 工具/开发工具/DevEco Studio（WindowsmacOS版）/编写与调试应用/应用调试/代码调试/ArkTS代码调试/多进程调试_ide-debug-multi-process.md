# 多进程调试

部分设备上，UIAbility支持以独立进程的方式运行并调试，详细请参考[动态指定进程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/isolation-process-development-guideline#动态指定进程)，可按照以下步骤对UIAbility进行调试。

## 编译构建配置

1. 新建一个Ability，该Ability继承AbilityStage，作为独立进程的入口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/leWEwBk9Qkmu1RHfwUeZSA/zh-cn_image_0000002821742625.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=82BE7121D50B7D45FDDB1398D4D6774291D99ED80699F6AA0F59C01D30550F86)

2. 右键ets目录，新建其它需要作为独立进程启动的UIAbility。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/1YT5esbNRQ2jOgyJ1UUGtA/zh-cn_image_0000002792862712.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B1E61F10405F71221E8BE62973AED4866CD450C74AA1B5942D9FFB28721009A "单击放大")

3. 修改module.json5配置文件，增加独立进程入口及isolationProcess配置项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/bJ91CiyUSe60HCK4Lv6tKA/zh-cn_image_0000002793022676.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7392E5C4AE32408FAB3C1B8B3C5385000F01EF2F1E41A2AA6FE462DFECB9444)

## 调试

1. 编写跳转UIAbility的代码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/hPEBP4vCT0-Bm5LOb5gRug/zh-cn_image_0000002821742619.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F37BF4E8FF800332F98B3E5E07ADAF77BCE99BD03412C48AAA85BD3009C095E)

2. 在跳转的UIAbility中或独立进程入口处设置断点，启动调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/-0xxRUrmSKCT6Ui8F5jYYg/zh-cn_image_0000002793022682.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2C73B4598F8FE7DF16EF381AC30EB11D4000E22CAA091FB9511A5591D4C582A)

   跳转到以独立进程启动的UIAbility时将会新启动一个调试会话窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/VJANFzj4Q4uw4gA48vkGvA/zh-cn_image_0000002821822615.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D658B35B8E14827481316C071DAB7CD35BFE898DA056BA429D3AF6AF845609C)

