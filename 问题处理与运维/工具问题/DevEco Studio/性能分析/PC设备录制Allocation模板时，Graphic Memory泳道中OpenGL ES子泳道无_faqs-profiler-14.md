# PC设备录制Allocation模板时，Graphic Memory泳道中OpenGL ES子泳道无数据

**问题现象**

在使用PC设备时，通过FP回栈模式录制Allocation模板，Graphic Memory泳道中的OpenGL ES子泳道无数据。

**可能原因**

GPU底层库不支持FP回栈模式。

**解决措施**

开始录制前，单击工具控制栏中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/ZkPeltyvTEKdor41zbWTMw/zh-cn_image_0000002654798179.png?HW-CC-KV=V1&HW-CC-Date=20261225T062447Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1BA661B420C842DFBCE8029B093BC02D7D86664AC6D6871F25D120385E74BA7 "点击放大")按钮，设置内存分配栈回栈模式为DWARF。使用DWARF回栈模式采集数据时，性能开销较大，因此在录制Graphic Memory泳道时，建议不同时录制Native Allocation泳道。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/w-kS7lnbSlS5nrv0AwUXRQ/zh-cn_image_0000002624638720.png?HW-CC-KV=V1&HW-CC-Date=20261225T062447Z&HW-CC-Expire=31536000000&HW-CC-Sign=839A0CF5689AD8BF7F828D90DCCB674710878168A8EE97F66205AD253F7B77AF "点击放大")

