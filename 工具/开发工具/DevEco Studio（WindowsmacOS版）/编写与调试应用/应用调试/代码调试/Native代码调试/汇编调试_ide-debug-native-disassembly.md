# 汇编调试

DevEco Studio支持查看汇编代码并进行调试，此外，当程序中断到没有源码的位置时（如step into到一个没有调试信息的函数中），DevEco Studio会打开汇编视图，让您了解程序当前停住的地址及对应的汇编代码。

## 汇编视图

在某一个堆栈处右键，在弹出菜单中选择"**Disassemble Frame**"，可以查看该栈帧对应的汇编代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/UHIEY6XZRoaTJTU-kGdkPg/zh-cn_image_0000002792863772.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=97D4D4640F9C61159762EC6DC83EEAFFB57373717092024CBF83347B1A8B8409)

支持在汇编视图中展示源码、函数名，可以跳转到对应源代码，汇编视图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/W158LP3WSeqSoWIj-2zzYQ/zh-cn_image_0000002821743677.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5CB27484FA183F4AD87BAC874CF238218BADCD0C81DE014E423B31478DFDFAA)

## 汇编断点

可以在汇编视图设置断点，程序运行到对应地址时中断。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/ja563fGISIiS4a57zqGwiw/zh-cn_image_0000002792863774.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=D704B282AB61C7C7E9267C6D301A2398CB451E70F06521CF22F309B6EE619815)

## 单步调试

汇编视图下，单步按钮默认以汇编指令级别进行单步调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/exu71JjmRXeBS_Wb_59FDA/zh-cn_image_0000002793023732.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABEC860CDEA1A974089A53D8107E1F98DF5DCAC491492FC8ECC43383EB2069DD)

