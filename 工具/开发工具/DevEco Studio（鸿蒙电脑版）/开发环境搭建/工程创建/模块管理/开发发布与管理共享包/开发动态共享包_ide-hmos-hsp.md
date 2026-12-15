# 开发动态共享包

鸿蒙电脑DevEco Studio支持开发动态共享包[HSP（Harmony Shared Package）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/in-app-hsp)。在应用/元服务开发过程中部分功能按需动态下载，或开发元服务场景时需要分包加载，可使用HSP实现相应功能。当有多个安装包需要资源共享时，也可利用HSP减少公共资源和代码重复打包。
> 说明
>
> HSP只支持在应用内共享，不支持跨应用共享。
>
> HSP及其使用方都必须使用[模块化编译](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-esmodule-compile)模式。

## 创建HSP模块

1. 点击菜单栏选择**新建 > 模块**，在工程中添加模块。
2. 模板类型选择**Shared Library** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/n3jBSlmKReGzVdJWBCHvhA/zh-cn_image_0000002798591128.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=F12D98009DC40D37889F222352A2C4CF6706AA19F26D6BF0B1B807D896C13E6C "单击放大")
3. 在**模块信息** 界面中，设置新添加的模块信息，设置完成后，单击**确认** 完成创建。
   * **模块名**：新增模块的名称，如设置为sharedlibrary。
   * **设备类型**：支持的设备类型。
   * **Enable Native**：是否创建一个用于调用C++代码的模块，勾选表示创建，未勾选表示不创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/p8Bhbwl5Q5-PGtBb0mgbyw/zh-cn_image_0000002827190967.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=E20B3613F01B5405B27DC0D79E77D12F43D7D87CCFE344BA9E9A009BB14301A8 "单击放大")

   创建完成后，会在工程目录中生成库模块及相关文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/7xOZpfXfRzav8JzVRCgy7A/zh-cn_image_0000002827031017.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDDE015CF3D81E2D3CBCD0C8CFC6BB81201F51F6E602E3A8B88255ECBF2B9FDF "单击放大")

## 编译HSP模块

> 说明
>
> 如果HSP未开启[混淆](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-build-obfuscation)，则后续HSP被集成使用时，将不会再对HSP包进行混淆。

参考[应用内HSP开发指导](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/in-app-hsp)开发完库模块后，选中模块名，然后通过鼠标右键点击**构建** **模块**，进行编译构建，生成HSP。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/lJ_xU01iSnOP6vYWOdqnmQ/zh-cn_image_0000002827031015.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=45807AF4F9D091696E91E8C1B93D73E9A163794C96AD0AC923282A74C06B77BF "单击放大")

打包HSP时，会同时默认打包出HAR，在模块下build目录下可以看到*.har和*.hsp。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/Kwxp_FKmQcmklQ79_ZHwBA/zh-cn_image_0000002798591126.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F6958B2DBF4455C57E8577B63254663DEA8EB05C287C2F03C808F97A8525FD2 "单击放大")

