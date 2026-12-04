# Native调试启动加速

在大型工程中，Native调试的启动耗时较长。为提升开发调试效率，从26.0.0版本开始，新增Native调试启动加速功能。开启该功能后，首次调试完成时，调试服务器会保持活跃状态，后续再次启动调试时，可以大幅减少调试连接的耗时。

## 使用约束

* 该配置是工程级配置，每个工程需要单独开启。
* 同一个工程中，同时创建多个Native调试会话，该加速功能只对第一个调试会话有效。

## 操作步骤

在**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ） **> Build, Execution, Deployment > Debugger > C++ Debugger** 中，勾选**Keep LLDB client alive**开启Native调试启动加速功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/6pCZLm7bT1KQNfE6pMNzMg/zh-cn_image_0000002793215788.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=FEB2B716C42635178E2FD8F88864EB2AA902E7CCAB183C4A2CBE0736008EA0E7)

也可以通过调试窗口控制台的超链接跳转到设置中开启。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/YagANhvLROG5mzZN9LUW8Q/zh-cn_image_0000002793023190.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=C88A9AE9559C0E17C37217E679F8FCDA179C156CB866145D0033628445041947)

开启开关并启动调试后，DevEco Studio底部会有调试服务器图标，调试过程中不能关闭服务器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/w0GPiqvwQrGdvcsWdvbvdw/zh-cn_image_0000002793023192.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=9ADA5F500B7B5FF73801FA6EE1A258FC1D8E161868AA347C3F7D3C950E60BD2E)

同时，开启开关后会占用内存和磁盘空间，在不调试时，可手动释放资源。

* 释放内存：点击DevEco Studio底部的调试服务器图标，关闭调试服务器释放内存。
* 释放磁盘空间：点击**File >** **Invalidate Caches** ，勾选**Clear LLDB caches** ，点击**Invalidate and Restart** 重启DevEco Studio以清理缓存数据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/dHdZEV1vTCmvkYuboIH4OQ/zh-cn_image_0000002793023194.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F2405CB1BFFAF1C563C0D6A4D55FADCED4EC06CB22D8E98CCB4D8F332C546A8)

