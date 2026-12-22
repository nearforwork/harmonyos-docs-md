# Native调试启动加速

在大型工程中，Native调试的启动耗时较长。为提升开发调试效率，从26.0.0版本开始，新增Native调试启动加速功能。开启该功能后，首次调试完成时，调试服务器会保持活跃状态，后续再次启动调试时，可以大幅减少调试连接的耗时。

## 使用约束

* 该配置是工程级配置，每个工程需要单独开启。
* 同一个工程中，同时创建多个Native调试会话，该加速功能只对第一个调试会话有效。

## 操作步骤

在**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ） **> Build, Execution, Deployment > Debugger > C++ Debugger** 中，勾选**Keep LLDB client alive**开启Native调试启动加速功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/vkIhIBOPSGisvL2QHOGx6A/zh-cn_image_0000002838591375.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=10882AD1D186D4F837E987C5A517CCDA208361FA9D790C53B267B42BEDFC62E1)

也可以通过调试窗口控制台的超链接跳转到设置中开启。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/gjdQYVRmS7GbcaSMYfmm6w/zh-cn_image_0000002810431462.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=3ED5E5DEAFF6184D5559F73413CCFD945E7A9EAF0DD59B2F2C595468D504FCAA)

开启开关并启动调试后，DevEco Studio底部会有调试服务器图标，调试过程中不能关闭服务器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/vHsiHPkJQh2f5W2SwklU4w/zh-cn_image_0000002838591377.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD6CF78D16912D5E69EECDB05754260B48C8A678BA355D5F586B2DC1E58DE114)

同时，开启开关后会占用内存和磁盘空间，在不调试时，可手动释放资源。

* 释放内存：点击DevEco Studio底部的调试服务器图标，关闭调试服务器释放内存。
* 释放磁盘空间：点击**File >** **Invalidate Caches** ，勾选**Clear LLDB caches** ，点击**Invalidate and Restart** 重启DevEco Studio以清理缓存数据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/YmFrBcmEQiKVbGJncPVNcw/zh-cn_image_0000002810431466.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECB6FD6549AFFEFE456EEEB931D67DB4E1422FBE195E55895E372E8D4DE0155B)

