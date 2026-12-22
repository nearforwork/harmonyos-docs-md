# 检查变量

调试时，在"Variables"页面查看变量，支持查看全局/静态变量、寄存器变量和局部变量。

## 查看全局/静态变量

点击"Edit Configurations..."打开调试配置，在 native 调试配置界面中勾选"Show static/global variables in the Variables Pane"，调试过程中变量列表会展示全局/静态变量。

## Simplify STL

在菜单栏点击"File > Settings（macOS为DevEco Studio > Preferences/Settings） > Build, Execution, Deployment > Debugger > C++ Debugger"，通过勾选"Display STL variables as visualization in the Variables Pane"在变量列表中展示简化后的 STL 变量值，或去掉勾选以展示其原始结构。

## 变量监视

在"Watches"列表中输入表达式，然后点击Add to Watches 图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/tLkXMzb6Tv2sjA3SzihMZg/zh-cn_image_0000002810432136.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=19670BAFD86A3FDFD97FC74562DFD4D4289032AF556F7D9035E508C7F7D2730A)，或在某个变量右键菜单中的"Add to Watches"添加监视的表达式，在每次程序停住之后会计算表达式的值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/y2bjhV2NTaWwSC7hl86uFA/zh-cn_image_0000002810592130.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBEBB185B1AF58C08E27288C3290AABEAC4B07FDED1D16E82D283FAC426F62B7)

## 表达式求值

通过点击"Evaluate Expression..."按钮，或Watches 页面中的输入行中，输入表达式进行计算。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/poQXEpsMTpW1SGAhQi5HPQ/zh-cn_image_0000002838592049.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDD60060AA45FD1839738E881E4524FCE9A1267111B9F0BCBA2FA6944A28CEC8)

## 查看十六进制视图

在"Variables"页面点击鼠标右键，弹出框中选择"Show As Hex Values"，此时页面中的整型变量会以十六进制进行展示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/Zdrkkr1MST22guwPBQ7tgQ/zh-cn_image_0000002838712067.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=87F35E213B54C606174A44DC74800FB50D0245252ACDF5DAF0E7679DE99C1126)

## 查看函数返回值

当使用"Step Out"从一个函数内步出后，变量列表中的"ReturnValues"会展示所步出函数的返回值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/zDIKJuWcRVaVe0gW8QgOAQ/zh-cn_image_0000002810432138.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FFF5111EC6DB3BD61B36CB67A7C7B170E837DD02E887DF8E0DCC37CB234C45A)
> 说明
>
> * 无法查看长度超过64位的数据结构。
> * 无法查看引用类型返回值。
> * Step Out返回的位置存在断点时，无法查看函数返回值。

## 其他说明

对于特定类型的变量，还支持查看bitmap预览、查看较长的字符串等功能。

* ...View Bitmap：支持在调试时查看bitmap预览。


* ...View：支持展开查看较长的字符串。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/nQdC2-OXS_mvwhzUd4ge5A/zh-cn_image_0000002838592047.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=600E4042876840CE36B4358F7F85C737D87D32B190200783D4E210876C554DEA)

