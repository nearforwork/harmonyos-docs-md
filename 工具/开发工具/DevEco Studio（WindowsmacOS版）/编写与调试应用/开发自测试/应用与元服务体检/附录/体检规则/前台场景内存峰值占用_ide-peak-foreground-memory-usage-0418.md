# 前台场景内存峰值占用

## 规则详情

应用/元服务前台场景峰值内存占用：应用在前台且亮屏使用过程的内存占用应≤1500MB。

## 检测逻辑

1. 执行hdc shell。
2. 执行hidumper --mem <进程pid>命令，获取如图Pss字段。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/swhhcMJpTJGcIDr-x6hDpQ/zh-cn_image_0000002810591034.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC727B6507263D6D3D1C6E556A0112CE508F514476C52B2E810137C166DBD494)

## 计算逻辑

执行多轮测试，取最大Pss值为占用峰值，内存占用小于1500MB。

