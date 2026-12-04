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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/qeqd2FwoTo-q9ieBW3YNRw/zh-cn_image_0000002820685367.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=59FEED7626B8BAA38413B38CED910D462E75D2D7075118D33CD4F7ACD653878F "点击放大")
3. 在**模块信息** 界面中，设置新添加的模块信息，设置完成后，单击**确认** 完成创建。
   * **模块名**：新增模块的名称，如设置为sharedlibrary。
   * **设备类型**：支持的设备类型。
   * **Enable Native**：是否创建一个用于调用C++代码的模块，勾选表示创建，未勾选表示不创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/e-1t7jMURemULLPwjI5Kzw/zh-cn_image_0000002792005658.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2E5BA865B811AB4C9716C6FA2E03A47007DE68EA3B9C61FE410C18F8AC0E3E2 "点击放大")

   创建完成后，会在工程目录中生成库模块及相关文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/8W2feDYdTD-siroRCyI59g/zh-cn_image_0000002792000870.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DEDDE81E070EA7A2CF9325CCA7F921A3B7185A8E3D8B0B2578CFC6E5751CD54 "点击放大")

## 编译HSP模块

> 说明
>
> 如果HSP未开启[混淆](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-build-obfuscation)，则后续HSP被集成使用时，将不会再对HSP包进行混淆。

参考[应用内HSP开发指导](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/in-app-hsp)开发完库模块后，选中模块名，然后通过鼠标右键点击**构建** **模块**，进行编译构建，生成HSP。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/bKNeIIqBT7ub0M99tZCPNw/zh-cn_image_0000002820680837.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F31EFE8FECECC8632E72837A21702DB5F28107F04B3C1946D01C14912999DF3 "点击放大")

打包HSP时，会同时默认打包出HAR，在模块下build目录下可以看到*.har和*.hsp。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/NVTOKR9rQ_mN0N2MXjoJXg/zh-cn_image_0000002820720845.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=9243334E3EA70898B394DE2018F8A75524D88FA332A29D198F26D784DBAD7D19 "点击放大")

