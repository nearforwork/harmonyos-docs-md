# 汇编调试

DevEco Studio支持查看汇编代码并进行调试，此外，当程序中断到没有源码的位置时（如step into到一个没有调试信息的函数中），DevEco Studio会打开汇编视图，让您了解程序当前停住的地址及对应的汇编代码。

## 汇编视图

在某一个堆栈处右键，在弹出菜单中选择"**Disassemble Frame**"，可以查看该栈帧对应的汇编代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/5UEzflaFSH-aiquZOWyVnA/zh-cn_image_0000002792863772.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F8B912E7BA9D1749436EC2FF022D4FA5529A491E00D34EB1F9D090450837B9B)

支持在汇编视图中展示源码、函数名，可以跳转到对应源代码，汇编视图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/O3sxZtUISguUviuvjwlfsA/zh-cn_image_0000002821743677.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0143A535C3C4FDB5920EB3E785C90CB1BB137CC0683CC02F5DFE0004D4A73C3)

## 汇编断点

可以在汇编视图设置断点，程序运行到对应地址时中断。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/snh4wPW7Rzu5Gyn4bCyr2Q/zh-cn_image_0000002792863774.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C67A2E42B419D1872D85BEC3BD510DA9F33D2E7FB45ACF349EF15331331C530)

## 单步调试

汇编视图下，单步按钮默认以汇编指令级别进行单步调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/gt7k9XORT1aMia3c8rUNPw/zh-cn_image_0000002793023732.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9E47BD5945E054C2353C14F76F5E2DF3D751E013396E96F3640DFD8E786B7AB)

