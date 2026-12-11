# 性能分析

## CPU Counter统计

CPU Counter是CPU硬件内部的计数，其数据项可以用来监控和分析CPU的性能。您可以采集并查看CPU Counter统计数据。

1. 在主界面左侧选择"游戏性能分析 > CPU Counter统计"，进入CPU Counter统计页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/EH1Z9TL6Rtukgx7e2jF_Rw/zh-cn_image_0000002382055309.png?HW-CC-KV=V1&HW-CC-Date=20261211T004033Z&HW-CC-Expire=31536000000&HW-CC-Sign=81FAD70A7A757F204C5554B2D9E8648D6F05D763C7D633DE77218E0EAF89CC96)

2. 填写需要采集的进程名称并设置采集时间。
3. 点击"开始测试"，进行采集。
4. 采集完成后界面如下，点击下方"点击跳转目录查看"可打开存放采集结果文件的本地文件夹。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/_BF8b5uWRKuJA2zAxPIr6A/zh-cn_image_0000002795815991.png?HW-CC-KV=V1&HW-CC-Date=20261211T004033Z&HW-CC-Expire=31536000000&HW-CC-Sign=79D30DA7EEAB50E5D3FFF4AD01F2D5021EEBCC26ED2B2B5704C8972ACE217ED0)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/978mVCihRsaBOe8v7L_iDQ/zh-cn_image_0000002382175013.png?HW-CC-KV=V1&HW-CC-Date=20261211T004033Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4C726E428A60F7D97F86B86E3BE3ADF77D1B700F25C51D6F03B6CE61657F292)

## CPU trace

CPU trace展示CPU调度、频点、进程线程时间片、绘帧、perf等数据的性能功耗，展示方式为泳道图，支持图形用户界面GUI操作、分析数据。您可以单独采集并查看CPU trace数据，进行性能分析。

1. 在主界面左侧选择"游戏性能分析 > CPU Trace"，进入CPU Trace页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/L8PZ691sQCCnU03C88M50g/zh-cn_image_0000002348294816.png?HW-CC-KV=V1&HW-CC-Date=20261211T004033Z&HW-CC-Expire=31536000000&HW-CC-Sign=D635BD1C3D98C51E47E3E1437B67FF563DD4183E67C14EF7C8EB54C9F89910E0)

2. 填写测试文件名称、缓存容量、最大文件大小并自定义配置采集的数据项。
3. 点击"开始采集"，进行采集。
4. 采集完成后，点击查看本地记录，可打开本地文件夹查看trace文件。 说明
   > * 后缀为".trace"的文件，可以点击上方"打开trace工具"，在工具中查看trace页面。
   > * 后缀为".htrace"的文件，可以点击文件右侧"查看Trace"按钮直接查看trace页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/SY-dGkXoSJC0m3d43c58wQ/zh-cn_image_0000002795816061.png?HW-CC-KV=V1&HW-CC-Date=20261211T004033Z&HW-CC-Expire=31536000000&HW-CC-Sign=B95AEEE08110A8350DEBA6273B2DD34A8CECD41A7B7DCB8DFCA7C8E7F3E05F18)

