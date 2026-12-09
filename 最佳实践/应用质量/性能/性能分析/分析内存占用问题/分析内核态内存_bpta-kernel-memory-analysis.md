# 分析内核态内存

**DevEco 工具堆内存抓栈功能说明**

DevEco Studio Profiler插件Allocation模板可以帮助用户分析堆内存分配、释放的信息，memory mapping信息，调用栈信息。

## 操作步骤

1. 打开IDE后，选择Profiler。

2. 点击Allocation选项。

3. 点击Create Session创建录制会话。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/sBHl5Kb9T9C8b73vWgb9-w/zh-cn_image_0000002829343329.png?HW-CC-KV=V1&HW-CC-Date=20261209T031630Z&HW-CC-Expire=31536000000&HW-CC-Sign=0353B6C84D8C7D5471B52687EE3B4C2143E4CF64A575748F6C13A492BE6987C5)
4. 在筛选中勾选Memory。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/bz2LIvGJTb61zl0OpLjHYw/zh-cn_image_0000002829303281.png?HW-CC-KV=V1&HW-CC-Date=20261209T031630Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A7E84384C7285D798BE0C0645A0BB6492F7939144BC75D5261D6415C41FFA75)
5. 点击按钮开始抓栈。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/FJnoKyNHR6-E9Z8TIAXXAQ/zh-cn_image_0000002800943400.png?HW-CC-KV=V1&HW-CC-Date=20261209T031630Z&HW-CC-Expire=31536000000&HW-CC-Sign=9739AAE0AD94EBEBFDA02FED1B82983892B50B26AB868F79449CE281854841CA)
6. 录制完成后点击录制的结果，分析Memory中各内存的增长趋势。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/XmDtTyu7S4SJUMa5a_xatA/zh-cn_image_0000002800783472.png?HW-CC-KV=V1&HW-CC-Date=20261209T031630Z&HW-CC-Expire=31536000000&HW-CC-Sign=14324103E06A1EB19B466F03FA2432C836F1EFF4B91C4D2BFF1FC273AE77376F)

## 内存类型说明

* FilePage Other：应用使用的ashmem（Anonymous Shared Memory，匿名共享内存）；

* GL：应用使用的GPU内存；

* Graph：应用使用的ION（内核内存管理器）内存。

如果这类内存发生增长，往往会导致卡死、花屏等较严重的问题，遇到这类问题，需要尽快修复，具体分析方法见[内存泄漏分析方法](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-leak-way#section728319329442)中的ashmem、ION内存泄漏分析方法。

