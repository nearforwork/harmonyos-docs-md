# DevEco Profiler术语

## 异步栈缝合

在异步回栈时，可单击工具控制栏中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/GQDVQhflRGu9qOKOwc6h9w/zh-cn_image_0000002792863540.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C572F8BB366C6E6E8F64FFB020F40F42F0C23EB5BBF5C5007FEA41367A45DAB "点击放大")按钮，配置异步栈嵌套层数和异步回栈层数。

如下图中的start_malloc_xxx_work异步调用malloc_xxx_work，当开关未开启时，仅能回malloc_xxx_work栈帧；当开关开启后，支持回malloc_xxx_work栈帧和start_malloc_xxx_work栈帧。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/-vtQQaKQRdyfn-yZhEDYJw/zh-cn_image_0000002821743447.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=D99A74556B983DDFFD9B2230C5FFDCE35C5FE5781B25F273397A81F7EF1C4A03 "点击放大")

