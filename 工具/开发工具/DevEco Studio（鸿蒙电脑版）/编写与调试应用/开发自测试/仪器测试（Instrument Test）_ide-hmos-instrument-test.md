# 仪器测试（Instrument Test）

鸿蒙电脑DevEco Studio支持应用/元服务测试框架，提供测试用例执行能力，提供用例编写基础接口，输出测试结果，支持用户开发简洁易用的自动化测试脚本，支持代码覆盖率统计。当前支持Instrument Test，测试用例存放在ohosTest测试目录下，需要运行在设备上。Instrument Test支持ArkTS/JS语言。
> 说明
>
> 覆盖率测试不支持开启混淆。

## 创建ArkTS测试用例

1. 手动在**ohosTest** >**ets** > **test** 文件夹下创建测试文件，文件名以.test.ets结尾，具体测试代码需要开发者根据业务逻辑进行开发，具体请参考[自动化测试框架使用指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkxtest-guidelines)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/LO2N9QSETsu-b76NFToZIQ/zh-cn_image_0000002798591350.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B0D822829B2A740D817F41317DDB42CB34415EDA5825CEE9EB7D445A158B793 "单击放大")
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/RnTngE5MSgeucAR9uX6eKg/zh-cn_image_0000002827191171.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=56DD205C97F42C2E0EA5F00A8F8CC9B1EB1EECE0DBA827C085A0BE07E6F7644F "单击放大")
* 打开测试文件，单击测试套件左侧按钮。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/nRS_duWVRZ-BcfB01DK0ng/zh-cn_image_0000002798751244.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF5AE73F633B1EB90CF1DB28D9443727938AF7F66E39D2092966102A5B0A51AE "单击放大")

* 如果要根据自定义的配置执行Instrument Test，在[创建测试用例运行任务](#section1631610401035)后，点击DevEco Studio的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/vnaLbV5xRQKlg2__1XgjeA/zh-cn_image_0000002798751262.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=A41AEFD95894078A83CE996671B3778D50F9A237E2FB5A381D031D99CD53526D "单击放大")图标选择测试任务，然后单击右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/Pwas4BhxRAKd77BBxHEOIw/zh-cn_image_0000002798751268.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF8C375D96BF1E28711C4F48CC6E9A7FCE99470067FD4911607CCC03554F89F3 "单击放大")按钮执行Instrument Test。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/X0j30c1mS1i-h_DbP7AHag/zh-cn_image_0000002827031237.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=2654D0867368FF45A85BB442E43E5A8E6EEF7FE21EE7656D50217006C8F92859 "单击放大")

执行完测试任务后，查看测试结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/MWf3oUHZQOaqtenNilHQVg/zh-cn_image_0000002798751242.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=168B955607660E31A878E0B097ED391286BFABF57C9817DA680E1066BE876756 "单击放大")

### 调试模式

调试模式相比运行模式增加了断点管理功能。在断点命中时，可以选择单步执行、步入步出、进入下个断点等方式进行调试，另外可以使用线程堆栈可视化、变量和表达式可视化功能，快速定位问题。

以文件级别为例，在添加断点之后，有两种方式启动测试：

* 方式一：在工程目录中，选中文件，单击**右键 > 调试 '测试文件名称'** ，以调试模式执行测试任务。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/kyn4LXg5QAKYvGoiTFa2Aw/zh-cn_image_0000002798591324.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=92E0E9F899F213E1DFBF6ABA2F0CBCF1C6E816F7166784F18FFB27A2A89B4117 "单击放大")
* 方式二：点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/908ySpbWTnuV6ORVSwvPXg/zh-cn_image_0000002798591352.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=8172CB2A80F70A2BDC480006DBF452C613E62A55A41F56089872C9FD6D09DD02)图标执行测试。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/Ur6j6I8ORN-jad0QveoaqQ/zh-cn_image_0000002827031215.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FAA48F054143BB23A680BB845D2B49401CE01259721CFC53AB8BEF496C9FBA2)

在断点命中时，下方将出现调试器窗口。开发者可在该窗口中进行断点管理与基础调试能力的可视化操作，在断点命中时可查看当前线程的变量和堆栈信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/ylR_LvrARVyThkd44r42kg/zh-cn_image_0000002827031213.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4D15A50AB1E4BF463A4DF1F5C395E7D9F5FEC1D0D8C8566771B57085B9DC219 "单击放大")

断点命中时，在调试窗口中将出现调试模式特有功能，如计算表达式、添加变量监视等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/CrmR-7M9SIuw76JTjEv4yA/zh-cn_image_0000002827031231.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAC6FFB18D4E05006D4B465F03BF2359E85C1144238B78F19D48EFA4336D62A8 "单击放大")

在跳出所有断点后，测试结束，与运行模式相同，在测试窗口查看测试结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/-Wb5uR7qT3G_fi0w0spi9A/zh-cn_image_0000002827191175.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAADC70A871A1CF4ACDB67BBCA0A7BAAE5929AFAEFA5F065AFD6F140CA8C41BF "单击放大")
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/60Fny3S6Qx6INEznvj4XpA/zh-cn_image_0000002798751246.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CEB2E4A2BF673E1E610E265AC81DDF4DA766B9EF1B1BA1FC904D2A242B48821 "单击放大")
* 方式二：点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/ExE4Fjp9SR6eXYIzDd3L-Q/zh-cn_image_0000002827031241.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=F25F9D0C8AEB8C7040D11BA885846D496DFBB8F8607BD6A15CFAA400CC5BB2D6 "单击放大")图标执行测试。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/jahkt0-5To-i_aLSG_xbFg/zh-cn_image_0000002827031229.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E32A3923C65C6169D02E71FE7E5B7B06FA068FBB35F6C789E7FECFE1EE7DD91)

启动测试后，进行编译构建，构建结束后自动拉起测试窗口，测试任务结束后，窗口中会打印测试报告的路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/47M-odxZREmhZj59ojWdqA/zh-cn_image_0000002827191191.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=865EE0FE39585CF3400A2C2D57B79A2AFE8D0665E1F491D62A55A82824563D48 "单击放大")

在本地找到报告后鼠标右键快速查看，打开报告，查看ArkTS代码覆盖率详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/_qw7-3frSfisxQ0udofZoQ/zh-cn_image_0000002798751252.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=82F3DF97DB0D12CBFFDB2A93DED6068B924BEC9FC3F8924F12400270961299C2 "单击放大")

## （可选）自定义测试用例运行任务

默认情况下，测试用例可直接运行，如果需要自定义测试用例运行任务，可通过如下方法进行设置。

1. 点击编辑器顶部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/oALbI3LNRASHW879QLIV4w/zh-cn_image_0000002827191165.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EBE4BFD0C54361563613E7247BAABD75D93BEE5B5FDAF223FC797C2CAC80979 "单击放大")图标**，** 选择**管理配置** 进入配置管理界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/by_dxVXJSjKvTONQU1FCGQ/zh-cn_image_0000002827191185.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=775237F5E1411A156E30FE40AA766C8DB8A0B5B68AA557EA255662243D33C161 "单击放大")
2. 在**管理配置** 界面，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/-G-GebGSR4SMJwVHjCbRjg/zh-cn_image_0000002827191169.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D527596805ABFBC3C3315C1BBB40C7398F63D676B72F11B1926DDE1EC92FBE7 "单击放大")按钮，在弹出的下拉菜单中，点击**Test** ，输入名称后点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/SLfjGN_dTGuhaE5jgM71VA/zh-cn_image_0000002827191179.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FA3A3096E90A5F6E2ED8DBF02E4AD1D226912345ECE08251C74861F44C4A8F2)图标打开配置面板。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/Sv16wCSwSYGSD18wuFmldQ/zh-cn_image_0000002827191173.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD1305D1551D1BDC3BB01AC944C816AE660C1D517E7B43126E57FE3AF6D59984 "单击放大")
3. 根据实际情况，配置Instrument Test的运行参数。
   * 如果模块依赖共享包，请提前设置HAP安装方式，勾选**保留应用数据**，则表示采用覆盖安装方式，保留应用/元服务缓存数据。
   * 如果工程中HAP/HSP模块直接依赖其他HSP模块（如entry模块依赖HSP模块）或间接依赖其他模块（如entry模块依赖HAR模块，HAR又依赖HSP模块），在测试阶段需要同时安装模块包及其所有依赖模块的包到设备中。此时，可以勾选**自动依赖**，测试时会自动将所有依赖的模块都安装到设备上。该选项默认勾选。
   * 如果不涉及UI测试，勾选**Only OhosTest Package**，则只会推送OhosTest测试包到设备上，不会推送HAP/HSP包，可以缩短推包时间。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/WJaMT_IPTZy-EFb9U5jLdw/zh-cn_image_0000002798751250.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=9542578779D470388461654F2EA68A7F44FCFB12C07584C84AB9AC128A54F376 "单击放大")

### 使用过滤条件筛选待运行的测试用例

1. 在用例编写时，通过配置it的第二个入参，为每个用例添加过滤参数。此参数用于为测试用例添加标注，不添加则参数默认为0表示未被标注。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/IA0vq42nR7qriQigGXeJhg/zh-cn_image_0000002827191167.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=52E8C224DDC01E7148466C6C20815FC7342DF08B6251DB472DEEF2FBE07D48D2 "单击放大")

2. 打开**运行/调试配置** 窗口，在**Test Args** 输入框中添加测试参数。例如将测试参数配置为level=1; size=medium。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/79DSZUZfRUCGn03nL8nudA/zh-cn_image_0000002798591338.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=38EBEBA62F5DD5749D0C6A4D6019F4911B7884125ED7200454F4B7184D79D971 "单击放大")

   |Key|含义说明|Value取值范围|
   |:-------|:-----|:--------------------------------------------------------------------------------------------------------------------------------------------------|
   |level|用例级别|"0","1","2","3","4", 例如：-s level 1|
   |size|用例粒度|"small","medium","large", 例如：-s size small|
   |testType|用例测试类型|"function","performance","power","reliability","security","global","compatibility","user","standard","safety","resilience", 例如：-s testType function|
   [**表1**参数规则参考]

3. 完成以上配置后，在运行此项配置对应的测试任务时，只运行过滤后的测试用例。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/pypkZI7STxmoU1bIJJbXYw/zh-cn_image_0000002798751240.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=A10E8ED6C01F4B33B54CB17462FE885FBDBFDA88BA3E297E8450252BD6917D5E "单击放大")

### 设置调试代码类型

打开**测试配置** 窗口，点击**调试器**页签，设置调试类型。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/w9ajMy6CTmWeytVnbx-JRg/zh-cn_image_0000002798751248.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D729528EC2A1614CF3DB910BAA40102C0015F8FBE7387F018F9BCDD10987E40 "单击放大")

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/QCpoQTGjQYmtmJ-fiiQJ1w/zh-cn_image_0000002798591344.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCDAC3CDF22286AFDF853F1EA66FE1C5E619FD93E6795016EA828F637D263125 "单击放大")
2. 如果有引用本地library，需在library模块的build-profile.json5文件中，配置arguments字段值为"-DOHOS_ENABLE_ASAN=ON"，表示以ASan模式编译so文件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/TL81B65NToSPfc2T-8TzGw/zh-cn_image_0000002827191177.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=2456ACB2AFACD13AF53AD0EC05DD8EDC2E93C5264A5351524E61837E5AD33B94 "单击放大")

3. 运行测试用例。
4. 当程序出现内存错误时，弹出ASan log信息，点击信息中的链接即可跳转至引起内存错误的代码处。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/PhmtGvLSRiuyGciAtz865A/zh-cn_image_0000002827191195.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B9EF23E224E40B9BE9016DECD62399D63FA95C37EB62DE93C5E6E41B735CB41 "单击放大")

