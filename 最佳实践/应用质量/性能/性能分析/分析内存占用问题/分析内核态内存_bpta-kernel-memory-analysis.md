# 分析内核态内存

**DevEco 工具堆内存抓栈功能说明**

DevEco Studio Profiler插件Allocation模板可以帮助用户分析堆内存分配、释放的信息，memory mapping信息，调用栈信息。

## 操作步骤

1. 打开IDE后，选择Profiler。

2. 点击Allocation选项。

3. 点击Create Session创建录制会话。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/CmD82QetSy21s3ToxzVC8g/en-us_image_0000003600201560.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB0935C6272D2873B4C00A51678AF01173B6D3E24640F4D5232A7420B738625C)
4. 在筛选中勾选Memory。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/dc4_zaYmRIKESAb9lRRdfQ/en-us_image_0000003600082072.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=59258616EF5CC93C735A339ECEDD2DFC82809F27584BD32617E3FB9E69BD3848)
5. 点击按钮开始抓栈。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/eKHdHKBHRqiRq2cNdBHtjQ/en-us_image_0000003600142019.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=C37A0F0C57662F82CBAA762B894B13A9B5B3CBDE122CE62876E930F5BC8075C3)
6. 录制完成后点击录制的结果，分析Memory中各内存的增长趋势。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/AnNwll-iQuGuK13wffuoMw/en-us_image_0000003600201561.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=55D3F294DC10F02F25D6CFEF6D72CC210EF7D4CB8C6CFC649A2F3F912D9D4551)

## 内存类型说明

* FilePage Other：应用使用的ashmem（Anonymous Shared Memory，匿名共享内存）；

* GL：应用使用的GPU内存；

* Graph：应用使用的ION（内核内存管理器）内存。

如果这类内存发生增长，往往会导致卡死、花屏等较严重的问题，遇到这类问题，需要尽快修复，具体分析方法见[内存泄漏分析方法](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-leak-way#section728319329442)中的ashmem、ION内存泄漏分析方法。

