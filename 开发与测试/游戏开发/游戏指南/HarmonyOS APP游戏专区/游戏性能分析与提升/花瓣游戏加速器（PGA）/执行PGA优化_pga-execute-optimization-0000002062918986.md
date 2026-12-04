# 执行PGA优化

PGA内部使用了自研的毕昇编译器，可以在开发态就将IL格式的DLL文件（C#源码的中间产物）转换成更为高效的目标架构本地代码，从而改善程序运行时的性能与功耗，解锁游戏体验。

将IL格式的DLL文件转换成架构相关本地代码的流程如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/M6hEVnxhRTWbfYY_RCc7HQ/zh-cn_image_0000002063077346.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7407F11685BF519C1B24AB791E6B46B97FEBBF16E5D886EC3C507158D891283)

