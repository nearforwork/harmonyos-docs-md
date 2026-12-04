# 调试云对象

云对象开发完成后，您可以对其进行调试，以验证云对象代码运行是否正常。

目前DevEco Studio云对象调试支持本地调用和远程调用，请根据实际场景选择使用：

* [通过本地调用方式调试云对象](#section248615546567)：在DevEco Studio调试本地开发好的云对象。支持单个调试和批量调试，并支持Run和Debug两种模式，调试功能丰富，常在云对象开发过程或问题定位过程中使用。
* [通过远程调用方式调试云对象](#section123191549587)：先将云对象部署至HarmonyOS 开发者中心，然后直接在DevEco Studio调用云端云对象。此方式主要用于测试云对象在云端的运行情况、或补充测试因各种因素限制未能在本地调用方式中发现的问题。

## 前提条件

* 请确保您已登录。
* 如果您的工程有代码逻辑涉及云对象调用云数据库，您需在调试前先[将整个云工程部署到HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-deploy)，否则云端将没有相关数据及环境变量。

## 通过本地调用方式调试云对象

您可在DevEco Studio调试本地开发好的云对象，支持单个调试和批量调试，并支持Run和Debug两种模式。

* 单个调试和批量调试流程相同，区别仅在于：单个调试是一次只为一个云对象启动本地调试，之后只能调用该云对象；批量调试是一次为"cloudfunctions"目录下所有云对象启动本地调试、然后逐个调用各个云对象。
* Run模式和Debug模式的区别在于：Debug模式支持使用断点来追踪云对象的运行情况，Run模式则不支持。

下文以Debug模式下调试单个云对象"my-cloud-object"为例，介绍如何在DevEco Studio调试本地云对象。

1. 右击"my-cloud-object"云对象目录，选择"Debug 'my-cloud-object'"。 说明
   > * 如需批量调试多个云对象，右击"cloudfunctions"目录，选择"Debug Cloud Functions"，即可启动该目录下所有云对象。如"cloudfunctions"目录下同时存在云函数和云对象，将会启动所有的云函数和云对象。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/CLY4qiSBQiy7Fq-Dm2pu8Q/zh-cn_image_0000002179338428.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=39F88C4D2C10934D8EFA28A8572DD91510EDA2897D8AE5FCF25D278CB0D9CAD5)
2. 在下方通知栏"cloudfunctions"窗口，查看调试日志。如果出现"Cloud Functions loaded successfully"，表示云对象已成功加载到本地运行的HTTP Server中，并生成对应的Function URI。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/psQOvZvYSwyUJEVIrEuN7Q/zh-cn_image_0000002179498092.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E3A4310EFBC6F42AF678031CE29BC474AD33C597D50558DA0DF336A8CA06760)

3. 如需设置断点调试，在函数代码中选定要设置断点的有效代码行，在行号（如下图行3）后单击鼠标左键设置断点（如下图的红点）。 设置断点后，调试能够在断点处中断，并高亮显示该行。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/qwfy6QmNRHCnQdPmcs8Y8w/zh-cn_image_0000002179498088.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=C738284BF1F381F9C2651A993A2D37DBE08C062F0BE7698828584024C71735B4)
4. 在菜单栏选择"View > Tool Windows > Cloud Functions Requestor"，使用事件模拟器（Cloud Functions Requestor）触发云对象调用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/DO0qiENfQjGV3YPUPdWX-A/zh-cn_image_0000002214704325.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B5C7BE19652521C2E974AF139661B49E045BB527B4A27E33F6B0A618A4F0967)

5. 在弹出的"Cloud Functions Requestor"面板，配置触发事件参数。
   * Cloud Function：选择需要触发的云对象，此处以云对象"my-cloud-object"为例。
   * Environment：选择云对象调用环境。此处选择"Local"，表示本地调用。
   * Method：必填项，输入云对象的方法名称，如"add"。
   * Event：方法参数列表，JSON array格式，依次代表Method的入参。如add方法接收两个number类型的形参，num1与num2，那么填入"[1, 2]"表示构造num1=1，num2=2的请求。 注意
     >
     > 如果Method的入参中的某一个是数组[]类型，那么Event中将至少包含两层方括号，如'[[1, 2], 3]'，外层的方括号表示参数列表。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/cuGjgvIyRli2o5wzNOJBrw/zh-cn_image_0000002214858713.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=439A60AA5642735D35E42504504E21BF41431483C8E07CD35A840FBBD3AD3304)
6. （可选）点击"Save"，可保存当前触发事件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/rcU5-j90TjOHhVHJCinB4w/zh-cn_image_0000002214704333.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=93BFAAE3477EAC16CA41C9B4912D2228FC9CE9206FF88018AE8BF55EC90CA899)

   点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/CXDDLeb6RZSup7sxe_VrJw/zh-cn_image_0000002179498084.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1A66A436D1E34513D04A2F178BB3512E672AD565BDF1BF84F84F1823ED045A3)可展开保存的触发事件，后续可直接点击"Load"加载事件。对于不需要保存的触发事件，也可以点击"Delete"删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/4-0crK2wQNuFPOMaj1R85w/zh-cn_image_0000002179498080.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBF2AE557CDDE6C8FDDD1762BED662D18912C2864E2482BC58AD40AD2482E493)
7. 点击"Trigger"， 将会触发执行云对象的方法，执行结果将展示在"Result"框内。 说明
   >
   > "Result"框右侧的"Logs"面板仅用于在[通过远程调用方式调试云对象](#section123191549587)时查看日志。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/1bUcLiPESHqw9m-o3d82sQ/zh-cn_image_0000002214704357.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9C15240F6D958CF8B689F9726C88EE302C98E9212BF5FA5305AAAF5B5875554)
8. 点击菜单栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/5XVZRGB2TFOa11QdHalaCA/zh-cn_image_0000002214704361.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E561A2483D826CD6875EE783576F712D90D538A203145B447CD6F0AAAF7D857)，可停止调试。
9. 根据调试结果修改云对象代码后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/UHuJHGopR8aRc-5F57lPZQ/zh-cn_image_0000002179338408.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=26B424970CF6A9DA6AE471B3EE5D5CE50AFCC35336C3F313C6ECF2B148FDC4CC)重新以Debug模式启动调试，直至没有问题。
10. 参考步骤5~9，完成云对象其他方法或其他云对象的调试。

## 通过远程调用方式调试云对象

您还可以将云对象部署至HarmonyOS 开发者中心，然后在DevEco Studio调用云端云对象，以测试云对象在云端的运行情况、或补充测试因各种因素限制未能在本地调试中发现的问题。

1. 参考[部署云对象](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-deploycloudobj)将需要调试的云对象部署至HarmonyOS 开发者中心。
2. 在菜单栏选择"View > Tool Windows > Cloud Functions Requestor"，使用事件模拟器（Cloud Functions Requestor）触发云对象调用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/ETB5c2TqSvSC3LdniBvnLQ/zh-cn_image_0000002179338432.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=10F89714CCD7F131A5FCE17F28124A93F651E35F7497E803DAA51F5AC15A5D7B)

3. 在弹出的"Cloud Functions Requestor"面板，配置触发事件参数。
   * Cloud Function：选择需要触发的云对象，此处依然以"my-cloud-object"为例。
   * Environment：选择云对象调用环境。此处选择"Remote"，表示远程调用。
   * Method：输入云对象的方法名称，如"add"。
   * Event：方法参数列表，JSON array格式，按顺序代表Method的入参，如add方法接收两个number类型的形参，num1与num2，那么填入"[1, 2]"表示构造num1=1，num2=2的请求，如"[1, 2]"。 注意
     >
     > 如果Method的入参中的某一个是数组[]类型，那么Event中将至少包含两层方括号，如'[[1, 2], 3]'，外层的方括号表示参数列表。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/S_VyL5ZFTeS7FRyNVU25vw/zh-cn_image_0000002214704353.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAB1F1E348C21EB1B3DE10E4F0619CEBE6A4C20A6EFFE4DC175B7C4B112BAFF3)
4. 点击"Trigger"， 将会触发执行云对象方法，执行结果将展示在"Result"框内。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/1e6-aYhjRoOxBthIKIFZeg/zh-cn_image_0000002314529249.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CF26967EA9E162CEC2587DA39F2F1327B34215B07F0E96263280FFE889826FE)

5. 点击"Logs"页签，还可查看打印的日志定位问题。修改云对象代码、重新部署云对象后再次执行远程调用，直至没有问题。
6. 参考步骤1~5，完成云对象其他方法或其他云对象的调试。

