# Native调试启动加速

在大型工程中，Native调试的启动耗时较长。为提升开发调试效率，从26.0.0版本开始，新增Native调试启动加速功能。开启该功能后，首次调试完成时，调试服务器会保持活跃状态，后续再次启动调试时，可以大幅减少调试连接的耗时。

## 使用约束

* 该配置是工程级配置，每个工程需要单独开启。
* 同一个工程中，同时创建多个Native调试会话，该加速功能只对第一个调试会话有效。

## 操作步骤

在**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ） **> Build, Execution, Deployment > Debugger > C++ Debugger** 中，勾选**Keep LLDB client alive**开启Native调试启动加速功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/hGm6wx8qRFeXEJ1GJAKAyw/zh-cn_image_0000002793215788.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=079BA04896DF0D843AD046DB0CDF8E8960BA93AEEB80B82FD386F038120E3862)

也可以通过调试窗口控制台的超链接跳转到设置中开启。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/JNNTi3RnSC-iA9FN0AUmDQ/zh-cn_image_0000002793023190.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D10B8C945EBE9E945F4C09A839EEDD1BE80C1BE18CD846AE5AA62CCE80AA47C)

开启开关并启动调试后，DevEco Studio底部会有调试服务器图标，调试过程中不能关闭服务器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/ZJhgsXCzQxaOoe6CmLWWKw/zh-cn_image_0000002793023192.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=589CAC2FCAAC7DB14F4C4BFCDB7C700A7E5EEAF96587BCD253FE28CB037FA02A)

同时，开启开关后会占用内存和磁盘空间，在不调试时，可手动释放资源。

* 释放内存：点击DevEco Studio底部的调试服务器图标，关闭调试服务器释放内存。
* 释放磁盘空间：点击**File >** **Invalidate Caches** ，勾选**Clear LLDB caches** ，点击**Invalidate and Restart** 重启DevEco Studio以清理缓存数据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/3AcHNBqISCeC5z2AsuwVFA/zh-cn_image_0000002793023194.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC6C51870737A4997354EE7A81EE83828E8D0B932CC577A5489FCF496FADCC60)

