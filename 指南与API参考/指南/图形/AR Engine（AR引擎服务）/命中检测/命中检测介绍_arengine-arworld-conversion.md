# 命中检测介绍

AR Engine通过命中检测（Hit Testing）技术，将终端设备屏幕上的兴趣点映射为现实环境中的兴趣点。命中检测以现实环境中的兴趣点为源，发出一条射线连接到摄像头所在位置，返回射线与平面、稀疏点云、Mesh的交点。

用户可以在平面上放置虚拟物体，实现虚拟和现实的融合。

通过命中检测能力，用户可以点击终端设备屏幕，在现实世界中放置虚拟物体，用于虚拟家具试用等，实现虚拟与现实世界融合。

**图1** 命中检测示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/UzUWHaiSRzeAcMg4xRKv-w/zh-cn_image_0000002810364568.jpg?HW-CC-KV=V1&HW-CC-Date=20261217T121126Z&HW-CC-Expire=31536000000&HW-CC-Sign=980F821BE4E561B6ED8031656E8B7F5AF2E86C38214288F22E1E9D26CE4A4C55)

