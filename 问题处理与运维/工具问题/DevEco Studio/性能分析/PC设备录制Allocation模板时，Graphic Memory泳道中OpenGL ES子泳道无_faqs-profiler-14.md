# PC设备录制Allocation模板时，Graphic Memory泳道中OpenGL ES子泳道无数据

**问题现象**

在使用PC设备时，通过FP回栈模式录制Allocation模板，Graphic Memory泳道中的OpenGL ES子泳道无数据。

**可能原因**

GPU底层库不支持FP回栈模式。

**解决措施**

开始录制前，单击工具控制栏中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/ZkPeltyvTEKdor41zbWTMw/zh-cn_image_0000002654798179.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A808E18412CF0FC2D8DF0A2B587E57A8F022F150901854151A270CEB8D82AD7 "点击放大")按钮，设置内存分配栈回栈模式为DWARF。使用DWARF回栈模式采集数据时，性能开销较大，因此在录制Graphic Memory泳道时，建议不同时录制Native Allocation泳道。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/w-kS7lnbSlS5nrv0AwUXRQ/zh-cn_image_0000002624638720.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=63B30F1A56EFB593C30BA241A543D041576B4DB96A87D3DBB567D225D511F65C "点击放大")

