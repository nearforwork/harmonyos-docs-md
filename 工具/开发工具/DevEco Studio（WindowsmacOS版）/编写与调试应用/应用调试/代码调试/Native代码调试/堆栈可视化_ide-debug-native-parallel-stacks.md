# 堆栈可视化

在native调试窗口中，点击**Layout Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/VTHMO08ITUWuc22o6LC2nw/zh-cn_image_0000002821823051.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BBBC1A7DB151A0A5A49C4D631AE8C28FC641D021585CE61FA0DA4518B282711)，勾选**Parallel Stacks**，打开并行栈视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/-d4MmJKiSfOszr0bClg0vA/zh-cn_image_0000002821743049.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5EF7DEFADB171C02CB6C581843162955830EB6FD3B4EB30F9DD3192FBA6FAEC)

在程序停下时，并行栈视图可以同时展示多个线程的调用栈信息，合并重复调用栈，帮助您更好地理解程序的并发执行情况，以及发现潜在的多线程问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/uxd6BOOzTOO2l4F9QaYuXA/zh-cn_image_0000002821823047.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=2881B443E520BFA65372B60FB764FA225E22D7E8A6A3ABB3E1029BC7C8526AF0)

## 调用栈跳转

您可以在视图上对某一个调用栈双击来跳转到对应堆栈，Frames页签中会随之跳转，此时可以查看该堆栈的变量等信息。

## 线程信息查看

在多个线程合并的位置处悬停鼠标，可以显示这些线程的具体信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/Ym4R04LFSqiOfyNRNq_VMA/zh-cn_image_0000002793023100.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=29FBB1984B123678FEF96902487A333F1AE44BB62CFCE4BFE0B7AC2B18386920)

