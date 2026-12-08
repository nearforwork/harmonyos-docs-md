# 堆栈可视化

在native调试窗口中，点击**Layout Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/4BijICVPT1SAP8z1NrixAw/zh-cn_image_0000002821823051.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCFEC7A896C14E1D191E10BAEECFA59B9AA9A837ADA66A68EE0DB36A93B18CB7)，勾选**Parallel Stacks**，打开并行栈视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/Zxz3h0_aRZOyQi3oMfYl8Q/zh-cn_image_0000002821743049.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BEA4D1C62D0B4F262BF9011EE83382631BD7A6FB817436D2376FF55146CC66C)

在程序停下时，并行栈视图可以同时展示多个线程的调用栈信息，合并重复调用栈，帮助您更好地理解程序的并发执行情况，以及发现潜在的多线程问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/T3U_cIW6SuiCJM7OjSjCZQ/zh-cn_image_0000002821823047.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=586573BACA26BAF5254F2F85D484E8618EA5A3C34B7EDC3817E144B2002C682F)

## 调用栈跳转

您可以在视图上对某一个调用栈双击来跳转到对应堆栈，Frames页签中会随之跳转，此时可以查看该堆栈的变量等信息。

## 线程信息查看

在多个线程合并的位置处悬停鼠标，可以显示这些线程的具体信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/u2AdGF-CRLKhsRRRiewyVA/zh-cn_image_0000002793023100.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D3C9F1E10F7E1A2B4F266CDA254D598033D7AAAB1370A74DCB87AA4449E381B)

