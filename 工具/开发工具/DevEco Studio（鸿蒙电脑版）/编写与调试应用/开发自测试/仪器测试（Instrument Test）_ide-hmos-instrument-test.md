# 仪器测试（Instrument Test）

鸿蒙电脑DevEco Studio支持应用/元服务测试框架，提供测试用例执行能力，提供用例编写基础接口，输出测试结果，支持用户开发简洁易用的自动化测试脚本，支持代码覆盖率统计。当前支持Instrument Test，测试用例存放在ohosTest测试目录下，需要运行在设备上。Instrument Test支持ArkTS/JS语言。
> 说明
>
> 覆盖率测试不支持开启混淆。

## 创建ArkTS测试用例

1. 手动在**ohosTest** >**ets** > **test** 文件夹下创建测试文件，文件名以.test.ets结尾，具体测试代码需要开发者根据业务逻辑进行开发，具体请参考[自动化测试框架使用指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkxtest-guidelines)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/RusjxaFPRPawwPhdn_498A/zh-cn_image_0000002798591350.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=6009387852D30605A47C4E2A85D5746945B5B0616F81A775269DB3FC25083639 "单击放大")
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/sNRRAXVnR06zbrgI0UUwJg/zh-cn_image_0000002827191171.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9D6A2F29C4F2C20B211A799C84FD56A60CA201D7EC030BF939A55EA9743E5AA "单击放大")
* 打开测试文件，单击测试套件左侧按钮。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/xCObNMceQ_yl1Z1R-qUuIw/zh-cn_image_0000002798751244.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=7791E1C030CCF8845564D52F46C0761185BA3421E2437FD7765F88BDCA97FBC0 "单击放大")

* 如果要根据自定义的配置执行Instrument Test，在[创建测试用例运行任务](#section1631610401035)后，点击DevEco Studio的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/thZyrK98TzePrYCiemwckQ/zh-cn_image_0000002798751262.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D38CF871DB55CFCDFE58DD26F1ECD159FC27B3EC9C192F5E087AAB604BEFFAA "单击放大")图标选择测试任务，然后单击右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/wSzM0oC6Q0SKFdRS00uOrg/zh-cn_image_0000002798751268.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBB69E331F8E22916EB35A5DDAD2B8C7436CD0138DB104D5C1AEF59A78A477DC "单击放大")按钮执行Instrument Test。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/Q5YCQ-7oRZa1Q1LMBDwyIw/zh-cn_image_0000002827031237.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=E951B4E5007A4603DD83DF8E203D33CEEE0E904F5262745D23059C965B6E1FB7 "单击放大")

执行完测试任务后，查看测试结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/FxE9HageSSKml_VxbC_hgA/zh-cn_image_0000002798751242.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8B7B48B964E9CFF7B9A3F0E62B0EDCDDFBBEEFCC4CF4399C4349F13097CE296 "单击放大")

### 调试模式

调试模式相比运行模式增加了断点管理功能。在断点命中时，可以选择单步执行、步入步出、进入下个断点等方式进行调试，另外可以使用线程堆栈可视化、变量和表达式可视化功能，快速定位问题。

以文件级别为例，在添加断点之后，有两种方式启动测试：

* 方式一：在工程目录中，选中文件，单击**右键 > 调试 '测试文件名称'** ，以调试模式执行测试任务。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/KUluM3HMRfuqiqHuDqWzPw/zh-cn_image_0000002798591324.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=450D6F99B22076DA22D61807E0DCB0FACC4CFCF0B76BB186DFEEB05357B13B0A "单击放大")
* 方式二：点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/0wOwbfR3SmaQ5uOrXqn28A/zh-cn_image_0000002798591352.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=05DFE68766598401D909CEAB76FCE9692E00C4FB8431181C310D1E09FF06B312)图标执行测试。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/7o_L_dWGThmKOHCd3apHbQ/zh-cn_image_0000002827031215.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=27F6EDC979875CB872E4CA9AAA3A701EB3A3F4F3DAF2294980FDCA889A87A593)

在断点命中时，下方将出现调试器窗口。开发者可在该窗口中进行断点管理与基础调试能力的可视化操作，在断点命中时可查看当前线程的变量和堆栈信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/AMLnfSMtRrig9EcEBl1wiw/zh-cn_image_0000002827031213.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=515F46EAAB53FB7F6589A4A50F9226B356E16F207CA0A23D3FBD9327F0E3DD0B "单击放大")

断点命中时，在调试窗口中将出现调试模式特有功能，如计算表达式、添加变量监视等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/oqSq-E7rT7aEzqERCee9Gw/zh-cn_image_0000002827031231.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DF8FDE928C254B27918891018E791E2FE8FA2061C57A5EA22AFE1D8B53C3EFA "单击放大")

在跳出所有断点后，测试结束，与运行模式相同，在测试窗口查看测试结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/mMRfnGsLQQC9-7iVp0qFow/zh-cn_image_0000002827191175.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=019583EF9836335D015103D4FC99AD0C4B05C3A70E2F1C97FB5B9BD19961A451 "单击放大")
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/HlKPjAQ7QhWDrvdPSmY8sA/zh-cn_image_0000002798751246.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=79159E7691C36F809A328C4EA638CDC7AD6F297864B9B20AA063C4B1AB5C8355 "单击放大")
* 方式二：点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/c1LESTT6QOeEP5zkr018Gg/zh-cn_image_0000002827031241.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DA966A5ED808680A83452B8E9FD2E58286B5AE1A1D69D8208C2F7B8FF865C04 "单击放大")图标执行测试。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/FKzRq6c5QWejIefKVfYqgw/zh-cn_image_0000002827031229.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=E82D2D5528CDD1FF7C17A8B9AFF1C7C52E1F9EFBF109729C7114CE75CA42D703)

启动测试后，进行编译构建，构建结束后自动拉起测试窗口，测试任务结束后，窗口中会打印测试报告的路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/6kI5HN8aSfWD6W9geO49mg/zh-cn_image_0000002827191191.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=896096F6124157CC56037E9A0803055E825787438A350774B1CDDEB61027ABF3 "单击放大")

在本地找到报告后鼠标右键快速查看，打开报告，查看ArkTS代码覆盖率详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/8WrFZnH0Q_ix518bhUICOw/zh-cn_image_0000002798751252.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=A53E3791BD5B4EE113685EC726663FD5324D43DDD151582252EA735B978F4B61 "单击放大")

## （可选）自定义测试用例运行任务

默认情况下，测试用例可直接运行，如果需要自定义测试用例运行任务，可通过如下方法进行设置。

1. 点击编辑器顶部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/V6Nz8EMFRfuRuTX-d7NOgw/zh-cn_image_0000002827191165.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=B40B6CB9D5895E39202A2592DA86A415D08567A0A666036CD3704FF4EBBFF00D "单击放大")图标**，** 选择**管理配置** 进入配置管理界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/TsEeRO8-Q6iGBVn_k8Ak8g/zh-cn_image_0000002827191185.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AC6631820919D32AA7ECEA64B4B11467C05EEB5550A6FC4925CCBDE9008B0D7 "单击放大")
2. 在**管理配置** 界面，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/Ycorklw3SgaXRZz-Vb50Ow/zh-cn_image_0000002827191169.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AE2D7EA8F9ED1763CF7321E60AA002ED4594AF3AF8676D69FBDD7DD57BB9E89 "单击放大")按钮，在弹出的下拉菜单中，点击**Test** ，输入名称后点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/g8ncQymrQhOCMgPvtn27hw/zh-cn_image_0000002827191179.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=339441F405240F218B3D83B1EB8A2EAD734AEDC109429E1443017E8CB4623B52)图标打开配置面板。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/KzEWyjkKQ4eNOQkU_NT3gw/zh-cn_image_0000002827191173.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE00C7218E92D8668B771D7D85F5D9A96BA62B85D8B9223A67D92293A4A97042 "单击放大")
3. 根据实际情况，配置Instrument Test的运行参数。
   * 如果模块依赖共享包，请提前设置HAP安装方式，勾选**保留应用数据**，则表示采用覆盖安装方式，保留应用/元服务缓存数据。
   * 如果工程中HAP/HSP模块直接依赖其他HSP模块（如entry模块依赖HSP模块）或间接依赖其他模块（如entry模块依赖HAR模块，HAR又依赖HSP模块），在测试阶段需要同时安装模块包及其所有依赖模块的包到设备中。此时，可以勾选**自动依赖**，测试时会自动将所有依赖的模块都安装到设备上。该选项默认勾选。
   * 如果不涉及UI测试，勾选**Only OhosTest Package**，则只会推送OhosTest测试包到设备上，不会推送HAP/HSP包，可以缩短推包时间。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/atKiuxMBS8-UIL-zR4PFHQ/zh-cn_image_0000002798751250.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C26F1B2BE629831697B671ADBD1E3A2D573FB7362B4C6032BDECAD83A4A6A3A "单击放大")

### 使用过滤条件筛选待运行的测试用例

1. 在用例编写时，通过配置it的第二个入参，为每个用例添加过滤参数。此参数用于为测试用例添加标注，不添加则参数默认为0表示未被标注。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/HC5qaJi7SAakkPaIOIHq2g/zh-cn_image_0000002827191167.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1A9FBEDB2C9A2CF3BC6C8B11A4F23C8E997534FD38E21400D13ACA6C74AFAAE "单击放大")

2. 打开**运行/调试配置** 窗口，在**Test Args** 输入框中添加测试参数。例如将测试参数配置为level=1; size=medium。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/5cAJsmKcTIuOUj82uVgrXA/zh-cn_image_0000002798591338.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=3453CBC2BFD3B9890F93B74A52F5E404E478501132A9FA23CCA2F9031AA7161D "单击放大")

   |Key|含义说明|Value取值范围|
   |:-------|:-----|:--------------------------------------------------------------------------------------------------------------------------------------------------|
   |level|用例级别|"0","1","2","3","4", 例如：-s level 1|
   |size|用例粒度|"small","medium","large", 例如：-s size small|
   |testType|用例测试类型|"function","performance","power","reliability","security","global","compatibility","user","standard","safety","resilience", 例如：-s testType function|
   [**表1**参数规则参考]

3. 完成以上配置后，在运行此项配置对应的测试任务时，只运行过滤后的测试用例。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/edTEX-mZTH-EEH5dElzOsw/zh-cn_image_0000002798751240.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=335C4AAAC98A40E35EE2590FB0131076CB542E2361D2AC7D651699A0CE4E862F "单击放大")

### 设置调试代码类型

打开**测试配置** 窗口，点击**调试器**页签，设置调试类型。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/_tL2DdaBSqeKqKQHiyMm2w/zh-cn_image_0000002798751248.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=57BAECA22FAF29DE40191E44B5EA95D5AEC6BDE16C1DB8A67D3EFFD5215B6B27 "单击放大")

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/qeeXIIkIQYCzR4yqT3Owtg/zh-cn_image_0000002798591344.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=426B1C4A74E9F95F85D6E47BF9D5892EF93655D723BA331A4CA1EE3266D90FAC "单击放大")
2. 如果有引用本地library，需在library模块的build-profile.json5文件中，配置arguments字段值为"-DOHOS_ENABLE_ASAN=ON"，表示以ASan模式编译so文件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/ko5OOKjCTuCTpdWKtHOEJQ/zh-cn_image_0000002827191177.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DAEC6DF71CB560C0B7A9C13D720FB1EDE2CC1FEA989F978FD10B93EB5448D0C "单击放大")

3. 运行测试用例。
4. 当程序出现内存错误时，弹出ASan log信息，点击信息中的链接即可跳转至引起内存错误的代码处。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/JzQjAFjmSCWb2emdqFCG-w/zh-cn_image_0000002827191195.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=55527CE3341D8F0A9B66746897FE7E821B76ED9902C943FE984B6AAC8202554C "单击放大")

