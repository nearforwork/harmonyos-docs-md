# 控制后台进程CPU使用率

CPU使用率表示进程在CPU上的运行时间占总时间的百分比，计算公式为：CPU使用率 = 运行时间 / 总时间。单核CPU使用率的最大值为100%，多核CPU使用率的最大值为核数乘以100%。例如，8核CPU使用率的最大值为800%。

系统将进程的任务调度到多个CPU核上，进程在所有核上运行的时间总和与总时间的比值即为该进程的CPU使用率。例如，1秒内进程在所有核上运行的总时间为1.1秒，则该进程的CPU使用率为110%。

## 约束

后台进程在10分钟内的单核CPU使用率不得超过80%。

短时任务后台进程CPU使用率约束：后台进程任务期间单核CPU使用率不得高于80%。

## 调测验证

1. 连接设备，打开命令行窗口，输入hdc shell进入设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/JYzyfK2cTwS2VujwDKp76w/zh-cn_image_0000002800942282.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=9571947E8F5A5DCE9D036E3ACD48E95D84ABF3ABB30B46E126ED400030D9F245)
2. 输入ps -ef | grep bundleName，查询应用使用率的进程号。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/zdXH5W-SRtOj9wVdSxfiVA/zh-cn_image_0000002800782354.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F3CE27645B5E896B577B9508B30D5C98BC0EDCA57BF141B478FFC6405DC0128)
3. 输入：top -p xxx，查看对应进程的使用率。查询结果中，CPU列显示进程的实时使用率。其中，xxx是进程ID(PID)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/2FYZQ1iYR6Su1MlSCPZhyA/zh-cn_image_0000002829342213.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B19CD566BD7B9E19DC433B002FE12A919CBBF35F0407C10CEA6BC3F0893B5D5)

