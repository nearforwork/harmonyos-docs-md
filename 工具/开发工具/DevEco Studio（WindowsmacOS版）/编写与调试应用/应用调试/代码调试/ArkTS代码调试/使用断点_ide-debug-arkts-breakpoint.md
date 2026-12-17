# 使用断点

DevEco Studio ArkTS代码调试支持行断点、日志断点等多种类型的断点，这些断点可以触发不同的操作。

## 行断点

行断点是最常见的类型，用于在指定的代码行暂停应用的执行，在暂停时，可以检查变量，对表达式求值，然后逐行执行，以确定运行时错误的原因。

如需添加行断点，请按以下步骤操作：

1. 找到需要暂停执行的代码行。
2. 点击该代码行的左侧边线，或将光标置于该行上并按**Ctrl + F8** （macOS为**Command+F8**）。

   当设置断点时，相应的代码行旁边会出现一个红点，如图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/qyDnbCOKSRWzV8BK6Hx98w/zh-cn_image_0000002793023456.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C03AC71C80A21B3004439E8E0C40450AD72C0E65D8D645F87482BA92F655EEC)

   在设置的断点红点处，单击鼠标右键，在Condition中可以设置条件断点，此类断点仅在满足特定条件时暂停应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/FUC1EQF2Rqu29asJcCWLmw/zh-cn_image_0000002793023462.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=46914FAE8B13D216AD6BD00321AE366E5CC6615AE33FB767635DB6DB5D1A6E19)

3. 点击Debug图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/7oiv8WxLSAaapS-tOvCihg/zh-cn_image_0000002821823399.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=A02BBEE59C8C547C0EED03132FFAAB7D6F2D0E976720B26C98B3954B9F6FFA43)，开始调试。如果您的应用已经在运行，请点击Attach Debugger to Process图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/02sYd6JbQ1Grapl81RHb2A/zh-cn_image_0000002793023452.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=239B1EE9246A2E35F3A2A28190FFD1CB7040919FE452F85C4940F12BF9E0861F)。

   当应用运行到断点处，会在断点处停住，并高亮显示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/Jouz9rToQVW7au6wajND0g/zh-cn_image_0000002793023458.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=E58C15450D0399346B02CE001E64DBE5879543734D849E78539A2AED8B4B6131)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/IZ8m7MK7QSms_n-Wtlf1qg/zh-cn_image_0000002821743387.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E122EFDCFA93A159A1D2417B2DEB328046E631360514C45828556FE493282A9) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/CkIgVzcVTZa-ZkF2RyinGg/zh-cn_image_0000002821743383.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA429E0BE67F00032AE9207459BBAE09F62CB409415AD23ED0A693EC861FE758)
> 说明
>
> DevEco Studio 6.0.1 Release及以下版本，调试过程中如果命中在C++断点，则无法添加和移除ArkTS函数断点，6.0.2 Beta1及以上版本，支持添加和移除。

## 异常断点

异常断点会在应用执行时发生异常的地方暂停应用。

在[BreakPoints](#section168791742202819)中，勾选**ArkTS/JS Exception Breakpoints**，开启异常断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/fdEhTPquRAmpr0HJm1i5GQ/zh-cn_image_0000002821823395.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B1C2311CCFCF819E801F98C9608CD7A5119FB8925325F7BB1181BE403F912BC)

当调试应用程序中出现异常时，会在异常处高亮，并且代码左侧有![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/GqhEKXpvQhim7EL8OmQwvQ/zh-cn_image_0000002821823407.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=69FE599647501A8C291569EFCDEA3726C19945C20BB2A242F63B704694C69936)标志，并展示当前Frames和Variable，以及错误信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/mHveMGbKSKKXtpxn652Cjw/zh-cn_image_0000002821823389.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B6DF6E36A378B29A1DD7AFBFB5ED35E6BCD3937F14E4675C258BE8007A0A5F3)

## 断点管理

在设置的程序断点红点处，单击鼠标右键。然后单击**More** 或按快捷键**Ctrl+Shift+F8** （macOS为**Shift+Command+F8**），可以管理断点。

或者在"Debug"窗口中点击**View Breakpoints** 图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/M1P9V6j5TWCjNHsRYdvF1A/zh-cn_image_0000002793023444.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8BA4A9FB03E1E0EF99DB52C465E6B8FB506E52041C4E24232A5AA6E93EB2A24)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/xyluEHl8SO6IKkMNRhU_Qg/zh-cn_image_0000002821743399.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=036AFB949D4D4D6BEEAA94278F16D2D38A5729CC20826EB640B7707143E6052B)

