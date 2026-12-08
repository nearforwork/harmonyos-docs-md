# 后台CPU占用峰值

## 规则详情

应用/元服务后台CPU占用峰值：应用/元服务切换到后台等待3min后，开始采集3min内CPU Load < 5%。

## 检测逻辑

1. 执行hdc shell。
2. 执行hidumper --cpuusage <进程pid>命令，获取总的CPU使用率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/jP2Qa2fNS7GZr_fIdzZl4w/zh-cn_image_0000002793023214.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFA02D2E1597D9A091B6C850B01D058ACDDFDBC867E11AED3B47D7C43C5EFF55)

## 计算逻辑

执行多轮测试，取最大值为CPU占用峰值，CPU占用率须小于5%。

