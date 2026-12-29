# 堆栈可视化

在native调试窗口中，点击**Layout Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/mbYhtA4bTkiYrlGWiZ5N9A/zh-cn_image_0000002821823051.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B5F36BFDB1ED96D812E1A937AF8DFEE63E44179D4ABEC7449830D0F95A04A48)，勾选**Parallel Stacks**，打开并行栈视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/zw0ySN_XSI-jRwaBK62yTg/zh-cn_image_0000002821743049.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=297D40BD9203BA2AE1D34201FC4C651044BDF740373613A05AC804A3EBA07AB2)

在程序停下时，并行栈视图可以同时展示多个线程的调用栈信息，合并重复调用栈，帮助您更好地理解程序的并发执行情况，以及发现潜在的多线程问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/buupNgU_SVqFyHH9bhWurw/zh-cn_image_0000002821823047.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=631911521AE615925C456FCFD7A04C8AF39F08B0A41205A592DF4582E9C43C66)

## 调用栈跳转

您可以在视图上对某一个调用栈双击来跳转到对应堆栈，Frames页签中会随之跳转，此时可以查看该堆栈的变量等信息。

## 线程信息查看

在多个线程合并的位置处悬停鼠标，可以显示这些线程的具体信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/MLuwOkDQS1SKVS1dU8qwbQ/zh-cn_image_0000002793023100.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAA1ED95052E74D1D95B35C71FFC883F1D6BFD4D87BCD49A9F686C8C321ED982)

