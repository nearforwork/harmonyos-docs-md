# 使用断点

鸿蒙电脑DevEco Studio ArkTS代码调试支持行断点、日志断点等多种不同类型的断点，这些断点可以触发不同的操作。

## 行断点

行断点是最常见的类型，用于在指定的代码行暂停应用的执行。在暂停时，可以检查变量，对表达式求值。然后逐行执行，以确定运行时错误的原因。

如需添加行断点，请按以下步骤操作：

1. 找到需要暂停执行的代码行。
2. 点击该代码行的左侧边线。当设置断点后，相应的代码行旁会出现断点图标，如图。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/u1gpJG9WQtyoLqwEXxKtiA/zh-cn_image_0000002838447015.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5094F34A428B446C17913C6445176DB602B00EB3976F37E5071CE32839DEC77)

   在设置的断点红点处，鼠标右键选择**编辑断点**，在表达式输入框中设置表达式作为条件。此类断点仅在满足特定条件时暂停应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/vSqaIpUsR9C3Ne4Nll4xXA/zh-cn_image_0000002810327062.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CAFDAE9CB7852052F4AC02C0F7D936ADF6F791B339BF2B12A686911919472FC)
3. 点击调试图标 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/m-hDekkjRROn2royqGPeaA/zh-cn_image_0000002810327054.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=906262844348EFA87C4000191D1931B6929948A33DE27EB1E1F6818BD6A088EE "单击放大")，开始调试。如果应用已经在运行，请点击附加调试图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/pe5X6EnhQgOSYKjwfkD4Aw/zh-cn_image_0000002810167070.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=937F3B016ED622A23A928F0E06C03DE70B91E2C7170E7A511BF1FFC60E52C7AE)。

   当应用运行到断点处，会在断点处停住，并高亮显示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/_udq41djRbCMa6LKa6lmzQ/zh-cn_image_0000002838447003.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B995B71F8990304FEEFE2F4607462F56C333F356C6BE069A8DA7925FF056237)

## 日志断点

日志断点可以帮助开发者减少在业务代码中添加额外的日志代码。在编辑器行号侧边栏单击鼠标右键，选择**添加记录点**设置日志断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/xzVWCGDFSsGzaKPjGC6Cxw/zh-cn_image_0000002838366989.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=004A360E9E9727E47EDE0BEC138E978EB0A26666E71C5B63A755119B4AA21AFD)

在日志消息输入框中添加需要记录的模板字符串表达式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/5MXTXvy8SI6s6ignWKlGqQ/zh-cn_image_0000002838366997.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=63C020F957DE4CFE177CC303C5A82EC0BBF2A65F26FDAA233198CA4C62A2846B)

## 临时断点

临时断点允许开发者在光标停留处设置断点，点击调试器![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/zXZZ66RbSoGX8Er-Ukbo7Q/zh-cn_image_0000002810167074.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=E150B67618143881C192736B7C3F231C757886F0FA0286CEC7D5F8E744D22B81 "单击放大")图标，断点运行至光标停留处。该断点只生效一次，生效后该断点会被删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/V2-EKaDGQzS3c6QvUp9Big/zh-cn_image_0000002838447013.gif?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=3693A6BEA730BEDD26D17355B64A91CEEBDBD64B185AE3E4F9457A6F8F78DE3E "单击放大")

## 命中数断点

命中数断点允许开发者设置断点命中次数，当达到命中次数时才会触发断点。在编辑器行号侧边栏单击鼠标右键，选择**添加命中数断点**，在输入框中输入命中次数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/dC5JzuwXQESwilvVDLFSiQ/zh-cn_image_0000002810327060.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=74B0A992DD603EB5550533041652963664037D823590A91FC9558D2936198EEA)

## 异常断点

异常断点会在应用执行时发生异常的地方暂停应用。在[断点管理](#section168791742202819)中，勾选**Caught Exceptions/Uncaught Exceptions**，开启异常断点。

* **Caught Exceptions**："caught" 表示已被捕获的异常。当程序执行到已捕获的异常时，它会被捕获并由catch语句块进行处理，程序可以继续执行。
* **Uncaught Exceptions**："uncaught" 表示未捕获的异常，当程序执行到未捕获的异常时，它会停止运行并抛出错误。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/R8n2nEa5Rq-8iWytX-_6dA/zh-cn_image_0000002810327070.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C7642552095E703BB3FDE7A1A0C3DC582C13075F42B99A6C9D7AB49B733683B)

## 断点管理

点击编辑器左侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/PI7QuaXPQqOsXLI4-GSwLw/zh-cn_image_0000002838366999.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=D33C86563C4AD2A138274002E654A57AA2622B390F2A8D948FF407497137F0F5 "单击放大")图标，打开断点管理界面进行断点管理。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/b64RzS3NS5Szq2BlExYlWQ/zh-cn_image_0000002810167080.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=59EA74FDC28FC4D0D4BC8C2C64778D04BBC5E25912B954FB58C919ECA233E650)

### 批量操作断点

在断点管理窗口中，**Ctrl + 鼠标左键** 可以选择多个断点。选中后点击鼠标右键，选择**全部禁用** 、**全部启用** 或**全部删除**可对断点批量禁用、使能或移除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/BrCor_2NQU60OBJJ75n3RA/zh-cn_image_0000002838367003.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=726F2074B450E0985A1429F28F7A4C448AECE4B043FE31D877B3201C56DB28E0)

