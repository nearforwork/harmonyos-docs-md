# Native调试启动加速

在大型工程中，Native调试的启动耗时较长。为提升开发调试效率，从26.0.0版本开始，新增Native调试启动加速功能。开启该功能后，首次调试完成时，调试服务器会保持活跃状态，后续再次启动调试时，可以大幅减少调试连接的耗时。

## 使用约束

* 该配置是工程级配置，每个工程需要单独开启。
* 同一个工程中，同时创建多个Native调试会话，该加速功能只对第一个调试会话有效。

## 操作步骤

在**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ） **> Build, Execution, Deployment > Debugger > C++ Debugger** 中，勾选**Keep LLDB client alive**开启Native调试启动加速功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/f34iQrqST7KM7eSEa3b_sg/zh-cn_image_0000002793215788.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AE2FF591B50125B6D7799012D02889B09D0C0423B223FB9D11CB12833DE19A5)

也可以通过调试窗口控制台的超链接跳转到设置中开启。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/A8m0t-L5TZ657zAWK2p6kw/zh-cn_image_0000002793023190.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=88C2BD9BD51A81DCFF59EAB08B51EC7A1ADEBF167B134ADBF67BCD790BEF43B9)

开启开关并启动调试后，DevEco Studio底部会有调试服务器图标，调试过程中不能关闭服务器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/JeKQzml0TF2rx_-MjrMsug/zh-cn_image_0000002793023192.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC693D5BABC3B0DA9412B1F1BD393160494F7B9EA6746F85FCDDBFBADDFD450F)

同时，开启开关后会占用内存和磁盘空间，在不调试时，可手动释放资源。

* 释放内存：点击DevEco Studio底部的调试服务器图标，关闭调试服务器释放内存。
* 释放磁盘空间：点击**File >** **Invalidate Caches** ，勾选**Clear LLDB caches** ，点击**Invalidate and Restart** 重启DevEco Studio以清理缓存数据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/chb3xJbiSMaklmB4sIfugQ/zh-cn_image_0000002793023194.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC4987DA4FF733BC658728DEE24C160DB0B3B97A3831C176514A09066923EAD8)

