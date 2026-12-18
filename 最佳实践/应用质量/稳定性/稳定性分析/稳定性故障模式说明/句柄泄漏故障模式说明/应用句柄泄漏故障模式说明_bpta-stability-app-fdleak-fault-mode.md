# 应用句柄泄漏故障模式说明

## 概述

应用运行期间，若存在文件句柄未正常释放、连接池参数配置不合理、IO资源关闭逻辑缺失等问题，容易导致进程句柄数量持续上涨。如果句柄总量突破系统单进程句柄上限（32768个），可能导致进程无法新建文件描述符，无法对外提供服务。本文旨在为开发者梳理句柄泄漏的各种常见根因，并结合实际故障案例，分别讲解运维态与开发态的问题分析思路。本文提供了以下五种类型的句柄泄漏问题分析说明和案例：

* [文件句柄泄漏](#文件句柄泄漏)
* [socket句柄泄漏](#socket句柄泄漏)
* [pipe句柄泄漏](#pipe句柄泄漏)
* [ASHMEM句柄泄漏](#ashmem句柄泄漏)
* [dmabuf句柄泄漏](#dmabuf句柄泄漏)

## 文件句柄泄漏

### 根因描述

文件句柄是用来访问硬盘数据的标识符。文件句柄泄漏根因包括：

* 创建文件句柄后未关闭：开发者通过open()、fopen()等接口创建文件句柄后，由于编码疏忽或业务逻辑复杂，后续流程未能调用close()、fclose()关闭句柄。
* 异常路径导致文件句柄泄漏：在异步回调、异常处理或提前返回的逻辑分支中，跳过了本该执行的close()。
* fork后的文件句柄泄漏：父进程在fork()之前已打开某些文件句柄，且没有设置O_CLOEXEC标志，子进程即使不使用这些句柄，也被迫继承导致泄漏。
* ArkTS中的文件对象未释放资源：ArkTS的[fileIo.openSync()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-file-fs#fileioopensync)接口调用之后，没有调用[fileIo.closeSync()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-file-fs#fileioclosesync)关闭文件句柄。

### 问题分析思路

开发者可以参考[运维态分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#运维态分析方法)和[开发态分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#开发态分析方法)对句柄泄漏问题进行分析。

### 案例：文件句柄泄漏

本案例模拟了因大量文件句柄未释放引发的泄漏故障。系统检测到应用发生了句柄泄漏后，在后台管控了此应用，再次打开时，应用冷启动。

**运维态问题案例分析思路**

1. 通过订阅[资源泄漏事件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/resource-leak-events)，当应用发生句柄泄漏故障时，开发者可以在沙箱中获取到句柄泄漏相关的故障日志/data/storage/el2/log/resourcelimit/RESOURCE_OVERLIMIT_XXXX_XXXX.log。

2. 参考[句柄基础日志分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#section9627141273)分析以下基础维测日志，日志中显示泄漏最多的句柄为/data/storage/el2/log/fdea_f*rt，可以确认泄漏的句柄类型为文件句柄。

   ```screen
   *****************************
   Summary:
   Leaked fd:/data/storage/el2/log/fd*ea*_f*rt

   Leaked fd Top 10:
   18002	/data/storage/el2/log/fd*ea*_f*rt
   9001	/data/storage/el2/log/fd*ea*_u*
   10	eventpoll
   8	eventfd
   8	pipe
   7	socket
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-dwr
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-wal
   3	/dev/null
   ```

3. 如果获取到了句柄栈，可以按照[句柄栈分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#句柄栈分析方法)提供的步骤依次分析，通过单击下图1处导入句柄栈文件，再依次单击下图2-4处，可筛选出泄漏的调用栈如下图5、6处所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/ctF7_1t3RqWHW8VQ4fGuTQ/zh-cn_image_0000002810391304.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=058C4216F5E90BFD7719EA5E90A727A8984A8226EECA6E06801E0FA89714BE12)
4. 分析调用栈指向的代码段，发现FileHandleLeakUvWork()函数正在循环申请文件句柄，且未释放，最终导致了句柄泄漏，调用栈指向的代码段如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/kH0Jf8IPSH-DBJ2eaRBNyA/zh-cn_image_0000002838551241.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=832806644F60AB1D7BA7070D505623FA5655839979494E76EAF8FACB492F9D2D)

**开发态问题案例分析思路**

1. 按照[开发态分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#开发态分析方法)提供的步骤完成录制后，依次单击下图1、2处，可找到泄漏句柄的申请调用栈如下图3处框中所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/gJlijD6dRDipLnf7TVbxKw/zh-cn_image_0000002838671243.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=614F3DDA0006F5D2AB262A6AAE7E95FB91D3CCBC4EC9E8FE23E8F3733A18D310)
2. 分析调用栈指向的代码段，发现FileHandleLeakUvWork()函数正在循环申请文件句柄，且未释放，最终导致了句柄泄漏。调用栈指向的代码段如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/mm3ghRi0S5SH3fRR0ZevWA/zh-cn_image_0000002838551227.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A2325E4CB0A230AE3C6373CA78ED9BE59586B1D305948614C2AFBC6C8D22F8D)

**修复建议**

* 遵循RAII原则，利用对象的生命周期管理资源。
* 确保所有控制流路径都执行资源清理代码，优先使用语言特性保证资源释放。
* ArkTS开发过程中使用fileIo.openSync()获取句柄，使用完后必须调用fileIo.closeSync()释放句柄。

## socket句柄泄漏

### 根因描述

socket句柄一般为访问网卡、网络连接的标识符。socket句柄泄漏根因包括：

* 创建socket后没有关闭：开发者通过socket()等接口创建句柄后，由于编码疏忽或业务逻辑复杂，后续流程未能调用close()关闭句柄。
* select/poll/epoll中socket句柄泄漏：开发者将socket添加到多路复用器（如epoll）监听事件，但在socket关闭时忘记从epoll中移除。
* fork后的socket句柄泄漏：父进程在fork()之前已打开某些socket句柄，且没有设置O_CLOEXEC标志，子进程即使不使用这些句柄，也被迫继承导致泄漏。

### 问题分析思路

**运维态问题分析思路**

开发者可以根据[句柄基础日志分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#section9627141273)对日志中的top10进行分析，如果类型为socket的句柄数量最多，那么可以将当前句柄泄漏问题定位为socket泄漏问题。

```text
Leaked fd Top 10:
20008	socket
10	eventpoll
8	eventfd
8	pipe
5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db
5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-dwr
5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-wal
3	/dev/null
3	/sys/kernel/debug/tracing/trace_marker
2	/dev/kmsg
```

除了使用运维态问题分析方法中展示的通用方法外，socket作为特殊类型句柄，会有进程详细的维测信息输出如下所示：

```text
ProcessName ProcessID Fd inode PeerTid
xample.dfx_test 6611 3 7883 592
xample.dfx_test 6611 25 7883 592
xample.dfx_test 6611 29 17361 2136
xample.dfx_test 6611 31 7883 592
xample.dfx_test 6611 50 17417 927
xample.dfx_test 6611 51 17425 1657
xample.dfx_test 6611 54 17411 1657
```

开发者可以通过以下方法分析socket基础维测日志缩小排查范围：

1. 查看本应用所占用的socket句柄，日志经过pid过滤，每一行表示一个socket句柄。
2. 查看inode和对端进程，两方进程通信持有的inode相同，PeerTid一般就是对端进程的pid。如果出现大量相同PeerTid，可以通过命令行或者流水日志搜索获取该pid对应的进程，再结合业务逻辑，追踪到相应代码。
3. 关注应用代码中是否使用socket()等接口创建socket句柄，排查其生命周期是否存在泄漏。

参考[句柄栈日志获取方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#句柄栈日志获取方法)获取到句柄栈日志后，开发者可以参考[句柄栈分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#句柄栈分析方法)进行下一步定位。

**开发态问题分析思路**

如果应用发生了socket句柄泄漏，可以参考[开发态分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#开发态分析方法)，尝试按场景复现并使用DevEco Studio中Profiler工具的Allocation功能定位句柄泄漏问题。

### 案例：socket句柄泄漏

本案例模拟创建大量socket句柄未释放引发的句柄泄漏故障。系统检测到应用发生了句柄泄漏后，在后台管控了此应用，再次打开时，应用冷启动。

**运维态问题案例分析思路**

1. 通过订阅[资源泄漏事件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/resource-leak-events)，当应用发生句柄泄漏故障时，开发者可以在沙箱中获取到句柄泄漏相关的故障日志/data/storage/el2/log/resourcelimit/RESOURCE_OVERLIMIT_XXXX_XXXX.log。

2. 参考[句柄基础日志分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#句柄基础日志分析方法)，根据以下基础维测日志确认泄漏的句柄类型为socket。

   ```screen
   Leaked fd Top 10:
   4990	socket
   10	eventpoll
   8	eventfd
   8	pipe
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-dwr
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-wal
   3	/dev/null
   3	/sys/kernel/debug/tracing/trace_marker
   2	/dev/kmsg
   ```

3. 参考[问题分析思路](#问题分析思路-1)，分析详细日志中inode、PeerTid等数据，可进一步缩小排查范围。

4. 如果获取到了句柄栈，可以按照[运维态分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#运维态分析方法)提供的步骤依次分析，通过单击下图1处导入句柄栈文件，再依次单击下图2-4处，可筛选出泄漏的调用栈如下图5、6处所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/TihDm1VZSEmOuuwbFKvC_g/zh-cn_image_0000002810551310.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=3755CFEBCD4331853B7FDDA1DD052DE07391F2DAC4D78D39C42CA08DC3AE81CF)
5. 分析调用栈指向的代码段，发现SocketFDLeak()函数正在循环调用CreateSocketAndLeak()函数，后者会申请socket句柄，且未释放，最终导致了句柄泄漏，调用栈指向的代码段如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/PlBlcF4yT1-Cd9-rbeCcqA/zh-cn_image_0000002810551316.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CC73C2D261A9458C85D1020DDB2E6708DFB9A24924F3094A60576C6927C190C)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/_hwc-w_1SHW2l45b2YqfJQ/zh-cn_image_0000002838551229.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2C7DF03ECD5C650E80A800CAC4A0A9D8302425280BD22750DC3E80337AC02AD)

**开发态问题案例分析思路**

1. 按照[开发态分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#开发态分析方法)提供的步骤完成录制后，依次单击下图1、2处，在下图3处可找到泄漏句柄的申请调用栈。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/GWLBeyKRS7e9MKJZfPTKsg/zh-cn_image_0000002838671259.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C4FFA29B95D44CE9A6FBF77A545BAF4ED560AE7C0DEC8E82012FBC2136E0370)
2. 分析调用栈指向的代码段，发现SocketFDLeak()函数正在循环调用CreateSocketAndLeak()函数，后者会申请socket句柄，且未释放，最终导致了句柄泄漏，调用栈指向的代码段如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/fRUm7Eo_Sdau8KW5LzeqlQ/zh-cn_image_0000002838671261.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=C845EA3555B3A131D8162B69B709A4541CE7041198E5E5B184D259A1245DC044)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/_kFy29G0R0CUCdCxnTAqbw/zh-cn_image_0000002838671247.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=44665BE63DB1D47B7AC4269AF694EFEDF3C63F8EA06C29A3E406C442274C15BC)

**修复建议**

* 遵循RAII原则，利用对象的生命周期管理资源。
* epoll场景的socket句柄使用结束后，应当按照顺序，先调用epoll_ctl(epfd, EPOLL_CTL_DEL, fd, NULL)从事件监听器中移除，再调用close(fd)关闭句柄。
* 当参数错误或资源不足时，清理所有已分配资源。

## pipe句柄泄漏

### 根因描述

pipe句柄是一种单向通信管道，依托于内核中的环形缓冲区，常用于实现轻量级的进程间通信（IPC）。pipe句柄泄漏根因包括：

* 创建pipe后没有关闭：开发者通过pipe()、pipe2()等接口创建句柄后，因编码疏忽或业务逻辑复杂，未能在后续流程中调用close()予以释放，导致句柄残留。
* 异常路径绕过关闭逻辑：在异步回调、异常处理或提前返回等分支中，本应执行的close()意外跳过，从而造成泄漏。
* fork后的pipe句柄泄漏：父进程在fork()之前已打开某些pipe句柄，且没有设置O_CLOEXEC标志，子进程即使不使用这些句柄，也被迫继承导致泄漏。
* popen使用后未配对pclose：通过popen()创建的管道流，若忘记调用pclose()进行清理，同样会产生句柄泄漏。

### 问题分析思路

**运维态问题分析思路**

开发者可以根据[句柄基础日志分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#句柄基础日志分析方法)对日志中的top10进行分析，如果类型为pipe的句柄数量最多，那么可以将当前句柄泄漏问题定位为pipe句柄泄漏问题。

```screen
Leaked fd Top 10:
20008	pipe
10	eventpoll
8	eventfd
7	socket
5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db
5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-dwr
5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-wal
3	/dev/null
3	/sys/kernel/debug/tracing/trace_marker
2	/dev/urandom
```

除了使用运维态问题分析方法中展示的通用方法外，pipe作为特殊类型句柄，会有进程详细的维测信息输出如下所示：

```screen
ProcessName ProcessID Fd PipeName inode MaxUsage NumAccounted RingSize
xample.dfx_test 20767 5 / 6943 16 16 16
xample.dfx_test 20767 7 / 6943 16 16 16
xample.dfx_test 20767 12 / 8564 16 16 16
```

开发者可以通过以下方法分析pipe基础维测日志来缩小排查范围：

1. 查看本应用所占用的pipe句柄，日志经过pid过滤，每一行表示一个pipe句柄。
2. 对于命名pipe句柄，可以进行排查，如果大量句柄PipeName相同，则可以根据名称定位到主要泄漏点。
3. 关注应用代码中是否使用pipe()和pipe2()等接口创建pipe句柄，排查其生命周期是否存在泄漏。

参考[句柄栈日志获取方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#句柄栈日志获取方法)获取到句柄栈日志后，开发者可以参考[句柄栈分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#句柄栈分析方法)进行下一步定位。

**开发态问题分析思路**

如果应用发生了pipe句柄泄漏，可以参考[开发态分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#开发态分析方法)，尝试按场景复现并使用DevEco Studio中Profiler工具的Allocation功能定位句柄泄漏问题。

### 案例：pipe句柄泄漏

本案例模拟了因大量pipe句柄未释放引发的泄漏故障。系统检测到应用发生了句柄泄漏后，在后台管控了此应用，再次打开时，应用冷启动。

**运维态问题案例分析思路**

1. 通过订阅[资源泄漏事件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/resource-leak-events)，当应用发生句柄泄漏故障时，开发者可以在沙箱中获取到句柄泄漏相关的故障日志/data/storage/el2/log/resourcelimit/RESOURCE_OVERLIMIT_XXXX_XXXX.log。

2. 参考[句柄基础日志分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#句柄基础日志分析方法)分析以下基础维测日志，可以确认泄漏的句柄类型为pipe。

   ```screen
   Leaked fd Top 10:
   20008	pipe
   10	eventpoll
   8	eventfd
   7	socket
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-dwr
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-wal
   3	/dev/null
   3	/sys/kernel/debug/tracing/trace_marker
   2	/dev/urandom
   ```

3. 如果获取到了句柄栈，可以按照[运维态分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#运维态分析方法)提供的步骤依次分析，通过下图1处导入句柄栈文件，再依次单击下图2-4处，可筛选出泄漏的调用栈如下图5、6处所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/jsmuey7tR5WOSQY8_5h67g/zh-cn_image_0000002838551243.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA19263E59A898819CDEE845C33E5989EA11FB4E6F96EB633E60AAB903A926A1)
4. 分析调用栈指向的代码段，发现PipeFDLeak()函数正在循环申请pipe句柄，且未释放，最终导致了句柄泄漏，调用栈指向的代码段如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/IAo9fiOzQlKOwowU8uY0Jg/zh-cn_image_0000002838671257.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB4C02D07EB0E3E06B0248D8330486205975A3B58D1A509EFE3827618A3DCB0B)

**开发态问题案例分析思路**

1. 按照[开发态分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#开发态分析方法)提供的步骤完成录制后，并依次单击下图1、2处，在下图3处可找到泄漏句柄的申请调用栈。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/QtXRe1V1Q7qnuQSoqkdJTw/zh-cn_image_0000002810391314.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=15215594AFD03C23AEAE68F40B4944583FC9C2F44907ADF9F408061D5DEC1CF8)
2. 分析调用栈指向的代码段，发现PipeFDLeak()函数正在循环申请pipe句柄，且未释放，最终导致了句柄泄漏，调用栈指向的代码段如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/l_wffHIWQeyLfOacUPdX0A/zh-cn_image_0000002838551233.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA904054510314CD4386ED0653755D22B68B8A29E115BB721ADD6C30744E6285)

**修复建议**

* 遵循RAII原则，利用对象的生命周期管理资源。
* 确保所有控制流路径都执行资源清理代码，优先使用语言特性保证资源释放。
* 关闭事件监听之前，检查事件描述符是否已经释放。

## ASHMEM句柄泄漏

### 根因描述

ASHMEM句柄：匿名共享内存句柄，用于大量数据的跨进程通信（IPC）。ASHMEM句柄泄漏根因包括：

* 未正确关闭文件描述符：创建ASHMEM区域后未及时调用close()释放句柄，导致系统资源泄漏。
* 异常处理不完善：代码执行中发生异常或进入错误分支时，未能清理已分配的资源，致使句柄残存。
* ArkTS开发中的典型遗漏：使用Ashmem.[create()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-rpc#create9-2)后未调用[closeAshmem()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-rpc#closeashmem8)，或使用[createPixelMap()](https://developer.huawei.ditamap)后未执行对应的释放操作（如[release()](https://developer.huawei.ditamap)），从而造成内存与句柄双重泄漏。

### 问题分析思路

**运维态问题分析思路**

开发者可以根据[句柄基础日志分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#句柄基础日志分析方法)对日志中的top10进行分析，如果类型为ASHMEM的句柄数量最多，那么可以将当前句柄泄漏问题定位为ASHMEM句柄泄漏问题。

```screen
Leaked fd Top 10:
20001	ashmem
10	eventpoll
8	eventfd
8	pipe
7	socket
5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db
5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-dwr
5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-wal
3	/dev/null
3	/sys/kernel/debug/tracing/trace_marker
```

除了使用运维态问题分析方法中展示的通用方法外，ASHMEM作为特殊类型句柄，会有进程详细的维测信息输出如下所示，分析方法可参考[ASHMEM内存基础维测日志分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-ashmemleak-fault-mode-overreview#ashmem内存基础维测日志分析方法)。

```screen
Process ashmem detail info:
---------------------------------------------------------------------------------
Process_name	Process_ID	Fd	Cnode_idx	Applicant_Pid	Ashmem_name	Virtual_size	Physical_size	magic
audio_server	832	17	328231	832	dev/ashmem/PolicyVolumeMap	722	4096	2
composer_host	1467	20	328281	1659	dev/ashmem/hdi_smq	135168	135168	20
composer_host	1467	21	328281	1467	dev/ashmem/hdi_smq	135168	135168	21
composer_host	1467	41	328281	1465	dev/ashmem/gralloc_shared_attr	4096	4096	131
composer_host	1467	47	328281	1465	dev/ashmem/gralloc_shared_attr	4096	4096	23
composer_host	1467	48	328281	1465	dev/ashmem/gralloc_shared_attr	4096	4096	32
composer_host	1467	50	328281	1465	dev/ashmem/gralloc_shared_attr	4096	4096	25
composer_host	1467	53	328281	1465	dev/ashmem/gralloc_shared_attr	4096	4096	22
composer_host	1467	60	328281	1465	dev/ashmem/gralloc_shared_attr	4096	4096	4392
```

此外，针对ASHMEM句柄泄漏问题，可参考[句柄栈日志获取方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#句柄栈日志获取方法)提取句柄申请调用栈日志，进而结合[句柄栈分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#句柄栈分析方法)定位到申请句柄的具体代码位置。

**开发态问题分析思路**

如果应用发生了ASHMEM句柄泄漏，可以参考[开发态分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#开发态分析方法)，尝试按场景复现并使用DevEco Studio中Profiler工具的Allocation功能定位句柄泄漏问题。

### 案例：ASHMEM句柄泄漏

本案例模拟了因大量ASHMEM句柄未释放引发的泄漏故障。系统检测到应用发生了句柄泄漏后，在后台管控了此应用，再次打开时，应用冷启动。

**运维态问题案例分析思路**

1. 通过订阅[资源泄漏事件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/resource-leak-events)，当应用发生句柄泄漏故障时，开发者可以在沙箱中获取到句柄泄漏相关的故障日志/data/storage/el2/log/resourcelimit/RESOURCE_OVERLIMIT_XXXX_XXXX.log。

2. 参考[句柄基础日志分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#句柄基础日志分析方法)，根据以下基础维测日志，可以确认泄漏的句柄类型为ASHMEM。

   ```screen
   Leaked fd Top 10:
   20001	ashmem
   10	eventpoll
   8	eventfd
   8	pipe
   7	socket
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-dwr
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-wal
   3	/dev/null
   3	/sys/kernel/debug/tracing/trace_marker
   ```

3. ASHMEM基础维测日志提供了申请的各个节点信息，可参考[问题分析思路](#根因描述-3)分析ASHMEM句柄的具体使用业务，缩小排查范围。

4. 如果获取到了句柄栈，可以按照[运维态分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#运维态分析方法)提供的步骤依次分析，通过单击下图1处导入句柄栈文件，再依次单击下图2-4处，筛选出泄漏的调用栈如下图5、6处所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/eyvthiJdS0iq6UJ29Xdb6g/zh-cn_image_0000002810391312.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4634B19AA05FF4FEA1E8002376A612755F9E3D3F229452139A010FF148EB277)
5. 分析调用栈指向的代码段，发现AshmemFDLeak()函数正在循环调用AshmemCreate()函数，之后又进入AshmemOpenLocked()函数申请ASHMEM句柄，且未释放，最终导致了句柄泄漏，调用栈指向的代码段如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/f5yXk7yBRb6BIpn39PP39g/zh-cn_image_0000002838671255.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F5345CAA79F7D15805E21E1F6279F411597209819EE816E8B3533547670CF06)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/P2wBc9TTQte6JDICxfyqEg/zh-cn_image_0000002810551324.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=56C2A92F5EF0C26AD0FB22614B3A8EA6E4450E71505C1C6969CFE0C7D3506982)

**开发态问题案例分析思路**

1. 按照[开发态分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#开发态分析方法)提供的步骤完成录制后，依次单击下图1、2处，可找到泄漏句柄的申请调用栈如下图3处所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/hj8LFdn3S4i1FLl9E0GECQ/zh-cn_image_0000002810391306.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E714E041FD855A9C20AF31806BF9F710E614791ECF9D9EE004BAD8836A4DBBC)
2. 分析调用栈指向的代码段，发现AshmemFDLeak()函数正在循环调用AshmemCreate()函数，之后又进入AshmemOpenLocked()函数申请ASHMEM句柄，且未释放，最终导致了句柄泄漏，调用栈指向的代码段如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/WgYWAbM2TgiGMZm3-IYbgw/zh-cn_image_0000002810391320.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9B93019E1A6EDF8AE1C2C77E5419164811C36E5F3BEC002133193818559B0FA)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/RkxYrpTpRba5xSMbfYmQ5A/zh-cn_image_0000002810551320.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFD556DB779A2134A28B7A74228819220682F08D5EAFD26F2F8732EB0A3F5F2F)

**修复建议**

* 遵循RAII原则，利用对象的生命周期管理资源。
* 确保所有控制流路径都执行资源清理代码，优先使用语言特性保证资源释放。
* 规范使用Ashmem.create()函数，在调用该函数创建共享内存区域后，必须建立严格的配对机制及时释放。
* 使用完毕后及时释放PixelMap资源，PixelMap通常使用量较大，因此在不再需要渲染或处理图像数据时，应立即调用其释放接口。

## dmabuf句柄泄漏

### 根因描述

dmabuf句柄：硬件直接访问内存的句柄。dmabuf句柄泄漏根因包括：

* 未正确关闭文件描述符：创建dmabuf区域后未及时调用close()释放句柄，导致系统资源泄漏。
* 异常处理不完善：代码执行中发生异常或进入错误分支时，未能清理已分配的资源，致使句柄残留。
* ArkTS开发中的典型遗漏：使用[OH_NativeBuffer_Alloc()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-native-buffer-h#oh_nativebuffer_alloc)后未调用[OH_NativeBuffer_Unreference()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-native-buffer-h#oh_nativebuffer_unreference)，或使用[createPixelMap()](https://developer.huawei.ditamap)后未及时释放，导致dmabuf句柄大量堆积，造成资源泄漏。

### 问题分析思路

**运维态问题分析思路**

开发者可以根据[句柄基础日志分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#句柄基础日志分析方法)对日志中的top10进行分析，如果类型为dmabuf的句柄数量最多，那么可以将当前句柄泄漏问题定位为dmabuf句柄泄漏问题。

```screen
Leaked fd Top 10:
32698	dmabuf
10	eventpoll
8	eventfd
8	pipe
7	socket
5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db
5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-dwr
5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-wal
3	/dev/null
3	/sys/kernel/debug/tracing/trace_marker
```

dmabuf作为特殊类型句柄，会有进程详细的维测信息输出如下所示：

```screen
Process 	pid     	fd      	size_bytes	ino     	exp_pid 	exp_task_comm	buf_name	exp_name	buf_type	leak_type	ahost-cpid	ahost-iova	ahost-usage
xample.dfx_test	28812   	67      	130965504	7899    	28812   	xample.dfx_test	srcImageSize-7008x4672-pixelMapSize-7008x4672-streamsize-3422437-mimetype-jpeg	mm_heap_helpers	pixelmap	pixelmap	28812   	0       	0
xample.dfx_test	28812   	69      	130965504	5397    	37152   	xample.dfx_test	srcImageSize-7008x4672-pixelMapSize-7008x4672-streamsize-32188836-mimetype-png	mm_heap_helpers	pixelmap	pixelmap	28812   	0       	0
xample.dfx_test	28812   	71      	130965504	7900    	28812   	xample.dfx_test	srcImageSize-7008x4672-pixelMapSize-7008x4672-streamsize-3422437-mimetype-jpeg	mm_heap_helpers	pixelmap	pixelmap	28812   	0       	0
xample.dfx_test	28812   	73      	130965504	7901    	28812   	xample.dfx_test	srcImageSize-7008x4672-pixelMapSize-7008x4672-streamsize-3422437-mimetype-jpeg	mm_heap_helpers	pixelmap	pixelmap	28812   	0       	0
xample.dfx_test	28812   	76      	147456  	7902    	28812   	xample.dfx_test	srcImageSize-192x192-pixelMapSize-192x192-streamsize-5386-mimetype-png	mm_heap_helpers	pixelmap	pixelmap	28812   	0       	0
xample.dfx_test	28812   	77      	131563520	5398    	1428    	allocator_host	srcImageSize-7008x4672-pixelMapSize-7008x4672-streamsize-3422437-mimetype-jpeg	mm_heap_helpers	pixelmap	pixelmap	28812   	0       	0
xample.dfx_test	28812   	80      	130965504	8829    	37152   	xample.dfx_test	srcImageSize-7008x4672-pixelMapSize-7008x4672-streamsize-32188836-mimetype-png	mm_heap_helpers	pixelmap	pixelmap	28812   	0       	0
```

开发者可以先参考[DMA内存基础日志分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-dmaleak-fault-mode-overreview#dma内存基础日志分析方法)找到可疑的dmabuf句柄，并分析对应的组件以及关联的业务场景，以缩小排查范围。

通过[句柄栈日志获取方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#句柄栈日志获取方法)获取到栈日志后，开发者还可以按照以下步骤进行分析，定位至泄漏点：

1. 单击下图1处Open File按钮导入句柄栈日志。

2. 选择VM:others泳道，如下图2处，其对应的是dmabuf句柄信息。

3. 单击下图3处Call Trees查看句柄申请调用栈。

4. 单击下图4处选择Created & Existing，筛选申请并且未释放的句柄及其调用栈。

5. 找到申请异常的dmabuf句柄及其调用栈，如下图5、6处框选的内容。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/1WjwHL17Qo-DHB00XT0okw/zh-cn_image_0000002838551239.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=337D4A1C4A48C5C1E25F8530ACEF6B1EEC2124D90A21FE6682D781155A3A7D26)

**开发态问题分析思路**

如果应用发生了dmabuf句柄泄漏，推荐开发者使用DevEco Studio中Profiler工具的Allocation功能抓取句柄的异常增长点。

1. 确认问题为句柄泄漏后，开发者可以使用DevEco Studio中Profiler工具的Allocation功能抓取句柄数量和申请调用栈，使用方法可参考[基础内存：Allocation分析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-allocations)。
2. 启动录制后，不断尝试复现发生过句柄泄漏的场景。
3. 录制完成后，可参考上文运维态分析思路对句柄泄漏点进行定位。

### 案例：dmabuf句柄泄漏

本案例模拟了因大量dmabuf句柄未释放引发的泄漏故障。系统检测到应用发生了句柄泄漏后，在后台管控了此应用，再次打开时，应用冷启动。

**运维态问题案例分析思路**

如果开发者在运维态遇到此问题，可以按照如下步骤进行分析：

1. 通过订阅[资源泄漏事件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/resource-leak-events)，当应用发生句柄泄漏故障时，开发者可以在沙箱中获取到句柄泄漏相关的故障日志/data/storage/el2/log/resourcelimit/RESOURCE_OVERLIMIT_XXXX_XXXX.log。

2. 参考[句柄基础日志分析方法](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-fdleak-fault-mode-overreview#句柄基础日志分析方法)分析以下基础维测日志，可以确认泄漏的句柄类型为dmabuf。

   ```screen
   Leaked fd Top 10:
   32698	dmabuf
   10	eventpoll
   8	eventfd
   8	pipe
   7	socket
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-dwr
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-wal
   3	/dev/null
   3	/sys/kernel/debug/tracing/trace_marker
   ```

3. 如果获取到了句柄栈，可以按照[问题分析思路](#问题分析思路-4)中的运维态分析思路提供的步骤依次分析，通过下图1处导入句柄栈文件，再依次单击下图2-4处，可筛选出泄漏的调用栈如下图5、6处所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/9V6qL-vBQ6urlXam24tcGA/zh-cn_image_0000002838551231.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=E136815398D0A35F54E84D6C36DE995C3A5857EAD31F4112E60FBBB118810E28)
4. 分析调用栈指向的代码段，发现应用InitLeak()函数正在循环调用ResourceFactory::CreateResource()函数，之后又进入DmaBufResource::Acquire()函数，申请dmabuf句柄，且未释放，最终导致了句柄泄漏。调用栈指向的代码段如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/XOVvyYBJSXanKztP_jpK4g/zh-cn_image_0000002810391318.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=68E562E216145B7AC281EB9A8B1D2ACF6F3577E01D8A44066DB671678891A69C)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/WYuo0ppeQFKga0n_slyWxA/zh-cn_image_0000002838671249.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=33B301BEFF318F4ED324F4538EEBBE72E97121D0B512D7C790CDAB1F5F16AFDB)

**开发态问题案例分析思路**

如果开发者在开发态遇到此问题，可以按照如下步骤进行分析：

1. 按照[问题分析思路](#问题分析思路-4)中开发态问题分析思路提供的步骤完成录制，并依次单击下图1、2处，在下图3处可找到泄漏句柄的申请调用栈。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/9CXgvq-iSMS3VTT0JIrGYQ/zh-cn_image_0000002838671251.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CD93BEA0EDAFB0CFC77870E6532C4599C4374BAA5635882AA4E0E59D797528C)
2. 分析调用栈指向的代码段，发现应用InitLeak()函数正在循环调用ResourceFactory::CreateResource()函数，之后又进入DmaBufResource::Acquire()函数，申请dmabuf句柄，且未释放，最终导致了句柄泄漏。调用栈指向的代码段如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/WZvnK9sMT76hXsfTtmP4Qg/zh-cn_image_0000002838671239.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA3E2BD7ECB3FE3DDC8DDAD6B3311FAAC1317945A91E28B1B7E0E31D67EDDB8F)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/iLx3mW8TRbyFS5UzjLE7hQ/zh-cn_image_0000002810551318.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=50DA4F36CB2738F28CCB12D08066734C80AF44A2F14AC808B547E089BAC63926)

**修复建议**

* 遵循RAII原则，利用对象的生命周期管理资源。
* 确保所有控制流路径都执行资源清理代码，优先使用语言特性保证资源释放。
* 规范使用NativeBuffer类的相关函数，在创建NativeBuffer实例后，严格对应其生命周期进行管理，确保在不再需要缓冲区数据时，正确调用销毁或释放接口。
* 使用完毕后及时释放PixelMap资源，PixelMap通常使用量较大，因此在不再需要渲染或处理图像数据时，应立即调用其释放接口。

