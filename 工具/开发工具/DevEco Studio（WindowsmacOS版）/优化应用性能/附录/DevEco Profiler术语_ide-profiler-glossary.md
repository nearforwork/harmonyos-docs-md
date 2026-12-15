# DevEco Profiler术语

## 异步栈缝合

在异步回栈时，可单击工具控制栏中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/sbN1HymBTH2AbPKolxvbyw/zh-cn_image_0000002792863540.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=4564F1521BA17B962B222A25353F333F521DCA942F7004FEEA3F8E53327468CF "单击放大")按钮，配置异步栈嵌套层数和异步回栈层数。

如下图中的start_malloc_xxx_work异步调用malloc_xxx_work，当开关未开启时，仅能回malloc_xxx_work栈帧；当开关开启后，支持回malloc_xxx_work栈帧和start_malloc_xxx_work栈帧。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/-QeLAQqESWK6t9rqBkMhkA/zh-cn_image_0000002821743447.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=7936DC489162B0E7F9258938F5AB8770C846262934DB9C4958EFA8CDE333611B "单击放大")

