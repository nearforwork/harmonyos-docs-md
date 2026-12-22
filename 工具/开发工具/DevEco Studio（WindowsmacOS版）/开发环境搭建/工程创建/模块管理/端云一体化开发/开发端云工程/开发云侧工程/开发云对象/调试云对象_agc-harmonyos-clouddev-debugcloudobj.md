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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/71f4EbwsRaa_1qBG26B1sQ/zh-cn_image_0000002179338428.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6D1512F11AB376F2A3C204B4F54822F3BC8430FC9539A212023EAAFBE5649CA)
2. 在下方通知栏"cloudfunctions"窗口，查看调试日志。如果出现"Cloud Functions loaded successfully"，表示云对象已成功加载到本地运行的HTTP Server中，并生成对应的Function URI。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/sPXDu8aaQryS2vfDyeMgYw/zh-cn_image_0000002179498092.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=71B38665BDC2485301A9507B14C9ECDE633BBB8AA4009B581355317E8AD57975)

3. 如需设置断点调试，在函数代码中选定要设置断点的有效代码行，在行号（如下图行3）后单击鼠标左键设置断点（如下图的红点）。 设置断点后，调试能够在断点处中断，并高亮显示该行。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/hFQ3it_UQ8SIr92sVaLaYg/zh-cn_image_0000002179498088.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=227D8B3B0584B95599715A4352354A4DB66A0366FC2E61387B9239CA389BC41C)
4. 在菜单栏选择"View > Tool Windows > Cloud Functions Requestor"，使用事件模拟器（Cloud Functions Requestor）触发云对象调用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/cAR2QYOCTmCIH2DaoAzTCg/zh-cn_image_0000002214704325.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4D9F3BEDFE5BDF202FCCC7BA6AC93013021F3269AE048405E0C228187FE42B2)

5. 在弹出的"Cloud Functions Requestor"面板，配置触发事件参数。
   * Cloud Function：选择需要触发的云对象，此处以云对象"my-cloud-object"为例。
   * Environment：选择云对象调用环境。此处选择"Local"，表示本地调用。
   * Method：必填项，输入云对象的方法名称，如"add"。
   * Event：方法参数列表，JSON array格式，依次代表Method的入参。如add方法接收两个number类型的形参，num1与num2，那么填入"[1, 2]"表示构造num1=1，num2=2的请求。 注意
     >
     > 如果Method的入参中的某一个是数组[]类型，那么Event中将至少包含两层方括号，如'[[1, 2], 3]'，外层的方括号表示参数列表。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/pEQH9Hb7Sdewj9wbv21xVA/zh-cn_image_0000002214858713.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=44393B8DBAB648531A09F64E22C49063C80E0473758DF95CB12CF39F57086537)
6. （可选）点击"Save"，可保存当前触发事件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/tnJhtyE_QrmUch4hf5L7vA/zh-cn_image_0000002214704333.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=983116DAE98A98E4085978CA876B0E344DBFB52816D40FB16BC8E2CC0D741C05)

   点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/Yf3ZyRj8TZiqbU6o-CfOpw/zh-cn_image_0000002179498084.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E016F4AD4650BE8221D0EDEBBED2EC1E49CC2C9297FD5096F7A0EA48535F6FE)可展开保存的触发事件，后续可直接点击"Load"加载事件。对于不需要保存的触发事件，也可以点击"Delete"删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/HrulRSgIRjae9hSceKOxhw/zh-cn_image_0000002179498080.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=68C02C789F9F0AD356D453CE06473475CE37E4071CF14A67F0254F8F4B4189AB)
7. 点击"Trigger"， 将会触发执行云对象的方法，执行结果将展示在"Result"框内。 说明
   >
   > "Result"框右侧的"Logs"面板仅用于在[通过远程调用方式调试云对象](#section123191549587)时查看日志。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/f-XyBDP2TbWEOPvyYKmqFQ/zh-cn_image_0000002214704357.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=0065DC6F30D44CA1D8D30966E11E0011E62909B35729912463A2215911BCB17F)
8. 点击菜单栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/KbpR8epLSVqDd_XsdjYNIg/zh-cn_image_0000002214704361.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF91802F2BF7A01DB65F5B35A678BE644419CDB49FEC6C26EC2A49D8327A3BF1)，可停止调试。
9. 根据调试结果修改云对象代码后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/dQGNL19ZQRa7BvGcUdVbKQ/zh-cn_image_0000002179338408.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=9740FA125698C05927249A8E0E1D2D9972946163157009A29D352CDB047A3703)重新以Debug模式启动调试，直至没有问题。
10. 参考步骤5~9，完成云对象其他方法或其他云对象的调试。

## 通过远程调用方式调试云对象

您还可以将云对象部署至HarmonyOS 开发者中心，然后在DevEco Studio调用云端云对象，以测试云对象在云端的运行情况、或补充测试因各种因素限制未能在本地调试中发现的问题。

1. 参考[部署云对象](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-deploycloudobj)将需要调试的云对象部署至HarmonyOS 开发者中心。
2. 在菜单栏选择"View > Tool Windows > Cloud Functions Requestor"，使用事件模拟器（Cloud Functions Requestor）触发云对象调用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/SEV-WUqPSXGAxECQrDj28A/zh-cn_image_0000002179338432.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B958FACFD38EE4CD033C2949F935364455E8AA3538DA89EBBABC4012760FCA7)

3. 在弹出的"Cloud Functions Requestor"面板，配置触发事件参数。
   * Cloud Function：选择需要触发的云对象，此处依然以"my-cloud-object"为例。
   * Environment：选择云对象调用环境。此处选择"Remote"，表示远程调用。
   * Method：输入云对象的方法名称，如"add"。
   * Event：方法参数列表，JSON array格式，按顺序代表Method的入参，如add方法接收两个number类型的形参，num1与num2，那么填入"[1, 2]"表示构造num1=1，num2=2的请求，如"[1, 2]"。 注意
     >
     > 如果Method的入参中的某一个是数组[]类型，那么Event中将至少包含两层方括号，如'[[1, 2], 3]'，外层的方括号表示参数列表。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/VZGVn64_RgihXBFw4cZNXQ/zh-cn_image_0000002214704353.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=29B70AE2B0FB659B88CCAA02701DF49FB9CAC7CD08038DB5CDDC42ACC735E395)
4. 点击"Trigger"， 将会触发执行云对象方法，执行结果将展示在"Result"框内。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/6ldeKjEaS6Csban5GOL7Ug/zh-cn_image_0000002314529249.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B3823ED90EE69C7BE4ABAE8F6F98F355E7592D32C4D545015E5AF511F0E0197)

5. 点击"Logs"页签，还可查看打印的日志定位问题。修改云对象代码、重新部署云对象后再次执行远程调用，直至没有问题。
6. 参考步骤1~5，完成云对象其他方法或其他云对象的调试。

