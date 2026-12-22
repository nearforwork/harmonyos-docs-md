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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/_CZjuTDES2qSJ1YTutlkDA/zh-cn_image_0000002810326992.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=675DF975A878D4C7EBDBC2163D4291E606BA791F83AECF498D5113EA118DBC5B "单击放大")
3. 在**模块信息** 界面中，设置新添加的模块信息，设置完成后，单击**确认** 完成创建。
   * **模块名**：新增模块的名称，如设置为sharedlibrary。
   * **设备类型**：支持的设备类型。
   * **Enable Native**：是否创建一个用于调用C++代码的模块，勾选表示创建，未勾选表示不创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/ZdWtMaVNTGuC9xsSHDSSpw/zh-cn_image_0000002838366923.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=9872B080F539731D84F626FAE01F63DC876A6D7DBFC5588163D90CCCC75D6BA6 "单击放大")

   创建完成后，会在工程目录中生成库模块及相关文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/ZMdCmEftTr22kj3-b6PNnA/zh-cn_image_0000002838366925.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAEEA514997D22F9675C83F1C9895AA211A6195330B08F6DF053F02D867E351E "单击放大")

## 编译HSP模块

> 说明
>
> 如果HSP未开启[混淆](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-build-obfuscation)，则后续HSP被集成使用时，将不会再对HSP包进行混淆。

参考[应用内HSP开发指导](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/in-app-hsp)开发完库模块后，选中模块名，然后通过鼠标右键点击**构建** **模块**，进行编译构建，生成HSP。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/ZrlWRoMiT42zYXHxLyF8qw/zh-cn_image_0000002810167004.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=025B617B89E41D9D4A20C558F999E56201BC4FA3B6630C039EEBBBD882BDFBE7 "单击放大")

打包HSP时，会同时默认打包出HAR，在模块下build目录下可以看到*.har和*.hsp。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/OIJ0uMU8TRKV8R85IBPaZg/zh-cn_image_0000002838446935.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=B60B7CAB767F0FC380B12625BCCAB9DE5D53EA8F3500BFCE3D42F6B422461C42 "单击放大")

