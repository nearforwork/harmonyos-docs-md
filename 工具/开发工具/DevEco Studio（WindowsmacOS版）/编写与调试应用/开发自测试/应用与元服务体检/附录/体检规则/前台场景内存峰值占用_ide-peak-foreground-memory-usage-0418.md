# 前台场景内存峰值占用

## 规则详情

应用/元服务前台场景峰值内存占用：应用在前台且亮屏使用过程的内存占用应≤1500MB。

## 检测逻辑

1. 执行hdc shell。
2. 执行hidumper --mem <进程pid>命令，获取如图Pss字段。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/JKD9dlckS3y4ANzbpRqkYA/zh-cn_image_0000002793022480.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0356B4AE99FADA42C073CA298D10EC971B0927F391A1AC570E9414E5C0CE5A5)

## 计算逻辑

执行多轮测试，取最大Pss值为占用峰值，内存占用小于1500MB。

