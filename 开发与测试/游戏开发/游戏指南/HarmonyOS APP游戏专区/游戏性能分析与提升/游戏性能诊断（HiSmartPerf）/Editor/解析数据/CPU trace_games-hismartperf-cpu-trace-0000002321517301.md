# CPU trace

CPU trace展示CPU调度、频点、进程线程时间片、绘帧、perf等数据的性能功耗，展示方式为泳道图，支持图形用户界面GUI操作、分析数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/KRvfcV1FRqe3Xm6TkGYhHQ/zh-cn_image_0000002348453936.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=6678A1295E1A4B89A8B0A647B0E433369138EFBFD94079352542CB8C9F2DF38E)

## CPU使用情况

* 点击查看任一核心CPU上运行的总进程数，包括进程名和进程ID，也可以查看任一进程下的总线程数，包括线程名和线程ID。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/49iLdmYRRxGdCoI7fLLM6w/zh-cn_image_0000002382054649.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=11C36ADDAE99B41A6FB93D4BB1200E43C567769C567CF3489B94AAFF4050397A)

* 框选查看多个核心CPU的统计数据。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/PU_RnlrgSkKTUb9n_ffhtA/zh-cn_image_0000002382054661.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=53E8ABB81EBDE50D7EE8B92E90B749372D1193A7C93DD60BC0B78F1F27D3FC2F)

## CPU频率信息

* 点击查看任一核心CPU的频率信息。若CPU进程长时间运行在低频的状态，建议优化。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/9wt087MxRh-KALruL3TqmA/zh-cn_image_0000002382174349.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E2B2BF3828B2F69E851B1B7129B2B0A9C7BEF036D4EA616CA4611C35A7B954A)

* 框选查看多个核心CPU的频率。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/lF6nmHqhRyyQ62PuUblZ0w/zh-cn_image_0000002348294164.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=11104CC1CAD5197307FF7F5B37EA66EFCEEE88D8550F09BF49850C3055A5FAB1)

## CPU工作状态

CPU的工作状态主要有"0"、"1"、"2"、"3"。"0"表示"工作中"；"1"、"2"、"3"表示"不在工作状态"，且数值越大代表CPU睡眠程度越深，功耗也越低。

* 查看任一核心CPU的idle状态信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/I9czYtDdQVmRTPq5oNsdKw/zh-cn_image_0000002348294160.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BED5A228B5FB5A233510CDA0C99A5F045EED5EEF102ABF1006AA82BC9780080)

* 框选多个CPU的idle状态。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/iE3Dv-dnQo6uyXC3l007Mw/zh-cn_image_0000002348294156.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A795A8FAD215C1A4A647E65C86639587B85E02B5D348321B0BEBAD28C2482DC)

## Hiperf数据

Hiperf性能数据体现了进程的函数调用情况，在测试过程中测试工具会每隔一段时间去访问CPU的运行栈。您可以框选查看Hiperf数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/bQaCxNrHTuuuMs6k9xk97A/zh-cn_image_0000002348453940.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=64AF78C0C136C799D9ECE22AE8FDACFF92B6FED8D88C0710CCF70C3ECCA8063F)

您也可以切换到火焰图进行可视化观察。观察调用函数的运行时长，若函数的实际运行时长偏离预估时长，建议优化。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/uITrxUooSueyoDICS5OLNQ/zh-cn_image_0000002348453944.gif?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=A486C5DAABF5091341612E0A601209530D0DA6AF9D25D4D52F29064651DAE3D6)

