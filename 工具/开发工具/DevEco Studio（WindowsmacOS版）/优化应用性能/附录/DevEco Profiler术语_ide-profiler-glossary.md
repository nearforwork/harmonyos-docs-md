# DevEco Profiler术语

## 异步栈缝合

在异步回栈时，可单击工具控制栏中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/tjyYNHYmTaGMU_4ZymHUtw/zh-cn_image_0000002792863540.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD9324CB653B067BE72C88492626D23E9B67EBD92A2959B0BDFC109E70FDB7D1 "单击放大")按钮，配置异步栈嵌套层数和异步回栈层数。

如下图中的start_malloc_xxx_work异步调用malloc_xxx_work，当开关未开启时，仅能回malloc_xxx_work栈帧；当开关开启后，支持回malloc_xxx_work栈帧和start_malloc_xxx_work栈帧。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/bm3iivDVQ0-rnB9PlhW8xQ/zh-cn_image_0000002821743447.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=0946F3C26AADCDBED2341A21B8846E26EB7B475A35754F09159B841F5F2DACC4 "单击放大")

