# 组合使用过大导致内存泄漏故障模式说明

## 概述

NativeHeap过大、匿名映射过大、文件映射过大等单类问题各自未必触发RSS泄漏管控。这些单类问题叠加累积后极易突破系统阈值，同样会引发RSS内存泄漏。本文聚焦于此类组合内存过大场景，为开发者提供分析方法与优化建议。

## 问题分析思路

### 运维态问题分析思路

开发者可以参考[基础日志分析方法](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-rssleak-fault-mode-overreview#基础日志分析方法)分析轻量化Smaps维测日志，将所有内存按照内存类别（Category）聚类并按照总内存占用排序，选取TOP3占用的内存类型作为本次问题分析的重点。结合[内存栈日志获取方法](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-rssleak-fault-mode-overreview#内存栈日志获取方法)获取到的内存栈日志后，还可以按照[内存栈日志分析方法](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-rssleak-fault-mode-overreview#内存栈日志分析方法)对调用栈进行分析并找到优化点。
> 说明
>
> 如果怀疑的内存类型为NativeHeap堆内存，还可以参考[运维态问题分析方法](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-rssleak-fault-mode-overreview#运维态问题分析方法)中提供的思路进行分析。

### 开发态问题分析思路

如果应用发生了RSS内存泄漏，参考[开发态问题分析方法](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-rssleak-fault-mode-overreview#开发态问题分析方法)找到占比TOP3的内存类型。然后根据[内存栈日志分析方法](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-rssleak-fault-mode-overreview#内存栈日志分析方法)分析录制后的内存调用栈，确定可疑内存泄漏点。

## 案例分析

为直观展示组合过大导致内存泄漏的问题定位方法，下文结合NativeHeap与匿名映射组合过大导致内存泄漏的负向案例介绍了开发态与运维态下的问题分析过程。

### 案例：NativeHeap与匿名映射组合过大导致内存泄漏

此负向案例为应用NativeHeap内存过大与匿名映射组合过大，系统检测到应用发生RSS内存泄漏后在前台管控此应用，最终造成应用闪退故障。

**运维态分析思路**

* 通过订阅[资源泄漏事件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/resource-leak-events)，在沙箱中接收到故障日志/data/storage/el2/log/resourcelimit/RESOURCE_OVERLIMIT_XXXX_XXXX.log。

* 在故障日志中找到关键字LOGGER_MEMCHECK_SAMPLIFY_SMAPS_INFO，并读取数据如下：

  ```screen
  LOGGER_MEMCHECK_SAMPLIFY_SMAPS_INFO
      Size         Rss        Swap                Category      Counts    Name
       512           0          52       arkts-static heap           2    [anon:ArkTs Static Object Space]
       512           0         288       arkts-static heap           2    [anon:ArkTs Static Non Movable Space]
   4150716     2253640       18176          AnonPage other          61    [anon]
   1778944         120         804             ark ts heap          19    [anon:ArkTS Heap]
      3328         232        2380             ark ts heap           4    [anon:ArkTS Heapnon movable space]
       512           8           8             ark ts heap           2    [anon:ArkTS Heapread only space]
       256           4          44             ark ts heap           1    [anon:ArkTS Heapshared non movable space]
       256          28          20             ark ts heap           1    [anon:ArkTS Heapshared read only space]
     40960           0       40480             ark ts heap           1    [anon:ArkTS Heapshared huge object space]
      6144         292        5740             ark ts heap           1    [anon:ArkTS Heapappspawn space]
      1792         236        1196             ark ts heap           6    [anon:ArkTS Heapsemi space]
      2560         188        1540             ark ts heap           8    [anon:ArkTS Heapshared appspawn space]
       256         104         120             ark ts heap           1    [anon:ArkTS Heapshared old space]
  33554432           0         120          arkweb-pa heap           5    [anon:partition_alloc]
       148         144           4          FilePage other           4    /system/bin/appspawn
        36          20          16             native heap           1    [anon:native_heap:meta]
      2180        1852          20                     .so           4    /system/lib/ld-musl-aarch64.so.1
      2992          60          20          AnonPage other           1    [anon:ld-musl-aarch64.so.1.bss]
        28           8          12                     .so           4    /system/lib64/chipset-sdk-sp/libclang_rt.ubsan_minimal.so
         4           0           4          AnonPage other           1    [anon:ArkTS Code:/etc/abc/framework/arkCommon.abc]
     34844         980        1020             native heap          21    [anon:native_heap:jemalloc meta]
   7391744     3783808      989812             native heap          16    [anon:native_heap:jemalloc]
       284         256           8                     .so           4    /system/lib64/chipset-sdk-sp/libunwinder.z.so
         8           8           0          AnonPage other           1    [anon:libunwinder.z.so.bss]
        84          80           0                     .so           4    /system/lib64/chipset-sdk-sp/libhitrace_meter.so
         4           4           0          AnonPage other           1    [anon:libhitrace_meter.so.bss]
  ......
  ```

* 分析Smaps维测日志，并按照Category列进行聚类，对每种类型的Rss列、Swap列求和，得到每种内存类型的申请总量，经过排序发现占比最大的为NativeHeap堆内存（占用约4.5GB）和匿名映射内存（占用约2.1GB）：

  ```screen
     Size         Rss        Swap                Category      Counts    Name
   4150716     2253640       18176          AnonPage other          61    [anon]
  ......
     34844         980        1020             native heap          21    [anon:native_heap:jemalloc meta]
   7391744     3783808      989812             native heap          16    [anon:native_heap:jemalloc]
  ......
  ```

* 优先分析占用最高的NativeHeap堆内存，参考[内存栈日志获取方法](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-rssleak-fault-mode-overreview#内存栈日志获取方法)获取轻量化NMD维测日志以及内存调用栈后，按照[运维态问题分析思路](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-nativeheap-fault-mode#运维态问题分析思路)进行下一步分析：

  * 分析以下NMD维测日志得出：402653184字节的内存共申请了4831838208字节，导致应用NativeHeap堆内存过大。

    ```screen
    ******************************
    LOGGER_MEMCHECK_SAMPLE_NMD_INFO
                size       allocated         nmalloc         ndalloc
                   8          380464          335069          287511
                  16          595840          234006          196766
                  32         4292576          288151          154008
                  48         7271040          310762          159282
                  64         7685056          567100          447021
                  80         4250640          106810           53677
                  96         1257792           32049           18947
                 112         1301552           14495            2874
                 128         2095232           27505           11136
                 160          770080            9013            4200
       ......
              393216          393216               3               2
              458752          458752               1               0
              524288         1048576               3               1
              655360          655360               6               5
              917504          917504               2               1
             1048576         2097152               3               1
             1835008         1835008               2               1
             8388608         8388608               2               1
           402653184      4831838208              12               0
    ************ endl ************
    ```

  * 参考[内存栈日志分析方法](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-rssleak-fault-mode-overreview#内存栈日志分析方法)选中Native Heap泳道并找到内存申请异常的内存及其调用栈如下图所示。从图中可以看出这份内存栈共申请了12次402653184字节大小的内存块，总共申请了4.5GB内存，恰好与分析NMD维测日志得到的结果一致，进一步证实此调用栈为泄漏的内存栈。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/b_OuuEQySl-kt6rVor1YmA/zh-cn_image_0000002835662899.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=A61516C550CFC98F2D5B1B6E04F6753D398D61AF486EFDF90E0F6662AB8EF6AD)
  * 分析内存调用栈指向的代码段，发现应用正在循环申请超大内存但是未释放，最终导致NativeHeap内存占用过大。内存调用栈指向的代码段如下图所示：

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/p5vlIVMlSUWCzPOuSwtK-Q/zh-cn_image_0000002835942901.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB18A56D3B468D65F5CA500A30A9A5276AF0BFBBFFDE7EC130ABCA4E32D530E7)
* 再分析占用第二大的匿名页内存，并找到匿名映射过大的原因，具体步骤如下：

  * 参考[内存栈日志分析方法](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-rssleak-fault-mode-overreview#内存栈日志分析方法)选中VM:others泳道并按Bytes列从大到小排序，找到内存申请异常的内存及其调用栈如下图所示：

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/gcPsm2k9Soa2JA6AD02Mng/zh-cn_image_0000002807502908.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=198BE37ED1722CEC267D3CC18E0A3EFA690CA66E358351EF51750963FBBAF215)
  * 分析内存调用栈指向的代码段，发现应用通过Native层MmapMemoryLeak()函数申请一次超大匿名页内存且未释放。累计申请过多导致匿名页内存过大。内存调用栈指向的代码段如下图所示：

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/FkJjZTpURYCXT6-iCW3YXA/zh-cn_image_0000002807782900.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=54961F1FA95F681FC053F1F5945D88657F11394E830B443034142BFE228E1B5D)

**开发态分析思路**

对于开发态存在的问题，开发者大致能够推断出当前出现RSS内存泄漏的测试场景。尝试复现此场景并使用DevEco Studio中Profiler工具的Allocation功能抓取内存异常增长点。具体分析步骤如下：

* 完成录制后，单击下图1处Memory的options按钮展开观察内存类型，并在下图2处选择除了GL、Graph外的所有内存复选框。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/l3RM4t1iSXCU3XIRfNJqVQ/zh-cn_image_0000002835662901.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C5FDC93CE2152C91BCBD53B808702562D727C40FDEB94E32D453F424BE9F7A6)
* 展开Memory泳道，观察每个时刻各子类型内存占比与增长趋势如下图：Native Heap和AnonPage Other两个泳道存在明显增长趋势，应该优先排查这两处内存是否存在泄漏。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/W9WfpPEoR8CtDpqcGEyvgg/zh-cn_image_0000002835942903.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=698DA2499B024AA03F8D7661BAD62C805FB6B5285DB66B82585C58E084BC9104)


* 选中Native Heap泳道并找到内存申请异常的内存及其调用栈如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/0SXLMrA0QYuQ4DRG-voKLw/zh-cn_image_0000002835662899.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=4580A68BACB5000F7F3391E11DF8CCC19B36955036BF0D0F74DC71EACCD4161A)
* 分析内存调用栈指向的代码段，发现应用正在循环申请超大内存但是未释放，最终导致NativeHeap内存占用过大。内存调用栈指向的代码段如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/BX-idbe9Q-uyth5ANKLKsw/zh-cn_image_0000002835942901.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=20B387DF48D92CFCEEE7911D1633AC56621991A7E60F36C55152CEAC768EA778)
* 选中VM:others泳道并按Sizes列从大到小排序，找到内存申请异常的内存及其调用栈如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/JYsd-g9mQgeQyJ0qj591NQ/zh-cn_image_0000002807502908.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=1033CA66E274E2F000F8B572B4B9E928993E207BCC785A582BF60439475C81A1)
* 分析内存调用栈指向的代码段，发现应用通过Native层MmapMemoryLeak()函数申请一次超大匿名页内存且未释放。累计申请过多导致匿名页内存过大。内存调用栈指向的代码段如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/OvGzCmbSToKy5PxCeGdZOg/zh-cn_image_0000002807782900.png?HW-CC-KV=V1&HW-CC-Date=20261215T110837Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6B1278F25ADA0A5B417B3B559FE4E27C8B66D772250CDD7AAB5A402C5E418D6)

**修复建议**

对于NativeHeap堆内存过大：分配与释放必须严格成对匹配，确保每次malloc()或new操作都有对应的free()或delete操作，重置指针前先释放旧内存。同时应借助RAII机制管理异常分支中的资源释放，并减少函数内多处return路径带来的重复释放代码，从源头规避遗漏风险。

对于匿名映射过大：需全面梳理代码执行流，涵盖异常跳转、循环迭代与异步信号上下文，严格保证mmap()与munmap()成对出现，避免内存泄漏。
> 说明
>
> 组合过大导致RSS内存泄漏问题，优先分析内存占用最大的子内存类型，可以参考[RSS内存泄漏故障模式概述](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-rssleak-fault-mode-overreview)定界至具体二级根因，再根据不同的二级根因跳转至对应的故障模式说明查找问题分析方法。

