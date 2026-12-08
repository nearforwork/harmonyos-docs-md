# 分析内核态内存

**DevEco 工具堆内存抓栈功能说明**

DevEco Studio Profiler插件Allocation模板可以帮助用户分析堆内存分配、释放的信息，memory mapping信息，调用栈信息。

## 操作步骤

1. 打开IDE后，选择Profiler。

2. 点击Allocation选项。

3. 点击Create Session创建录制会话。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/sBHl5Kb9T9C8b73vWgb9-w/zh-cn_image_0000002829343329.png?HW-CC-KV=V1&HW-CC-Date=20261208T090630Z&HW-CC-Expire=31536000000&HW-CC-Sign=132DCE5D57DE1CF6642015E25E1A4FAEBD14DCCC8D74E439DC7D7ACC8EE488A8)
4. 在筛选中勾选Memory。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/bz2LIvGJTb61zl0OpLjHYw/zh-cn_image_0000002829303281.png?HW-CC-KV=V1&HW-CC-Date=20261208T090630Z&HW-CC-Expire=31536000000&HW-CC-Sign=944585A33F3DF75A63DA60089F66605641889FA7872313671A3AA132F17B0E13)
5. 点击按钮开始抓栈。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/FJnoKyNHR6-E9Z8TIAXXAQ/zh-cn_image_0000002800943400.png?HW-CC-KV=V1&HW-CC-Date=20261208T090630Z&HW-CC-Expire=31536000000&HW-CC-Sign=D852971DB7810066F8CE8BD94654650D8B1098A414960F78E1FBC578D751F3B2)
6. 录制完成后点击录制的结果，分析Memory中各内存的增长趋势。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/XmDtTyu7S4SJUMa5a_xatA/zh-cn_image_0000002800783472.png?HW-CC-KV=V1&HW-CC-Date=20261208T090630Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C2483C0B8EE441DE0CAF742B9B425C9E249F3E9E58549C1908E29969BC9E353)

## 内存类型说明

* FilePage Other：应用使用的ashmem（Anonymous Shared Memory，匿名共享内存）；

* GL：应用使用的GPU内存；

* Graph：应用使用的ION（内核内存管理器）内存。

如果这类内存发生增长，往往会导致卡死、花屏等较严重的问题，遇到这类问题，需要尽快修复，具体分析方法见[内存泄漏分析方法](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-leak-way#section728319329442)中的ashmem、ION内存泄漏分析方法。

