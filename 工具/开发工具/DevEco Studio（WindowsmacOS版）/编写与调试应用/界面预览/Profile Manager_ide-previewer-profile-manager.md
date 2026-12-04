# Profile Manager

由于真机设备型号众多，不同设备型号的屏幕分辨率可能各不相同。因此，在HarmonyOS应用/元服务开发过程中，为了适配多种设备型号，可能需要查看不同设备上的界面显示效果。对此，DevEco Studio的预览器提供了Profile Manager功能，支持开发者自定义预览设备Profile（包含分辨率和语言），从而可以查看HarmonyOS应用/元服务在不同设备上的预览显示效果。当前支持自定义设备分辨率及系统语言。

定义设备后，可以在Previewer右上角，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/xYTtyi2BQsqnO9Hv62KcdA/zh-cn_image_0000002821742423.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=EACE3F5327FEAF167C5D730EC8C51AF9B12D10321B7BDFAB40C32AB215737695 "点击放大")按钮，打开Profile Manager，切换预览设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/yiV4hRXpSueCIsV4ZmwMZA/zh-cn_image_0000002792862514.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AEAAEA337435DA49DFFE2A10608B7A6AA4B07D7428FEFB129147B475D523428 "点击放大")

同时，Profile Manager还支持多设备预览功能，具体请参考[查看多端设备预览效果](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-previewer-multi-profile)。

下面以自定义一款Phone设备为例，介绍设备Profile Manager的使用方法。

1. 在预览器界面，打开Profile Manager界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/vD_1NHdXSy2jAHliquJ7oQ/zh-cn_image_0000002792862508.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=216ECFB780B8012702989A17CF283C38DFB06CA6059191AB496E8E66A2C68F14)

2. 在Profile Manager界面，单击**+ New Profile**按钮，添加设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/jtYhl1LZRH2-mH7eRSBmhQ/zh-cn_image_0000002821742419.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6FF8F3809C90ED2F2E53FCED26824D66DFD1BE82DD869867AE65463B4633F89)

3. 在**Create Profile** 界面，填写新增设备的信息，如**Profile ID** （设备型号）、**Device type** （设备类型）、**Resolution** （分辨率）和**Language and region**（语言和区域）等。其中Device type只能选择module.json5中deviceTypes字段已定义的设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/1iHcbZR2TyW16MZPHKlesQ/zh-cn_image_0000002793022474.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E2EE318A51B189981692725174F7112DC018F2BEBBAB2F97F914611969B2D26)

4. 设备信息填写完成后，单击**OK**完成创建。

