# 概述

从5.1.0(18)版本开始，新增支持系统送显模式。

系统送显模式是相较于游戏送显模式，能减少开发者集成复杂度的方案。在游戏送显模式下，系统完成预测后需要游戏应用主动调用图形API来完成预测帧的送显。 系统送显模式下游戏虽仍需要触发插帧任务，但不再需要负责预测帧送显，系统会完成送显。当前系统送显模式仅支持内插模式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/CPG4fTVlQB6r_WXN0ZsM-Q/zh-cn_image_0000002797992516.png?HW-CC-KV=V1&HW-CC-Date=20261130T072726Z&HW-CC-Expire=31536000000&HW-CC-Sign=87045B73D0E9309278842F9CBBEFA2DD8B52DE3498ABA466ECA3DECDEE9A9BBA)

