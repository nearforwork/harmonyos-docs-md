# 使用断点

鸿蒙电脑DevEco Studio ArkTS代码调试支持行断点、日志断点等多种不同类型的断点，这些断点可以触发不同的操作。

## 行断点

行断点是最常见的类型，用于在指定的代码行暂停应用的执行。在暂停时，可以检查变量，对表达式求值。然后逐行执行，以确定运行时错误的原因。

如需添加行断点，请按以下步骤操作：

1. 找到需要暂停执行的代码行。
2. 点击该代码行的左侧边线。当设置断点后，相应的代码行旁会出现断点图标，如图。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/2BiLAuDCQdKOI7zMW83HtQ/zh-cn_image_0000002838447015.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CF1512057CBA71E6CBF31D64E4ED135BC91C6ACFC9B21A8DAABC6A324BC551B)

   在设置的断点红点处，鼠标右键选择**编辑断点**，在表达式输入框中设置表达式作为条件。此类断点仅在满足特定条件时暂停应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/d9Eb_0fzQ3OjDiaLRQRkAQ/zh-cn_image_0000002810327062.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=375BEE793F38EB2FCD4793E879DF87AC5141A4E9FCA966892D7EBD545DA88E72)
3. 点击调试图标 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/8YlMLczdTIy1N9TY9NRdCw/zh-cn_image_0000002810327054.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=49EB0E4187AF8FA1DF46874240FB35929046AAE057480520832C2DB61B99C8F8 "单击放大")，开始调试。如果应用已经在运行，请点击附加调试图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/fJ6CsJHjTT2zTCymiOFHQA/zh-cn_image_0000002810167070.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=87689626EE68668163B0E33536E90BE9C93705D2243AD793498D0EF2D3445F35)。

   当应用运行到断点处，会在断点处停住，并高亮显示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/97s3ihukTYOGOredkfkiUw/zh-cn_image_0000002838447003.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC5B07E2598D754C16BC2CB6FBCC142D4157FC287C5F6007349EDCEE9B76C1E3)

## 日志断点

日志断点可以帮助开发者减少在业务代码中添加额外的日志代码。在编辑器行号侧边栏单击鼠标右键，选择**添加记录点**设置日志断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/YFIb-eEIRxKyibDiWPPEUg/zh-cn_image_0000002838366989.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=29B0770A4DE03A6F77FAA2EBFFB0A7C25BF88656BA69A8E2F257D2735B40FFC8)

在日志消息输入框中添加需要记录的模板字符串表达式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/99e-aRg4SKiXPM3ZytoF3Q/zh-cn_image_0000002838366997.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=53405551BF26CC6DADFA47A3BE5FE8559420ED6D44C64CB85173B695ED4B4F49)

## 临时断点

临时断点允许开发者在光标停留处设置断点，点击调试器![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/KNILBTmLTlm7m5gYJCBoqw/zh-cn_image_0000002810167074.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=D87564233C0E637239BEFA620C9984747C28B66BBD27F509375B3D27BDD00BB3 "单击放大")图标，断点运行至光标停留处。该断点只生效一次，生效后该断点会被删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/lNCuIkbkTM279UVJE7AAJg/zh-cn_image_0000002838447013.gif?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=C705DB2EAAB48F976BE88029A352EAD6B6C7D4D44019A500059B19B7214D3DD6 "单击放大")

## 命中数断点

命中数断点允许开发者设置断点命中次数，当达到命中次数时才会触发断点。在编辑器行号侧边栏单击鼠标右键，选择**添加命中数断点**，在输入框中输入命中次数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/rScN5-T1QAubbXASa_k2kg/zh-cn_image_0000002810327060.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=56F062FAB732A9272C72EC300BE5B2E1D9D091A780175E35791C9D81107CA225)

## 异常断点

异常断点会在应用执行时发生异常的地方暂停应用。在[断点管理](#section168791742202819)中，勾选**Caught Exceptions/Uncaught Exceptions**，开启异常断点。

* **Caught Exceptions**："caught" 表示已被捕获的异常。当程序执行到已捕获的异常时，它会被捕获并由catch语句块进行处理，程序可以继续执行。
* **Uncaught Exceptions**："uncaught" 表示未捕获的异常，当程序执行到未捕获的异常时，它会停止运行并抛出错误。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/3b3Mt1gfQqqcrLLVcqBXXw/zh-cn_image_0000002810327070.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E37C3D3C70CA94E4BA8C9493A0F2DC4137E325DC5B4EFB38A2582007DBE18F2)

## 断点管理

点击编辑器左侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/8RUZOWauSRaGDVwtyUgdgQ/zh-cn_image_0000002838366999.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C6DBF864B59A4F55D91902C9D13D8A66782FB28DF54109933EB61D3A368C030 "单击放大")图标，打开断点管理界面进行断点管理。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/daqzqPxiTXSIgxkBBEUqtw/zh-cn_image_0000002810167080.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAA5B96DCA07E8EAAF0C343E088080ABA63F2C26A37D757EA92BB64582F2F698)

### 批量操作断点

在断点管理窗口中，**Ctrl + 鼠标左键** 可以选择多个断点。选中后点击鼠标右键，选择**全部禁用** 、**全部启用** 或**全部删除**可对断点批量禁用、使能或移除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/jZcvpbJUQ_2Pkt5oMsGJVA/zh-cn_image_0000002838367003.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E6910E8161254E45BD8EFAADA20C38837041C575155858B738C0411A8BA3615)

