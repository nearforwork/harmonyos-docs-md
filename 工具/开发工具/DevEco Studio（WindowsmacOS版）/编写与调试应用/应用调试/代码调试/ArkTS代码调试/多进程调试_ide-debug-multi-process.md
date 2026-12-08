# 多进程调试

部分设备上，UIAbility支持以独立进程的方式运行并调试，详细请参考[动态指定进程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/isolation-process-development-guideline#动态指定进程)，可按照以下步骤对UIAbility进行调试。

## 编译构建配置

1. 新建一个Ability，该Ability继承AbilityStage，作为独立进程的入口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/yrb_VNRlTS6OWHRBoNPrrA/zh-cn_image_0000002821742625.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=9357D75B1F5A65477D8A82A49C4ECA380920CCAFA442EF011AB3A9AC1550E9F2)

2. 右键ets目录，新建其它需要作为独立进程启动的UIAbility。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/y9bb5INaSP-bO91Jr5G6sQ/zh-cn_image_0000002792862712.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=190FCCE048D3521984DC982EC85728C9BEC1A51B91C53BBF4239CA74114304C7 "单击放大")

3. 修改module.json5配置文件，增加独立进程入口及isolationProcess配置项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/8HCS9wASSFOk5bwn7kq3ow/zh-cn_image_0000002793022676.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=E97BFB07E2B0465740C597F48FFBD09EEC02754639CE165532A8EB1FC74CB04C)

## 调试

1. 编写跳转UIAbility的代码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/-m-yIcd9ToSmHJiYA9_JnA/zh-cn_image_0000002821742619.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=C288E8BA8907DA7F3DBF8A27A267C0D3A2EDFA26C522108F67428127A0F16A56)

2. 在跳转的UIAbility中或独立进程入口处设置断点，启动调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/v2PLcyh8RO6xdA5a9GVpVw/zh-cn_image_0000002793022682.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=4577EC5BD45D138AD6D060E729F41971931A1A5B01C5A9FE8CE2DF87EA117D05)

   跳转到以独立进程启动的UIAbility时将会新启动一个调试会话窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/7if6k-aYQIiR6d-MJ3HlFg/zh-cn_image_0000002821822615.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=31D96C05259FD54B6B43ED97C9D187DC6D42735FCA78E84A5FC2A7B783F0E218)

