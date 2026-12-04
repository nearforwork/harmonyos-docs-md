# 概述

超帧内插模式是利用相邻两个真实渲染帧进行超帧计算生成中间的预测帧，即利用第N-1帧和第N帧真实渲染帧预测第N-0.5帧预测帧，如下图所示。由于中间预测帧的像素点通常能在前后两帧中找到对应位置，因此内插模式的预测帧效果较外插模式更优。由于第N帧真实渲染帧需要等待第N-0.5帧预测帧生成并送显后才能最终送显，因此会新增1~2帧的响应时延。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/na1nI0awTiKm2UNqiHZzqg/zh-cn_image_0000002797992512.png?HW-CC-KV=V1&HW-CC-Date=20261130T072726Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAD0A158499D71F4F9A3301C529767C1548190C07C838B056A29C6FA8781361A)

