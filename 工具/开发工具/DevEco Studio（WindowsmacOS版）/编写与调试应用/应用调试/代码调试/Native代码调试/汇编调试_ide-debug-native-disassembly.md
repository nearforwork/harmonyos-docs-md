# 汇编调试

DevEco Studio支持查看汇编代码并进行调试，此外，当程序中断到没有源码的位置时（如step into到一个没有调试信息的函数中），DevEco Studio会打开汇编视图，让您了解程序当前停住的地址及对应的汇编代码。

## 汇编视图

在某一个堆栈处右键，在弹出菜单中选择"**Disassemble Frame**"，可以查看该栈帧对应的汇编代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/_iNZ9biRQWKAogWWe8ozBA/zh-cn_image_0000002810591962.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=27CF0449FE190AD0EF92E53DD8E55E85B7BF246BD3EA908D9381AE8892D7B92D)

支持在汇编视图中展示源码、函数名，可以跳转到对应源代码，汇编视图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/FVmNpuIgR7WM1hhhN9xCQw/zh-cn_image_0000002838591879.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE204F0A513BD08DD8309A74CB3C92505C7269810A8F63CF3E6CF95C91B7393C)

## 汇编断点

可以在汇编视图设置断点，程序运行到对应地址时中断。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/SXrMxLwgTC6GEGwNL-YaWw/zh-cn_image_0000002810431962.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=310EBD9B54F1D1630D9D5AF7004E4A033D6C62C081288404FED6D7C74164AC8D)

## 单步调试

汇编视图下，单步按钮默认以汇编指令级别进行单步调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/TPl5Q8RTR4G5hndiqkCGbg/zh-cn_image_0000002838711893.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=8803ADD85A704612829A71DCD00C8B6C88F44071FEFD4EA26DF7B37B7FEFAB5E)

