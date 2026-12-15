# 命中检测介绍

AR Engine通过命中检测（Hit Testing）技术，将终端设备屏幕上的兴趣点映射为现实环境中的兴趣点。命中检测以现实环境中的兴趣点为源，发出一条射线连接到摄像头所在位置，返回射线与平面、稀疏点云、Mesh的交点。

用户可以在平面上放置虚拟物体，实现虚拟和现实的融合。

通过命中检测能力，用户可以点击终端设备屏幕，在现实世界中放置虚拟物体，用于虚拟家具试用等，实现虚拟与现实世界融合。

**图1** 命中检测示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/dnYkEttrScucOQF8QaKleA/zh-cn_image_0000002834385785.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T061716Z&HW-CC-Expire=31536000000&HW-CC-Sign=B17E7272901C767FA5A2DBA04D774F92FAD6551F795412A2C2B8D6410E351938)

