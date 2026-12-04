# 运动跟踪介绍

AR Engine通过获取终端设备摄像头数据，结合图像特征和惯性传感器（IMU），计算设备位置（沿x、y、z轴方向位移）和姿态（绕x、y、z轴旋转），实现6自由度（6DoF）运动跟踪能力。

设备位姿描述了物体在真实世界中的位置和朝向。通过AR Engine，开发者可以实时获取设备在空间中任意时刻的位姿。

**图1** 6DoF运动跟踪能力示意图（红色线代表设备运动方向）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/BmA331qzSCCo-dQreUsuTQ/zh-cn_image_0000002826632271.png?HW-CC-KV=V1&HW-CC-Date=20261130T072726Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8A2A264D57B3A0520D36D56841909011ACEF48F51725077B659A4CD604FC8B2)

## 世界坐标系与位姿示意

设备位姿一般在世界坐标系下进行表示。世界坐标系描述了真实物理空间中物体的绝对位置，其正方向如图2所示。

**图2** 世界坐标系示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/uWkMyZcNQVm8dZHLImCqmg/zh-cn_image_0000002826512331.png?HW-CC-KV=V1&HW-CC-Date=20261130T072726Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F662E173F6EA59D6F3A9EC45356D5C3BF68C7CEF1670B6E2723BCA3871F5573)

AR Engine会自动完成世界坐标系初始化。

在AR Engine中，设备位姿由一个7维向量描述，包括旋转量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/s19rW3cZTD2qtanOaeagIg/zh-cn_image_0000002798152334.png?HW-CC-KV=V1&HW-CC-Date=20261130T072726Z&HW-CC-Expire=31536000000&HW-CC-Sign=DED28B7623DA400C699EE1291A60980123BFC4E9F703C67000C64D3CB35BBC26)和位移量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/EYsgGHt0T6mpRHyePA8VLw/zh-cn_image_0000002797992406.png?HW-CC-KV=V1&HW-CC-Date=20261130T072726Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FAFC8D2DB91FE004AF3646F9459CE3706C46A5039ABBA2E203315DA2F54E310)。其中旋转量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/B8EUqsQCQjuulC35Dy-wGQ/zh-cn_image_0000002826632273.png?HW-CC-KV=V1&HW-CC-Date=20261130T072726Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F7940C2799B4AC189490883AEBE5F6CAC9FC75E3AC971ADF8CB0399B69E9041)是一组四元数，描述了设备相对于坐标原点的旋转状态；位移量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/SLohYmckTWSAwOPQiF9gIw/zh-cn_image_0000002826512333.png?HW-CC-KV=V1&HW-CC-Date=20261130T072726Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9FA313EFE1CC2C823F25584929E3763D6E8FF191DFF78963003D1C8D7E261B2)是一组三维向量，描述了设备相对于坐标原点的平移状态，如下图所示。

**图3** 设备位姿的旋转和平移变化示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/FD7_ftBBT1mUAfdpHtWXrA/zh-cn_image_0000002798152336.png?HW-CC-KV=V1&HW-CC-Date=20261130T072726Z&HW-CC-Expire=31536000000&HW-CC-Sign=C40C7AC5B4243E0EECC6CA425D9B25145CFDE058C79AD829F09965E021F88AA7)

通过旋转分量和平移分量，可以描述设备在空间中任意时刻的位姿状态。

