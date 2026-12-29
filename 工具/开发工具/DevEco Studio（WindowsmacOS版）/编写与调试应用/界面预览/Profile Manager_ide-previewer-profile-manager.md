# Profile Manager

由于真机设备型号众多，不同设备型号的屏幕分辨率可能各不相同。因此，在HarmonyOS应用/元服务开发过程中，为了适配多种设备型号，可能需要查看不同设备上的界面显示效果。对此，DevEco Studio的预览器提供了Profile Manager功能，支持开发者自定义预览设备Profile（包含分辨率和语言），从而可以查看HarmonyOS应用/元服务在不同设备上的预览显示效果。当前支持自定义设备分辨率及系统语言。

定义设备后，可以在Previewer右上角，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/yNwsmBHnQzi57UI1XsyJkA/zh-cn_image_0000002821742423.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E14AE9AD4FD9D74EA118100D19339513C2061D400AE40AC221378CDEC89BAFC "单击放大")按钮，打开Profile Manager，切换预览设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/AUYT2N5uSHqXsRamIFHWSg/zh-cn_image_0000002792862514.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC6288FD92EFC52C58131C279D0EC8632A79F490FB93D0A9A0947AF0D1F3DF6C "单击放大")

同时，Profile Manager还支持多设备预览功能，具体请参考[查看多端设备预览效果](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-previewer-multi-profile)。

下面以自定义一款Phone设备为例，介绍设备Profile Manager的使用方法。

1. 在预览器界面，打开Profile Manager界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/itbc-9QiTA64u91504YM0w/zh-cn_image_0000002792862508.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=378945ED6B1476D0AC767AC919264C9F3F3AA2F095F9D7F3CD4702864D02BEDB)

2. 在Profile Manager界面，单击**+ New Profile**按钮，添加设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/QHZvCYbwRqqCzlkFf5qk6A/zh-cn_image_0000002821742419.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A1F0E4DA9A077D8C84B9FF9AC05150B0BC149BB72C237ED7809508ED8A71180)

3. 在**Create Profile** 界面，填写新增设备的信息，如**Profile ID** （设备型号）、**Device type** （设备类型）、**Resolution** （分辨率）和**Language and region**（语言和区域）等。其中Device type只能选择module.json5中deviceTypes字段已定义的设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/ikN5Kb0mR8aEJ3n21-hXJA/zh-cn_image_0000002793022474.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAF58ED438B4101037E4818611D80D65383406EF818C7EF16559FA18F869C17A)

4. 设备信息填写完成后，单击**OK**完成创建。

