# 使用断点

DevEco Studio ArkTS代码调试支持行断点、日志断点等多种类型的断点，这些断点可以触发不同的操作。

## 行断点

行断点是最常见的类型，用于在指定的代码行暂停应用的执行，在暂停时，可以检查变量，对表达式求值，然后逐行执行，以确定运行时错误的原因。

如需添加行断点，请按以下步骤操作：

1. 找到需要暂停执行的代码行。
2. 点击该代码行的左侧边线，或将光标置于该行上并按**Ctrl + F8** （macOS为**Command+F8**）。

   当设置断点时，相应的代码行旁边会出现一个红点，如图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/hBQsGyE5TlSG9FGzDfeT2Q/zh-cn_image_0000002793023456.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=69F71408A5987CDA7F3B1659F5663A16BA16898281098C3A4A46A18F23584C35)

   在设置的断点红点处，单击鼠标右键，在Condition中可以设置条件断点，此类断点仅在满足特定条件时暂停应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/6Yy-OioFQkKYO8qhLDhVlg/zh-cn_image_0000002793023462.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=915CA7ED239427F9B4799FD32C7D53B62E7084107F6EBC5A016E7D064101997A)

3. 点击Debug图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/qSxthpjiRiyO6lzXjZbYWA/zh-cn_image_0000002821823399.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CE8C42781AE562D4DD140ABF54AD1F1484BFD94A9C4FEACC6D52FA8C5AE73DD)，开始调试。如果您的应用已经在运行，请点击Attach Debugger to Process图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/lIz8nXnkSky9oongEYzZ1g/zh-cn_image_0000002793023452.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD5D5F4368CA23B1C582601101B905C3F7B48D1F5030C528FC5AB8BF0B6C3A25)。

   当应用运行到断点处，会在断点处停住，并高亮显示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/LSyfcjsPRUeTIf-qM_3tcA/zh-cn_image_0000002793023458.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=9698AD7CFFDF7842B72A6A9FE94681BD16D85536178D072F2D37FD4368129CA1)

## 日志断点

在[BreakPoints](#section168791742202819)某个断点的配置中，勾选以下类型的Log，可以使进程运行到断点时在Console窗口打印相应日志。

* 勾选**"Breakpoint hit"message**，程序运行到断点时，打印"Breakpoint reached"。
* 勾选**Stack trace**，程序运行到断点时，打印当前线程的堆栈。
* 勾选**Evaluate and log**，并添加表达式，程序运行到断点时，打印表达式的值。

> 说明
>
> 未勾选Enable的断点不会打印日志，未勾选Suspend execution的断点会打印日志，不满足所设置的Condition的断点不会打印日志。

## 临时断点

在[BreakPoints](#section168791742202819)某个断点的配置中，勾选**Remove once hit**，该断点只生效一次，生效后该断点会被删除。

## 函数断点

从DevEco Studio 6.0.0 Beta2版本开始，支持在ArkTS代码中设置函数断点。

函数断点也叫方法断点或符号断点，使用函数名设置断点，当程序运行到对应函数时，中断进程。

在[BreakPoints](#section168791742202819)中，点击**+ > ArkTS Symbolic Breakpoints**，在弹出窗口中填写函数名，添加函数断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/CqBWjWtdRjyU2tUlq3SONw/zh-cn_image_0000002821743387.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7378D90A135C0FDFE4D82D910FE0BEC2889FD2C138CE683527D213F65132FF1) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/eDE3_3kCRMKP3zJnTJGHAA/zh-cn_image_0000002821743383.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=9764FDA3E93AD38B96BA8FFBFF0A7916A1540189690C0ED72119D67F67864C44)
> 说明
>
> DevEco Studio 6.0.1 Release及以下版本，调试过程中如果命中在C++断点，则无法添加和移除ArkTS函数断点，6.0.2 Beta1及以上版本，支持添加和移除。

## 异常断点

异常断点会在应用执行时发生异常的地方暂停应用。

在[BreakPoints](#section168791742202819)中，勾选**ArkTS/JS Exception Breakpoints**，开启异常断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/0yKw91pbTHClRWFH-7XvFw/zh-cn_image_0000002821823395.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=C975004CD6B2A5FE3036CE0A709504E118A4A12205298575F26B61CE6F9AEBF5)

当调试应用程序中出现异常时，会在异常处高亮，并且代码左侧有![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/S-9S2RZ9RLqvgCVHiEQ23A/zh-cn_image_0000002821823407.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE3114BE4CEFCCB8559430E236816F3AB7046C9CF9D23558760F10ED5D15532C)标志，并展示当前Frames和Variable，以及错误信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/-xq1wFZtT0eAExhVS3cpOw/zh-cn_image_0000002821823389.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=86DEBC30A2FB19142384379EC77A512B0094C79B68164499B6E15BC5B930BF2A)

## 断点管理

在设置的程序断点红点处，单击鼠标右键。然后单击**More** 或按快捷键**Ctrl+Shift+F8** （macOS为**Shift+Command+F8**），可以管理断点。

或者在"Debug"窗口中点击**View Breakpoints** 图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/yGsIMTyKS4SV_CDgc7kCPA/zh-cn_image_0000002793023444.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=27DE01F131B86AB5E3B6577485D36BDA3A455C82F0C45B2BA18983A5BA50CDA6)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/W0KxTre-SXu_wbkGOaOrIw/zh-cn_image_0000002821743399.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=D17E4C059D818E07713ADA1C03A2D269A61D149F9642D2F480346CB5CE65D34B)

