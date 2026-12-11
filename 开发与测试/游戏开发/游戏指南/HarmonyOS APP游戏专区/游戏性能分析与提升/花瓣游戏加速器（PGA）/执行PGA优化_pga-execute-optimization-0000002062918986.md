# 执行PGA优化

PGA内部使用了自研的毕昇编译器，可以在开发态就将IL格式的DLL文件（C#源码的中间产物）转换成更为高效的目标架构本地代码，从而改善程序运行时的性能与功耗，解锁游戏体验。

将IL格式的DLL文件转换成架构相关本地代码的流程如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/M6hEVnxhRTWbfYY_RCc7HQ/zh-cn_image_0000002063077346.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E976DEF530917AB1AB351E3CF2EDF98276ABE1A6638BFD0F8982F9B14822113)

