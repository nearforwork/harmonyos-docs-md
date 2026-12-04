# 堆栈可视化

在native调试窗口中，点击**Layout Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/qE05TQfCSK2Go8Pyzr6p5A/zh-cn_image_0000002821823051.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=C39BA20BDEAA54CA5BC90E40104FC3F13828F75D2F4516139BCC8BC6A3D80853)，勾选**Parallel Stacks**，打开并行栈视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/jAG6k2BmQ3ahwpvqJNZXrw/zh-cn_image_0000002821743049.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=01851DEF0340A964523A29CDE4A8153624F51D849BBCFB4CF4D7F2B6908A25E2)

在程序停下时，并行栈视图可以同时展示多个线程的调用栈信息，合并重复调用栈，帮助您更好地理解程序的并发执行情况，以及发现潜在的多线程问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/mfC3WmufSfGopmdfoPjjeA/zh-cn_image_0000002821823047.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE0BE5E10DA234D1C8D8B65A712F0CB857099B4D53264F3BB4DAFA969B2822FE)

## 调用栈跳转

您可以在视图上对某一个调用栈双击来跳转到对应堆栈，Frames页签中会随之跳转，此时可以查看该堆栈的变量等信息。

## 线程信息查看

在多个线程合并的位置处悬停鼠标，可以显示这些线程的具体信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/JqgTwAuFRs2VKGn2mEU0JQ/zh-cn_image_0000002793023100.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=55A45FD8A160A75C2A676309A9B90D709D676DB0615DB22A94B76F450212979B)

