# 多进程调试

部分设备上，UIAbility支持以独立进程的方式运行并调试，详细请参考[动态指定进程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/isolation-process-development-guideline#动态指定进程)，可按照以下步骤对UIAbility进行调试。

## 编译构建配置

1. 新建一个Ability，该Ability继承AbilityStage，作为独立进程的入口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/XSZ5Mq-cSfO3RMvBgkDO0w/zh-cn_image_0000002821742625.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=B08FF1DBA4909131CCA5ABE066743D9FAE617F61E3D82608E0C6CDE25664BA55)

2. 右键ets目录，新建其它需要作为独立进程启动的UIAbility。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/1yediAyfSOiWjfUGUG770A/zh-cn_image_0000002792862712.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E7D4D12C5DA55BD200C5A80B87C8412FCCF8F764CEA1E923CD3DD90CFD735F0 "单击放大")

3. 修改module.json5配置文件，增加独立进程入口及isolationProcess配置项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/TfxVSSt0R0--dSlH_EzOPw/zh-cn_image_0000002793022676.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=489E2B5ADA527F4AA23678707014AB2566612D1A863E78146AA73513D3E84329)

## 调试

1. 编写跳转UIAbility的代码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/d_o5CvKpQVmco0o1FmD0zA/zh-cn_image_0000002821742619.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=1657406D97FAA7C16137996CEBC2C9CBA006F2754A68C7FD00B84DB14EF759E0)

2. 在跳转的UIAbility中或独立进程入口处设置断点，启动调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/J_pncE5LRKCMlX0mGKylAQ/zh-cn_image_0000002793022682.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=D459054DAEFCC851307703453A11845689CE6D9228F429D7654BB02F9A60884E)

   跳转到以独立进程启动的UIAbility时将会新启动一个调试会话窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/xCQjMwGlRxmBiM4GLlDLjg/zh-cn_image_0000002821822615.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=C03E3D30B4D349643F3C9F9D48AD9CCB2637799E098F528F8AAC001F092910B9)

