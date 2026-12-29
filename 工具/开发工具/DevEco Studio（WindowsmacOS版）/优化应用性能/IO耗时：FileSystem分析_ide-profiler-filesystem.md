# IO耗时：FileSystem分析

## 功能介绍

应用在开发过程中，可能因为线程频繁切换、磁盘负载高等情况导致文件系统IO耗时问题。从26.0.0版本开始，DevEco Profiler新增FileSystem模板，可以结合应用逻辑IO和物理IO的读写耗时、整机（设备上所有应用）逻辑IO和物理IO的读写耗时等情况，定位IO耗时问题。

FileSystem模板支持的泳道包括：APP Name IO、File System IO、Callstack、Frame。本文介绍APP Name IO、File System IO泳道，其他泳道的详细信息请参考对应模板内容。

* Callstack泳道的介绍请参考[基础耗时：Time分析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-time)。
* Frame泳道的介绍请参考[Frame分析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-frame)。

> 说明
>
> * 任务分析前，需创建FileSystem分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/deep-recording)，或在[会话区](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-session)选择**Open File**，导入历史数据。
> * 仅应用触发逻辑IO读写时，Callstack泳道才会采集数据。

## 约束与限制

仅支持2in1设备。

## 查看应用IO耗时

APP Name IO泳道显示调测应用的逻辑读、逻辑写、物理读写的累计次数和字节数，具体统计项如下。默认显示所有的统计项，如需取消查看某项数据，可在APP Name IO泳道的右上角取消勾选。

* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/Uc9EooF3TbWQalaqDpbMIg/zh-cn_image_0000002821742793.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6B746A5FF8D3C3BFC705394CBA74D9B3242F3C9ADAC4ED0C5CFAC44F8149AF9)Logical Write Bytes：逻辑写的累计次数和字节数。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/HexThZmKSN2S88LW_4tlqQ/zh-cn_image_0000002821822787.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=01E024B6A78F75AB261BC5BC899D86552811A66BC294EB501EF4E6F58C43BA37)Logical Read Bytes：逻辑读的累计次数及字节数。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/9WFW9E79S46E4UgRh0UmHA/zh-cn_image_0000002821822781.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CBF9D272108430C3DB8AD0898D0290B44225A986575AF68B5AA0FCB939CCB01)Physical Write/Read Bytes：物理读写的累计次数和字节数。

框选**APP Name IO** 主泳道，通过**Statistics** 区域和**Details** 区域查看选定时间段内的统计数据。

* Statistics区域：以进程维度展示了选定时间段内IO的统计数据，包括进程信息、IO类型、累计次数、累计字节数、最小时延、最大时延、平均时延、平均方差时延。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/7AZyEYD3TIWOIfZLAKsopA/zh-cn_image_0000002792862882.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEFA3693E808581887CC8439050C83DAE012603319E7CAC6D23BF7DCF3625215 "单击放大")

* Details区域：展示详细的IO数据，包括开始时间、进程信息、线程信息、IO类型、单次时延、单次字节数。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/Laz_mkdSTX2HXI9-NJ_wVQ/zh-cn_image_0000002821742773.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=745B66F746338196EF45B4BA339EC51BDFFE9236B7A3065464DCD79698F80A05 "单击放大")

主泳道包括Logical Writes、Logical Reads、Physical Writes/Reads三条子泳道。Logical Writes展示应用逻辑写的详细数据，Logical Reads展示应用逻辑读的详细数据，Physical Writes/Reads用于展示应用物理读写的详细数据。通过点选子泳道中的条块或框选子泳道，查看特定的统计数据。

* 点选子泳道中的条块，**Slice Detail** 区域展示详情数据，包括IO的开始时间、所属进程、所属线程、类型、单次时延、单次字节数。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/FdP_UCRUQEOeY4zBahItkg/zh-cn_image_0000002793022844.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D1F9D2A2DE6612A21509EAC357633501BE334930C7C3271F9465DB6B5FF0D48 "单击放大")


* 框选子泳道，**Details** 详情区查看选定时间段内的详细数据，包括IO的开始时间、进程信息、线程信息、类型、单次时延、单次字节数。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/xjgMqRTiSge61q91--Wacg/zh-cn_image_0000002821742785.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BD4719E6C49722EB8337D99FAA10D66118441A620DECBC692E6A0A037BA59BB "单击放大")

## 查看整机IO耗时

File System IO泳道显示整机的逻辑读、逻辑写、物理读写累计次数和字节数，具体统计项如下。默认显示所有的统计项，如需取消查看某项数据，可在File System IO泳道的右上角取消勾选。

* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/W0l40x-mRbajyCtkd8GdhA/zh-cn_image_0000002821742789.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A1C1715B9BDB9DCF4C9C701E0CECE956ECEBD70BB2897BFE9DF8B02D417F84D)Logical Write Bytes：逻辑写的累计次数和字节数。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/7fSXnUZuSaKNTMvimhgV6Q/zh-cn_image_0000002821742795.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=973E2BB3572BAA76C99B720A0017242B83966C0E2F97E59AF53D2A585D4664C7)Logical Read Bytes：逻辑读的累计次数和字节数。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/-3EfGC6kTTie81ZYovBL_A/zh-cn_image_0000002792862876.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=A170368BD535511F2A0372872B9363AE2D75DCCA02CC3B0054599D1913B16C1A)Physical Write/Read Bytes：物理读写的累计次数和字节数。

主泳道包括Logical Writes、Logical Reads、Physical Writes/Reads三条子泳道。Logical Writes子泳道展示整机逻辑写的详细数据，Logical Reads子泳道展示整机逻辑读的详细数据，Physical Writes/Reads子泳道展示整机物理读写的详细数据。

框选File System IO主泳道或子泳道，**Statistics**区域以进程维度展示选定时间段内的IO统计数据，包括进程信息、IO类型、次数、字节数、最小时延、最大时延、平均时延、平均方差时延。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/2EsteI-DT3eiRU60atI98w/zh-cn_image_0000002821742779.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AA28D59C747598E265120825FDA788DBE1006DA4DFD21AE06612D9155153BF5 "单击放大")

单击主泳道或子泳道的Statistics区域中任意一行，右侧**More**区域中会显示详情数据，包括IO的开始时间、线程信息、单次时延、单次字节数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/kXdcOU8NQ9arWiOwlPnJOQ/zh-cn_image_0000002793022850.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=0119953C13332A41B6BCF8F661EA77E278570B47D961CC130B1E31F262FA9237 "单击放大")

点选子泳道中的条块，展示条块对应时间区域的整机IO聚合数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/DV4ioZFYRBiVbwqiWEKuKg/zh-cn_image_0000002821742777.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=E113A8BCBDE039A618D6D4AA7C82E1D4874D84D0A0CB634145973FA7C162CD69 "单击放大")

