# 仪器测试（Instrument Test）

鸿蒙电脑DevEco Studio支持应用/元服务测试框架，提供测试用例执行能力，提供用例编写基础接口，输出测试结果，支持用户开发简洁易用的自动化测试脚本，支持代码覆盖率统计。当前支持Instrument Test，测试用例存放在ohosTest测试目录下，需要运行在设备上。Instrument Test支持ArkTS/JS语言。
> 说明
>
> 覆盖率测试不支持开启混淆。

## 创建ArkTS测试用例

1. 手动在**ohosTest** >**ets** > **test** 文件夹下创建测试文件，文件名以.test.ets结尾，具体测试代码需要开发者根据业务逻辑进行开发，具体请参考[自动化测试框架使用指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkxtest-guidelines)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/ZqHhPDigTCW_mOTCMF4f4Q/zh-cn_image_0000002792001162.jpg?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=111DB35AD9F433B072F79D2BE50B9339DB1869CE5EA57B66DF91DF656C34556B "点击放大")
2. 在List.test.ets文件中添加创建的用例类，例如用例类abilityTest。

   ```ts
   import abilityTest from './Ability.test';

   export default function testsuite() {
     abilityTest();
   }
   ```

   > 说明
   > * 手动创建的工程或历史工程，ohosTest > ets > test文件夹下所有文件的文件名必须以.test.ets结尾。
   > * 测试文件名称应保持唯一性，并且不能使用逗号、横线、空格以及\ / : * ? ""< > | （）&等特殊字符。
   > * 首次在HarmonyOS设备上运行UI测试框架需要使用命令"hdc -n shell param set persist.ace.testmode.enabled 1"使能UITest测试能力。

## 运行测试用例

### 运行模式

使用DevEco Studio运行测试用例前，需要将设备与电脑进行连接，将工程编译成带签名信息的HAP，再安装到真机设备上运行，具体请参考[应用/元服务运行](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-run-device)。

可以采用运行工程目录（test）、测试文件（如Ability.test.ets）、测试套件（describe）、测试方法（it）的方式来运行测试用例：

* 在工程目录中，单击**右键 > 运行 '测试文件名称'** ，执行测试。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/zgrArNAwSGWCQt5x9_v0WA/zh-cn_image_0000002792001144.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=1498FB96E9AD6BE0FB6DDA1778FE2F38A1DACF2FC3316FC179FDE05631AA472A "点击放大")
* 打开测试文件，单击测试套件左侧按钮。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/6iUAe14vRq6Pzs2_5yxKgQ/zh-cn_image_0000002792001154.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE65B649E60E48EE736DE4AA0056A682D62CEDA97EA23256515FE269A6115F1C "点击放大")

* 如果要根据自定义的配置执行Instrument Test，在[创建测试用例运行任务](#section1631610401035)后，点击DevEco Studio的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/CF0Vb6fuStGy5zSBYagq9Q/zh-cn_image_0000002820721117.jpg?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=CAAD95A6A9C8CD5A122F4CB7690286786118EEF7ED8E7C9DFE09E5320582AC2F "点击放大")图标选择测试任务，然后单击右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/A1c5N6MlRaWI3evhKAym8A/zh-cn_image_0000002820721129.jpg?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C1035CD46765E635260D412B270A577D26F2A4D9F5CF6758C4A3A9E1806920E "点击放大")按钮执行Instrument Test。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/D9TDULmARDqgl7Id5p0fCw/zh-cn_image_0000002792001148.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=835B15892BC8677F30B0FEBF51570B949697D0D4ED2FCC6A1DB751A27C611B47 "点击放大")

执行完测试任务后，查看测试结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/taTJj-1FSMGZ8dMfWsiYBQ/zh-cn_image_0000002792001164.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC0059D7FAD16CA7760F859DC0A912A0A508702712F8A5A604FB3BFEFC31C94F "点击放大")

### 调试模式

调试模式相比运行模式增加了断点管理功能。在断点命中时，可以选择单步执行、步入步出、进入下个断点等方式进行调试，另外可以使用线程堆栈可视化、变量和表达式可视化功能，快速定位问题。

以文件级别为例，在添加断点之后，有两种方式启动测试：

* 方式一：在工程目录中，选中文件，单击**右键 > 调试 '测试文件名称'** ，以调试模式执行测试任务。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/TTdDXE8rRvK07m0aP3KaQw/zh-cn_image_0000002791841180.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=43175EFE54E62C7B43B2CF62D15E6411CC9F75F0F29680B378D2831860988F4E "点击放大")
* 方式二：点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/Rz1VCUkdRJ6DV3rb-UBXNA/zh-cn_image_0000002820681117.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=557417551ADEB1F58C50F27C26279CFD9A74B88B68370FDBB205F6DBE1DCABFF)图标执行测试。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/fqwMynAgQdyhQFeNFw4QTg/zh-cn_image_0000002792001150.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=093F0312835EBA7C3E0A9A543D0937F7B5D23B306D928987ED287202B4F9CD2B)

在断点命中时，下方将出现调试器窗口。开发者可在该窗口中进行断点管理与基础调试能力的可视化操作，在断点命中时可查看当前线程的变量和堆栈信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/gAzDTW4pSNKRTIfcoKyIKw/zh-cn_image_0000002820721123.jpg?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=90183386049BAE8A55BB024F4482F52FF57021F864EA65316C7CEE00F22101BD "点击放大")

断点命中时，在调试窗口中将出现调试模式特有功能，如计算表达式、添加变量监视等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/J783lDeMQjSDIdH_2neWFA/zh-cn_image_0000002820721119.jpg?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=F80844EA5D49076B9440A406C10197D94B91BE9A24B0498FAE3DD8328F2897AE "点击放大")

在跳出所有断点后，测试结束，与运行模式相同，在测试窗口查看测试结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/rxp88SLAQyqP9mAP74d81g/zh-cn_image_0000002820721111.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=660DFD63674862326C489EB1143553E3FD6470CD4B595B9A276B53B1A4A0890E "点击放大")
> 说明
>
> DevEco Studio支持设置调试代码类型，具体请参考[设置调试代码类型](#section386512457406)。

### 覆盖率统计模式

> 说明
>
> 源码文件的命名不可为"test.ets"、"xx.test.ets"、"test.ts"和"xx.test.ts"，该命名的文件不会生成报告。

在Instrument Test运行的基础上支持代码覆盖率统计。

可以采用运行工程目录（test）、测试文件（如Ability.test.ets）、测试套件（describe）、测试方法（it）的方式来启动代码覆盖率的统计。

以文件级别为例，有两种方式启动测试：

* 方式一：在工程目录中，选中文件，单击**右键 > 使用覆盖率运行 '测试文件名称'** ，执行测试。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/Gjf5b0wOSzWW4WqR6x1zZw/zh-cn_image_0000002820721121.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=14AA329345FD8DC815B91F64B9CCC176ABAF151E9F9404D597FAAA8AD1788734 "点击放大")
* 方式二：点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/_UTS8NSkQ_uIrMP87ZRDWA/zh-cn_image_0000002791841182.jpg?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FB8C33A4C095D8396D5CB809F8B23FE62138B33188D698F686653FCD94F9E94 "点击放大")图标执行测试。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/QjU39o9gQKmNYzX7TWPx_w/zh-cn_image_0000002791841168.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA6E3E61FA6B095635E8CB9C5E9766CE2B93FA25D64E903BB3C232D8B5064A7C)

启动测试后，进行编译构建，构建结束后自动拉起测试窗口，测试任务结束后，窗口中会打印测试报告的路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/gxfHCjAmQXuJ3-4wGeL3Mg/zh-cn_image_0000002820681121.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F0E6998697770DF41CD71EA250739A8AF723FED3406988A00A53C10CD85AE63 "点击放大")

在本地找到报告后鼠标右键快速查看，打开报告，查看ArkTS代码覆盖率详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/wu4F02cWSKutv2lkw_xC3Q/zh-cn_image_0000002820721109.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9588775D53E429F104685C92245D56CC00F1C648E8CDCB9A7EF67D2346CAADE "点击放大")

## （可选）自定义测试用例运行任务

默认情况下，测试用例可直接运行，如果需要自定义测试用例运行任务，可通过如下方法进行设置。

1. 点击编辑器顶部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/TVyMCdCqSQO2t5WIuSUejQ/zh-cn_image_0000002792001146.jpg?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=F37A21F8BE85909BC0CC1A01147B8456B4E5E4463E8BF265FF27F650DE48F6EA "点击放大")图标**，** 选择**管理配置** 进入配置管理界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/_ZRZkvgZT_G9HYpltmKcFQ/zh-cn_image_0000002820681103.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F9DB3E809EA1788782DCF7B00A70F2D11DA660D1B08090F70650DC395BFB9B9 "点击放大")
2. 在**管理配置** 界面，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/stuc4WgAS_i-oeRMX7VBGA/zh-cn_image_0000002820721113.jpg?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=30E89129B5B1EA1F3630946828CC14AEE7BF9EAA72F36B1C69657117C3F1547A "点击放大")按钮，在弹出的下拉菜单中，点击**Test** ，输入名称后点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/wYt7gxVpSJy3_pjpNBW1eQ/zh-cn_image_0000002820721107.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD247D1AC72ACE2538F5DCCB6D6851C68316CC5C553568F7C095072B46E308D6)图标打开配置面板。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/REYBGqHETXC2AsXPnb0YtQ/zh-cn_image_0000002792001142.jpg?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=722DFCA38ADD0923362B44AD4E49474D11DB1F926CBA65E1FC3CF691E35039E4 "点击放大")
3. 根据实际情况，配置Instrument Test的运行参数。
   * 如果模块依赖共享包，请提前设置HAP安装方式，勾选**保留应用数据**，则表示采用覆盖安装方式，保留应用/元服务缓存数据。
   * 如果工程中HAP/HSP模块直接依赖其他HSP模块（如entry模块依赖HSP模块）或间接依赖其他模块（如entry模块依赖HAR模块，HAR又依赖HSP模块），在测试阶段需要同时安装模块包及其所有依赖模块的包到设备中。此时，可以勾选**自动依赖**，测试时会自动将所有依赖的模块都安装到设备上。该选项默认勾选。
   * 如果不涉及UI测试，勾选**Only OhosTest Package**，则只会推送OhosTest测试包到设备上，不会推送HAP/HSP包，可以缩短推包时间。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/HPzouszySAOzBKAzQ3dLjw/zh-cn_image_0000002792001160.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F1AE70E09A9F7E456CB560358B5E8DC6D70FF5DE53B6706DF357B490152747C "点击放大")

### 使用过滤条件筛选待运行的测试用例

1. 在用例编写时，通过配置it的第二个入参，为每个用例添加过滤参数。此参数用于为测试用例添加标注，不添加则参数默认为0表示未被标注。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/Qkemr6nPS_OJJu4PCy-DFQ/zh-cn_image_0000002792001156.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=138E6F31C05A7C49FFCF5CF3B0911BE392B81C82E51E59FADC4FC105ECED14E3 "点击放大")

2. 打开**运行/调试配置** 窗口，在**Test Args** 输入框中添加测试参数。例如将测试参数配置为level=1; size=medium。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/BkvKKokDQuGrt9xmEacuYA/zh-cn_image_0000002792001152.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F7D1B47344FE824ED1306D7F29C15403CFDF83A5B73E723568DBA21069A0E8B "点击放大")

   |Key|含义说明|Value取值范围|
   |:-------|:-----|:--------------------------------------------------------------------------------------------------------------------------------------------------|
   |level|用例级别|"0","1","2","3","4", 例如：-s level 1|
   |size|用例粒度|"small","medium","large", 例如：-s size small|
   |testType|用例测试类型|"function","performance","power","reliability","security","global","compatibility","user","standard","safety","resilience", 例如：-s testType function|
   [**表1**参数规则参考]

3. 完成以上配置后，在运行此项配置对应的测试任务时，只运行过滤后的测试用例。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/qo5sOZxOQxKTgY7dz0s_1g/zh-cn_image_0000002820721115.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDD3364F59CA3ED8953A0D1A4E4A39B9A21441933E6A2D95480A320DF29ACADA "点击放大")

### 设置调试代码类型

打开**测试配置** 窗口，点击**调试器**页签，设置调试类型。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/TfmOUC9VQ02947fZv_MZ5w/zh-cn_image_0000002791841186.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E066F78D3D030AA2D110FF1993A9618D73B53EEC66CDBF5178CEF1B4456963B "点击放大")

调试类型默认为Detect Automatically，关于各调试类型的说明如下表所示：

|调试类型|调试代码|
|:--------------------------|:-------------------------------------------|
|**Detect Automatically**|新建工程默认调试器选项。根据工程模块及其依赖的模块涉及的编程语言，自动启动对应的调试器。|
|**ArkTS/JS**|* 调试ArkTS代码 * 调试JS代码|
|**Native**|仅调试C/C++代码|
|**Dual(ArkTS/JS + Native)**|调试C/C++工程的ArkTS/JS和C/C++代码|

> 说明
>
> 调试C++代码时，当前模块及所有依赖的HSP模块的[Address Sanitizer配置](#section8352185341915)要保持一致，若不一致，可能无法进入C++代码的断点处。

### ASan检测

Instrument Test针对C/C++方法提供ASan检测能力，关于ASan的介绍请参考[ASan检测](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-asan)，当前不支持JS语言。

1. 在运行/调试配置窗口，选择对应的Instrument Test，点击**诊断** 页签，勾选**Address Sanitizer** 选项，勾选后，测试包和源码包均开启ASan能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/zo4cmLbQQOaRmEP-C6nIrw/zh-cn_image_0000002820681119.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6B028F2D44E79EDF4E6B7025B49B077C7407678F6C2C3B2633E875056C1E320 "点击放大")
2. 如果有引用本地library，需在library模块的build-profile.json5文件中，配置arguments字段值为"-DOHOS_ENABLE_ASAN=ON"，表示以ASan模式编译so文件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/PeTCttGOTeua1l0b2k-pXQ/zh-cn_image_0000002820721127.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=E144375C73AD3B206702392EEC8CE8F9FC9F02D4DF814093B977C696567AA4DD "点击放大")

3. 运行测试用例。
4. 当程序出现内存错误时，弹出ASan log信息，点击信息中的链接即可跳转至引起内存错误的代码处。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/vmp4HVMXT_KUCWRONnU3PA/zh-cn_image_0000002820721131.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF8EEC353C22D193EA113A30591B33E49187D3311A0D1963F64B676915825449 "点击放大")

