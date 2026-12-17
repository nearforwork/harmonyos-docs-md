# 动态内存峰值占用

## 规则详情

应用/元服务完成操作后，各类应用在后台的内存占用峰值应≤1300MB；应用完成操作后切换到后台，静置3min以后采集内存占用。

## 检测逻辑

1. 执行hdc shell。
2. 执行hidumper --mem <进程pid>命令，获取如图Pss字段。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/ufdosbxNR62USPooS-tsxw/zh-cn_image_0000002792863758.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=D13B84F91C0E473A7FE16EF4E13D0D80F927D2AA7F35A7C640B905AFBC69A3C1)

## 计算逻辑

执行多轮测试，取最大Pss值为内存占用峰值，内存占用须小于1300MB。

