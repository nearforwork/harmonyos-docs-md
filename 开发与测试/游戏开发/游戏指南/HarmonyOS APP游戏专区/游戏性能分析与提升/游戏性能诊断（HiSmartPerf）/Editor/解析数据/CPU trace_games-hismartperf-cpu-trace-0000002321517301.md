# CPU trace

CPU trace展示CPU调度、频点、进程线程时间片、绘帧、perf等数据的性能功耗，展示方式为泳道图，支持图形用户界面GUI操作、分析数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/KRvfcV1FRqe3Xm6TkGYhHQ/zh-cn_image_0000002348453936.png?HW-CC-KV=V1&HW-CC-Date=20261214T084232Z&HW-CC-Expire=31536000000&HW-CC-Sign=48B1FA8CA0D4935BC8AE493E3987C3B7C3ABA968A777ABB40489FF90725A3730)

## CPU使用情况

* 点击查看任一核心CPU上运行的总进程数，包括进程名和进程ID，也可以查看任一进程下的总线程数，包括线程名和线程ID。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/49iLdmYRRxGdCoI7fLLM6w/zh-cn_image_0000002382054649.png?HW-CC-KV=V1&HW-CC-Date=20261214T084232Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4C373B699A1EE2B4F8924CDD880A4D1F04DFCFDA4D3E7E63D0AF0FF6BE71E6D)

* 框选查看多个核心CPU的统计数据。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/PU_RnlrgSkKTUb9n_ffhtA/zh-cn_image_0000002382054661.png?HW-CC-KV=V1&HW-CC-Date=20261214T084232Z&HW-CC-Expire=31536000000&HW-CC-Sign=70149B7FE7437F861B225DC982775803BADC424C1CBB4F88B91546563C7AE6FD)

## CPU频率信息

* 点击查看任一核心CPU的频率信息。若CPU进程长时间运行在低频的状态，建议优化。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/9wt087MxRh-KALruL3TqmA/zh-cn_image_0000002382174349.png?HW-CC-KV=V1&HW-CC-Date=20261214T084232Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6C9D940DC8A3DA839D20912085FDFEE9A18EA773E079E6EDA8C260F50455C90)

* 框选查看多个核心CPU的频率。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/lF6nmHqhRyyQ62PuUblZ0w/zh-cn_image_0000002348294164.png?HW-CC-KV=V1&HW-CC-Date=20261214T084232Z&HW-CC-Expire=31536000000&HW-CC-Sign=209E53D90E1721F2397CA2260AC0A77F5277C483B05E49404350FEE105BE1FCF)

## CPU工作状态

CPU的工作状态主要有"0"、"1"、"2"、"3"。"0"表示"工作中"；"1"、"2"、"3"表示"不在工作状态"，且数值越大代表CPU睡眠程度越深，功耗也越低。

* 查看任一核心CPU的idle状态信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/I9czYtDdQVmRTPq5oNsdKw/zh-cn_image_0000002348294160.png?HW-CC-KV=V1&HW-CC-Date=20261214T084232Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE89D308F6B0CFDC1AFBFFBD8523C18596D139A662FC96F740E1F5E11705B487)

* 框选多个CPU的idle状态。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/iE3Dv-dnQo6uyXC3l007Mw/zh-cn_image_0000002348294156.png?HW-CC-KV=V1&HW-CC-Date=20261214T084232Z&HW-CC-Expire=31536000000&HW-CC-Sign=F628337B878B985769B551B3998903D345390C9DC9B25149764FE2A17AD131A1)

## Hiperf数据

Hiperf性能数据体现了进程的函数调用情况，在测试过程中测试工具会每隔一段时间去访问CPU的运行栈。您可以框选查看Hiperf数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/bQaCxNrHTuuuMs6k9xk97A/zh-cn_image_0000002348453940.png?HW-CC-KV=V1&HW-CC-Date=20261214T084232Z&HW-CC-Expire=31536000000&HW-CC-Sign=39CC6B5EC81879FB0F1C8C283DB684420712E35ED258A0AA87067CF52122A767)

您也可以切换到火焰图进行可视化观察。观察调用函数的运行时长，若函数的实际运行时长偏离预估时长，建议优化。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/uITrxUooSueyoDICS5OLNQ/zh-cn_image_0000002348453944.gif?HW-CC-KV=V1&HW-CC-Date=20261214T084232Z&HW-CC-Expire=31536000000&HW-CC-Sign=39673D201E6CE37E257F6781201F45CF37FECF00B56E7235BA15C260A3E0D7C5)

