# 仪器测试（Instrument Test）

鸿蒙电脑DevEco Studio支持应用/元服务测试框架，提供测试用例执行能力，提供用例编写基础接口，输出测试结果，支持用户开发简洁易用的自动化测试脚本，支持代码覆盖率统计。当前支持Instrument Test，测试用例存放在ohosTest测试目录下，需要运行在设备上。Instrument Test支持ArkTS/JS语言。
> 说明
>
> 覆盖率测试不支持开启混淆。

## 创建ArkTS测试用例

1. 手动在**ohosTest** >**ets** > **test** 文件夹下创建测试文件，文件名以.test.ets结尾，具体测试代码需要开发者根据业务逻辑进行开发，具体请参考[自动化测试框架使用指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkxtest-guidelines)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/JN8a8WGCQSWboPTJnGtq2g/zh-cn_image_0000002810327190.jpg?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=68A9B742E516C13627FAF8CFE55AAB3FBB22D5AD5D72E4CDC36EE87CDD2BBD37 "单击放大")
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/lVoEAUx_SP-N24V18NrqrQ/zh-cn_image_0000002810167190.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5417807FAA591E5DE995D7E39DD2CF54113D7D83D5B86203503F599DC9C4B55 "单击放大")
* 打开测试文件，单击测试套件左侧按钮。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/FHMSdfdeSzOBitXT_22QOg/zh-cn_image_0000002810327174.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=5720787430A9B71378359169A424D35754445E1773DCF2FC989AE503BB8D9C04 "单击放大")

* 如果要根据自定义的配置执行Instrument Test，在[创建测试用例运行任务](#section1631610401035)后，点击DevEco Studio的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/fiL0Uo5GRB6NuW3WrzgeRw/zh-cn_image_0000002838367121.jpg?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DF882AC051C53E1965F461F4A06A615384D50790825C7BBDC17ED074614BE84 "单击放大")图标选择测试任务，然后单击右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/4enAOiGhQOWF7FXU5PJ9CQ/zh-cn_image_0000002810327192.jpg?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC37175A6848A1EC7CF6D277C9F9EBDF65A1E1E2BEFBAA984DD3269D7BA44CD4 "单击放大")按钮执行Instrument Test。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/x6VMqBmeT5ilYIioF8vDUg/zh-cn_image_0000002810327188.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=232809E0CDC48AD788D4926A35304EE46F37B22162B79AF4E4168B140733ACD9 "单击放大")

执行完测试任务后，查看测试结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/FxeXpAwhRDyyvX5Y9Rz_Qg/zh-cn_image_0000002810167188.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C76D178D7A3DE53E64F06973539D49EF0DFBC47C69920F56BCAC6FC354AD962 "单击放大")

### 调试模式

调试模式相比运行模式增加了断点管理功能。在断点命中时，可以选择单步执行、步入步出、进入下个断点等方式进行调试，另外可以使用线程堆栈可视化、变量和表达式可视化功能，快速定位问题。

以文件级别为例，在添加断点之后，有两种方式启动测试：

* 方式一：在工程目录中，选中文件，单击**右键 > 调试 '测试文件名称'** ，以调试模式执行测试任务。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/D_U3UqnpQKOBoE-ljIYegA/zh-cn_image_0000002838367105.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=B545E08C264BE24FAC8BBB0C60B46D7F562088E3A17A55C61AB9B365A4DDC610 "单击放大")
* 方式二：点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/gLcVlgwKRS6TrTkYuPEd6w/zh-cn_image_0000002838447135.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=842E035B5F7A2CD0A98181551CBF9B34469DBDFE75548DDE3157450E4E289A17)图标执行测试。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/mFtPgSelQBG_9MKxIFeCfg/zh-cn_image_0000002838447115.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1C0C1D27CC135258A93F8317CB393870CE53A11D1C90C70EC9382B62155393F)

在断点命中时，下方将出现调试器窗口。开发者可在该窗口中进行断点管理与基础调试能力的可视化操作，在断点命中时可查看当前线程的变量和堆栈信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/yJU6rjWDRGaGoVJlOywcCw/zh-cn_image_0000002838447113.jpg?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=906E8136B4AAB05B48A4670E191EE52687827D4FDF1A8F5C65B02BA9EC262D11 "单击放大")

断点命中时，在调试窗口中将出现调试模式特有功能，如计算表达式、添加变量监视等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/t2ilGxZsTn-FFSK5PZmIwg/zh-cn_image_0000002838447127.jpg?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB97CFFC005F9F0DB9F8E856691F425260AAB04BC199BE2B2E9AB032ABC0AED6 "单击放大")

在跳出所有断点后，测试结束，与运行模式相同，在测试窗口查看测试结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/S3Mp0sXJS3SV9kVj7gyQ2w/zh-cn_image_0000002838447121.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC5E547989C3CADF5D39D62A5ABC6DC7AC3F298F526CCAC6660CAEEB7444C739 "单击放大")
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/MoP8e69-S0q0tqL4iAtzfQ/zh-cn_image_0000002810327176.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E1415E3DA1A5AC015F2B038A366E7310DB4D5F2F6863BD64CDF41AA90334A0C "单击放大")
* 方式二：点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/V7u88Bm4ToSJs0s82B2yFw/zh-cn_image_0000002810167208.jpg?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=622DC72193D5E1C67E7D3E3E35FB6DF22846FA577F21ABD17DC7188C267AB8C3 "单击放大")图标执行测试。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/xigPPiAhQ5mYFhb2Bhb2PQ/zh-cn_image_0000002838367117.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=1816C9CD73221AD92168EFF2E19E3119D375FA2CD94D70155EEAB463980C6E1A)

启动测试后，进行编译构建，构建结束后自动拉起测试窗口，测试任务结束后，窗口中会打印测试报告的路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/6IVaAJf3QuGZBC-rdAPqXA/zh-cn_image_0000002810167206.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=F691939FAD0C7E9C9147CE33D813B9D37D00958C781382E7903C9FDB9F0506B8 "单击放大")

在本地找到报告后鼠标右键快速查看，打开报告，查看ArkTS代码覆盖率详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/QTgXz1qZT6uT9qlRO7Vmsw/zh-cn_image_0000002810167196.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=70CD7F10E2F315C216A9A98E95AD6D5AFC802C59DF24F6B57322A8D31F5E3A80 "单击放大")

## （可选）自定义测试用例运行任务

默认情况下，测试用例可直接运行，如果需要自定义测试用例运行任务，可通过如下方法进行设置。

1. 点击编辑器顶部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/LJtWXWSjQwSCA3XB4Udt7w/zh-cn_image_0000002810327170.jpg?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F3A5D07586B19A7790E58051D6CB58C64887E2BE7BD5791CEC2BEE0A302FF75 "单击放大")图标**，** 选择**管理配置** 进入配置管理界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/JiGNApF8Tay0hkypqQDzMA/zh-cn_image_0000002838367119.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E5B59DE56D65D17097A3D9F62BCA85317EF0287FA62473E1CA3085CFBB3A68A "单击放大")
2. 在**管理配置** 界面，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/A43zja8WQNiuwpCK335VQg/zh-cn_image_0000002838367107.jpg?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC3A8772C1A06531B903AE2ABD9E9BAE3B70F899E3035D17A1A8F7720BA186DE "单击放大")按钮，在弹出的下拉菜单中，点击**Test** ，输入名称后点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/bwiO_xmwT_WASq1sg41MPQ/zh-cn_image_0000002838367115.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5F023AF6E490FDEB320C7379E6320DB0A3DB0DBDE9318CFA72FE054C45749D6)图标打开配置面板。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/UsFgHLxSSM2v5frrAIYgmw/zh-cn_image_0000002838447119.jpg?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F74147C8DBF49329FCE557DA892736B270961EEF82F7E69A7C5CC3B6620A305 "单击放大")
3. 根据实际情况，配置Instrument Test的运行参数。
   * 如果模块依赖共享包，请提前设置HAP安装方式，勾选**保留应用数据**，则表示采用覆盖安装方式，保留应用/元服务缓存数据。
   * 如果工程中HAP/HSP模块直接依赖其他HSP模块（如entry模块依赖HSP模块）或间接依赖其他模块（如entry模块依赖HAR模块，HAR又依赖HSP模块），在测试阶段需要同时安装模块包及其所有依赖模块的包到设备中。此时，可以勾选**自动依赖**，测试时会自动将所有依赖的模块都安装到设备上。该选项默认勾选。
   * 如果不涉及UI测试，勾选**Only OhosTest Package**，则只会推送OhosTest测试包到设备上，不会推送HAP/HSP包，可以缩短推包时间。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/_HfIwH1uQYyDFXuyH2y7Lg/zh-cn_image_0000002810167194.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C9F00832E57ED267DB64906FAB3CF4F3013A2B26A03053E83482B16EB1AE76A "单击放大")

### 使用过滤条件筛选待运行的测试用例

1. 在用例编写时，通过配置it的第二个入参，为每个用例添加过滤参数。此参数用于为测试用例添加标注，不添加则参数默认为0表示未被标注。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/52xZ1SIIT2mCg2xywkbsQA/zh-cn_image_0000002810327172.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A75EEC1C4AA8882A3503477E3C51B204261484FAE94EDB5A4BC251A9E007FCB "单击放大")

2. 打开**运行/调试配置** 窗口，在**Test Args** 输入框中添加测试参数。例如将测试参数配置为level=1; size=medium。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/b5tOBJNBRHqjAL0njYNSRA/zh-cn_image_0000002810167198.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=48D3B8CAA45A7660289D3F7DDC3D3D9139A0962F51E6E525B0055894375D5C4C "单击放大")

   |Key|含义说明|Value取值范围|
   |:-------|:-----|:--------------------------------------------------------------------------------------------------------------------------------------------------|
   |level|用例级别|"0","1","2","3","4", 例如：-s level 1|
   |size|用例粒度|"small","medium","large", 例如：-s size small|
   |testType|用例测试类型|"function","performance","power","reliability","security","global","compatibility","user","standard","safety","resilience", 例如：-s testType function|
   [**表1**参数规则参考]

3. 完成以上配置后，在运行此项配置对应的测试任务时，只运行过滤后的测试用例。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/7ANLyZNoSCCaFfiI1z8sow/zh-cn_image_0000002810167186.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=39604588A6D2E37290CB74DD8D3F46D31A15541875CA78F4B7AD918766CFF0C6 "单击放大")

### 设置调试代码类型

打开**测试配置** 窗口，点击**调试器**页签，设置调试类型。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/0thHn3BwSGqeSZUdRCRS8A/zh-cn_image_0000002838367111.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2E45526A9C2456C5D51E7F0BE6A55BB87AA8488BD3B7FDF34F38F1D173E49D6 "单击放大")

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/QsuGKu-eSSWL4fYyQwEaZw/zh-cn_image_0000002838447129.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F5999EBB4D4AAB82E0207DA26556D835557B343D6F8E4FE2FA1122D6BE8C67B "单击放大")
2. 如果有引用本地library，需在library模块的build-profile.json5文件中，配置arguments字段值为"-DOHOS_ENABLE_ASAN=ON"，表示以ASan模式编译so文件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/UBttbRj4QNqWo4z5HMYMYA/zh-cn_image_0000002810327180.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=393C720924E2B10E14DD1CB6211961A8EB79746D92D5628CE47ED18A0D09D04A "单击放大")

3. 运行测试用例。
4. 当程序出现内存错误时，弹出ASan log信息，点击信息中的链接即可跳转至引起内存错误的代码处。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/4mmjzCzfT8isbWqi6qNw7w/zh-cn_image_0000002838367127.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A6F2961E2563195CD08D3BD553BFE038BCFF30C52A01D9BEACA93191E42DE52 "单击放大")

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

