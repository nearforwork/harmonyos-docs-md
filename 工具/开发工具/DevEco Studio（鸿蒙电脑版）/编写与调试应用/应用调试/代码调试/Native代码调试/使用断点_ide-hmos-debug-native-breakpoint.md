# 使用断点

点击编辑器左侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/hCoKC4QQQlGAc4vJOB9nzg/zh-cn_image_0000002820720955.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=B664A364B2A618077D988171F9DC8BBEE7153F69B3D675D4AB0603CC26AAF5E4 "点击放大")图标，打开断点管理界面进行断点管理。

* 勾选复选框，启用该断点。
* 取消勾选复选框，禁用该断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/bV6MXtblTsyKdkYpHDHxYQ/zh-cn_image_0000002791841014.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAEEC759C8C750C5C54EDC7959E61E0D6095F8789A7F1C18284D69D52B303E65)

## 条件断点

在编辑器行号侧边栏单击鼠标右键，选择**添加条件** **断点**并在输入框中设置表达式作为条件，使程序运行到断点且满足设置的条件时才会中断进程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/uT68A_reR1aaG6NUtNIdIg/zh-cn_image_0000002792000990.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=657CDFCDB18DCB8B8606E55AA4C061EFB8179BEC89233733206C629273414904)

## 日志断点

在编辑器行号侧边栏单击鼠标右键，选择**添加记录点**设置日志断点，在输入框中添加表达式，可以使进程运行到断点时在console窗口打印相应日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/rDhY8IGNRb2eZkWG9Jy80w/zh-cn_image_0000002791841020.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=0884F3A9ED6D67484E54682BF69B9B2A99EE0B330B3FC700DC4AEFC28DC53441)
> 说明
>
> 未勾选**启用**的断点不会打印日志。

## 临时断点

临时断点允许开发者在光标停留处设置断点，点击调试器![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/bC_ScI9YSAuiGC2uyLI7NQ/zh-cn_image_0000002791841012.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8F5DBDA0058BA87A73158AC4F4545B5E152CBBF3A03BF78E6AAA8270BD6F5BC "点击放大")图标，断点运行至光标停留处。该断点只生效一次，生效后该断点会被删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/yGrFdwu2Ql6wHWoL8NkS5Q/zh-cn_image_0000002820680949.gif?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=86D85B27D45D338290A3525AA663A9E203930A52DFF9CE5936A9489C867BC066 "点击放大")

## 函数断点

也称为方法断点或符号断点，使用函数名设置断点，当程序运行到对应函数时，中断进程。

在断点管理界面中点击"+"，在弹出窗口中填写函数名，添加函数断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/KmU6SfB6SsOS2LAq4Q3rmQ/zh-cn_image_0000002792000986.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=04D06E21B34945E916AAB438EDC9FF7600FCF647FD02A185C9BADEFA59423A0E)

## 异常断点

异常断点可以使程序运行到抛异常或捕获异常的代码处停住。
> 说明
>
> 其他系统异常，如SIGSEGV等信号量异常会默认捕获并中断进程。

在断点管理界面中勾选**catch catch** 和**catch throw**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/JLqxn8aKSFOLdo_Rjzkh_w/zh-cn_image_0000002820680947.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=4754DB899668018C2EE2F15E432C4B1EA548CDCFAC8F604936975886637E2F0C)

## 数据断点

支持三种类型的数据断点，即变量被读、被写、被读写时中断进程。

在变量列表中对某一个变量右键，在菜单中选择添加数据断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/aWBtrLTNQAql7MiXTrAPRw/zh-cn_image_0000002791841016.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6B9F6DD530E443066FE39EBE15AB41247BD9DEF2F5DA7842EDFE2AEFFFF293A)

在断点管理界面进行查看和禁用/启用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/8bVreWJqSpSMUFevdJ5CvQ/zh-cn_image_0000002820680951.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF7967D182CA110107274B9E3F76824869581D89F4B800A61CEEE0DE70900556)
> 说明
>
> 1. 数据断点支持的类型受硬件限制，支持设置数据断点的变量类型size不能超过硬件支持的范围；
> 2. 受硬件限制，最多同时设置2个数据断点；
> 3. 对局部变量设置的数据断点，需要在离开作用域时手动删除，否则会由于变量地址被重用导致进程中断。

