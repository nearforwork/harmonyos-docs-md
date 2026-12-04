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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/f9L985mUTqWz9Oipfb5hwg/zh-cn_image_0000002214858717.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFF3B2F10290204C176A2C1C07C6EDE01420E70D396AAA0A1BD1247018087EEB)
2. 在下方通知栏"cloudfunctions"窗口，查看调试日志。如果出现"Cloud Functions loaded successfully"，表示函数成功加载到本地运行的HTTP Server中，并生成对应的Function URI。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/_BpTzRIHQ2GvTiE7ty5FBw/zh-cn_image_0000002214704369.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=FEE81631B033168A57C53479D101C9235F281C5029D96E516F9F6D2C3EBBC359)

3. 如需设置断点调试，在函数代码中选定要设置断点的有效代码行，在行号（如下图行15）后单击鼠标左键设置断点（如下图的红点）。 设置断点后，调试能够在断点处中断，并高亮显示该行。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/kSr4Vz1WSTGh82Yv5_j5-A/zh-cn_image_0000002533684069.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=82219A0C5C27D8492B241DF2F84174F766CFC4F51174397099642DAC8E64D775)
4. 在菜单栏选择"View > Tool Windows > Cloud Functions Requestor"，使用事件模拟器（Cloud Functions Requestor）触发函数调用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/WW0sqimTTie3b67fk-cYlw/zh-cn_image_0000002179338456.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BDCEE2200604649C8D03BA44DEF4ABFBB292F034F7D5BA260CA38ECE85AA5BC)

5. 在弹出的"Cloud Functions Requestor"面板，配置触发事件参数。
   * Cloud Function：选择需要触发的云函数，此处以函数"my-cloud-function"为例。
   * Environment：选择函数调用环境。此处选择"Local"，表示本地调用。
   * Event：输入事件参数，内容为JSON格式请求体数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/T6MTNUELSzql5OlytNblVw/zh-cn_image_0000002179338412.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=80421AF37EF805BAFA3EE4D360B0203CA551A69DB048FB29016EDF3370951C92)
6. （可选）点击"Save"，可保存当前触发事件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/UgvPXfhGT9aVJLYeLIyOsA/zh-cn_image_0000002179498072.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=7573FFE16245294A22CDF6D0721B10FA66B00014871E07E56896710A2FEA83A1)

   点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/1Gi9ROQ_QUu_AYz4OG9ZSw/zh-cn_image_0000002179498132.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=57A448F2A90EE2660A9ABB6DA93EE8507460B8EE8F3171BC3F4A9CDF19FCA092)可展开保存的触发事件，后续可直接点击"Load"加载事件。对于不需要保存的触发事件，也可以点击"Delete"删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/vMoKAFamRIOr8tzFgRr4Og/zh-cn_image_0000002278063192.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E1C2E129E0B29F4B0AF28C45B96AD1F5DE9BA9AF336DA5FB48774A371FED52C)
7. 点击"Trigger"， 将会触发执行用户函数代码。执行结果将展示在"Result"框内，"cloudfunctions"窗口同时打印调试日志。 说明
   >
   > "Result"框右侧的"Logs"面板仅用于在[通过远程调用方式调试函数](#section123191549587)时查看日志。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/41K4CC5cQfWv4Cl1EOcgfQ/zh-cn_image_0000002503613920.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=71E5E0A17712AF0A438C3F3F53B6876CFB6B2F2BC389E9F5FD5995F22A9873A1)
8. （可选）如[配置了环境变量](#li15793566149)，可将变量信息传入到函数执行环境中，用于函数运行时读取。

   ```screen
   logger.info(context.env.name);//name为环境变量名称
   ```

   如下图，函数"my-cloud-function"配置了环境变量"env1"，可成功访问环境变量"env1"的值"value1"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/AHWDDOfpQASpNVeTIf4y_w/zh-cn_image_0000002503615754.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=28C0F588750D8697ADE9EE2565CBFDEB1053A00422F3F629E93C2A8B168A8A6C)
9. 点击菜单栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/VYU2d1TsQ4mllZ185n9NcA/zh-cn_image_0000002179338396.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=27BB0EF102CDD3AE12765C7D96284DE0C7752E7DEBF8107274E608995F8D299A)，可停止调试。
10. 根据调试结果修改函数代码后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/kVeZXvtuQ5yJcJGJoX0ywQ/zh-cn_image_0000002179338420.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AEFCF3D0BA9C20F932CEF8E7A1A8CE37DA2318700D439D9E963B61A9A67DAD8)重新以Debug模式启动调试，直至没有问题。
11. 参考步骤5~10，完成其他函数的调试。

## 通过远程调用方式调试函数

您还可以将函数部署至HarmonyOS 开发者中心，然后在DevEco Studio调用云端函数，以测试函数在云端的运行情况、或补充测试因各种因素限制未能在本地调试中发现的问题。

1. 参考[部署函数](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-deployfunc)将需要调试的函数部署至HarmonyOS 开发者中心。
2. （可选）如函数代码涉及访问环境变量，需在HarmonyOS 开发者中心函数列表中点击函数名称，为函数配置环境变量的值，供函数在运行时读取和使用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/Pm95YtaIRBC_Ps58YiK7pw/zh-cn_image_0000002214858729.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=C06BFB452C3E2FED01E6631CFA8C66C129836E977AED85FC59C5183502681827)

3. 在菜单栏选择"View > Tool Windows > Cloud Functions Requestor"，使用事件模拟器（Cloud Functions Requestor）触发函数调用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/n5DbJbiLRd2T7_TXA9G7XQ/zh-cn_image_0000002179498140.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=6ABE58013B31A3AB0B58DE92CB19A1CC678CD33F89B0E005DB41F3D1AEEF44F4)

4. 在弹出的"Cloud Functions Requestor"面板，配置触发事件参数。
   * Cloud Function：选择需要触发的云函数，此处依然以函数"my-cloud-function"为例。
   * Environment：选择函数调用环境。此处选择"Remote"，表示远程调用。
   * Event：输入事件参数，内容为JSON格式请求体数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/cslDA3H5SK2ujgcDdrJd0A/zh-cn_image_0000002179338388.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=B96E579C2E81E36B4ED9D1C9C3F5EF84E353A20B0234A7225006D28504C3C466)
5. 点击"Trigger"， 将会触发执行用户函数代码，执行结果将展示在"Result"框内。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/3Rri7ASST8CH4sIoGHv1og/zh-cn_image_0000002214704345.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE5333EC91AE429553F81944C06B95D0628450F3C8549A3166B46A4FFE186A56)

6. 点击"Logs"页签，可查看打印的日志定位问题。修改函数代码、重新部署函数后再次执行远程调用，直至没有问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/Xbw95cwaQdG4Vp6La4t3WA/zh-cn_image_0000002535303613.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDFBE80B691A72B58964E2138D70AE122AF535B0ECA95171005C30922B8CA011)
7. 参考步骤1~5，完成其他函数的调试。

## （可选）自定义Run/Debug配置

直接启动函数调试采用的是默认的Run/Debug配置。如有特殊需求，您也可使用自定义Run/Debug配置项来进行调试。

1. 在菜单栏选择"Run > Edit Configurations"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/jxSyI8vyRSCtGYRYmJbY4g/zh-cn_image_0000002179498096.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2490E20231CA05839245D96A9E795AC8F6F948D058D5FBA0EC41EF2F621B211)

2. 在"Run/Debug Configurations"窗口，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/SuY_36RyRGiyxBctPQJVwQ/zh-cn_image_0000002214858773.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7405FA905897A77E3DF9E39B892DF6C1D913C74B62F22F6F5D41CB84E3033F8)，选择"Cloud Functions"，新增一个Run/Debug配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/QrlSiB3xQ4-VW04kpCsvSw/zh-cn_image_0000002214704341.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D2EE108CC68EFA91F5342E8EC92E2EA859AA9C3DD41CC1C0F17FE5C6065AD55)
3. 自定义Run/Debug配置，完成后点击"Run"或"Debug"即可立即按当前自定义配置启动本地调试。 如当前暂不使用自定义配置，可点击"OK"保存配置。后续有需要时再选择自定义配置，分别点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/d7msFlIcT8qLuqa_6uVPPg/zh-cn_image_0000002179338416.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=64A19E78DFC801927D7B16C9B982A3BBFA986B111F9AC974529D8CBB6F4E44C7)或![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/ixC2nfXSQ16KGoXO6k0b0w/zh-cn_image_0000002214704373.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF24007D7F323A7CD3ADBC7DA00E08431752FE449398D0C292342A9D4F6FA9F1)进行Run或Debug。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/W4eL7YsIS_6JuHqI7etxKw/zh-cn_image_0000002214704377.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE8A73E978F7DB0E6BA36C6DCBBF3C8B507BC03C25677E39912563909E6E3081)
   * Name：Run/Debug配置的名称，如"functions-custom1"。
   * Server IP Address：HTTP服务端监听IP地址，默认为localhost，支持切换为您的局域网IP地址。
   * Server Port：HTTP服务端监听端口。默认为"18090"，自定义端口号建议大于1024。勾选"Auto increment"表示如当前端口被占用则端口号自动加"1"。
   * Environment variables：函数运行的环境变量，为key-value形式。 点击"Edit environment variables"按钮，在"Environment Variables"弹窗中点击"+"添加一个环境变量，然后点击"OK"。添加成功后，您便可以将变量配置信息传入到函数执行环境中，用于函数运行时读取。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/jJkciesxTEWacYMYDmKp4w/zh-cn_image_0000002179338424.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABD6C146AE208CF5C2F29824D72E1468E86D0C328F1914E4FC8E9C2090378F36)

