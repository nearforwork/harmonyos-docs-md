# Stack布局设置Alignment.Bottom没有生效

**问题现象**

在build()中使用Stack作为容器，设置alignContent为Alignment.Bottom，同时设置align为Alignment.Center。但alignContent为Alignment.Bottom未生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/fmbmBcWjSPCBbdr-wlcCHA/zh-cn_image_0000002654795287.png?HW-CC-KV=V1&HW-CC-Date=20261218T030513Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D914505FB56FF6CB8E10642DB0AE1FFB1E9A8942C5A6B3D715D6EDF986964E6 "点击放大")

**解决措施**

由于Stack布局默认采用单一对齐策略，当同时设置alignContent与align属性时，后设置的值将生效。

