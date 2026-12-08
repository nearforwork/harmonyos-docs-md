# 使用断点

点击编辑器左侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/sQ7oJ6F-SxqiwhJ6iJBsfw/zh-cn_image_0000002827191047.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B5AB7A1D0B4D5BD5B40B7ADF8BE0232276262827A6B736A4481587B8F916211 "单击放大")图标，打开断点管理界面进行断点管理。

* 勾选复选框，启用该断点。
* 取消勾选复选框，禁用该断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/Dbh0xi0zS2erqJDv38PHIw/zh-cn_image_0000002827031089.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=67D7E3FA413F7E63CAF8372F9D9BAFD6F0E270B40A04289B16FEB496B6D3DCD4)

## 条件断点

在编辑器行号侧边栏单击鼠标右键，选择**添加条件** **断点**并在输入框中设置表达式作为条件，使程序运行到断点且满足设置的条件时才会中断进程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/Dgrhb8ssSkm0O_5ewefB5Q/zh-cn_image_0000002798591206.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E81950840E290B310EA497DEDCCFA331D784C923D0BB46D7B49D6305E79B6F3)

## 日志断点

在编辑器行号侧边栏单击鼠标右键，选择**添加记录点**设置日志断点，在输入框中添加表达式，可以使进程运行到断点时在console窗口打印相应日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/T5x1i0v7RoaBtkBamapUTw/zh-cn_image_0000002827031093.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D38085B481C5620813843E75B1F2C6337BA68290FB8756099BBF35CF56F1E5F)
> 说明
>
> 未勾选**启用**的断点不会打印日志。

## 临时断点

临时断点允许开发者在光标停留处设置断点，点击调试器![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/fh1C_PwtSaeKqo44R10_Mg/zh-cn_image_0000002798751118.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A1B702B5C95E588BF3111FE43A0DAFEC63249E5EF662684795741176FECBE62 "单击放大")图标，断点运行至光标停留处。该断点只生效一次，生效后该断点会被删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/x6BDNmpTSqy9Y3slaSdAHA/zh-cn_image_0000002798751122.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=55A6CBCD12BE4661595AB77D9DF893ADEC365F56F60EFE6DC359359674CFE244 "单击放大")

## 函数断点

也称为方法断点或符号断点，使用函数名设置断点，当程序运行到对应函数时，中断进程。

在断点管理界面中点击"+"，在弹出窗口中填写函数名，添加函数断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/2_zkLh7nT_2laAxtSirnZg/zh-cn_image_0000002798591200.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=28F594C0AB1C8048D9034EDF90E674E04475A312C954AA613E1590C4FBE12390)

## 异常断点

异常断点可以使程序运行到抛异常或捕获异常的代码处停住。
> 说明
>
> 其他系统异常，如SIGSEGV等信号量异常会默认捕获并中断进程。

在断点管理界面中勾选**catch catch** 和**catch throw**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/bh0lNT5FQUC6t1Pbj-DevQ/zh-cn_image_0000002827191049.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=550A5FB3B3E65C711DA1977F6CF5FCC214D58756456D5312C6E2D1CEFD7ABE93)

## 数据断点

支持三种类型的数据断点，即变量被读、被写、被读写时中断进程。

在变量列表中对某一个变量右键，在菜单中选择添加数据断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/TPXU8nP_QOCuXHO0cDyBGA/zh-cn_image_0000002827191045.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=83ECFB4E745B901B94A98775185D2693CBCFFCFEDAE4090A1B3A7F0EC541B81B)

在断点管理界面进行查看和禁用/启用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/0mdtCCP7QyiGycm3cuYKYQ/zh-cn_image_0000002798751120.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=13AD29A5308E42AE3B6C159DAD4DDE4D537B0D5F1B5EF535B9715EBBFC5F8506)
> 说明
>
> 1. 数据断点支持的类型受硬件限制，支持设置数据断点的变量类型size不能超过硬件支持的范围；
> 2. 受硬件限制，最多同时设置2个数据断点；
> 3. 对局部变量设置的数据断点，需要在离开作用域时手动删除，否则会由于变量地址被重用导致进程中断。

