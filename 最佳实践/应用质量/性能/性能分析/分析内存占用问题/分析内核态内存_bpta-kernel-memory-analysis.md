# 分析内核态内存

**DevEco 工具堆内存抓栈功能说明**

DevEco Studio Profiler插件Allocation模板可以帮助用户分析堆内存分配、释放的信息，memory mapping信息，调用栈信息。

## 操作步骤

1. 打开IDE后，选择Profiler。
2. 点击Allocation选项。
3. 点击Create Session创建录制会话。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/b3wwxt-bRgq-2t5yAcKDAw/zh-cn_image_0000002370565340.png?HW-CC-KV=V1&HW-CC-Date=20261130T080535Z&HW-CC-Expire=31536000000&HW-CC-Sign=1437E5CD17DA870BD71BD03B6DD0087FFEA21F045D82F89D3D85F31B2C138621 "点击放大")

4. 在筛选中勾选Memory。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/2RxKz0heQ5eXuMR3D39uNg/zh-cn_image_0000002404125005.png?HW-CC-KV=V1&HW-CC-Date=20261130T080535Z&HW-CC-Expire=31536000000&HW-CC-Sign=2265CA9CCC27F0FEEC79F2B28012A3EDF01EA8E811B5C5EBC4286FEE15BDA231)

5. 点击按钮开始抓栈。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/8s9XNFnBRTiD5TECbcXS2w/zh-cn_image_0000002370405452.png?HW-CC-KV=V1&HW-CC-Date=20261130T080535Z&HW-CC-Expire=31536000000&HW-CC-Sign=166C6C176163103F132C8CEF75BBCEE9C983B1C3D4EFCB13EF4BC0404BD3DC17)

6. 录制完成后点击录制的结果，分析Memory中各内存的增长趋势。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/RSxEq-P-SOKzDfEHOtNNBQ/zh-cn_image_0000002404045177.png?HW-CC-KV=V1&HW-CC-Date=20261130T080535Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB18E42E45C63D419A35447A7C1E4F8051B7B7338ADB3097A16213826FB3D8D1 "点击放大")

## 内存类型说明

* FilePage Other：应用使用的ashmem（Anonymous Shared Memory，匿名共享内存）；
* GL：应用使用的GPU内存；
* Graph：应用使用的ION（内核内存管理器）内存。

如果这类内存发生增长，往往会导致卡死、花屏等较严重的问题，遇到这类问题，需要尽快修复，具体分析方法见[内存泄漏分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-leak-way#section728319329442)中的ashmem、ION内存泄漏分析方法。

