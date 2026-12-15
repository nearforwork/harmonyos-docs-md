# 检查变量

调试时，在"Variables"页面查看变量，支持查看全局/静态变量、寄存器变量和局部变量。

## 查看全局/静态变量

点击"Edit Configurations..."打开调试配置，在 native 调试配置界面中勾选"Show static/global variables in the Variables Pane"，调试过程中变量列表会展示全局/静态变量。

## Simplify STL

在菜单栏点击"File > Settings（macOS为DevEco Studio > Preferences/Settings） > Build, Execution, Deployment > Debugger > C++ Debugger"，通过勾选"Display STL variables as visualization in the Variables Pane"在变量列表中展示简化后的 STL 变量值，或去掉勾选以展示其原始结构。

## 变量监视

在"Watches"列表中输入表达式，然后点击Add to Watches 图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/ul5lpAYpRhiB5aOQZRK7Pw/zh-cn_image_0000002821823885.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=934116E3CF0E03D460323BFEFBC133FB9FB6F0BEF0165AB33AFC27933268FF5E)，或在某个变量右键菜单中的"Add to Watches"添加监视的表达式，在每次程序停住之后会计算表达式的值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/BmDJg_eLQKqxStkzMRYyXg/zh-cn_image_0000002793023940.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=E954560C8DD0B4259DC3BB747CE1E989E5185EF007AED021C75301289DFAB12B)

## 表达式求值

通过点击"Evaluate Expression..."按钮，或Watches 页面中的输入行中，输入表达式进行计算。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/etpiom2TQXyotcjOa3_fZA/zh-cn_image_0000002821743879.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF924559EC1E689A55DB43C1BE681BF37EE071B2451D99FF3274935CE44BE318)

## 查看十六进制视图

在"Variables"页面点击鼠标右键，弹出框中选择"Show As Hex Values"，此时页面中的整型变量会以十六进制进行展示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/_bwA5T1ZT56Sqo2yrkAajw/zh-cn_image_0000002792863978.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=A630A61B6E2E7A373A0B33C509BE7D5C79ABDF8BCE725753080D201D8BB61C24)

## 查看函数返回值

当使用"Step Out"从一个函数内步出后，变量列表中的"ReturnValues"会展示所步出函数的返回值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/QEGIoAOBQ0u_sEqbOzEe1A/zh-cn_image_0000002793023936.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=94AE79EC0E673F08E46541F130BFABDAB39EE4F2D91EFD1C51DD68646FD13E47)
> 说明
>
> * 无法查看长度超过64位的数据结构。
> * 无法查看引用类型返回值。
> * Step Out返回的位置存在断点时，无法查看函数返回值。

## 其他说明

对于特定类型的变量，还支持查看bitmap预览、查看较长的字符串等功能。

* ...View Bitmap：支持在调试时查看bitmap预览。


* ...View：支持展开查看较长的字符串。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/ey6joUF4RKO9USYn0fw5rQ/zh-cn_image_0000002821743881.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=E80059F887FFB374AA15EF97C64D73429707168A09A17F7C879477C0B388CFE2)

