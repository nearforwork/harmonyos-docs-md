# Profile Manager

由于真机设备型号众多，不同设备型号的屏幕分辨率可能各不相同。因此，在HarmonyOS应用/元服务开发过程中，为了适配多种设备型号，可能需要查看不同设备上的界面显示效果。对此，DevEco Studio的预览器提供了Profile Manager功能，支持开发者自定义预览设备Profile（包含分辨率和语言），从而可以查看HarmonyOS应用/元服务在不同设备上的预览显示效果。当前支持自定义设备分辨率及系统语言。

定义设备后，可以在Previewer右上角，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/J7jL6AR8T6atcVh6wFitcA/zh-cn_image_0000002821742423.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=9733ABBC64C44FF3EEEDD806338A6C7AB77A4E3018254A13D505D1982A860422 "单击放大")按钮，打开Profile Manager，切换预览设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/9vbJrjb4Q3i_TdPhbPV66w/zh-cn_image_0000002792862514.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=29C0B819DBCFA7B2EFAFC472CE414A1C6383A4E527AF97A0B2BD65B89205182A "单击放大")

同时，Profile Manager还支持多设备预览功能，具体请参考[查看多端设备预览效果](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-previewer-multi-profile)。

下面以自定义一款Phone设备为例，介绍设备Profile Manager的使用方法。

1. 在预览器界面，打开Profile Manager界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/S1-fNAhtRO-Npm-N9Bo4Sw/zh-cn_image_0000002792862508.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=005198BFCBE0D5251A054D828C71F24040DAB947A05920D8801C1A918CA75C9C)

2. 在Profile Manager界面，单击**+ New Profile**按钮，添加设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/gUAcs8IsSiqneBA0RSThhQ/zh-cn_image_0000002821742419.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACF3A1AAFE7CEBF9118D6F099ABD4D1F16718222D66430BBFC1E37CBB3521159)

3. 在**Create Profile** 界面，填写新增设备的信息，如**Profile ID** （设备型号）、**Device type** （设备类型）、**Resolution** （分辨率）和**Language and region**（语言和区域）等。其中Device type只能选择module.json5中deviceTypes字段已定义的设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/WC-jL19DQK2X4i4TQH7DMw/zh-cn_image_0000002793022474.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=38E0BFA4DD30B6510B4F71AAF020D9203AD0DABFA6C1442489A743259AD5EBFE)

4. 设备信息填写完成后，单击**OK**完成创建。

