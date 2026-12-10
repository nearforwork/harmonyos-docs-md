# 使用断点

点击编辑器左侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/JpX3nmLDS8WJmEAppofaMg/zh-cn_image_0000002827191047.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=34480278E12CBB069D2484696D02AD086543DD1A0C8D51107823D6283539E151 "单击放大")图标，打开断点管理界面进行断点管理。

* 勾选复选框，启用该断点。
* 取消勾选复选框，禁用该断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/Mk8fCuwHSS2wA6I3atnRYQ/zh-cn_image_0000002827031089.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=C85F76BD65D2152DD8664D4F8E85692111D435DBDDBAEA0C52EDFB6F1213B6D3)

## 条件断点

在编辑器行号侧边栏单击鼠标右键，选择**添加条件** **断点**并在输入框中设置表达式作为条件，使程序运行到断点且满足设置的条件时才会中断进程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/fTSn1YB4Rte6MliCqj-Zkw/zh-cn_image_0000002798591206.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C10456DFF4AA488DB6F8535170BAC0623FE523DBAB08402210A7C40E0DB4FBC)

## 日志断点

在编辑器行号侧边栏单击鼠标右键，选择**添加记录点**设置日志断点，在输入框中添加表达式，可以使进程运行到断点时在console窗口打印相应日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/-XYCBPBFTiG0oCK9r8v7Og/zh-cn_image_0000002827031093.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FEB0FAF16D63CA0F4DD4FBFEF917A695D5BB867AE3049FA43F50BAD4FDD7F74)
> 说明
>
> 未勾选**启用**的断点不会打印日志。

## 临时断点

临时断点允许开发者在光标停留处设置断点，点击调试器![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/KDphM3kgQkGLO2cA3rBPew/zh-cn_image_0000002798751118.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=361CA10527BFF299A8C2D5779B91E2C28E26730638C98C4DEDD3F8F469122260 "单击放大")图标，断点运行至光标停留处。该断点只生效一次，生效后该断点会被删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/7OUCH72cQCqjj6dM9zbazQ/zh-cn_image_0000002798751122.gif?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=F85B1826CD1E3622B4A48E3BAA4366B1B5CACDCA8A8962E6CCCAB4E17103E280 "单击放大")

## 函数断点

也称为方法断点或符号断点，使用函数名设置断点，当程序运行到对应函数时，中断进程。

在断点管理界面中点击"+"，在弹出窗口中填写函数名，添加函数断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/DcKsnbJ2SzyglD9oxSsPMw/zh-cn_image_0000002798591200.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=42C19AC4B41F542183A7A2505969EDC085ED06931DE23CA2CB5D63F345DB4F1C)

## 异常断点

异常断点可以使程序运行到抛异常或捕获异常的代码处停住。
> 说明
>
> 其他系统异常，如SIGSEGV等信号量异常会默认捕获并中断进程。

在断点管理界面中勾选**catch catch** 和**catch throw**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/0pNYJflSTQCCnZk7sh3rTQ/zh-cn_image_0000002827191049.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E35690498CDAF991DF544B05A0259E4A2324CA0211A8116534DC25CFEDDD20D)

## 数据断点

支持三种类型的数据断点，即变量被读、被写、被读写时中断进程。

在变量列表中对某一个变量右键，在菜单中选择添加数据断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/J-7czxjyQ4a5dRkvsgCamQ/zh-cn_image_0000002827191045.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C41008C36C23F7B518B9BEC043D36B0C38AEF78640D4EA6D00662C1CCB40777)

在断点管理界面进行查看和禁用/启用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/c8axeIPdQ96gtRCfdeLvgw/zh-cn_image_0000002798751120.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=898DB1D1EE12045F370777D7B501FD06A554478910CCBBFC6C9765A6AAEE8822)
> 说明
>
> 1. 数据断点支持的类型受硬件限制，支持设置数据断点的变量类型size不能超过硬件支持的范围；
> 2. 受硬件限制，最多同时设置2个数据断点；
> 3. 对局部变量设置的数据断点，需要在离开作用域时手动删除，否则会由于变量地址被重用导致进程中断。

