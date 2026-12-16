# 分析内核态内存

**DevEco 工具堆内存抓栈功能说明**

DevEco Studio Profiler插件Allocation模板可以帮助用户分析堆内存分配、释放的信息，memory mapping信息，调用栈信息。

## 操作步骤

1. 打开IDE后，选择Profiler。

2. 点击Allocation选项。

3. 点击Create Session创建录制会话。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/emQZaqPXR46M5lHiSSg6ag/zh-cn_image_0000002835942419.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=00047E27E8614F030D91696BBA6874217E76D843AADCAF394A19A1B4EC392925)
4. 在筛选中勾选Memory。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/gePy70adQX6yrapMbQbNiQ/zh-cn_image_0000002807502426.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=03CCB6D826A79E4B147B3C1B6046657CC204394E17EBEC4E5DA621BF5C561AD1)
5. 点击按钮开始抓栈。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/rQ0HFLC2SFuL_yP5RRyFRw/zh-cn_image_0000002807782418.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=0870DB5BF9EA4A90EB19DF68D8DE6F55E86E7E88A29ACADF0B48BC27755A0417)
6. 录制完成后点击录制的结果，分析Memory中各内存的增长趋势。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/5MabTGC9R_OsnXddMC7tBA/zh-cn_image_0000002835662419.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AC532A1E1B1E6CC3158FEC599D164D548601C3D86429C1199A18C90A23A5787)

## 内存类型说明

* FilePage Other：应用使用的ashmem（Anonymous Shared Memory，匿名共享内存）；

* GL：应用使用的GPU内存；

* Graph：应用使用的ION（内核内存管理器）内存。

如果这类内存发生增长，往往会导致卡死、花屏等较严重的问题，遇到这类问题，需要尽快修复，具体分析方法见[内存泄漏分析方法](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-leak-way#section728319329442)中的ashmem、ION内存泄漏分析方法。

