# 控制后台进程CPU使用率

CPU使用率表示进程在CPU上的运行时间占总时间的百分比，计算公式为：CPU使用率 = 运行时间 / 总时间。单核CPU使用率的最大值为100%，多核CPU使用率的最大值为核数乘以100%。例如，8核CPU使用率的最大值为800%。

系统将进程的任务调度到多个CPU核上，进程在所有核上运行的时间总和与总时间的比值即为该进程的CPU使用率。例如，1秒内进程在所有核上运行的总时间为1.1秒，则该进程的CPU使用率为110%。

## 约束

后台进程在10分钟内的单核CPU使用率不得超过80%。

短时任务后台进程CPU使用率约束：后台进程任务期间单核CPU使用率不得高于80%。

## 调测验证

1. 连接设备，打开命令行窗口，输入hdc shell进入设备。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/dFqcz4k7Qwu8LdD7QRIa6Q/zh-cn_image_0000002229450601.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0DF9AB31D3C18DB4796750B60E63F94D9A29AB2CF0368EF308157DF40468FAA "点击放大")

2. 输入ps -ef | grep bundleName，查询应用使用率的进程号。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/3q18j1a9T6aQ54oTEi_22Q/zh-cn_image_0000002229336117.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=69BE4891FDEB341DC504E6864C639D73DA1E7C212E055AEE2A5A2489C3FD9025 "点击放大")

3. 输入：top -p xxx，查看对应进程的使用率。查询结果中，CPU列显示进程的实时使用率。其中，xxx是进程ID(PID)。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/QGSBs2brReuC3dCbk64FuQ/zh-cn_image_0000002194010320.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D17DEAC429747B7940A1FDC4D6F69ED1C7548D7210CB4F06D3B5343EF278507 "点击放大")

