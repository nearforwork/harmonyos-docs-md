# DevEco Profiler术语

## 异步栈缝合

在异步回栈时，可单击工具控制栏中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/kXggwU_gRBGgEuMZHImh6g/zh-cn_image_0000002792863540.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=A979BB50EF20D2A485FDEF56234397F36915ACF0ECA40FFFFB28CEB59D6B6846 "单击放大")按钮，配置异步栈嵌套层数和异步回栈层数。

如下图中的start_malloc_xxx_work异步调用malloc_xxx_work，当开关未开启时，仅能回malloc_xxx_work栈帧；当开关开启后，支持回malloc_xxx_work栈帧和start_malloc_xxx_work栈帧。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/VTcB_8PhQMmQRg-gk2XoBA/zh-cn_image_0000002821743447.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=11729E6BD64E42D5FC19C43BE7AAB5B6DABCDD41DED8CD0C975567639DBA6F5B "单击放大")

