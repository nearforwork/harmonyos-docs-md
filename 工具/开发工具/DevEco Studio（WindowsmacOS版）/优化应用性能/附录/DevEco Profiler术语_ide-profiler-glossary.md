# DevEco Profiler术语

## 异步栈缝合

在异步回栈时，可单击工具控制栏中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/xfedWLJJTBCoatalvqa4gw/zh-cn_image_0000002792863540.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=270CDDFF07755D81BCE37B5A55D699699D2FF7DA1D31C688B15195AA71DF2A79 "单击放大")按钮，配置异步栈嵌套层数和异步回栈层数。

如下图中的start_malloc_xxx_work异步调用malloc_xxx_work，当开关未开启时，仅能回malloc_xxx_work栈帧；当开关开启后，支持回malloc_xxx_work栈帧和start_malloc_xxx_work栈帧。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/aKs5DFqATt-je1cUca2yKQ/zh-cn_image_0000002821743447.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=65598BF303AFD3854903E36944198A5B714AC104A533F856B2E6E4299F9F1B1E "单击放大")

