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

开发者可以根据[基础日志分析方法](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-rssleak-fault-mode-overreview#基础日志分析方法)对维测日志中的轻量化smaps维测信息进行分析，如果类型为AnonPage other的内存最大，那么可以将当前遇到的RSS内存泄漏问题精确到匿名映射过大导致的内存泄漏问题。如果要进一步分析泄漏点，开发者可以参考[内存栈日志获取方法](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-rssleak-fault-mode-overreview#内存栈日志获取方法)获取内存栈日志后，将日志导入DevEco Studio，按照[内存栈日志分析方法](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-rssleak-fault-mode-overreview#内存栈日志分析方法)对调用栈进行分析并找到泄漏点。

### 开发态问题分析思路

如果应用发生了RSS内存泄漏，可以参考[开发态问题分析方法](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-rssleak-fault-mode-overreview#开发态问题分析方法)，结合场景复现并使用DevEco Studio中Profiler工具的Allocation功能定位匿名页内存泄漏问题。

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

* 参考[内存栈日志获取方法](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-rssleak-fault-mode-overreview#内存栈日志获取方法)获取内存调用栈后，可以按照[内存栈日志分析方法](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-rssleak-fault-mode-overreview#内存栈日志分析方法)进行下一步分析：

  * 打开DevEco Studio中的Profiler组件，单击下图①处导入获取的内存栈日志。
  * 单击选择All Anonymous VM下的VM:others泳道，如下图②处。
  * 单击③处Call Trees查看内存申请调用栈。
  * 单击④处选择Created & Existing，筛选申请并且未释放的内存及其调用栈。
  * 找到内存申请异常的内存及其调用栈，如下图⑤、⑥处框选的内容。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/A_TEs1X9TCOqvtmLpA4a7w/zh-cn_image_0000002807782896.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=18251ADF08D43EDC985EC6EEB3B226C7B253BDF7841F60F483EB9C6643256B6A)
* 分析内存栈指向的代码段，可以得出单次点击"mmap"按钮，会通过Native层MmapMemoryLeak()函数，申请一次超大匿名页内存且未释放：

  * ArkTS层函数如下图所示：响应按钮点击动作，调用Native层的MmapMemoryLeak()函数：

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/apZoaEL4RTOzOilUbVlSyA/zh-cn_image_0000002835662897.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=73A2F9A9AB762C9E3744D20B4FE84C954E7FD2C19456CE63E3233F1EED6D3762)
  * Native层函数实现如下图所示：每次执行都会通过mmap()创建匿名页内存，并且退出前未释放：

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/L8_gGitzTM64rPgvjmyM_A/zh-cn_image_0000002835942899.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BD740E2DB9E0F8928D8DBE9A29E9899F717A158F40D71CEE803D67A8ABCEEF0)

**开发态问题分析思路：**

对于开发态存在的问题，开发者大致能够推断出，当前出现RSS内存泄漏的测试场景，那么可以通过尝试复现此场景并使用DevEco Studio中Profiler工具的Allocation功能抓取内存异常增长的点，可以参考[基础内存：Allocation分析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-allocations)。

* 完成录制后，在下图①处Memory的options按钮中选择下图②处AnonPage Other复选框，观察下图③处AnonPage Other内存增长趋势，发现AnonPage Other内存的增长趋势最明显：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/lbIBtHybSG-kxinlUwnteQ/zh-cn_image_0000002807502906.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D45C22CEDE3E1F74E84CC1FDE43BDCEFEF1033EA598E972C205FB9FD71A57E7)
* 选择①处ALL Anonymous VM中的VM:others泳道如②处，单击③处Call Trees查看内存申请调用栈，单击④处筛选Created & Existing可以找到内存增长点的内存申请调用栈，内存申请调用栈如下图⑤、⑥处框中所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/AjeCakpmQFyLf1ezoVdy0g/zh-cn_image_0000002807782898.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=41189AF80B14A8777D2CFFF9E172F6351F2CCC7A391D84B2ABF2515ADD109819)
* 根据调用栈能够找到具体的代码行，通过分析代码功能，发现每次点击按钮"mmap"，ArkTS层会响应点击动作，并调用Native层的MmapMemoryLeak()函数去通过mmap申请500MB匿名页内存，连续点击多次按钮后，最终发生了RSS内存泄漏。

  * ArkTS层函数如下图所示，响应按钮点击动作，调用Native层的MmapMemoryLeak()函数：

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/KARGI_p2TeqlIPjMvy64oA/zh-cn_image_0000002835662897.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB374FC570514989CFFA4756F3588D3A02273E970B66B483B5542BB97497B6C4)
  * Native层函数实现如下图所示，每次执行都会通过mmap()创建匿名页内存，并且退出前未释放：

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/N_qy6qURT8ivmiZhTvZVsw/zh-cn_image_0000002835942899.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA37DE85F9F8B6B4764D6E9131259F9E75BD5CC059471A9EE8D6B389C16F9FD4)

### 预防建议

开发者需全面梳理代码执行流，涵盖异常跳转、循环迭代与异步信号上下文，严格保证mmap()与munmap()成对出现，杜绝内存泄漏。

