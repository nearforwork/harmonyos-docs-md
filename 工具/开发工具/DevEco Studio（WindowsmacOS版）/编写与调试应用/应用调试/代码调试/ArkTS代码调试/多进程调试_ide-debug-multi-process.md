# 多进程调试

部分设备上，UIAbility支持以独立进程的方式运行并调试，详细请参考[动态指定进程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/isolation-process-development-guideline#动态指定进程)，可按照以下步骤对UIAbility进行调试。

## 编译构建配置

1. 新建一个Ability，该Ability继承AbilityStage，作为独立进程的入口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/zoD4vJh6QfWOIMGJy6ktUQ/zh-cn_image_0000002810431470.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6F88588621C55077A120C1558F6A52596AB52FFB26FAAB35262650579B8E157)

2. 右键ets目录，新建其它需要作为独立进程启动的UIAbility。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/Z2owV8PmQu6XbS7xOKLRtA/zh-cn_image_0000002810591470.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5371031D95368577BDE1277DCCBA87138860A6B4613962D62FF9DA78A29D8BB "单击放大")

3. 修改module.json5配置文件，增加独立进程入口及isolationProcess配置项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/kRlLomGWSPy1WXCFJLDvCg/zh-cn_image_0000002810591464.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3DD9BC3DD7299CDEC7519E5F2BB66BCC7D2678203D8D0394B7FA0838C092DCC)

## 调试

1. 编写跳转UIAbility的代码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/IaJbu9emTa6A_x8eW4kYKg/zh-cn_image_0000002838591385.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DA3A3DE0128E7E601BF0A595A111DFEAFB83BB46C13D56C53A56B9A6518BFC5)

2. 在跳转的UIAbility中或独立进程入口处设置断点，启动调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/LGMr8zgXSbGBXKnIXUKhcg/zh-cn_image_0000002810431468.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=086CF59B9BDF3A914B99DEF2EFFA5EAE38EAE9A341B502CDA44B5BCE36BB09DD)

   跳转到以独立进程启动的UIAbility时将会新启动一个调试会话窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/XnNL7fEJRCmrLklt8PxRcA/zh-cn_image_0000002838591381.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E7AA0A499E6B7B182E2C369B04E2962D90E517CCB32E7A9AA4DFFB175A092FD)

