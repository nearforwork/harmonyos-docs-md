# CPU trace

CPU trace展示CPU调度、频点、进程线程时间片、绘帧、perf等数据的性能功耗，展示方式为泳道图，支持图形用户界面GUI操作、分析数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/KRvfcV1FRqe3Xm6TkGYhHQ/zh-cn_image_0000002348453936.png?HW-CC-KV=V1&HW-CC-Date=20261211T004031Z&HW-CC-Expire=31536000000&HW-CC-Sign=33E60C17AF3B071B58350C8AAC3A1CE564E547434E316016E6FA8F3FF0846E11)

## CPU使用情况

* 点击查看任一核心CPU上运行的总进程数，包括进程名和进程ID，也可以查看任一进程下的总线程数，包括线程名和线程ID。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/49iLdmYRRxGdCoI7fLLM6w/zh-cn_image_0000002382054649.png?HW-CC-KV=V1&HW-CC-Date=20261211T004031Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3925A23067240C58A37F8C59EE9165A19750AAEB9E2B14EE0D0AFA2FE238C2F)

* 框选查看多个核心CPU的统计数据。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/PU_RnlrgSkKTUb9n_ffhtA/zh-cn_image_0000002382054661.png?HW-CC-KV=V1&HW-CC-Date=20261211T004031Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FC8D2A7715CBEFA2C20DE3DEF9E721B8BD257E37C9AC15ACBCF79A81F31F0C8)

## CPU频率信息

* 点击查看任一核心CPU的频率信息。若CPU进程长时间运行在低频的状态，建议优化。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/9wt087MxRh-KALruL3TqmA/zh-cn_image_0000002382174349.png?HW-CC-KV=V1&HW-CC-Date=20261211T004031Z&HW-CC-Expire=31536000000&HW-CC-Sign=88429E4A88DF1BAE785F9D384208E1641AF9227C1CDD8D5466ECB45D06801010)

* 框选查看多个核心CPU的频率。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/lF6nmHqhRyyQ62PuUblZ0w/zh-cn_image_0000002348294164.png?HW-CC-KV=V1&HW-CC-Date=20261211T004031Z&HW-CC-Expire=31536000000&HW-CC-Sign=69A08FBB862EB6B7A4683C8970147C652861E9FABC2CBEE0977FC4601BEF09F7)

## CPU工作状态

CPU的工作状态主要有"0"、"1"、"2"、"3"。"0"表示"工作中"；"1"、"2"、"3"表示"不在工作状态"，且数值越大代表CPU睡眠程度越深，功耗也越低。

* 查看任一核心CPU的idle状态信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/I9czYtDdQVmRTPq5oNsdKw/zh-cn_image_0000002348294160.png?HW-CC-KV=V1&HW-CC-Date=20261211T004031Z&HW-CC-Expire=31536000000&HW-CC-Sign=60C8153EDCCDADE0DB689B4DBF0693DC957A24BB1F79D098F8AF6372B0D38162)

* 框选多个CPU的idle状态。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/iE3Dv-dnQo6uyXC3l007Mw/zh-cn_image_0000002348294156.png?HW-CC-KV=V1&HW-CC-Date=20261211T004031Z&HW-CC-Expire=31536000000&HW-CC-Sign=3808BC72276FFC6D937602D131FF9311FEFC18D82D9F78435EDF98DCAF3B200E)

## Hiperf数据

Hiperf性能数据体现了进程的函数调用情况，在测试过程中测试工具会每隔一段时间去访问CPU的运行栈。您可以框选查看Hiperf数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/bQaCxNrHTuuuMs6k9xk97A/zh-cn_image_0000002348453940.png?HW-CC-KV=V1&HW-CC-Date=20261211T004031Z&HW-CC-Expire=31536000000&HW-CC-Sign=B22571BCDFBB4D5DBD5C446A46899315EF8B94601153AB32DFE6ACED064551FC)

您也可以切换到火焰图进行可视化观察。观察调用函数的运行时长，若函数的实际运行时长偏离预估时长，建议优化。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/uITrxUooSueyoDICS5OLNQ/zh-cn_image_0000002348453944.gif?HW-CC-KV=V1&HW-CC-Date=20261211T004031Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F6DF4C685CDBFB27599FADB70E297B9643F1D616A2BEFA2833D1D27367AD53D)

