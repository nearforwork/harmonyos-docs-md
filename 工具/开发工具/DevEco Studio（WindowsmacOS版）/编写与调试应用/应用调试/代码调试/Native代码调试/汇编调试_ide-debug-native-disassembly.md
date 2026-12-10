# 汇编调试

DevEco Studio支持查看汇编代码并进行调试，此外，当程序中断到没有源码的位置时（如step into到一个没有调试信息的函数中），DevEco Studio会打开汇编视图，让您了解程序当前停住的地址及对应的汇编代码。

## 汇编视图

在某一个堆栈处右键，在弹出菜单中选择"**Disassemble Frame**"，可以查看该栈帧对应的汇编代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/f5yv5v-MSi65AtMckGB_dw/zh-cn_image_0000002792863772.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC5D57849F22C0F8E2B8937B2AC2FA1B36CDA7268774B28E67D4686B177085BF)

支持在汇编视图中展示源码、函数名，可以跳转到对应源代码，汇编视图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/t6GS_yJiRmaey9Or_fnUvQ/zh-cn_image_0000002821743677.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=3ECC1EF8A92359BF4A157C43888D3E346892355604C5EF8A559D5BDE4DAE0E6D)

## 汇编断点

可以在汇编视图设置断点，程序运行到对应地址时中断。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/rmrb72ZiQ2S4TBrNrkFxCQ/zh-cn_image_0000002792863774.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BBA111C2462A70BDC2C36CE0C8A3458D8B59FA4CE273C111BBE69561B6D32E9)

## 单步调试

汇编视图下，单步按钮默认以汇编指令级别进行单步调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/KYLblRg3T0iU6VgOleaSgA/zh-cn_image_0000002793023732.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=30DDEF94D66A6327D09B7B8A64DD90F62144B9E68811EB842F6BA46A3C2A6604)

