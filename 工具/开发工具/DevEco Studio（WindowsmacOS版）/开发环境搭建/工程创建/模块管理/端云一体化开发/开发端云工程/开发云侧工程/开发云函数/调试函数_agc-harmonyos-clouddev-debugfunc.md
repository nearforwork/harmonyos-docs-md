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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/KKXkFtKeSMWIZ-gvBTnTUg/zh-cn_image_0000002214858717.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBE3579F781FCEC6B1D089C2C01B756FECC5CAA457BC8C58AE41D32858931715)
2. 在下方通知栏"cloudfunctions"窗口，查看调试日志。如果出现"Cloud Functions loaded successfully"，表示函数成功加载到本地运行的HTTP Server中，并生成对应的Function URI。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/3jNrWCjHSAGmb1E_WxJgVw/zh-cn_image_0000002214704369.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=105ABAC99FA2DD353FA2041AF72EF09BDB1CAB0457EB5A16FA56CBCE15EEAFFF)

3. 如需设置断点调试，在函数代码中选定要设置断点的有效代码行，在行号（如下图行15）后单击鼠标左键设置断点（如下图的红点）。 设置断点后，调试能够在断点处中断，并高亮显示该行。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/udkGeK6_SOuf8houFa_ZKw/zh-cn_image_0000002533684069.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=32CF51D6E6C6455BD52D068C445A1711D3DD4B695128138AC4E26BB85354214A)
4. 在菜单栏选择"View > Tool Windows > Cloud Functions Requestor"，使用事件模拟器（Cloud Functions Requestor）触发函数调用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/zStMfYzfS3m8fxLYMvOg1A/zh-cn_image_0000002179338456.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BF71E9C63C7CEAD4C912154D8F9B9F20992A171B66CD1480DBBAFFD8A352DA6)

5. 在弹出的"Cloud Functions Requestor"面板，配置触发事件参数。
   * Cloud Function：选择需要触发的云函数，此处以函数"my-cloud-function"为例。
   * Environment：选择函数调用环境。此处选择"Local"，表示本地调用。
   * Event：输入事件参数，内容为JSON格式请求体数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/qAR7DlTvQVS0G7-gl-oO4g/zh-cn_image_0000002179338412.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3C6213922505D2C08E018529F608153A24B55999B610B774BE01238B0C1C4BC)
6. （可选）点击"Save"，可保存当前触发事件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/zZXDdUn2SLC-EcONuw6HeA/zh-cn_image_0000002179498072.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1BF589864767042BC0739A77FCF63B6CCC2DF9C2B99D797C305C881E09B0AA5)

   点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/nWNk5vMQTrGGF-ND29D08A/zh-cn_image_0000002179498132.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E99C0BF87B7B505EA34B7463E5987512289084AF1C2B83DFD3B554275639B3E)可展开保存的触发事件，后续可直接点击"Load"加载事件。对于不需要保存的触发事件，也可以点击"Delete"删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/n91_RnGoQ_qWZWz8Y1DINw/zh-cn_image_0000002278063192.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=3ECB7AD5B1FA7E2F8A602FB616850B9B29F376809991D1CA4AEF846502734F45)
7. 点击"Trigger"， 将会触发执行用户函数代码。执行结果将展示在"Result"框内，"cloudfunctions"窗口同时打印调试日志。 说明
   >
   > "Result"框右侧的"Logs"面板仅用于在[通过远程调用方式调试函数](#section123191549587)时查看日志。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/3-fRbzY9Tbyyo6mxAzwvtw/zh-cn_image_0000002503613920.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=F820E857D1287021401DEB7DAC6AD81E89CD57F5E0EA889228AE3E00AF10C2E4)
8. （可选）如[配置了环境变量](#li15793566149)，可将变量信息传入到函数执行环境中，用于函数运行时读取。

   ```screen
   logger.info(context.env.name);//name为环境变量名称
   ```

   如下图，函数"my-cloud-function"配置了环境变量"env1"，可成功访问环境变量"env1"的值"value1"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/HZJjpa8HTL-irUyIuk70gQ/zh-cn_image_0000002503615754.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5A59ADB4E57BE8CACC482A10D50426E1BB3EBB608CC81B83D2DCBDB20F6411C)
9. 点击菜单栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/8jysARkQSX6VtOtopVQSVA/zh-cn_image_0000002179338396.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2C84B50F74E03539DF8F488C3838A1FAE87CCA12F06ADDA8A3C855E17FE4D24)，可停止调试。
10. 根据调试结果修改函数代码后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/RskytGFvTXeERpZIFu0Adw/zh-cn_image_0000002179338420.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=C26CFB82AB396C0D99B6018C3F12F2A95FD40C9E3DA0837B0EF2A4F9338E910D)重新以Debug模式启动调试，直至没有问题。
11. 参考步骤5~10，完成其他函数的调试。

## 通过远程调用方式调试函数

您还可以将函数部署至HarmonyOS 开发者中心，然后在DevEco Studio调用云端函数，以测试函数在云端的运行情况、或补充测试因各种因素限制未能在本地调试中发现的问题。

1. 参考[部署函数](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-deployfunc)将需要调试的函数部署至HarmonyOS 开发者中心。
2. （可选）如函数代码涉及访问环境变量，需在HarmonyOS 开发者中心函数列表中点击函数名称，为函数配置环境变量的值，供函数在运行时读取和使用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/46opIiodROOxtPgG_x0sFA/zh-cn_image_0000002214858729.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=48C36975B6454D4187B3CB0A681037D6829CF80C8193C0A8C859741864B0B43B)

3. 在菜单栏选择"View > Tool Windows > Cloud Functions Requestor"，使用事件模拟器（Cloud Functions Requestor）触发函数调用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/h_pQcA1rTSK8UfsF4ed0Bw/zh-cn_image_0000002179498140.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E42E66E6849E253EC77562A885F6304866BCD502218C13D1E26611776AD0920)

4. 在弹出的"Cloud Functions Requestor"面板，配置触发事件参数。
   * Cloud Function：选择需要触发的云函数，此处依然以函数"my-cloud-function"为例。
   * Environment：选择函数调用环境。此处选择"Remote"，表示远程调用。
   * Event：输入事件参数，内容为JSON格式请求体数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/9yszHkciTcWO3KV6Dq4ieA/zh-cn_image_0000002179338388.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=D557647C5292D20C03F19E2921BBEF8A7EA5A317F77709AB490CC799B932AAD2)
5. 点击"Trigger"， 将会触发执行用户函数代码，执行结果将展示在"Result"框内。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/jP3RIf2vTw-7OWTt4NluQQ/zh-cn_image_0000002214704345.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=E98056CD987658BD14461BBFE759056F41762F2040132B9AC394227DD783585F)

6. 点击"Logs"页签，可查看打印的日志定位问题。修改函数代码、重新部署函数后再次执行远程调用，直至没有问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/VjcyoSReQf2E2YDpU1lRbQ/zh-cn_image_0000002535303613.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BDE2F9B7D717C1A68FFAB982C34ADB98107A7EF70048028E5CBC5E731110376)
7. 参考步骤1~5，完成其他函数的调试。

## （可选）自定义Run/Debug配置

直接启动函数调试采用的是默认的Run/Debug配置。如有特殊需求，您也可使用自定义Run/Debug配置项来进行调试。

1. 在菜单栏选择"Run > Edit Configurations"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/izd1Hej6QPWhmh1OYPZ5mQ/zh-cn_image_0000002179498096.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4B8E1D3F1C56099B225C1ECDD1C8756EA3B8DDD04A249760E4E897D5074CC77)

2. 在"Run/Debug Configurations"窗口，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/QX7rDPJpRTK0nHeIwCypkA/zh-cn_image_0000002214858773.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BCAD33AC235C49A18DCA039C703CF9D6A58DE22508CA4E915558FB9732FA59F)，选择"Cloud Functions"，新增一个Run/Debug配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/4gDVn05RSaOiL7mjgLA6rw/zh-cn_image_0000002214704341.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE73FEE0B4A58B17CB1832B074601B46E64017C8CEEC1B806D789CAE47AF7825)
3. 自定义Run/Debug配置，完成后点击"Run"或"Debug"即可立即按当前自定义配置启动本地调试。 如当前暂不使用自定义配置，可点击"OK"保存配置。后续有需要时再选择自定义配置，分别点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/leTORYgKQhODDwgWnBBd0g/zh-cn_image_0000002179338416.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8728D1D3954C629109102E6BE386BD9244508034BA742B0E7B009BE88D987B6)或![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/AGtJA9F4QfqvGWaUEJZbbw/zh-cn_image_0000002214704373.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B4CC24871B66E449C0F4BDF94E681B89C3ADF92B9906C1DAA6C876924A3258D)进行Run或Debug。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/MF0-lxhKQ5m75hX93CStuA/zh-cn_image_0000002214704377.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EC70202F8977E4C2C169D1A47C41C7D0186135C65A581841D5B13ADD6BE44DF)
   * Name：Run/Debug配置的名称，如"functions-custom1"。
   * Server IP Address：HTTP服务端监听IP地址，默认为localhost，支持切换为您的局域网IP地址。
   * Server Port：HTTP服务端监听端口。默认为"18090"，自定义端口号建议大于1024。勾选"Auto increment"表示如当前端口被占用则端口号自动加"1"。
   * Environment variables：函数运行的环境变量，为key-value形式。 点击"Edit environment variables"按钮，在"Environment Variables"弹窗中点击"+"添加一个环境变量，然后点击"OK"。添加成功后，您便可以将变量配置信息传入到函数执行环境中，用于函数运行时读取。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/FBrPTa08S1CC9xL58HNqkw/zh-cn_image_0000002179338424.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BEB2FD96F4A4EA860F76C6E45FF7386855E9DE81DB0F93BA9AD2BCDC7776668)

