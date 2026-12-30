# 卡顿率指标是怎么定义的

卡顿率是指在一段动效区间内累计的丢帧时长，用于评估整个动效时段的画面流畅度。卡顿率的值是累计丢帧时长与动效时长的比值，单位为ms/s。

单帧丢帧时长等于实际上屏时间减去期望上屏时间。上屏时间可在trace图形子系统的present线程中查看，取泳道结束点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/myx3EGc7SSujhHG5TlJJeg/zh-cn_image_0000002624478980.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CBCDBDE337EC14B848DFC4AAD0B2960C20549BD21EDC32BD325CA1FC4DFEBBA "点击放大")

