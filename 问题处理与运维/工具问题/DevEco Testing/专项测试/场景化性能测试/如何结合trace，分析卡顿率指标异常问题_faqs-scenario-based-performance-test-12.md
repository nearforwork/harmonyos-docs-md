# 如何结合trace，分析卡顿率指标异常问题

下载并打开trace后，通过上报的Present ID字段搜索，可快速定位问题点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/jsw03qDjSG6gjGk-WvmKPg/zh-cn_image_0000002624638878.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=A46BE12110A089A7AB69A10A6BC915E38EED5317E36CCA22F9FC55ECA223AE65 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/l6P2agLKQgCGdU8hGrLqBg/zh-cn_image_0000002654838299.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=F63C86679FF848AB7204716C8CAB22DE091525DE9D7C06B9D1B0090D993E2B99 "点击放大")

上图中，99009这一帧在屏幕上持续了33ms，超出应持续的16.6ms，被统计为丢1帧。

