# Windows x86模拟器卡在开机界面，无法进入桌面

**问题现象**

Windows x86模拟器卡在开机界面，无法进入桌面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/qophjYmeQhWkvZ06G_QQPg/zh-cn_image_0000002635735156.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=08CF222F79486DA8BEC4C1BC34DBB117C1161B9F9735D66CED6EBD735F350979 "点击放大")

场景一：

检查本机CPU是否支持AES指令集。模拟器需要AES指令集支持。

场景二：

本机计算机系统CPU、内存资源不足。

可通过任务管理器，查看当前运行模拟器时本机CPU、内存占用，若发现CPU或内存占用过高时，可能导致模拟器无法启动。![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/UIEvyPbkTxOppR3bVQ6Jvw/zh-cn_image_0000002666054267.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BE7E000F516089D6C0E20A4A38BC3527AD3066A7265BF3ACA087BB2331093A3 "点击放大")

**解决措施：**

1. 更换支持AES指令集支持的CPU。
2. 若是因为CPU负载过高时，需根据CPU使用的TOP应用排名，清除掉一部分高cpu消耗的应用；若是因为内存负载过高时，需根据内存使用的TOP应用排名，清除掉一部分高内存消耗的应用。反复执行此操作，确保cpu、内存资源充足，再启动模拟器。 说明
   >
   > 例如，CPU型号为Intel Core i7-12700，内存为32G的Windows 11机器，需要确保模拟器启动时，CPU占用率低于97%，内存需预留4G或以上。

