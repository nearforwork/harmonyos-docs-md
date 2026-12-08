# 汇编调试

DevEco Studio支持查看汇编代码并进行调试，此外，当程序中断到没有源码的位置时（如step into到一个没有调试信息的函数中），DevEco Studio会打开汇编视图，让您了解程序当前停住的地址及对应的汇编代码。

## 汇编视图

在某一个堆栈处右键，在弹出菜单中选择"**Disassemble Frame**"，可以查看该栈帧对应的汇编代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/v-APpOhVQGmWMBXUJMeN8A/zh-cn_image_0000002792863772.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D2E6F53AB65372B3DFC93768C4AD1BF581503E1E793FD07C63F1B27CF225DCE)

支持在汇编视图中展示源码、函数名，可以跳转到对应源代码，汇编视图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/afQhF4SqS7SmtbJtYQ4gJg/zh-cn_image_0000002821743677.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8BCD221D9BE7ADF89D69A783F98440417D35C77FDA16D049EB7FA5F93452A74)

## 汇编断点

可以在汇编视图设置断点，程序运行到对应地址时中断。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/nb79R33qSMCqZI3S6Zq-tQ/zh-cn_image_0000002792863774.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=764D002AC6EE0785FB172F4D0E1A9BBC9FB4CD2967AAD4D0CEE66C650AD7D490)

## 单步调试

汇编视图下，单步按钮默认以汇编指令级别进行单步调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/fXe1sd93Sbmd9GfF5xFFxw/zh-cn_image_0000002793023732.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B6985B99AC6B9D90225425B9D9C2279F9FFE7AE3D9904E350376151DFD099B3)

