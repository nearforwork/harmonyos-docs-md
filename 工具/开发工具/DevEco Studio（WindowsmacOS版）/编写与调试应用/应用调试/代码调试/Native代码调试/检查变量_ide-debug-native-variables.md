# 检查变量

调试时，在"Variables"页面查看变量，支持查看全局/静态变量、寄存器变量和局部变量。

## 查看全局/静态变量

点击"Edit Configurations..."打开调试配置，在 native 调试配置界面中勾选"Show static/global variables in the Variables Pane"，调试过程中变量列表会展示全局/静态变量。

## Simplify STL

在菜单栏点击"File > Settings（macOS为DevEco Studio > Preferences/Settings） > Build, Execution, Deployment > Debugger > C++ Debugger"，通过勾选"Display STL variables as visualization in the Variables Pane"在变量列表中展示简化后的 STL 变量值，或去掉勾选以展示其原始结构。

## 变量监视

在"Watches"列表中输入表达式，然后点击Add to Watches 图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/EVhUe1xASHKyZJj-DQq1vQ/zh-cn_image_0000002821823885.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=025828F3197D5340B8E7F4B205798B870B7B05490901480501208F62DD774456)，或在某个变量右键菜单中的"Add to Watches"添加监视的表达式，在每次程序停住之后会计算表达式的值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/6V-gir_qS4yFkrhyelmlKA/zh-cn_image_0000002793023940.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=598CABA1C0EFCB7C610EEA4AEA0E2BB15C14D373C0B6AD0101E601259CC195D6)

## 表达式求值

通过点击"Evaluate Expression..."按钮，或Watches 页面中的输入行中，输入表达式进行计算。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/Tdb49Cz_RuSNURbAASiDvw/zh-cn_image_0000002821743879.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=90AA26A05F8355EEC97B811EABFFFF54B9E1D61BEC4D585B529ACB4F2183F4AD)

## 查看十六进制视图

在"Variables"页面点击鼠标右键，弹出框中选择"Show As Hex Values"，此时页面中的整型变量会以十六进制进行展示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/wNc3djRMTeuunoT1xHOPuw/zh-cn_image_0000002792863978.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=A64DF08351544343716E392776C6480CBF2BE13DC0C44FCFAB3258F4345A32F0)

## 查看函数返回值

当使用"Step Out"从一个函数内步出后，变量列表中的"ReturnValues"会展示所步出函数的返回值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/RbRF1LHnSFSMh80JqzE14Q/zh-cn_image_0000002793023936.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9AAF2F486B3F75467230EB5BAD0DCC850CA019E2DE8CE69961CFA1E921056EF)
> 说明
>
> * 无法查看长度超过64位的数据结构。
> * 无法查看引用类型返回值。
> * Step Out返回的位置存在断点时，无法查看函数返回值。

## 其他说明

对于特定类型的变量，还支持查看bitmap预览、查看较长的字符串等功能。

* ...View Bitmap：支持在调试时查看bitmap预览。


* ...View：支持展开查看较长的字符串。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/vc-ysut6T1ee8xDA6mA9Bw/zh-cn_image_0000002821743881.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=22EB5998FEBE8C46255E4FD1944374AEFD90B9E924ABA1BCD5C8DDB277544A3D)

