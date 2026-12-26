# 运动跟踪介绍

AR Engine通过获取终端设备摄像头数据，结合图像特征和惯性传感器（IMU），计算设备位置（沿x、y、z轴方向位移）和姿态（绕x、y、z轴旋转），实现6自由度（6DoF）运动跟踪能力。

设备位姿描述了物体在真实世界中的位置和朝向。通过AR Engine，开发者可以实时获取设备在空间中任意时刻的位姿。

**图1** 6DoF运动跟踪能力示意图（红色线代表设备运动方向）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/XFoKPr3YR-6F3m-aqBJu9w/zh-cn_image_0000002843858433.png?HW-CC-KV=V1&HW-CC-Date=20261225T101702Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2F1743950C9AD0EE6383A62ECDABEDF3D75862B8CBA7EF0B369DB86E47712DC)

## 世界坐标系与位姿示意

设备位姿一般在世界坐标系下进行表示。世界坐标系描述了真实物理空间中物体的绝对位置，其正方向如图2所示。

**图2** 世界坐标系示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/aNCcW1BXQJ28i6bptNDz-w/zh-cn_image_0000002843778453.png?HW-CC-KV=V1&HW-CC-Date=20261225T101702Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEF9FE10CADC85634C6A383120DBE2D516E79C11E01362B9B7121F4ACE740E45)

AR Engine会自动完成世界坐标系初始化。

在AR Engine中，设备位姿由一个7维向量描述，包括旋转量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/tLcSINjDQo6-7NxoQtAPBA/zh-cn_image_0000002815738662.png?HW-CC-KV=V1&HW-CC-Date=20261225T101702Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2C5A569BD99E16BE41DB2F0E280B07300388A375B0F7686E3677F61743FB122)和位移量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/6GYhNqWFQ0umejJTp1EELg/zh-cn_image_0000002815578692.png?HW-CC-KV=V1&HW-CC-Date=20261225T101702Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4EFE7D2DC47533B56C0645D1FCF9E22CED05670CF4489E49AFC4E204C15BECB)。其中旋转量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/roEkHM0oTEK56y8wIu1toA/zh-cn_image_0000002843858435.png?HW-CC-KV=V1&HW-CC-Date=20261225T101702Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E20E9367D94C9DB765D1EA0155E5C5701F927834BEE47F68D6C29733D916DE1)是一组四元数，描述了设备相对于坐标原点的旋转状态；位移量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/FeVXiRFAR0WvYprNeC7r-g/zh-cn_image_0000002843778455.png?HW-CC-KV=V1&HW-CC-Date=20261225T101702Z&HW-CC-Expire=31536000000&HW-CC-Sign=8946C7C992F69DCE5A616FEE86A73D4B4098292D4189D417665E63E026922FFF)是一组三维向量，描述了设备相对于坐标原点的平移状态，如下图所示。

**图3** 设备位姿的旋转和平移变化示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/_Tz4ZcuqQJqsfmBmw579OQ/zh-cn_image_0000002815738664.png?HW-CC-KV=V1&HW-CC-Date=20261225T101702Z&HW-CC-Expire=31536000000&HW-CC-Sign=291D5B49C35D5D97E3185E4BC336A995674C215CC10B2C5B89B7787FD84908E2)

通过旋转分量和平移分量，可以描述设备在空间中任意时刻的位姿状态。

