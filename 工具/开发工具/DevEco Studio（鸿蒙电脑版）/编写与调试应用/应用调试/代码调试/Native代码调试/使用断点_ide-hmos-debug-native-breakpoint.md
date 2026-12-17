# 使用断点

点击编辑器左侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/usCIeTOZRjSygtS5K-CxsQ/zh-cn_image_0000002810167064.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=FEAFE6FAD1252E00E0271687DF103EF7E2EC67D692773EA4E652D2F6D3EC3D2B "单击放大")图标，打开断点管理界面进行断点管理。

* 勾选复选框，启用该断点。
* 取消勾选复选框，禁用该断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/DKnYX5HZRdK7gRLIQeVZng/zh-cn_image_0000002810327056.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=57B3CC2F42FB301F42D310617C6FEA0A3A3F2AA3F2CF67761E7864EA86E77EDB)

## 条件断点

在编辑器行号侧边栏单击鼠标右键，选择**添加条件** **断点**并在输入框中设置表达式作为条件，使程序运行到断点且满足设置的条件时才会中断进程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/HxeD8dalRhme0SkYInZHOQ/zh-cn_image_0000002838447005.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACF251FFD6E94B4E916E3B9BA74FD5D7A436B5B7C4C76940C4A4D8C4FC984CD3)

## 日志断点

在编辑器行号侧边栏单击鼠标右键，选择**添加记录点**设置日志断点，在输入框中添加表达式，可以使进程运行到断点时在console窗口打印相应日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/Do_-365cTbSECZ1vLpDMhQ/zh-cn_image_0000002838446999.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA1369CE317E270B654C2F6620B03061C29048DAD56E30AD6B86778C08E527F3)
> 说明
>
> 未勾选**启用**的断点不会打印日志。

## 临时断点

临时断点允许开发者在光标停留处设置断点，点击调试器![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/LfmrsJWNTX2h4-teCXctgA/zh-cn_image_0000002810167066.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=D89560FBE110D3029E6DBFF19BBCDB321B55BFDA52AF41C64263F4639FB6F387 "单击放大")图标，断点运行至光标停留处。该断点只生效一次，生效后该断点会被删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/KA-Vl_6zT7KO7SQhuoODeg/zh-cn_image_0000002838366985.gif?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=13BF89CB792CF6AC5FA256B64DCB32E38FC4FDAC7507904D6ADE6CABBA43746D "单击放大")

## 函数断点

也称为方法断点或符号断点，使用函数名设置断点，当程序运行到对应函数时，中断进程。

在断点管理界面中点击"+"，在弹出窗口中填写函数名，添加函数断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/QWC_GP4tSn-JTVhYbX8e2Q/zh-cn_image_0000002838366995.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE96D42B1C609A27A1849FD44C5C309E38357DAD5AB5E183CD5BC4A7D488CF41)

## 异常断点

异常断点可以使程序运行到抛异常或捕获异常的代码处停住。
> 说明
>
> 其他系统异常，如SIGSEGV等信号量异常会默认捕获并中断进程。

在断点管理界面中勾选**catch catch** 和**catch throw**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/m8JfxTttQSKaJTqRpAxiCA/zh-cn_image_0000002838366991.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=50404DB889BB281B5CE22E10955C83CDBD0C8B0F8FADC291853B519CE61D83B4)

## 数据断点

支持三种类型的数据断点，即变量被读、被写、被读写时中断进程。

在变量列表中对某一个变量右键，在菜单中选择添加数据断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/4OdmUN4wRPiBU_DZOLoYUw/zh-cn_image_0000002810167072.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=5729ABFDA81BCC5E8860880B8A88B8B0C49ACA6736D708C20C4295A51FC4E61C)

在断点管理界面进行查看和禁用/启用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/VrnVVmiFR-6qYh0_JIn4dw/zh-cn_image_0000002810327052.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=8609DE6D298144FEA44B48689A5C68D558CD89CAF6F50AC16E56D74847D98CB6)
> 说明
>
> 1. 数据断点支持的类型受硬件限制，支持设置数据断点的变量类型size不能超过硬件支持的范围；
> 2. 受硬件限制，最多同时设置2个数据断点；
> 3. 对局部变量设置的数据断点，需要在离开作用域时手动删除，否则会由于变量地址被重用导致进程中断。

