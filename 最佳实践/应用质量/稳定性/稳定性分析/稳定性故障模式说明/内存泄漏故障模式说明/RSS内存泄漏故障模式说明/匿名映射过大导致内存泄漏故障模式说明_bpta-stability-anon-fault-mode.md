# 匿名映射过大导致内存泄漏故障模式说明

## 概述

应用的匿名映射过大属于RSS内存泄漏的二级根因之一。本文旨在为开发者介绍匿名映射过大的可能根因，并结合案例为开发者介绍开发态与运维态的问题分析思路。

## 根因描述

匿名页内存：没有对应到磁盘上任何具体文件的内存页。

匿名页内存泄漏：应用进程通过mmap()等方式大量申请无文件后备的私有内存，导致物理内存占用过高。这类内存无法回收、不关联磁盘，常因泄漏或缓存膨胀引发内存紧张，挤占系统可用内存，可能会触发系统主动管控，造成应用前台闪退等体验影响。

此类问题，通常情况下，是因为应用使用mmap()申请了内存，但是未释放导致的泄漏问题。开发者可以通过prctl()方法直接在mmap()阶段绑定名字，便于开发者直接根据内存名进行初步问题定界。

prctl()方法使用示例如下：

```screen
prctl(PR_SET_VMA, PR_SET_VMA_ANON_NAME, addr, size, "MyDebugBuffer");
```

## 问题分析思路

### 运维态问题分析思路

开发者可以根据[基础日志分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-rssleak-fault-mode-overreview#section112542151112)对维测日志中的轻量化smaps维测信息进行分析，如果类型为AnonPage other的内存最大，那么可以将当前遇到的RSS内存泄漏问题精确到匿名映射过大导致的内存泄漏问题。如果要进一步分析泄漏点，开发者可以参考[内存栈日志获取方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-rssleak-fault-mode-overreview#section18531162841113)获取内存栈日志后，将日志导入DevEco Studio，按照[内存栈日志分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-rssleak-fault-mode-overreview#section94641340515)对调用栈进行分析并找到泄漏点。

### 开发态问题分析思路

如果应用发生了RSS内存泄漏，可以参考[开发态问题分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-rssleak-fault-mode-overreview#section1663214591559)，结合场景复现并使用DevEco Studio中Profiler工具的Allocation功能定位匿名页内存泄漏问题。

## 关键字

smaps维测关键字：LOGGER_MEMCHECK_SAMPLIFY_SMAPS_INFO。

## 案例分析

### 案例一：mmap()申请内存使用不合理

以下为负向案例，应用mmap()申请大量内存未及时释放会导致RSS内存泄漏，最终触发系统管控，出现前台闪退。本案例旨在指导开发者遇到匿名页内存泄漏时需要如何进行分析。

**运维态问题分析思路：**

* 通过订阅[资源泄漏事件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/resource-leak-events)，开发者可以在沙箱中接收到故障日志/data/storage/el2/log/resourcelimit/RESOURCE_OVERLIMIT_XXXX_XXX.log。
* 在故障日志中找到关键字LOGGER_MEMCHECK_SAMPLIFY_SMAPS_INFO，并读取数据如下：

  ```screen
  LOGGER_MEMCHECK_SAMPLIFY_SMAPS_INFO
  Size         Rss        Swap                Category      Counts    Name
          512           0          52       arkts-static heap           2    [anon:ArkTs Static Object Space]
          256           0         224       arkts-static heap           1    [anon:ArkTs Static Non Movable Space]
      8869848     4218636     2827804          AnonPage other          48    [anon]
      1778944        1080        1052             ark ts heap          29    [anon:ArkTS Heap]
          512          12           4             ark ts heap           2    [anon:ArkTS Heapread only space]
         3072        2376         192             ark ts heap          12    [anon:ArkTS Heapnon movable space]
          256          24          24             ark ts heap           1    [anon:ArkTS Heapshared non movable space]
          256          28          20             ark ts heap           1    [anon:ArkTS Heapshared read only space]
        40960           8       40472             ark ts heap           1    [anon:ArkTS Heapshared huge object space]
         5888        5144         584             ark ts heap          23    [anon:ArkTS Heapappspawn space]
         1792         460        1204             ark ts heap           7    [anon:ArkTS Heapsemi space]
          768         108         540             ark ts heap           3    [anon:ArkTS Heapshared old space]
         2560         228        1364             ark ts heap          10    [anon:ArkTS Heapshared appspawn space]
     33554432           0         120          AnonPage other           5    [anon:partition_alloc]
  ......
  ```

* 分析smaps维测，并按照Category列进行聚类，对每种类型的Rss列、Swap列求和，得到每种内存类型的申请总量，经过排序发现AnonPage other类型且Name为[anon]的内存总量最大：

  ```screen
     Size         Rss        Swap                Category      Counts    Name
  8869848     4218636     2827804          AnonPage other          48    [anon]
  ......
  ```

* 根据上述信息可初步定界当前RSS内存泄漏故障为其他类型匿名页内存申请过大。
* 参考[内存栈日志获取方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-rssleak-fault-mode-overreview#section18531162841113)获取内存调用栈后，可以按照[内存栈日志分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-rssleak-fault-mode-overreview#section94641340515)进行下一步分析：
  * 打开DevEco Studio中的Profiler组件，单击下图①处导入获取的内存栈日志。
  * 单击选择All Anonymous VM下的VM:others泳道，如下图②处。
  * 单击③处Call Trees查看内存申请调用栈。
  * 单击④处选择Created & Existing，筛选申请并且未释放的内存及其调用栈。
  * 找到内存申请异常的内存及其调用栈，如下图⑤、⑥处框选的内容。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/jn4L1nVBTDW-WjwVC02JJQ/zh-cn_image_0000002829085295.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=528CD302DBE8420725F2AC4EF81B37E05685AE229ED55E250C8A0A0B73488C7F "单击放大")
* 分析内存栈指向的代码段，可以得出单次点击"mmap"按钮，会通过Native层MmapMemoryLeak()函数，申请一次超大匿名页内存且未释放：
  * ArkTS层函数如下图所示：响应按钮点击动作，调用Native层的MmapMemoryLeak()函数： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/D9isx5m1QUK9j9VJEA-p4Q/zh-cn_image_0000002829205237.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=65574CC544AFE52061F6FDC9D8D1F4E1F8E3542954CFC629A4D1DAE60FF8D8DF "单击放大")

  * Native层函数实现如下图所示：每次执行都会通过mmap()创建匿名页内存，并且退出前未释放： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/3JsYGccITZamjUH3f0lX6A/zh-cn_image_0000002800525424.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=47509368F00FED44F3F747671AAA13F1FBFB1FD15DDE928F40FF8410E261100F)

**开发态问题分析思路：**

对于开发态存在的问题，开发者大致能够推断出，当前出现RSS内存泄漏的测试场景，那么可以通过尝试复现此场景并使用DevEco Studio中Profiler工具的Allocation功能抓取内存异常增长的点，可以参考[基础内存：Allocation分析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-allocations)。

* 完成录制后，在下图①处Memory的options按钮中选择下图②处AnonPage Other复选框，观察下图③处AnonPage Other内存增长趋势，发现AnonPage Other内存的增长趋势最明显： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/BUHUl92kQOWRsili6rrp0w/zh-cn_image_0000002800685378.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=C58059C17F24398516DE6162F6023B40BBC99F93A68A2697C6CD07CA6AE47D02 "单击放大")

* 选择①处ALL Anonymous VM中的VM:others泳道如②处，单击③处Call Trees查看内存申请调用栈，单击④处筛选Created & Existing可以找到内存增长点的内存申请调用栈，内存申请调用栈如下图⑤、⑥处框中所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/pkK_Z6ZuSEeuSb60qrLe_w/zh-cn_image_0000002800525428.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AA58730838E3F39C843DEE6262DDFA43F49CA846829C3D7EE9EDA0DD332539A "单击放大")

* 根据调用栈能够找到具体的代码行，通过分析代码功能，发现每次点击按钮"mmap"，ArkTS层会响应点击动作，并调用Native层的MmapMemoryLeak()函数去通过mmap申请500MB匿名页内存，连续点击多次按钮后，最终发生了RSS内存泄漏。
  * ArkTS层函数如下图所示，响应按钮点击动作，调用Native层的MmapMemoryLeak()函数： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/6cpJvGqYQ6ek7YGCVWsCFw/zh-cn_image_0000002800685376.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB1DF6987EEA64DEE21CDE3697D28BE8E9A7B53C6C72A4903E2F83240D014ACF "单击放大")

  * Native层函数实现如下图所示，每次执行都会通过mmap()创建匿名页内存，并且退出前未释放： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/O0J2OEn_RIGCssAh_Zn3hA/zh-cn_image_0000002829085297.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=91A699E0263BEDBDBA9E1B2BAA74320A3322EA37717D02DE7C684FB86B5CC96E "单击放大")

### 预防建议

开发者需全面梳理代码执行流，涵盖异常跳转、循环迭代与异步信号上下文，严格保证mmap()与munmap()成对出现，杜绝内存泄漏。

