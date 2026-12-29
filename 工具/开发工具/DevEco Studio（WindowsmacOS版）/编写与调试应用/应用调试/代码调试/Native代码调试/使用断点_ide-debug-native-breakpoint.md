# 使用断点

点击**View Breakpoints** 图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/wS2WWdqzTX2wpp3lcMZtcw/zh-cn_image_0000002821742715.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBEE74F1C586DC2C9EE276A49B96F5C4E969A4EF32A5C3E1D4AC66F29436BD80)可以打开断点管理界面，您可以在断点管理界面查看或更改您的断点。

* 勾选 Enable ，使能该断点。
* 勾选 Suspend execution ，使程序运行到断点时中断。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/dIjdYVPvQ3yCpOaU0mNimg/zh-cn_image_0000002792862800.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=651160E59ADBA1A05D380D4499392B3BF4EE7C361D68DAE15236B952B81D55C6)

## 条件断点

在某个断点的配置中，勾选Condition，并设置表达式作为条件，使程序运行到断点且满足设置的条件时才会中断进程。

## 日志断点

在某个断点的配置中，勾选以下类型的log，可以使进程运行到断点时在 console 窗口打印相应 log。

* 勾选"Breakpoint hit"message，程序运行到断点时，打印"Breakpoint reached"。
* 勾选 Stack trace，程序运行到断点时，打印当前线程的堆栈。
* 勾选 Evaluate and log，并添加表达式，程序运行到断点时，打印表达式的值。

> 说明
>
> 未勾选 Enable 的断点不会打印日志，未勾选 Suspend execution 的断点会打印日志，不满足所设置的 Condition 的断点不会打印日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/0YjOiU1ZTFKx3qELQbzY2Q/zh-cn_image_0000002792862810.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=31778F3FDCFBF758A3B0B2BB459ABA2581E7228EFCC073561CFD8B70746AC8FA)

## 临时断点

在某个断点的配置中，勾选 Remove once hit，该断点只生效一次，生效后该断点会被删除。

## 函数断点

也叫方法断点或符号断点，使用函数名设置断点，当程序运行到对应函数时，中断进程。

在断点管理界面中点击"+"->"Cpp Symbolic Breakpoints"，在弹出窗口中填写函数名和模块名（模块名可缺省），添加函数断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/_vICAroSQYauXUWS4Xu2dg/zh-cn_image_0000002821822715.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=B84E7395356F673BE961FEAF1C86E984B50F8C3A1D900DEC3BECC0D55E9B05AF)

## 异常断点

异常断点可以使程序运行到抛异常或捕获异常的代码处停住。
> 说明
>
> 其他系统异常，如 SIGSEGV 等信号异常会默认捕获并中断进程。

在断点管理界面中点选 "Cpp Exception Breakpoints" 下的 "Any exception"，勾选 Enable 使能异常断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/OewrxAcqRz-vl112LdZCHg/zh-cn_image_0000002792862802.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=44A275089428494C17FE130096AD79B1196003C725935D65D297B8497E34A8D0)

## 数据断点

支持三种类型的数据断点，即变量被读、被写、被读写时中断进程。

在变量列表中对某一个变量右键，在菜单中选择添加数据断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/fwtJ9uJlRKClFFVSwVuRxw/zh-cn_image_0000002792862806.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=9558DDD425684AAB7E9B06E3564DB0477E36EA2CEC1116593DB6569E0C7CD9EE)

在断点管理界面进行查看和修改。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/W8kPVSTTTzSwJwgZkqXC1A/zh-cn_image_0000002821742707.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5E72B5520752883A7FAF9A09742B7E0D5E0110F7E9F391DC405469DD8437AC8)
> 说明
>
> 1. 数据断点支持的类型受硬件限制，支持设置数据断点的变量类型 size 不能超过硬件支持的范围；
> 2. 受硬件限制，最多同时设置 2 个数据断点；
> 3. 对局部变量设置的数据断点，需要在离开作用域时手动删除，否则会由于变量地址被重用导致进程中断。

