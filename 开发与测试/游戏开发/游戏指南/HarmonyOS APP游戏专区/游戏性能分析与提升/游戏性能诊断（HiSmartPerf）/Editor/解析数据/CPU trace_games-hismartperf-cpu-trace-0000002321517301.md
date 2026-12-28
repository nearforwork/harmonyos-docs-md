# CPU trace

CPU trace展示CPU调度、频点、进程线程时间片、绘帧、perf等数据的性能功耗，展示方式为泳道图，支持图形用户界面GUI操作、分析数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/KRvfcV1FRqe3Xm6TkGYhHQ/zh-cn_image_0000002348453936.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=531436B501B049977CE46F095B33929AFC91881A46B4D30B096E8D3251BF19EA)

## CPU使用情况

* 点击查看任一核心CPU上运行的总进程数，包括进程名和进程ID，也可以查看任一进程下的总线程数，包括线程名和线程ID。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/49iLdmYRRxGdCoI7fLLM6w/zh-cn_image_0000002382054649.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EC79601A61F2450A990D85AD44520F19B53766E8A36946C7BF36DAC7AC51DCE)

* 框选查看多个核心CPU的统计数据。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/PU_RnlrgSkKTUb9n_ffhtA/zh-cn_image_0000002382054661.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=D23BF1FCEDC0D3EE281A073D2CB07D5A160FAB30D6C2390117B6FF5E6B76AD44)

## CPU频率信息

* 点击查看任一核心CPU的频率信息。若CPU进程长时间运行在低频的状态，建议优化。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/9wt087MxRh-KALruL3TqmA/zh-cn_image_0000002382174349.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EB5EC8F184FD0E09E20DBD329616B7119522F1560F4FD0A8C80457F987D1ED1)

* 框选查看多个核心CPU的频率。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/lF6nmHqhRyyQ62PuUblZ0w/zh-cn_image_0000002348294164.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC9F5DC0456B15D8B7F5127190A44B258BFC93D96DCEA122B213BA7DC45D334E)

## CPU工作状态

CPU的工作状态主要有"0"、"1"、"2"、"3"。"0"表示"工作中"；"1"、"2"、"3"表示"不在工作状态"，且数值越大代表CPU睡眠程度越深，功耗也越低。

* 查看任一核心CPU的idle状态信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/I9czYtDdQVmRTPq5oNsdKw/zh-cn_image_0000002348294160.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=599F9B6B55366A36B0DED7C0EE4B22383AAC3B1D27D3DD8A94EA5CEEAE5C81D7)

* 框选多个CPU的idle状态。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/iE3Dv-dnQo6uyXC3l007Mw/zh-cn_image_0000002348294156.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=A003D2047404D72F9BA359AF884042DA26B9FB2ACFB89B1831CBCFC248809F82)

## Hiperf数据

Hiperf性能数据体现了进程的函数调用情况，在测试过程中测试工具会每隔一段时间去访问CPU的运行栈。您可以框选查看Hiperf数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/bQaCxNrHTuuuMs6k9xk97A/zh-cn_image_0000002348453940.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CC245A32B30C3556A8FEEBE7FE9987217657923D352B009487B9E8861D37B6D)

您也可以切换到火焰图进行可视化观察。观察调用函数的运行时长，若函数的实际运行时长偏离预估时长，建议优化。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/uITrxUooSueyoDICS5OLNQ/zh-cn_image_0000002348453944.gif?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A00FDE4B62135A9D7814108CEDFAFA3CC74D75EF88ADABA726731EF2C2A22AD)

