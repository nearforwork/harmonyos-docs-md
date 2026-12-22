# 调试函数

函数开发完成后，您可以对函数进行调试，以验证函数代码运行是否正常。

目前DevEco Studio函数调试支持本地调用和远程调用，请根据实际场景选择使用：

* [通过本地调用方式调试函数](#section248615546567)：在DevEco Studio调试本地开发好的函数。支持单个调试和批量调试，并支持Run和Debug两种模式，调试功能丰富，常在函数开发过程或问题定位过程中使用。
* [通过远程调用方式调试函数](#section123191549587)：先将函数部署至HarmonyOS 开发者中心，然后直接在DevEco Studio调用云端函数。此方式主要用于测试函数在云端的运行情况、或补充测试因各种因素限制未能在本地调用方式中发现的问题。

## 前提条件

* 请确保您已登录。
* 如果您的工程有代码逻辑涉及云函数调用云数据库，您需在调试前先[将整个云工程部署到HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-deploy)，否则云端将没有相关数据及环境变量。

## 通过本地调用方式调试函数

您可在DevEco Studio调试本地开发好的函数，支持单个调试和批量调试，并支持Run和Debug两种模式。

* 单个调试和批量调试流程相同，区别仅在于：单个调试是一次只为一个函数启动本地调试，之后只能调用该函数；批量调试是一次为"cloudfunctions"目录下所有函数启动本地调试、然后逐个调用各个函数。
* Run模式和Debug模式的区别在于：Debug模式支持使用断点来追踪函数的运行情况，Run模式则不支持。

下文以Debug模式下调试单个函数"my-cloud-function"为例，介绍如何在DevEco Studio调试本地函数。

1. 右击"my-cloud-function"函数目录，选择"Debug 'my-cloud-function'"。 说明
   > * 直接从当前路径下Debug，使用的是默认的Debug配置，您也可[自定义Debug配置](#section65830284215)。自定义Debug配置后再从此路径下Debug，将优先采用自定义Debug配置。
   > * 如需批量调试多个函数，右击"cloudfunctions"目录，选择"Debug Cloud Functions"，即可启动该目录下所有函数。如"cloudfunctions"目录下同时存在云函数和云对象，将会启动所有的云函数和云对象。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/9ApJVHkyTcqjybleN7nMIw/zh-cn_image_0000002214858717.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=35C6656557168908475044E5297682001E8F1408B778CAE845CE88E3BFADFDAA)
2. 在下方通知栏"cloudfunctions"窗口，查看调试日志。如果出现"Cloud Functions loaded successfully"，表示函数成功加载到本地运行的HTTP Server中，并生成对应的Function URI。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/bpl5B-RGSna576KQTgcq1g/zh-cn_image_0000002214704369.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACC44E47AA6A7B6473FA124D658CC02F93104EA87BA307F9C7F69A4626C05242)

3. 如需设置断点调试，在函数代码中选定要设置断点的有效代码行，在行号（如下图行15）后单击鼠标左键设置断点（如下图的红点）。 设置断点后，调试能够在断点处中断，并高亮显示该行。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/oltMx_6nT5axaV5jcnskSg/zh-cn_image_0000002533684069.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDE09AC6992E7ADE4BB2D2D0FE6BC2510ECE7A44A0A6316F523CCFFC5A331867)
4. 在菜单栏选择"View > Tool Windows > Cloud Functions Requestor"，使用事件模拟器（Cloud Functions Requestor）触发函数调用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/iE5eAKj1Szy74tgyTidNRA/zh-cn_image_0000002179338456.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E56AA9CEF5F1353DDF429A664FEE6A7C3853F71A905A86FE64B942BAA24BD3B)

5. 在弹出的"Cloud Functions Requestor"面板，配置触发事件参数。
   * Cloud Function：选择需要触发的云函数，此处以函数"my-cloud-function"为例。
   * Environment：选择函数调用环境。此处选择"Local"，表示本地调用。
   * Event：输入事件参数，内容为JSON格式请求体数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/CdCIYGPlQAGK_vsAdy7i0g/zh-cn_image_0000002179338412.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA4201E512600DA71FB63A0B3121345DF598523EBB4BD1C1D3B4943849EB4497)
6. （可选）点击"Save"，可保存当前触发事件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/_XaQjszkTSmS21DZE6gN6A/zh-cn_image_0000002179498072.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=563920F48D1BA55014482D969447C90F95FC3F2B9BC43A1933A1451A19514D4F)

   点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/nOY39T4HQmSurQ9xkIbxiw/zh-cn_image_0000002179498132.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=D16D809AE1292A06C0FD30482C5434EE031C9824F2C3CC7AA910C55311444AE9)可展开保存的触发事件，后续可直接点击"Load"加载事件。对于不需要保存的触发事件，也可以点击"Delete"删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/dJd6gtxmRMqZhohSL0PE4A/zh-cn_image_0000002278063192.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=D27FAD2647A09F44589A3DDC0B954D8ADD9367A5467E31B02ED4A88472D60849)
7. 点击"Trigger"， 将会触发执行用户函数代码。执行结果将展示在"Result"框内，"cloudfunctions"窗口同时打印调试日志。 说明
   >
   > "Result"框右侧的"Logs"面板仅用于在[通过远程调用方式调试函数](#section123191549587)时查看日志。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/V3xYJ-_ZR1SW5jyfKu4G3A/zh-cn_image_0000002503613920.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7B8D47A8833B8DE72772FBD18993D8825C876C5FFF9B1F256CBA7340B1331C5)
8. （可选）如[配置了环境变量](#li15793566149)，可将变量信息传入到函数执行环境中，用于函数运行时读取。

   ```screen
   logger.info(context.env.name);//name为环境变量名称
   ```

   如下图，函数"my-cloud-function"配置了环境变量"env1"，可成功访问环境变量"env1"的值"value1"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/DYkl_xUjRPCKH70AQeCQqg/zh-cn_image_0000002503615754.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=59726048BBE0B8DC36076205E2936C49AA651FFF85A80CB35D6C4D72C0B911F4)
9. 点击菜单栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/VpbV3yVLSs-MupJQrJtpHA/zh-cn_image_0000002179338396.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=5002D06F42640FA1077170E1267B0C7811ACE22A7B282F80B0AE11E66BCFB3CE)，可停止调试。
10. 根据调试结果修改函数代码后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/5H5NrBLZSE2T5oKvjbYSSw/zh-cn_image_0000002179338420.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=B927B84975336C699EF4507EFDA988CC06FCEEF2C61C9284DD1D5987C7604342)重新以Debug模式启动调试，直至没有问题。
11. 参考步骤5~10，完成其他函数的调试。

## 通过远程调用方式调试函数

您还可以将函数部署至HarmonyOS 开发者中心，然后在DevEco Studio调用云端函数，以测试函数在云端的运行情况、或补充测试因各种因素限制未能在本地调试中发现的问题。

1. 参考[部署函数](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-deployfunc)将需要调试的函数部署至HarmonyOS 开发者中心。
2. （可选）如函数代码涉及访问环境变量，需在HarmonyOS 开发者中心函数列表中点击函数名称，为函数配置环境变量的值，供函数在运行时读取和使用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/OwmZvlxeQ0aLwh88RN6cYA/zh-cn_image_0000002214858729.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=5818C80BD7EFA52ED2919B4B513F8F2703622C8FC2822290E0B1E21050D8D6E9)

3. 在菜单栏选择"View > Tool Windows > Cloud Functions Requestor"，使用事件模拟器（Cloud Functions Requestor）触发函数调用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/7PjKCMCIRZKnPpg9v3PEhg/zh-cn_image_0000002179498140.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=63E786946583894B6158F80FC99A36C7756595479544E2C5C1E61710FA819BFE)

4. 在弹出的"Cloud Functions Requestor"面板，配置触发事件参数。
   * Cloud Function：选择需要触发的云函数，此处依然以函数"my-cloud-function"为例。
   * Environment：选择函数调用环境。此处选择"Remote"，表示远程调用。
   * Event：输入事件参数，内容为JSON格式请求体数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/9gC-8Q_eTwGwOGwj0_5HSQ/zh-cn_image_0000002179338388.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=52ACAC516288020452FE93CBEFE425F8FA30E0488A81C11332428D870DC1D361)
5. 点击"Trigger"， 将会触发执行用户函数代码，执行结果将展示在"Result"框内。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/ypI7g3yJSYmFmTW5FI7h1A/zh-cn_image_0000002214704345.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7A1EBAE3737312CF13ECA88B85C96DC0F820A4C308202BE2103F58F84A39B58)

6. 点击"Logs"页签，可查看打印的日志定位问题。修改函数代码、重新部署函数后再次执行远程调用，直至没有问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/aeptR3UCRBiL2Jc7hGR9mw/zh-cn_image_0000002535303613.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=29C0C7C24198EC69DD68ACC146235E79EF7DBC49FC8BE0682822316D8F0FE56C)
7. 参考步骤1~5，完成其他函数的调试。

## （可选）自定义Run/Debug配置

直接启动函数调试采用的是默认的Run/Debug配置。如有特殊需求，您也可使用自定义Run/Debug配置项来进行调试。

1. 在菜单栏选择"Run > Edit Configurations"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/M8q9HsKsROeAE-gUIYQDAQ/zh-cn_image_0000002179498096.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=E401CD7A194A9CC3BEF60A927568FD76E3C75533B15651FB7657BA9B245440B8)

2. 在"Run/Debug Configurations"窗口，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/P9lnqaU3S8GxSnkqgZb5EA/zh-cn_image_0000002214858773.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=372AA74F563FA8A3EB932549701E5FD7344FF8559EF2E0640247CBD143328A41)，选择"Cloud Functions"，新增一个Run/Debug配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/DcFaT3JTQZCC3M71rIPP-g/zh-cn_image_0000002214704341.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4682E0085F4F4EC1BD24301F6FA377124CBA880AEDD80EDF5AA80A45ADF49F1)
3. 自定义Run/Debug配置，完成后点击"Run"或"Debug"即可立即按当前自定义配置启动本地调试。 如当前暂不使用自定义配置，可点击"OK"保存配置。后续有需要时再选择自定义配置，分别点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/ktGgvhzOTqSPLHsQ-urGMw/zh-cn_image_0000002179338416.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=43C138C0EEB8590F3A0257809BAA806E6F718C879E7D04F23FF6EA9D8244A83C)或![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/1sS7yx6HTTeBlXXRqaf9Yw/zh-cn_image_0000002214704373.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6D5CB45C7A95D529F87A59680671709531A0B11B4EBA4297231F4082E21A0BA)进行Run或Debug。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/OWeNHbaWTPKuXGvB1Y-pGw/zh-cn_image_0000002214704377.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED160CBC67ED59987701750A9C48F11230169417FA9A3727611F78DA2A8B6697)
   * Name：Run/Debug配置的名称，如"functions-custom1"。
   * Server IP Address：HTTP服务端监听IP地址，默认为localhost，支持切换为您的局域网IP地址。
   * Server Port：HTTP服务端监听端口。默认为"18090"，自定义端口号建议大于1024。勾选"Auto increment"表示如当前端口被占用则端口号自动加"1"。
   * Environment variables：函数运行的环境变量，为key-value形式。 点击"Edit environment variables"按钮，在"Environment Variables"弹窗中点击"+"添加一个环境变量，然后点击"OK"。添加成功后，您便可以将变量配置信息传入到函数执行环境中，用于函数运行时读取。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/Hwsc4v1XTJyY79tKkIyiUA/zh-cn_image_0000002179338424.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2731EDB6F695037DA12EBFB0EA805977BC7D183AA5C486AAB36734626FB53CD)

