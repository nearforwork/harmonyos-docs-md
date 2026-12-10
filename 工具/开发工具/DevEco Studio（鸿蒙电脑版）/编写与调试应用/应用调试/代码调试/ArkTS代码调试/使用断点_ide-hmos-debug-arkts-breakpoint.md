# 使用断点

鸿蒙电脑DevEco Studio ArkTS代码调试支持行断点、日志断点等多种不同类型的断点，这些断点可以触发不同的操作。

## 行断点

行断点是最常见的类型，用于在指定的代码行暂停应用的执行。在暂停时，可以检查变量，对表达式求值。然后逐行执行，以确定运行时错误的原因。

如需添加行断点，请按以下步骤操作：

1. 找到需要暂停执行的代码行。
2. 点击该代码行的左侧边线。当设置断点后，相应的代码行旁会出现断点图标，如图。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/0ONxhvYdR9SLB8JXlu5qAw/zh-cn_image_0000002798751116.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BD75C5CCAF9C785119C63400C76FD30CA2771CB3822DDFCE8583D5687E76536)

   在设置的断点红点处，鼠标右键选择**编辑断点**，在表达式输入框中设置表达式作为条件。此类断点仅在满足特定条件时暂停应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/MPqj6_L2QYWXrmKTEy4s9Q/zh-cn_image_0000002798591198.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=81532A45CAC905256B97911F7BF44AD4D80A71F334731191DEEBAAFE577A655C)
3. 点击调试图标 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/38W9M35pQvqjGPaP-0IN_Q/zh-cn_image_0000002827191039.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BD52FA917E910DA6CF979F553865DA08425A5C3671B9DBD57CF4A28C9AD063A "单击放大")，开始调试。如果应用已经在运行，请点击附加调试图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/Fn61ygDbQlu8xH2TPxJz0w/zh-cn_image_0000002827191041.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F39415AD5D89766A88B5549163F158EC73FEEFB0F66BEBE7192EBC0B96C3472)。

   当应用运行到断点处，会在断点处停住，并高亮显示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/_s9bDK93RiK_cFiSxMykTA/zh-cn_image_0000002827191043.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2B9A048460C214362D53FBE1BFB57185987B13FA27FA459B634D283D893E366)

## 日志断点

日志断点可以帮助开发者减少在业务代码中添加额外的日志代码。在编辑器行号侧边栏单击鼠标右键，选择**添加记录点**设置日志断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/XSeFh1wgSxuiYVyqVXns0g/zh-cn_image_0000002798751110.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=44C11D2D15755406908F1CA98236F0DCF48D3F597F1D72F8F8C2D606374B2652)

在日志消息输入框中添加需要记录的模板字符串表达式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/l-UDvu7lTZG5Z_kHEMu90g/zh-cn_image_0000002827031087.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A7EAC86A422088E43DEA81B6385E4EE94F2669B505B07637A917B12770051B0)

## 临时断点

临时断点允许开发者在光标停留处设置断点，点击调试器![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/W1mvIIBmR0ObTn_P_rqVnw/zh-cn_image_0000002798751114.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=294CDC860E7B2F6DC42318DDA06E8AC44756CB51C0472019E89983E29E0813FD "单击放大")图标，断点运行至光标停留处。该断点只生效一次，生效后该断点会被删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/QHXO562LRGi_24mMP7eC3Q/zh-cn_image_0000002827031091.gif?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=44B4362715C75C89C75759725EB609A62AD7ADA0B0F91BA543C68382222CB76B "单击放大")

## 命中数断点

命中数断点允许开发者设置断点命中次数，当达到命中次数时才会触发断点。在编辑器行号侧边栏单击鼠标右键，选择**添加命中数断点**，在输入框中输入命中次数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/l8PawxEhTU6xPtlYdtLSHA/zh-cn_image_0000002798591196.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B8E56C1BCAD0B60828E99DF42F4E9CD8352A511A478CA3D69A56583B93CF3F3)

## 异常断点

异常断点会在应用执行时发生异常的地方暂停应用。在[断点管理](#section168791742202819)中，勾选**Caught Exceptions/Uncaught Exceptions**，开启异常断点。

* **Caught Exceptions**："caught" 表示已被捕获的异常。当程序执行到已捕获的异常时，它会被捕获并由catch语句块进行处理，程序可以继续执行。
* **Uncaught Exceptions**："uncaught" 表示未捕获的异常，当程序执行到未捕获的异常时，它会停止运行并抛出错误。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/Wc__NSIaRc28Mr_2fw1JLw/zh-cn_image_0000002798591204.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2A0DCED6C755B94CAFAED71FC44135AAB3C6F441840D14AEED22223255D596B)

## 断点管理

点击编辑器左侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/ZTJpmgnRTb2Gc9sMfFdyvg/zh-cn_image_0000002827031083.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AFD0570FF0619660B3F2571DB11AD94053A126EA77DD3952408A92603D41F3A "单击放大")图标，打开断点管理界面进行断点管理。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/0i7rsB0rQyq68DSqfzg6aw/zh-cn_image_0000002798591202.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC7264BBD2B306A0D534BFEA60A5908D1B4B19B2537CC89E4848EBA649E54D8F)

### 批量操作断点

在断点管理窗口中，**Ctrl + 鼠标左键** 可以选择多个断点。选中后点击鼠标右键，选择**全部禁用** 、**全部启用** 或**全部删除**可对断点批量禁用、使能或移除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/lFTUQS4OSBO0DjJasWlvcw/zh-cn_image_0000002798591194.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC7E989967F98E0D30D204CC5D27B85F0BA9CA7C30F4D7CAF6A9C55003CD6141)

