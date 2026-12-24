# 运动跟踪介绍

AR Engine通过获取终端设备摄像头数据，结合图像特征和惯性传感器（IMU），计算设备位置（沿x、y、z轴方向位移）和姿态（绕x、y、z轴旋转），实现6自由度（6DoF）运动跟踪能力。

设备位姿描述了物体在真实世界中的位置和朝向。通过AR Engine，开发者可以实时获取设备在空间中任意时刻的位姿。

**图1** 6DoF运动跟踪能力示意图（红色线代表设备运动方向）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/G_JzJhPiQauLMXyMbxglsw/zh-cn_image_0000002840625565.png?HW-CC-KV=V1&HW-CC-Date=20261221T083049Z&HW-CC-Expire=31536000000&HW-CC-Sign=34A7D51929F986FAC20F2F9F6D92AB19A57D98DEA39BE9C4E416F0301265FF26)

## 世界坐标系与位姿示意

设备位姿一般在世界坐标系下进行表示。世界坐标系描述了真实物理空间中物体的绝对位置，其正方向如图2所示。

**图2** 世界坐标系示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/lnNRBS8wSMWlSOgSYtxqmA/zh-cn_image_0000002812585708.png?HW-CC-KV=V1&HW-CC-Date=20261221T083049Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B26558773881CD7C595C5064AE5D8CFE7B83F72F92C9FBDB839589D9FEE61BF)

AR Engine会自动完成世界坐标系初始化。

在AR Engine中，设备位姿由一个7维向量描述，包括旋转量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/FF2PcNS2TWmf3x0PoISnKA/zh-cn_image_0000002812745712.png?HW-CC-KV=V1&HW-CC-Date=20261221T083049Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B233E31A915E5EB900768E09CFA04B68E6584D1EAD456D679D2EF009BBC4253)和位移量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/50pYArWaTyWfdSBneGC7GA/zh-cn_image_0000002840745555.png?HW-CC-KV=V1&HW-CC-Date=20261221T083049Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4674567F54D7F2CB5ADA17E4AFE1C55DDE6FAEAC7EF0AAEC5B4A71C3EF365AE)。其中旋转量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/SVAuEr2JRSi9b_v5n2S74w/zh-cn_image_0000002840625567.png?HW-CC-KV=V1&HW-CC-Date=20261221T083049Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE637CD780F42F8EA5F08D51454991A710C4FC325B9CB4F56EAB8E01607244CA)是一组四元数，描述了设备相对于坐标原点的旋转状态；位移量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/OOgJHkhQTc68gJ_svr2LoA/zh-cn_image_0000002812585710.png?HW-CC-KV=V1&HW-CC-Date=20261221T083049Z&HW-CC-Expire=31536000000&HW-CC-Sign=20B71B4C718B0FFB8A04C88F426769D38070DD3AF01980A919A95A6072A459F6)是一组三维向量，描述了设备相对于坐标原点的平移状态，如下图所示。

**图3** 设备位姿的旋转和平移变化示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/3cL_fpKlQB-jdYKglXDA8g/zh-cn_image_0000002812745714.png?HW-CC-KV=V1&HW-CC-Date=20261221T083049Z&HW-CC-Expire=31536000000&HW-CC-Sign=778FE95B4291709EC997243D739B2F44249276521F62F30D3DF9920CF2CC30FD)

通过旋转分量和平移分量，可以描述设备在空间中任意时刻的位姿状态。

