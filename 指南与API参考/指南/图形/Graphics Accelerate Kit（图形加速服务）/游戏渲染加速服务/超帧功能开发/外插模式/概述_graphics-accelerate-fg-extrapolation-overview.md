# 概述

超帧外插模式是利用相邻两个真实渲染帧进行超帧计算并生成未来一帧预测帧，即利用第N-1帧、第N帧真实帧预测第N+0.5帧预测帧，如下图所示。由于外插模式不改变渲染时间线和显示时间线的帧间顺序，因此不会导致响应时延的增加。但由于外插模式预测的是未来帧画面，当发生场景画面帧间差异大、相机或物体运动方向突变时，在预测帧的画面边缘和物体边缘容易出现拖影和模糊现象。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/cbzpxMrzTfeAy45CaG7o0w/zh-cn_image_0000002801307874.png?HW-CC-KV=V1&HW-CC-Date=20261208T060750Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D0C5A565E460974272F43ED88448940A5910921F7F87995A6A6C948167FB6A0)

