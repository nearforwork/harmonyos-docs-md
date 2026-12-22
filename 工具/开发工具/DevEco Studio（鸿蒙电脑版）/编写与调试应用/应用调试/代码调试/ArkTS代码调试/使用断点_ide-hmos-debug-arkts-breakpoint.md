# 使用断点

鸿蒙电脑DevEco Studio ArkTS代码调试支持行断点、日志断点等多种不同类型的断点，这些断点可以触发不同的操作。

## 行断点

行断点是最常见的类型，用于在指定的代码行暂停应用的执行。在暂停时，可以检查变量，对表达式求值。然后逐行执行，以确定运行时错误的原因。

如需添加行断点，请按以下步骤操作：

1. 找到需要暂停执行的代码行。
2. 点击该代码行的左侧边线。当设置断点后，相应的代码行旁会出现断点图标，如图。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/qjqHuGTmRoaXMmcIaKqexg/zh-cn_image_0000002838447015.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABB9AA93B89AF0B2DF716DCB2039A104198FA6247B05CA23BADEC6954EA77599)

   在设置的断点红点处，鼠标右键选择**编辑断点**，在表达式输入框中设置表达式作为条件。此类断点仅在满足特定条件时暂停应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/PbyhKUXlTF-LgjrumI62uA/zh-cn_image_0000002810327062.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=486CDCD627A54438EB2D01D726AE193FF76764D471274C69949610FE5D45B7AC)
3. 点击调试图标 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/EwgOs7WuRkGhglYPPVx2ew/zh-cn_image_0000002810327054.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE51938B8F75709D7C209944AAF3A9997A28BB042DA527D3A07FAE029ED71B1E "单击放大")，开始调试。如果应用已经在运行，请点击附加调试图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/LgmbkYV4TeameWM_0EKaLA/zh-cn_image_0000002810167070.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=55DAA984516ECE35AB8940EB56ADDC6A66B9AD47044C1569BF64D26432D60AF4)。

   当应用运行到断点处，会在断点处停住，并高亮显示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/kqI4ILs4QJqNSf_nUmaXtw/zh-cn_image_0000002838447003.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=CEDF274425EBF6D24E8EE8FEE2058A483BA7D3FAC4256477DABD433D04C162A1)

## 日志断点

日志断点可以帮助开发者减少在业务代码中添加额外的日志代码。在编辑器行号侧边栏单击鼠标右键，选择**添加记录点**设置日志断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/PVmFoJmkTUalUwLbD0O9bg/zh-cn_image_0000002838366989.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=37A5D732DFE3085BD5AE2068F54E35285936065B67868549CD14B0DE999F8C15)

在日志消息输入框中添加需要记录的模板字符串表达式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/2XJc9dJwQMi8mHJenHIbxA/zh-cn_image_0000002838366997.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED43BA9CFA052501BAD4CCBB3C7D805BF034D7E20DA3C994A7CD78BC0179631E)

## 临时断点

临时断点允许开发者在光标停留处设置断点，点击调试器![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/lrgvdWTrRm-lkx2k2YzDfQ/zh-cn_image_0000002810167074.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=B363E1A72F82FF6AEEB3C1B183C0413D2EC8E3E6666583E37C4399C41D214590 "单击放大")图标，断点运行至光标停留处。该断点只生效一次，生效后该断点会被删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/ItYWNA8qQgCYHlrWpuF4ZQ/zh-cn_image_0000002838447013.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC43859DF71212DCAB0482C057E3BA9C71A8F58FD6BD2A01E59B2A87D5E9301D "单击放大")

## 命中数断点

命中数断点允许开发者设置断点命中次数，当达到命中次数时才会触发断点。在编辑器行号侧边栏单击鼠标右键，选择**添加命中数断点**，在输入框中输入命中次数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/KKh3nWOjSsmE1n0p_1OoyQ/zh-cn_image_0000002810327060.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E7E1681BA0834D2A5AD046FCE1209DF9D82B45DBB54CFC9573F99431B0ECB03)

## 异常断点

异常断点会在应用执行时发生异常的地方暂停应用。在[断点管理](#section168791742202819)中，勾选**Caught Exceptions/Uncaught Exceptions**，开启异常断点。

* **Caught Exceptions**："caught" 表示已被捕获的异常。当程序执行到已捕获的异常时，它会被捕获并由catch语句块进行处理，程序可以继续执行。
* **Uncaught Exceptions**："uncaught" 表示未捕获的异常，当程序执行到未捕获的异常时，它会停止运行并抛出错误。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/OlRUVhCqQZOOLaIjI6Rkpw/zh-cn_image_0000002810327070.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FD8D076C81CE1475D95F71BDFE8D34503AAB5623868A6F5016465513BBCB66D)

## 断点管理

点击编辑器左侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/K058LbBzSQ6vvwTD79lZ7Q/zh-cn_image_0000002838366999.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCBCF2931A9161390203F1ED0118928E6325607731F6A1D5DD4A6F527259626E "单击放大")图标，打开断点管理界面进行断点管理。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/P3tvs9WqQ1aTgdWARd5OSg/zh-cn_image_0000002810167080.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=19CF3C4C0DC61AEC6BD0E6DF4B037B14DD6E756077F5072EF0829A2E5D93AE9C)

### 批量操作断点

在断点管理窗口中，**Ctrl + 鼠标左键** 可以选择多个断点。选中后点击鼠标右键，选择**全部禁用** 、**全部启用** 或**全部删除**可对断点批量禁用、使能或移除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/qMq5sntBTeG20dzrg6B5LQ/zh-cn_image_0000002838367003.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=A40AF526D77ACB7B821B98CEB2FF6EA4E53B9D119FA5CD2D2FB50466A3BE74FC)

