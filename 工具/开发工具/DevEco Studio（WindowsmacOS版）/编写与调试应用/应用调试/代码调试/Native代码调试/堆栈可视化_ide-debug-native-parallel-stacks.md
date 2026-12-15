# 堆栈可视化

在native调试窗口中，点击**Layout Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/XLMHgmkLQmeEx0HFcUh3iw/zh-cn_image_0000002821823051.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=05EBD958C976A547237DCB06D6CD83D065D8FC6CF15B6905988A1E728F3CC4F0)，勾选**Parallel Stacks**，打开并行栈视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/RtQtQ7jySOKeJ7a2tEgfrQ/zh-cn_image_0000002821743049.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=648AD6E57458670E3652C58983B88DBA46280C1657CF0079B7D7E333D4D94BC6)

在程序停下时，并行栈视图可以同时展示多个线程的调用栈信息，合并重复调用栈，帮助您更好地理解程序的并发执行情况，以及发现潜在的多线程问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/X7DJ_RLMQSaTT3YmniNpJw/zh-cn_image_0000002821823047.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=20834F9C5515244FF3EEFEF2209896AE38D3D163B5B43A3980277D72FC9D7D21)

## 调用栈跳转

您可以在视图上对某一个调用栈双击来跳转到对应堆栈，Frames页签中会随之跳转，此时可以查看该堆栈的变量等信息。

## 线程信息查看

在多个线程合并的位置处悬停鼠标，可以显示这些线程的具体信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/eSsk8SlaQNaK2mO8zNgTaQ/zh-cn_image_0000002793023100.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE4FCC112F803CF9F9BC492E3E628A52C0637112AB337B40F248FE9395459A47)

