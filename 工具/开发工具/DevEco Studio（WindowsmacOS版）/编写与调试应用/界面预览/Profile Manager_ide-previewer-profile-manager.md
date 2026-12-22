# Profile Manager

由于真机设备型号众多，不同设备型号的屏幕分辨率可能各不相同。因此，在HarmonyOS应用/元服务开发过程中，为了适配多种设备型号，可能需要查看不同设备上的界面显示效果。对此，DevEco Studio的预览器提供了Profile Manager功能，支持开发者自定义预览设备Profile（包含分辨率和语言），从而可以查看HarmonyOS应用/元服务在不同设备上的预览显示效果。当前支持自定义设备分辨率及系统语言。

定义设备后，可以在Previewer右上角，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/If0lY7FESkS9p3woC0nVfw/zh-cn_image_0000002838590815.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=F204C95F1E094A6218B46C58B3633E4A0387F4B93E7C34CE41C21D692FCA6456 "单击放大")按钮，打开Profile Manager，切换预览设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/nd798RegS6CaMxGeENfkwg/zh-cn_image_0000002838590817.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=321694BD7AFEA12D165149C196F34236F2C8693FFBCAA1C991675407ADA37B7C "单击放大")

同时，Profile Manager还支持多设备预览功能，具体请参考[查看多端设备预览效果](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-previewer-multi-profile)。

下面以自定义一款Phone设备为例，介绍设备Profile Manager的使用方法。

1. 在预览器界面，打开Profile Manager界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/_Gr4tgQtSd6lnXJkhapdwQ/zh-cn_image_0000002810430906.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFCEDF66787EFDF780DBF91A623F680A7B32859B748CE7351CEA4F32E318BB72)

2. 在Profile Manager界面，单击**+ New Profile**按钮，添加设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/XkWQ776aTC6E3AlqqeL0UA/zh-cn_image_0000002838710831.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=C31BADDA1DD1AA43DECF7CBC78C01BED37D61BCBC0ACC970BCFC5CBE9A4BCB8D)

3. 在**Create Profile** 界面，填写新增设备的信息，如**Profile ID** （设备型号）、**Device type** （设备类型）、**Resolution** （分辨率）和**Language and region**（语言和区域）等。其中Device type只能选择module.json5中deviceTypes字段已定义的设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/4Q2kPC2bSDuMSwJAktrz9Q/zh-cn_image_0000002810590902.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DA65C185811ED55AA1EF6267C19BC3FAD450599B84EE878E8650A03CE72C6FD)

4. 设备信息填写完成后，单击**OK**完成创建。

