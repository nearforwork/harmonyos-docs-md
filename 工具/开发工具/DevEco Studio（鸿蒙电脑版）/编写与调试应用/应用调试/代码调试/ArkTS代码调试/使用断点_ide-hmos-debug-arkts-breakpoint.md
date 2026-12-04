# 使用断点

鸿蒙电脑DevEco Studio ArkTS代码调试支持行断点、日志断点等多种不同类型的断点，这些断点可以触发不同的操作。

## 行断点

行断点是最常见的类型，用于在指定的代码行暂停应用的执行。在暂停时，可以检查变量，对表达式求值。然后逐行执行，以确定运行时错误的原因。

如需添加行断点，请按以下步骤操作：

1. 找到需要暂停执行的代码行。
2. 点击该代码行的左侧边线。当设置断点后，相应的代码行旁会出现断点图标，如图。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/beDF4uJmQzu4siWaW0N75w/zh-cn_image_0000002820681095.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=98507EA5D7588EA13246EC618C47876FB0A70088E361FAFF5CF861FAD0E2EB69)

   在设置的断点红点处，鼠标右键选择**编辑断点**，在表达式输入框中设置表达式作为条件。此类断点仅在满足特定条件时暂停应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/HSeMx5wPQayzGXCnhBdMCg/zh-cn_image_0000002820721101.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A683DDFEF78E8CA4B699C74FC827477DA9118C4F4A08007B7EDAC315B5DC78C)
3. 点击调试图标 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/MWOsKYeMRZCW_iiukoyckg/zh-cn_image_0000002791841160.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=39ACF4478622C0C89F0CD1325351AC40C23BBD189C15ACFB693A81D90F07D53A "点击放大")，开始调试。如果应用已经在运行，请点击附加调试图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/HRfnHL0fTAiTatrX1yC0uQ/zh-cn_image_0000002820681099.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=02D099D54F9CB94072442568ABCFE4241AC70F11894AF37E79378D96F6BD839F)。

   当应用运行到断点处，会在断点处停住，并高亮显示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/4h51THZJRoGeFvqYu1EJqg/zh-cn_image_0000002792001140.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=38F259B648C5A22AB90099D0E7571A527CB1295884708A861545ED715A69B517)

## 日志断点

日志断点可以帮助开发者减少在业务代码中添加额外的日志代码。在编辑器行号侧边栏单击鼠标右键，选择**添加记录点**设置日志断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/U7hmKmkRRwevEShnpR-Tew/zh-cn_image_0000002791841162.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD10F717D0B4BD701CF8BDDC957CFCE033B2B625124CCF7F4D7CFD1E12EE5BC2)

在日志消息输入框中添加需要记录的模板字符串表达式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/RB_oxf23S2KhltEcZUIC1A/zh-cn_image_0000002820721105.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7C6CF5378F76A207E3751B61B49368F36CF00E2556D75785E098A2C76F06A04)

## 临时断点

临时断点允许开发者在光标停留处设置断点，点击调试器![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/ihDI5R1eS3O3MXLu7tsxdQ/zh-cn_image_0000002820681093.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=51F3585BA122EF00D763A73D7BE4BA10D5CFF8AA0373E43C29CBF76583EA5960 "点击放大")图标，断点运行至光标停留处。该断点只生效一次，生效后该断点会被删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/BQpg9qBqQ0-jn-QmhFzV3Q/zh-cn_image_0000002791841158.gif?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9086BD728E2DCC9A55C46DEA33A638E5280E2E0644131B5C064B363A7722B0D "点击放大")

## 命中数断点

命中数断点允许开发者设置断点命中次数，当达到命中次数时才会触发断点。在编辑器行号侧边栏单击鼠标右键，选择**添加命中数断点**，在输入框中输入命中次数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/kmrzW6ohTZeIkRtlXaX_lQ/zh-cn_image_0000002791841164.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=7917EB61A1F6E788AD721FB9AA6538F60FF5994D948BECA3C2B1B793E3BB88D0)

## 异常断点

异常断点会在应用执行时发生异常的地方暂停应用。在[断点管理](#section168791742202819)中，勾选**Caught Exceptions/Uncaught Exceptions**，开启异常断点。

* **Caught Exceptions**："caught" 表示已被捕获的异常。当程序执行到已捕获的异常时，它会被捕获并由catch语句块进行处理，程序可以继续执行。
* **Uncaught Exceptions**："uncaught" 表示未捕获的异常，当程序执行到未捕获的异常时，它会停止运行并抛出错误。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/0R7c-6MqTZS8K4j9SFqrdQ/zh-cn_image_0000002792001136.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFE4219E30753B195F79B3F5898F84036AF6202263875F36B2FF9AEE7D27D2A1)

## 断点管理

点击编辑器左侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/otDyECTaQwmcJwKYO2fV-w/zh-cn_image_0000002820681101.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=B168E59F4FC8758064CE3FA990682628886E1796FD66EF9374DF139A8EEFAFF7 "点击放大")图标，打开断点管理界面进行断点管理。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/P3j6cFuMS_iQyVY9bCxKyA/zh-cn_image_0000002792001134.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F77678B7242256415E6E02746846C039ADFDD2157A9B1811C0B62ACEC92497E)

### 批量操作断点

在断点管理窗口中，**Ctrl + 鼠标左键** 可以选择多个断点。选中后点击鼠标右键，选择**全部禁用** 、**全部启用** 或**全部删除**可对断点批量禁用、使能或移除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/n6S-68UFSLegd0cGrjVQBA/zh-cn_image_0000002792001132.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=8ECD166A1D0C72000715741CBF744E6D4366651D35480D7CDBC0C09CC6B335BC)

