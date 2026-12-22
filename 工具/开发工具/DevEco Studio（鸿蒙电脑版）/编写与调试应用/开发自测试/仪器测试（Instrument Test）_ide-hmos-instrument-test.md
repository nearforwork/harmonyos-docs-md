# 仪器测试（Instrument Test）

鸿蒙电脑DevEco Studio支持应用/元服务测试框架，提供测试用例执行能力，提供用例编写基础接口，输出测试结果，支持用户开发简洁易用的自动化测试脚本，支持代码覆盖率统计。当前支持Instrument Test，测试用例存放在ohosTest测试目录下，需要运行在设备上。Instrument Test支持ArkTS/JS语言。
> 说明
>
> 覆盖率测试不支持开启混淆。

## 创建ArkTS测试用例

1. 手动在**ohosTest** >**ets** > **test** 文件夹下创建测试文件，文件名以.test.ets结尾，具体测试代码需要开发者根据业务逻辑进行开发，具体请参考[自动化测试框架使用指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkxtest-guidelines)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/0uAbORUcTtyHyOt7Xi5mHQ/zh-cn_image_0000002810327190.jpg?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB52D2B2C5E5C958F75508787130F839FB886FB588E78CD169CA11C80FDE87C9 "单击放大")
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/_fikNy9aTPaiaLSg-Eb__Q/zh-cn_image_0000002810167190.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAD0B5D3AD8C5B232031A1F46039E3D8CA3060F68AA043774733A89ED7D8948D "单击放大")
* 打开测试文件，单击测试套件左侧按钮。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/CM3fqtA8QY6e34AUGq_IoA/zh-cn_image_0000002810327174.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=48150744EA29C293E47402BB9530857334FBC113B4C3C2C1D90B73967463F9A8 "单击放大")

* 如果要根据自定义的配置执行Instrument Test，在[创建测试用例运行任务](#section1631610401035)后，点击DevEco Studio的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/qlyUPFqQTVSuzHtVT9hriQ/zh-cn_image_0000002838367121.jpg?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8ACD98ED7F5588418DE024AE72F7603F0EECEA1300BF9E2743C0BAAF602828A "单击放大")图标选择测试任务，然后单击右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/fEzo1UupScWSh6Wf0cgdxw/zh-cn_image_0000002810327192.jpg?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=42FCAB8F98A052F2A07C0816A6A0811337FEA278EE981F96FBDDBD0F11FADBBA "单击放大")按钮执行Instrument Test。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/U5Z3aRkzT1Oi4owz0LrlUA/zh-cn_image_0000002810327188.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA938EF509A104B14CEFD45DB4ABFA9ED6DE6F675264B2892E46EF2175021AE7 "单击放大")

执行完测试任务后，查看测试结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/UTqkwhiUS_e0DbB7yVmlrA/zh-cn_image_0000002810167188.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EE93F3D16F0CBC070D20672C9D142B04BBEE6912C0BA2C9B3C4CE83139B81C9 "单击放大")

### 调试模式

调试模式相比运行模式增加了断点管理功能。在断点命中时，可以选择单步执行、步入步出、进入下个断点等方式进行调试，另外可以使用线程堆栈可视化、变量和表达式可视化功能，快速定位问题。

以文件级别为例，在添加断点之后，有两种方式启动测试：

* 方式一：在工程目录中，选中文件，单击**右键 > 调试 '测试文件名称'** ，以调试模式执行测试任务。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/-k18fyurQgODK87fqRlB3Q/zh-cn_image_0000002838367105.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=D850EF6827DFEC3C3D6D4EA47A985DD678FB62FB63EFBE4D3A585AD914483C02 "单击放大")
* 方式二：点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/ony1UWakR4a27mRfmBwbLw/zh-cn_image_0000002838447135.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CB944533CB164AD76DE272524863252CD2737ECB1022877C41FCEA675639A8F)图标执行测试。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/KJX4MZp7SrChQEsDMa1z3Q/zh-cn_image_0000002838447115.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=340CD709680A78183A14411C342C26A29A51E284334A8E5791E51BFD88D45B00)

在断点命中时，下方将出现调试器窗口。开发者可在该窗口中进行断点管理与基础调试能力的可视化操作，在断点命中时可查看当前线程的变量和堆栈信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/_E5nR7B8RtG1FdrweLlbEw/zh-cn_image_0000002838447113.jpg?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BBC8DFE9A17F125408A59A7BB09C8F28302B03234E426365BC7935CDA4B20B2 "单击放大")

断点命中时，在调试窗口中将出现调试模式特有功能，如计算表达式、添加变量监视等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/l3ODmKpSRoibeI7N3wmmkQ/zh-cn_image_0000002838447127.jpg?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3F13F58F0C7B78F37D35FEFA2622ED578148D6FF2DCC7B75416350B4BD2807B "单击放大")

在跳出所有断点后，测试结束，与运行模式相同，在测试窗口查看测试结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/cq4_jpxkTS6CiH1a6eyeGQ/zh-cn_image_0000002838447121.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=72EEB685C62340678F16127A2B8C0DE9F069C6E9C1796857F799603CC49BF1DD "单击放大")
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/dZnYDU7PRdeWZt0zvizBGQ/zh-cn_image_0000002810327176.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EAD072B5803686E4C2958B3DCDAB19F885DCDAADFF61F5CE673F7B058824092 "单击放大")
* 方式二：点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/W0dSXO2OQdi4WuilfBu5bQ/zh-cn_image_0000002810167208.jpg?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=A21E2AF7991A02F6DDFBF3313EAC31E35D2086379CA6826A9F9A1635496A6F87 "单击放大")图标执行测试。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/HVNRmFARS2OevQ8QP2I6nQ/zh-cn_image_0000002838367117.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BD3C1E343283189B5473F81E3B8EFEED8AE840F44A117AB77D0E95FEE8D06FB)

启动测试后，进行编译构建，构建结束后自动拉起测试窗口，测试任务结束后，窗口中会打印测试报告的路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/Kz6c9du2QZGWn-n2kWqMjw/zh-cn_image_0000002810167206.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=765EF4B73FB7FD8E2792E75B353F0A64759323E7CDE7283E0DE65A4224AFD829 "单击放大")

在本地找到报告后鼠标右键快速查看，打开报告，查看ArkTS代码覆盖率详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/kU5LAwlBSuufpV1lVejOvA/zh-cn_image_0000002810167196.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=1517A64B2ACB90330EDEFC535A743C6BE755E0814202EC01865EDF7523CB2728 "单击放大")

## （可选）自定义测试用例运行任务

默认情况下，测试用例可直接运行，如果需要自定义测试用例运行任务，可通过如下方法进行设置。

1. 点击编辑器顶部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/4QMgcOMFRl-esinA068tPA/zh-cn_image_0000002810327170.jpg?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4C16204F812F02D19B6560160F43D55A1DECD3A661623919100CE6E67CF4441 "单击放大")图标**，** 选择**管理配置** 进入配置管理界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/Bu95ippdStKHNtdf7v1q3Q/zh-cn_image_0000002838367119.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=013CB494CAA0DEA50E860205B8D622656F06E06D23B89262EE640A13AF8C44D3 "单击放大")
2. 在**管理配置** 界面，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/bEADmkgJQie48QZqyZWTzA/zh-cn_image_0000002838367107.jpg?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=D10BB2953E2909CDF19E3BC20671024B890C88637B896059FCE2CD79F524DDE1 "单击放大")按钮，在弹出的下拉菜单中，点击**Test** ，输入名称后点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/K_5weAksRqmAq3-3_YFrLQ/zh-cn_image_0000002838367115.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=C34E8DAD837D5581146186BB15BEFFE296BA99A9B5AF8FE6FDD1DFFF3DF300E0)图标打开配置面板。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/JY39zFAwSpy_QScIrUjtlw/zh-cn_image_0000002838447119.jpg?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A2DAF2CB3316CFC102D4F1AC5A8999E1C905C975264CC11B5EE0F568C69DA01 "单击放大")
3. 根据实际情况，配置Instrument Test的运行参数。
   * 如果模块依赖共享包，请提前设置HAP安装方式，勾选**保留应用数据**，则表示采用覆盖安装方式，保留应用/元服务缓存数据。
   * 如果工程中HAP/HSP模块直接依赖其他HSP模块（如entry模块依赖HSP模块）或间接依赖其他模块（如entry模块依赖HAR模块，HAR又依赖HSP模块），在测试阶段需要同时安装模块包及其所有依赖模块的包到设备中。此时，可以勾选**自动依赖**，测试时会自动将所有依赖的模块都安装到设备上。该选项默认勾选。
   * 如果不涉及UI测试，勾选**Only OhosTest Package**，则只会推送OhosTest测试包到设备上，不会推送HAP/HSP包，可以缩短推包时间。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/cr8eoQf4RXCCzG-UsTlbzg/zh-cn_image_0000002810167194.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=099C2AB4ACD1F2B7AB0A38C77353FD1A012703DEC2ADCE8BAFB3A3CB9F72E671 "单击放大")

### 使用过滤条件筛选待运行的测试用例

1. 在用例编写时，通过配置it的第二个入参，为每个用例添加过滤参数。此参数用于为测试用例添加标注，不添加则参数默认为0表示未被标注。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/vtncWoC-RDWcHxw3w984Jg/zh-cn_image_0000002810327172.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AAED8F5A248A69FBC07977AF903F52139AEA299A1474216C2BCF08F3DAF1FE5 "单击放大")

2. 打开**运行/调试配置** 窗口，在**Test Args** 输入框中添加测试参数。例如将测试参数配置为level=1; size=medium。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/Pd3P9gfEQDqnN3PtmUvadQ/zh-cn_image_0000002810167198.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CFBA029CFC055FCE6B138D8D54452C69ECF2506CDA40C4C868E7D611EA483DA "单击放大")

   |Key|含义说明|Value取值范围|
   |:-------|:-----|:--------------------------------------------------------------------------------------------------------------------------------------------------|
   |level|用例级别|"0","1","2","3","4", 例如：-s level 1|
   |size|用例粒度|"small","medium","large", 例如：-s size small|
   |testType|用例测试类型|"function","performance","power","reliability","security","global","compatibility","user","standard","safety","resilience", 例如：-s testType function|
   [**表1**参数规则参考]

3. 完成以上配置后，在运行此项配置对应的测试任务时，只运行过滤后的测试用例。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/uvHmVtUuQU6O4us31FJVxg/zh-cn_image_0000002810167186.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=6680745D61AC240948954E678566B11B581269BEFD2E476FE68AF0452AF432D8 "单击放大")

### 设置调试代码类型

打开**测试配置** 窗口，点击**调试器**页签，设置调试类型。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/E8NtrfydQRyh8cHrNd3eLQ/zh-cn_image_0000002838367111.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=76CEC0239CD78E021EDCAF291D31268B6A0871C1918862BFF523EBFBEBCD2018 "单击放大")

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/VbSd3NnZT-6iViQ03Fqw_w/zh-cn_image_0000002838447129.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=26CC011707D2A07EE135097632DC40ABDFE45418F6E2B8025523EF6A5216ADA1 "单击放大")
2. 如果有引用本地library，需在library模块的build-profile.json5文件中，配置arguments字段值为"-DOHOS_ENABLE_ASAN=ON"，表示以ASan模式编译so文件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/2sv2wo6bRfCnWu7vvbleEQ/zh-cn_image_0000002810327180.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=107EAFC7819F37A7D53282659941ACD1B9090E773B9A455E86FAC9FAB1A1F50B "单击放大")

3. 运行测试用例。
4. 当程序出现内存错误时，弹出ASan log信息，点击信息中的链接即可跳转至引起内存错误的代码处。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/udC3vuOkSY65jT9t8Zaq8w/zh-cn_image_0000002838367127.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAAE3DEFA7BAC50B4C9433CA4570318B9EC3740A2B781E22546874352B90573E "单击放大")

## 使用命令行执行测试

通过命令行方式执行Instrument Test，在工程根目录下执行命令：

```screen
hvigorw onDeviceTest -p module={moduleName} -p coverage={true|false} -p scope={suiteName}#{methodName} -p ohos-debug-asan={true|false} -p patch={patchPath} -p device={SN}
```

* module：执行测试的模块，默认为执行所有模块的用例。
* coverage：是否生成覆盖率报告，默认为true，在<module-path>/.test/default/outputs/ohosTest/reports路径下生成两份报告，一份是html格式（index.html），一份是json格式（coverageReport.json），具体参考[查看覆盖率报告](https://developer.huawei.com/consumer/cn/doc/doccenter-deveco-studio/ide-ui-test#section10394362109)。
* scope：格式为{suiteName}#{methodName}或{suiteName}，分别表示测试用例级别和测试套件级别的测试，默认为执行当前模块的所有用例。
* ohos-debug-asan：是否启用ASan检测，默认为false。 ASan日志路径：<module-path>/.test/default/intermediates/ohosTest/coverage_data

* patch：可选参数，指定代码补丁文件路径，用于统计增量代码覆盖率。仅支持绝对路径，后缀必须为.patch或.diff，可以通过git diff等命令生成。
* device：可选参数，用于连接多个设备时指定某个设备进行测试。设备的SN号可以通过命令hdc list targets获取。缺省时会使用hdc list targets命令返回的第一个设备。

> 说明
>
> * 通过命令行执行测试时，不支持配置product，默认为default。
> * 多个module和scope之间用逗号隔开。

测试结果文件：<module-path>/.test/default/intermediates/ohosTest/coverage_data/test_result.txt。

