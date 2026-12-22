# 使用断点

点击编辑器左侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/h1HPQvhsT6K-51jaYpmUMg/zh-cn_image_0000002810167064.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=86739ED7506610544076377EF0EB690B7AE9BC23028F789709ACB3A8A216C511 "单击放大")图标，打开断点管理界面进行断点管理。

* 勾选复选框，启用该断点。
* 取消勾选复选框，禁用该断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/Da1FpIMbQ9aisSMOM-g1Rg/zh-cn_image_0000002810327056.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=445BCD05EC7E6E3A706A26BE52016DF33C1292F8CE87A8FC915C6E54E2BA2FAD)

## 条件断点

在编辑器行号侧边栏单击鼠标右键，选择**添加条件** **断点**并在输入框中设置表达式作为条件，使程序运行到断点且满足设置的条件时才会中断进程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/8mg2ZfGHRXCTS98YVBAQbw/zh-cn_image_0000002838447005.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=1349B968434720ECDCE1C37D37AE0A37B5D0A2D2EB9F7AF12ABDD1BD0D2EA374)

## 日志断点

在编辑器行号侧边栏单击鼠标右键，选择**添加记录点**设置日志断点，在输入框中添加表达式，可以使进程运行到断点时在console窗口打印相应日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/zT6Dq8HVRoK9Dm4AOA4r4A/zh-cn_image_0000002838446999.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=CEF248C23A5F7A969D2B2D485BB1C14F5D56D9C3539E438301639BFD85071775)
> 说明
>
> 未勾选**启用**的断点不会打印日志。

## 临时断点

临时断点允许开发者在光标停留处设置断点，点击调试器![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/wFCFOFFdTbeRQa0eKtRhcg/zh-cn_image_0000002810167066.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=635CA9EE79C3EACC82CA52B81FC8CA4649820647F0A23A3C0B155FF839EC0942 "单击放大")图标，断点运行至光标停留处。该断点只生效一次，生效后该断点会被删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/15P_a4mPSpKBgaBdQ6Ju-g/zh-cn_image_0000002838366985.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=A482BCFADC834DA1F6461CD0A619C770FE149DBF26FE7ECC2851666EE463D241 "单击放大")

## 函数断点

也称为方法断点或符号断点，使用函数名设置断点，当程序运行到对应函数时，中断进程。

在断点管理界面中点击"+"，在弹出窗口中填写函数名，添加函数断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/SeSgkEclSaSq4LPcmEGo-g/zh-cn_image_0000002838366995.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB70B2183613D702F020DEC269C7CDF437D9571ED5399BE81B54C8DCCFA2E04A)

## 异常断点

异常断点可以使程序运行到抛异常或捕获异常的代码处停住。
> 说明
>
> 其他系统异常，如SIGSEGV等信号量异常会默认捕获并中断进程。

在断点管理界面中勾选**catch catch** 和**catch throw**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/svLzHS2IRP6_4ohZK6k_9Q/zh-cn_image_0000002838366991.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=60A9AD256713C002283B80F4D79EFB6655CDE4D73DB239FFF93A8C4F98C53ECC)

## 数据断点

支持三种类型的数据断点，即变量被读、被写、被读写时中断进程。

在变量列表中对某一个变量右键，在菜单中选择添加数据断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/AJ1ifOhZR-2JNbgRJe_QOg/zh-cn_image_0000002810167072.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=709E20B064E6EA51D3038804FFCB6EAD383E30EF27C3B30B21D391A7012F909E)

在断点管理界面进行查看和禁用/启用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/_NFZJl7_QmusCEHIL8e_2A/zh-cn_image_0000002810327052.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DD30CD65494F34E6EF3B7B5285D25EA1036F98DB8B38B7E71C380521B05C022)
> 说明
>
> 1. 数据断点支持的类型受硬件限制，支持设置数据断点的变量类型size不能超过硬件支持的范围；
> 2. 受硬件限制，最多同时设置2个数据断点；
> 3. 对局部变量设置的数据断点，需要在离开作用域时手动删除，否则会由于变量地址被重用导致进程中断。

