# 运动跟踪介绍

AR Engine通过获取终端设备摄像头数据，结合图像特征和惯性传感器（IMU），计算设备位置（沿x、y、z轴方向位移）和姿态（绕x、y、z轴旋转），实现6自由度（6DoF）运动跟踪能力。

设备位姿描述了物体在真实世界中的位置和朝向。通过AR Engine，开发者可以实时获取设备在空间中任意时刻的位姿。

**图1** 6DoF运动跟踪能力示意图（红色线代表设备运动方向）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/Y4PRaswgReKpzr9oMdsUdQ/zh-cn_image_0000002834385781.png?HW-CC-KV=V1&HW-CC-Date=20261215T061716Z&HW-CC-Expire=31536000000&HW-CC-Sign=F48EABCE7818665B6D274E167F8C3B22F2FE9CC4D733BF1B81A8536CC73A505D)

## 世界坐标系与位姿示意

设备位姿一般在世界坐标系下进行表示。世界坐标系描述了真实物理空间中物体的绝对位置，其正方向如图2所示。

**图2** 世界坐标系示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/vE49HCbWT161bmYeDaNBXA/zh-cn_image_0000002805986092.png?HW-CC-KV=V1&HW-CC-Date=20261215T061716Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9CCD17C65531266EAFFF69AE7C1AF0B48087E0ECFAE1DB7DE9201EBB1EA95B3)

AR Engine会自动完成世界坐标系初始化。

在AR Engine中，设备位姿由一个7维向量描述，包括旋转量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/UP2cX6unScCQ9nTlhLN3hA/zh-cn_image_0000002834465773.png?HW-CC-KV=V1&HW-CC-Date=20261215T061716Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A6664306BDF53AE978D49A144B624723BB32EBA6DB5482D1FECFD26D7B66979)和位移量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/kRHJlrNcSuuj0C5V-Z9NlA/zh-cn_image_0000002806146022.png?HW-CC-KV=V1&HW-CC-Date=20261215T061716Z&HW-CC-Expire=31536000000&HW-CC-Sign=C050A5A5F770E9FF4436B54F9C8889118C8B5218E8EA0EE4941C047FB2D80B92)。其中旋转量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/zg0a2u1ESjyKcJAHziLSAg/zh-cn_image_0000002834385783.png?HW-CC-KV=V1&HW-CC-Date=20261215T061716Z&HW-CC-Expire=31536000000&HW-CC-Sign=87B9ABCDDDBF81A05887696943A752B0090F17A1B42BB8D8E03097334FC628A4)是一组四元数，描述了设备相对于坐标原点的旋转状态；位移量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/zNxRBbp5TBOu-nX_Uwj3cQ/zh-cn_image_0000002805986094.png?HW-CC-KV=V1&HW-CC-Date=20261215T061716Z&HW-CC-Expire=31536000000&HW-CC-Sign=2521DC583AFF873D01DF9F680559110387E0A35EEEC712AF1A7F9531C860D7B2)是一组三维向量，描述了设备相对于坐标原点的平移状态，如下图所示。

**图3** 设备位姿的旋转和平移变化示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/DzJzLpv6Rhm2wTED3HRnHA/zh-cn_image_0000002834465775.png?HW-CC-KV=V1&HW-CC-Date=20261215T061716Z&HW-CC-Expire=31536000000&HW-CC-Sign=A01F2CF3F28EEC1D436FFB79558B6BAD42C7739E77181D18EA31FF221E71707C)

通过旋转分量和平移分量，可以描述设备在空间中任意时刻的位姿状态。

