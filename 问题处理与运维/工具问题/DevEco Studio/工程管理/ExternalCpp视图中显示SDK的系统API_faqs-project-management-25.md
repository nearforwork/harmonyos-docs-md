# ExternalCpp视图中显示SDK的系统API

**问题现象**

ExternalCpp视图中显示SDK的系统API。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/LWUR3s7vSv-MtjKefUpvsA/zh-cn_image_0000002624478440.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE56D63C6AA477B459C0F9D06D48AE7AE293A320DF76EDADE44780B1948F41BC)

**可能原因**

在本地存在多个DevEco Studio（包括Command Line Tools）打开同一个工程，并且使用daemon模式构建该工程。

**解决措施**

关闭多余的DevEco Studio（包括Command Line Tools）或者使用--no-daemon模式构建工程。

**参考链接**

[守护进程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-daemon)

