# 概述

超帧外插模式是利用相邻两个真实渲染帧进行超帧计算并生成未来一帧预测帧，即利用第N-1帧、第N帧真实帧预测第N+0.5帧预测帧，如下图所示。由于外插模式不改变渲染时间线和显示时间线的帧间顺序，因此不会导致响应时延的增加。但由于外插模式预测的是未来帧画面，当发生场景画面帧间差异大、相机或物体运动方向突变时，在预测帧的画面边缘和物体边缘容易出现拖影和模糊现象。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/3hCP5FDoTVuVDRXh01ohaw/zh-cn_image_0000002810524668.png?HW-CC-KV=V1&HW-CC-Date=20261217T121127Z&HW-CC-Expire=31536000000&HW-CC-Sign=211BA6027F75BE2E4F068E544D2CCD37D74B4E56331687F2D09B45DA5453C144)

