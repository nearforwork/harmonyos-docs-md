# 运动跟踪介绍

AR Engine通过获取终端设备摄像头数据，结合图像特征和惯性传感器（IMU），计算设备位置（沿x、y、z轴方向位移）和姿态（绕x、y、z轴旋转），实现6自由度（6DoF）运动跟踪能力。

设备位姿描述了物体在真实世界中的位置和朝向。通过AR Engine，开发者可以实时获取设备在空间中任意时刻的位姿。

**图1** 6DoF运动跟踪能力示意图（红色线代表设备运动方向）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/5b0yDGZFS-aGpLK29kFLEg/zh-cn_image_0000002810364564.png?HW-CC-KV=V1&HW-CC-Date=20261217T121126Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F1BBCF0C966669A977BC4AC679309070DB59199BB01994147D80AC15137857F)

## 世界坐标系与位姿示意

设备位姿一般在世界坐标系下进行表示。世界坐标系描述了真实物理空间中物体的绝对位置，其正方向如图2所示。

**图2** 世界坐标系示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/_Dtu_s_RRHKee03fQcyX4w/zh-cn_image_0000002838524461.png?HW-CC-KV=V1&HW-CC-Date=20261217T121126Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FC7976144EF8BD2BC3FABFDAEE5A5F3928BA9BC7273B0740F6A61C0AF79FC12)

AR Engine会自动完成世界坐标系初始化。

在AR Engine中，设备位姿由一个7维向量描述，包括旋转量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/R_NfTdyVSla61jgZOw0PyQ/zh-cn_image_0000002810524560.png?HW-CC-KV=V1&HW-CC-Date=20261217T121126Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCEDDAD29C47F3382CB5243862384CF59FFDDFAB2D9DF88857C142687D572B36)和位移量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/Nn1rpJpVR3Kc2rMnTkfQcg/zh-cn_image_0000002838484493.png?HW-CC-KV=V1&HW-CC-Date=20261217T121126Z&HW-CC-Expire=31536000000&HW-CC-Sign=1735556B52480E2EB06A0B9D7A5390C6749EEFDA244DBF41C27D90F667181C6E)。其中旋转量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/euh6kUpXQXuufh79SU18uQ/zh-cn_image_0000002810364566.png?HW-CC-KV=V1&HW-CC-Date=20261217T121126Z&HW-CC-Expire=31536000000&HW-CC-Sign=680E85CD7931DE76FC0DE818C67DC69AA1DC14DAF7A8A27AA7C99044C8FD6FAE)是一组四元数，描述了设备相对于坐标原点的旋转状态；位移量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/75t8XIFjSaaExh6rI2HK4A/zh-cn_image_0000002838524463.png?HW-CC-KV=V1&HW-CC-Date=20261217T121126Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5C64F247A0DE9F641C5BF0F3729626BAE99F32AE6F32FF7A01C0BDCF0FB31E6)是一组三维向量，描述了设备相对于坐标原点的平移状态，如下图所示。

**图3** 设备位姿的旋转和平移变化示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/KWADB0dYT5iAGovp8DeykQ/zh-cn_image_0000002810524562.png?HW-CC-KV=V1&HW-CC-Date=20261217T121126Z&HW-CC-Expire=31536000000&HW-CC-Sign=53ECF1A8D101A7111400E5A8CCD79FE300348696EE6FB819FC25F567D90AB59F)

通过旋转分量和平移分量，可以描述设备在空间中任意时刻的位姿状态。

