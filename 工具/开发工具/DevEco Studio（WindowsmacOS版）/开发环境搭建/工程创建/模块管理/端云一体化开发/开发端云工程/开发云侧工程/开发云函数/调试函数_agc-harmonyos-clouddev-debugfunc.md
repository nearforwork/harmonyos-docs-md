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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/YZprvy5BTz6CDVdNcQRpmQ/zh-cn_image_0000002214858717.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DCD8951F8999887A9E502E199CAAAB0FEA0D01310C9972773486F40A2088520)
2. 在下方通知栏"cloudfunctions"窗口，查看调试日志。如果出现"Cloud Functions loaded successfully"，表示函数成功加载到本地运行的HTTP Server中，并生成对应的Function URI。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/51dais2zRXuj77IXCjfJZw/zh-cn_image_0000002214704369.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2449314685CFBE92A4563C2DA396D095B482C60BE9DD481E99CBE1FDE454E8B)

3. 如需设置断点调试，在函数代码中选定要设置断点的有效代码行，在行号（如下图行15）后单击鼠标左键设置断点（如下图的红点）。 设置断点后，调试能够在断点处中断，并高亮显示该行。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/E6prXA9EQRmOOI_PSUTZGw/zh-cn_image_0000002533684069.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=552B0157EC31BB39FD731F3CD64E3BC0D02B1258635DF1DF62C260E1F1C67D03)
4. 在菜单栏选择"View > Tool Windows > Cloud Functions Requestor"，使用事件模拟器（Cloud Functions Requestor）触发函数调用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/39SUiMVER3i0cnSRaKzIMg/zh-cn_image_0000002179338456.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C6BD97336648C07B4D90B37D25E01515C6D3FE59244A9310925739E5E7EC480)

5. 在弹出的"Cloud Functions Requestor"面板，配置触发事件参数。
   * Cloud Function：选择需要触发的云函数，此处以函数"my-cloud-function"为例。
   * Environment：选择函数调用环境。此处选择"Local"，表示本地调用。
   * Event：输入事件参数，内容为JSON格式请求体数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/cnknfdI2TNKD_I6hS40Chw/zh-cn_image_0000002179338412.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1F80E470C1E6634C5C0EE0CEB0BD4BEEE64803D193CD8E47A351BA5FE55BD4D)
6. （可选）点击"Save"，可保存当前触发事件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/0wv-wytXTyyHLKsrw0Yyug/zh-cn_image_0000002179498072.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=53CBCAA1B6441DEEFC53E4082ADB92B199C60A2108A91622A1E92EBAFA22E913)

   点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/PHRZcnzWT6iKjP2Jf1-C4A/zh-cn_image_0000002179498132.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=925116B90370DC55410321D4F566946C594662B6DC8DD5C46D80E5EB8CF26E39)可展开保存的触发事件，后续可直接点击"Load"加载事件。对于不需要保存的触发事件，也可以点击"Delete"删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/4IIRUouqSAGvIC9DWNeJ1g/zh-cn_image_0000002278063192.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8BC5F29418A5B655DCFDA32B5CF9D3CA1054B83A4AFBFA17B58E29751A83CA0)
7. 点击"Trigger"， 将会触发执行用户函数代码。执行结果将展示在"Result"框内，"cloudfunctions"窗口同时打印调试日志。 说明
   >
   > "Result"框右侧的"Logs"面板仅用于在[通过远程调用方式调试函数](#section123191549587)时查看日志。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/zED9islFTGyHzf1vQz1C_w/zh-cn_image_0000002503613920.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=C778DD22D0CE9D006F1A2DE21F7ACD1A80B0F2619A2A6C6B53661AC36BB31D07)
8. （可选）如[配置了环境变量](#li15793566149)，可将变量信息传入到函数执行环境中，用于函数运行时读取。

   ```screen
   logger.info(context.env.name);//name为环境变量名称
   ```

   如下图，函数"my-cloud-function"配置了环境变量"env1"，可成功访问环境变量"env1"的值"value1"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/_9NctjTDQQe3O9HuWu0BTw/zh-cn_image_0000002503615754.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=785B3C5146705290D31618DD2B736F3D54A3A8E87E395A6BC0DC54C2C02E3639)
9. 点击菜单栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/VOIVrnhFT8aKKDeRGBx-Uw/zh-cn_image_0000002179338396.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=94561B574510E1B6643DF94ADE99AFD7E45102BF0CCAD3BF669AF924FAEFFBB5)，可停止调试。
10. 根据调试结果修改函数代码后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/JqYXQDleSx6DBJkJ8LFvbw/zh-cn_image_0000002179338420.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAA528C96D4DCE9E1707648C51884B519CAA751270EF8F92F506FCF2B9B1DD71)重新以Debug模式启动调试，直至没有问题。
11. 参考步骤5~10，完成其他函数的调试。

## 通过远程调用方式调试函数

您还可以将函数部署至HarmonyOS 开发者中心，然后在DevEco Studio调用云端函数，以测试函数在云端的运行情况、或补充测试因各种因素限制未能在本地调试中发现的问题。

1. 参考[部署函数](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-deployfunc)将需要调试的函数部署至HarmonyOS 开发者中心。
2. （可选）如函数代码涉及访问环境变量，需在HarmonyOS 开发者中心函数列表中点击函数名称，为函数配置环境变量的值，供函数在运行时读取和使用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/X70y23BqTX6Pa3Xvxi7VvQ/zh-cn_image_0000002214858729.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DD6007C742B70A6D40FC9BFF882339E9CF36755DA1CEE82346309395879585F)

3. 在菜单栏选择"View > Tool Windows > Cloud Functions Requestor"，使用事件模拟器（Cloud Functions Requestor）触发函数调用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/J2XjG7AbRtS_GxLyXNj71g/zh-cn_image_0000002179498140.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=508C2D1D2887414AF914CE77E4B9022F171F4E5FE2FA6E9AEC0F4A3B6CA755FB)

4. 在弹出的"Cloud Functions Requestor"面板，配置触发事件参数。
   * Cloud Function：选择需要触发的云函数，此处依然以函数"my-cloud-function"为例。
   * Environment：选择函数调用环境。此处选择"Remote"，表示远程调用。
   * Event：输入事件参数，内容为JSON格式请求体数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/6xkI7nFeSgqrTr9rsLHFbQ/zh-cn_image_0000002179338388.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C8CC14D15738C5279A8D02E3720E9BEF94F6459B7A5956BD468B70962EAB5ED)
5. 点击"Trigger"， 将会触发执行用户函数代码，执行结果将展示在"Result"框内。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/i_E_DtekTNS--JoDFbagVw/zh-cn_image_0000002214704345.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3858F547D8AA1F42788AFC2DC5E08C7A7F78A5E1E23B6E0FB5DE267EE75F679)

6. 点击"Logs"页签，可查看打印的日志定位问题。修改函数代码、重新部署函数后再次执行远程调用，直至没有问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/bUTYQrk_QAezWkUKfEJgqA/zh-cn_image_0000002535303613.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED7F67BAA2A0F8A30C67AB19FBEF18FC407D5F27079183F41C3717878D8DF8DF)
7. 参考步骤1~5，完成其他函数的调试。

## （可选）自定义Run/Debug配置

直接启动函数调试采用的是默认的Run/Debug配置。如有特殊需求，您也可使用自定义Run/Debug配置项来进行调试。

1. 在菜单栏选择"Run > Edit Configurations"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/HBRAPVyhT4CJVW_hgsJmNA/zh-cn_image_0000002179498096.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=20BA580B8B47162BB57EB028987593C5B35BE914B2AD722129EBCE98AF1273EE)

2. 在"Run/Debug Configurations"窗口，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/oMPurXTyQAi3KYkJpCV6LA/zh-cn_image_0000002214858773.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=63D794572570AD7C9B3C174B0D5E3DB2618040EC22A1DC85658D04ABA3D5E83F)，选择"Cloud Functions"，新增一个Run/Debug配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/DTwVyCm0QzqbUtVIQ4jQog/zh-cn_image_0000002214704341.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE4E7CBFE2C931782E5CBE1CAB0ABDCFB5D5478AAED04566462A9CFB4F393BD6)
3. 自定义Run/Debug配置，完成后点击"Run"或"Debug"即可立即按当前自定义配置启动本地调试。 如当前暂不使用自定义配置，可点击"OK"保存配置。后续有需要时再选择自定义配置，分别点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/OpKMjzVPSeOpXQoSHsXn9g/zh-cn_image_0000002179338416.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C40AF865FEB1BF63A07BB60B10D73C35BDF7DA536941C2FDDFE5D2C7973C5BE)或![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/_XiC7QT3TMSRWj70MGHzrQ/zh-cn_image_0000002214704373.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE0D8FC28030525BFACF57090B1F1E1F303B83F53AF0D834E7BA288F3C1C8A9F)进行Run或Debug。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/ODgHLWlNS2GTenmkOctFNQ/zh-cn_image_0000002214704377.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB9BCB97416F0198984D96184C3D89225A948B59B3C988B512E96E98E36E6CE1)
   * Name：Run/Debug配置的名称，如"functions-custom1"。
   * Server IP Address：HTTP服务端监听IP地址，默认为localhost，支持切换为您的局域网IP地址。
   * Server Port：HTTP服务端监听端口。默认为"18090"，自定义端口号建议大于1024。勾选"Auto increment"表示如当前端口被占用则端口号自动加"1"。
   * Environment variables：函数运行的环境变量，为key-value形式。 点击"Edit environment variables"按钮，在"Environment Variables"弹窗中点击"+"添加一个环境变量，然后点击"OK"。添加成功后，您便可以将变量配置信息传入到函数执行环境中，用于函数运行时读取。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/JtlKIAldS8GPWt6TjzgVzw/zh-cn_image_0000002179338424.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C301BA7CF384EE6B879D3995A3B196E24257AD16E617A2E4EDBA18E8F8F9BF4)

