# 运动跟踪介绍

AR Engine通过获取终端设备摄像头数据，结合图像特征和惯性传感器（IMU），计算设备位置（沿x、y、z轴方向位移）和姿态（绕x、y、z轴旋转），实现6自由度（6DoF）运动跟踪能力。

设备位姿描述了物体在真实世界中的位置和朝向。通过AR Engine，开发者可以实时获取设备在空间中任意时刻的位姿。

**图1** 6DoF运动跟踪能力示意图（红色线代表设备运动方向）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/yVKkoPIXTwa-84GRuOpPJw/zh-cn_image_0000002829707673.png?HW-CC-KV=V1&HW-CC-Date=20261208T060749Z&HW-CC-Expire=31536000000&HW-CC-Sign=9602966466C27B7B3801B16D01ED74CF82419B23763521DAC3CA8E93278B74D6)

## 世界坐标系与位姿示意

设备位姿一般在世界坐标系下进行表示。世界坐标系描述了真实物理空间中物体的绝对位置，其正方向如图2所示。

**图2** 世界坐标系示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/5i5SCN2bQXCQrm2tdMiJqQ/zh-cn_image_0000002829747613.png?HW-CC-KV=V1&HW-CC-Date=20261208T060749Z&HW-CC-Expire=31536000000&HW-CC-Sign=80EF2D68D8C67DE603D35206BD35A8E9883161B78F7CDEE6BC5CAE9EF2FDD37F)

AR Engine会自动完成世界坐标系初始化。

在AR Engine中，设备位姿由一个7维向量描述，包括旋转量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/aF2i7c44QIu1mHQoNLHkrg/zh-cn_image_0000002801307764.png?HW-CC-KV=V1&HW-CC-Date=20261208T060749Z&HW-CC-Expire=31536000000&HW-CC-Sign=975E561C1309DBB680A7DF443B9C449D7D45685528431717DA4FBDDE25561B56)和位移量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/Q5RZuKN5Sm2kFNLAhsBr4g/zh-cn_image_0000002801147818.png?HW-CC-KV=V1&HW-CC-Date=20261208T060749Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFCAADC2F720FBCCB348AE4A22C61FE0572918F975B920B9C88D07984767747D)。其中旋转量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/Z80i6TVYRFOdh2-a6Fm3rQ/zh-cn_image_0000002829707675.png?HW-CC-KV=V1&HW-CC-Date=20261208T060749Z&HW-CC-Expire=31536000000&HW-CC-Sign=44AD4960DC9F50B4AF7D8391D0A1CDFD3A039693E601A990E98CB100E84BDCC2)是一组四元数，描述了设备相对于坐标原点的旋转状态；位移量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/7qEptIdVSxubT_0-h1saiw/zh-cn_image_0000002829747615.png?HW-CC-KV=V1&HW-CC-Date=20261208T060749Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7BBB7700155C99B2CA7B4CD321313146A22B611EC7007C7158A26DF0A3EE691)是一组三维向量，描述了设备相对于坐标原点的平移状态，如下图所示。

**图3** 设备位姿的旋转和平移变化示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/gRaBjB2-QrS5983md9xMvA/zh-cn_image_0000002801307766.png?HW-CC-KV=V1&HW-CC-Date=20261208T060749Z&HW-CC-Expire=31536000000&HW-CC-Sign=987DD3242610BC576D7B923AB0272E7B424C16184847F7250318B82AC95EE633)

通过旋转分量和平移分量，可以描述设备在空间中任意时刻的位姿状态。

