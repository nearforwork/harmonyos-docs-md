# 概述

从5.1.0(18)版本开始，新增支持系统送显模式。

系统送显模式是相较于游戏送显模式，能减少开发者集成复杂度的方案。在游戏送显模式下，系统完成预测后需要游戏应用主动调用图形API来完成预测帧的送显。 系统送显模式下游戏虽仍需要触发插帧任务，但不再需要负责预测帧送显，系统会完成送显。当前系统送显模式仅支持内插模式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/RP4cEwI7Tv6Lle6PbA7V-w/zh-cn_image_0000002806146134.png?HW-CC-KV=V1&HW-CC-Date=20261215T061717Z&HW-CC-Expire=31536000000&HW-CC-Sign=5ACA77BBC387BB321058FB58D12DFF34957BFD4ACCE5EA67CCC7BD476C18AC7F)

