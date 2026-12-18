# 分析内核态内存

**DevEco 工具堆内存抓栈功能说明**

DevEco Studio Profiler插件Allocation模板可以帮助用户分析堆内存分配、释放的信息，memory mapping信息，调用栈信息。

## 操作步骤

1. 打开IDE后，选择Profiler。

2. 点击Allocation选项。

3. 点击Create Session创建录制会话。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/lpPxZ9PMTZKfI3RMjODoSA/zh-cn_image_0000002838672541.png?HW-CC-KV=V1&HW-CC-Date=20261218T073835Z&HW-CC-Expire=31536000000&HW-CC-Sign=861DE5A6A425F5A50FEC56E02736525361B78E3A31225C6915DA411C6F6A8A2F)
4. 在筛选中勾选Memory。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/SgoiwJ8hTFaINOJDuCSnkA/zh-cn_image_0000002810552614.png?HW-CC-KV=V1&HW-CC-Date=20261218T073835Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFECA6A5C08D8E03816E96073C9D5BCCD7359906FFFB51408B00865C02EF0D08)
5. 点击按钮开始抓栈。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/lovX8s6JT_mCoL-gkpFbBg/zh-cn_image_0000002838672539.png?HW-CC-KV=V1&HW-CC-Date=20261218T073835Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD14EC20346F986F441114905B5998D87174068F6FE831E9A1C379111942FB09)
6. 录制完成后点击录制的结果，分析Memory中各内存的增长趋势。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/rgk1GNUPSvqFgDJxIn5GEQ/zh-cn_image_0000002810552612.png?HW-CC-KV=V1&HW-CC-Date=20261218T073835Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5D081ADD0D211ED1DCF8CB72990592A2D1F1D87007C5A90003C0A04863DCD29)

## 内存类型说明

* FilePage Other：应用使用的ashmem（Anonymous Shared Memory，匿名共享内存）；

* GL：应用使用的GPU内存；

* Graph：应用使用的ION（内核内存管理器）内存。

如果这类内存发生增长，往往会导致卡死、花屏等较严重的问题，遇到这类问题，需要尽快修复，具体分析方法见[内存泄漏分析方法](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-leak-way#section728319329442)中的ashmem、ION内存泄漏分析方法。

