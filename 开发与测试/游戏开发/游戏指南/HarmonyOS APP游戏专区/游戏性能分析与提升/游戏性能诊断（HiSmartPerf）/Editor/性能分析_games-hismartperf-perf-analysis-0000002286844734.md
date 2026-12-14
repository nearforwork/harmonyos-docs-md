# 性能分析

## CPU Counter统计

CPU Counter是CPU硬件内部的计数，其数据项可以用来监控和分析CPU的性能。您可以采集并查看CPU Counter统计数据。

1. 在主界面左侧选择"游戏性能分析 > CPU Counter统计"，进入CPU Counter统计页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/EH1Z9TL6Rtukgx7e2jF_Rw/zh-cn_image_0000002382055309.png?HW-CC-KV=V1&HW-CC-Date=20261214T084232Z&HW-CC-Expire=31536000000&HW-CC-Sign=17DC0CAECB0994511FA3AEA1846BF8E5416F7653FD178621A02E5D8E0F2E2323)

2. 填写需要采集的进程名称并设置采集时间。
3. 点击"开始测试"，进行采集。
4. 采集完成后界面如下，点击下方"点击跳转目录查看"可打开存放采集结果文件的本地文件夹。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/_BF8b5uWRKuJA2zAxPIr6A/zh-cn_image_0000002795815991.png?HW-CC-KV=V1&HW-CC-Date=20261214T084232Z&HW-CC-Expire=31536000000&HW-CC-Sign=147F5264F87A1D96551EDEBBA57127B71BF34743BBB36F985F2947F7C5C07068)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/978mVCihRsaBOe8v7L_iDQ/zh-cn_image_0000002382175013.png?HW-CC-KV=V1&HW-CC-Date=20261214T084232Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB1A3C24EA79A1FC93FD834B993002A78B1E2B3A579FBF3C5EA0418EF4B4FBDA)

## CPU trace

CPU trace展示CPU调度、频点、进程线程时间片、绘帧、perf等数据的性能功耗，展示方式为泳道图，支持图形用户界面GUI操作、分析数据。您可以单独采集并查看CPU trace数据，进行性能分析。

1. 在主界面左侧选择"游戏性能分析 > CPU Trace"，进入CPU Trace页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/L8PZ691sQCCnU03C88M50g/zh-cn_image_0000002348294816.png?HW-CC-KV=V1&HW-CC-Date=20261214T084232Z&HW-CC-Expire=31536000000&HW-CC-Sign=24F9E8303B58D007346FD08CF2F7F1F9488C841001987CDF626EF106D03489EB)

2. 填写测试文件名称、缓存容量、最大文件大小并自定义配置采集的数据项。
3. 点击"开始采集"，进行采集。
4. 采集完成后，点击查看本地记录，可打开本地文件夹查看trace文件。 说明
   > * 后缀为".trace"的文件，可以点击上方"打开trace工具"，在工具中查看trace页面。
   > * 后缀为".htrace"的文件，可以点击文件右侧"查看Trace"按钮直接查看trace页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/SY-dGkXoSJC0m3d43c58wQ/zh-cn_image_0000002795816061.png?HW-CC-KV=V1&HW-CC-Date=20261214T084232Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C7DEA8C348FC9684024AA8F36F73F9E6493AFC2409F99120CFD93AC030A9E91)

