# DevEco Profiler术语

## 异步栈缝合

在异步回栈时，可单击工具控制栏中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/pIZh_OTqS3yVV0Zk41dnzA/zh-cn_image_0000002792863540.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B8F483160C76D059F2F8453FC4B91D0B2467B8F8366ED0EF4A7CCD3C3DD590E "单击放大")按钮，配置异步栈嵌套层数和异步回栈层数。

如下图中的start_malloc_xxx_work异步调用malloc_xxx_work，当开关未开启时，仅能回malloc_xxx_work栈帧；当开关开启后，支持回malloc_xxx_work栈帧和start_malloc_xxx_work栈帧。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/RO1Srfz_RhqMYoR4V0Ozpw/zh-cn_image_0000002821743447.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=812ECA3EA6C0FA72DEFE068D7EDABDA020720FC2F25ED021E6CF1611B07E4A4A "单击放大")

