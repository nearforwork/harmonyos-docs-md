# 代码阅读

DevEco Studio支持使用多种语言进行应用/元服务的开发，包括ArkTS、JS和C/C++。在编写应用/元服务阶段，可以通过掌握代码编写的各种常用技巧，来提升编码效率。

## 代码高亮

支持对代码关键字、运算符、字符串、类、标识符、注释等进行高亮显示，您可以打开**File >** **Settings** （macOS为**DevEco Studio > Preferences/Settings** ）面板，在**Editor > Color Scheme** 自定义各字段的高亮显示颜色**。** 默认情况下，您可以在**Language Defaults**中设置源代码中的各种高亮显示方案，该设置将对所有语言生效；如果您需要针对具体语言的源码高亮显示方案进行定制，可以在左侧边栏选择对应的语言，然后取消"Inherit values from"选项后设置对应的颜色即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/0_Hb14xATa62YmkbHCJhLA/zh-cn_image_0000002821823777.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DB7231CBD05959AD576DA18FE0C0BB2242865F48C459A0C7924E87ED0102FB8)

## 代码跳转

在编辑器中，可以按住**Ctrl** 键（macOS为**Command**键），鼠标单击代码中引用的类、方法、参数、变量等名称，自动跳转到定义处。若单击定义处的类、变量等名称，当仅有一处引用时，可直接跳转到引用位置；若有多处引用，在弹窗中可以选择想要查看的引用位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/_un-FDZmQEKaD0h0e0uuVw/zh-cn_image_0000002792863874.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5CD506D89503D5212F2EAD3F62140E9EB62DA2BC74593777ABEBE2C8355FF64)

## 跨语言跳转

DevEco Studio支持在声明或引用了Native接口的文件中（如d.ts）跨语言跳转其对应的C/C++函数，从而提升混合语言开发时的开发效率。您可以选中接口名称单击右键，在弹出的菜单中选择**Go To > Implementation(s)** （或使用快捷键**Ctrl+Alt+B** ，macOS为****Command**+Option+B**）实现跨语言跳转。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/2b7xkdAaS8aNyJAXBhtmGg/zh-cn_image_0000002821743771.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=167A646C778642FBCCB023EFE123A986DB6B2B8D3EE52182A6C698CF0FA4EE58)

## 代码格式化

代码格式化功能可以帮助您快速地调整和规范代码格式，提升代码的美观度和可读性。默认情况下，DevEco Studio已预置了代码格式化的规范，您也可以个性化的设置各个文件的格式化规范，设置方式如下：在**File > Settings > Editor > Code Style** （macOS为**DevEco Studio > Preferences/Settings > Editor > Code Style**）下，选择需要定制的文件类型，如ArkTS，然后自定义格式化规范即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/tgKvIGPATn-fRIbxdVbZTQ/zh-cn_image_0000002792863880.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=4034845E43FD079DED2FF949B066096A9B4352C0FA4F30D98125AFB627BACAC4)

在使用代码格式化功能时，您可以使用快捷键**Ctrl + Alt + L** （macOS为**Option+Command +L**） 快速对选定范围的代码进行格式化。

如果部分代码片段不需要进行自动的格式化处理，可以通过如下方式进行设置：

1. 在**File > Settings >Editor > Code Style** （macOS为**DevEco Studio > Preferences/Settings > Editor > Code Style** ），单击"Formatter"，勾选"Turn formatter on/off with markers in code comments"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/g6Un72kwTjajramYwsknwA/zh-cn_image_0000002793023804.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=E228482EBAA2C3D1036A37113D4FA146ABDC6D98F8C550CE7A06BDD5A487A0C0)

2. 在不需要进行格式化操作的代码块前增加"//@formatter:off"，并在该代码块的最后增加"//@formatter:on"，即表示对该范围的代码块不需要进行格式化操作。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/lBEIzJIpSKSPAGR7Rq3GoQ/zh-cn_image_0000002821743751.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=23921E088FE36ED7D14BC50E2E47BB3F5C3E1C109CD662B3D04DC0F0676E55BE)

若工程已配置code-linter.json5文件，选中code-linter.json5文件右键选择**Apply CodeLinter Style Rules** ，代码格式化规则将与已配置的code-linter.json5文件中相关规则保持一致。code-linter.json5文件配置请参考[配置代码检查规则](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-code-linter#section19310459444)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/uMyMIAhZRk6_xxODMDERtA/zh-cn_image_0000002821823741.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD6205BEF9050B32E6531BA6570B6B8EC16A48C84D1F8F5B0B6123C48C96AC0A)

## 代码折叠

支持对代码块的快速折叠和展开，既可以单击编辑器左侧边栏的折叠和展开按钮对代码块进行折叠和展开操作，还可以对选中的代码块单击鼠标右键选择折叠方式，包括折叠、递归折叠、全部折叠等操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/UQKpa08EShmrWep9LC7kug/zh-cn_image_0000002793023784.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A606AE355337F7886CBA4092429C244E4F202C2DA9FAAB0CD244D91AC836D96)

## 代码快速注释

支持对选择的代码块进行快速注释，使用快捷键**Ctrl+/** （macOS为**Command+/** ）进行快速注释。对于已注释的代码块，再次使用快捷键**Ctrl+/** （macOS为**Command+/**）取消注释。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/saNTTWX6TaSMhxlJT4p7cw/zh-cn_image_0000002821743783.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A58C8CEE83D7B94C247BD1A3CAB59FDF6E3C9A54CD59AB9131184656B2F9FD8)

## 代码结构树

使用快捷键**Alt + 7 / Ctrl + F12** （macOS为**Command+7**）打开代码结构树，快速查看文件代码的结构树，包括全局变量和函数，类成员变量和方法等，并可以跳转到对应代码行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/xbcl8gNXQZuOav8PUPyMpQ/zh-cn_image_0000002821743777.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=C62564B660930B7F38391273BE45E6F23B29AABE4F0A8CC38D182443FFE8FE15)

## 代码引用查找

提供Find Usages代码引用查找功能，帮助开发者快速查看某个对象（变量、函数或者类等）被引用的地方，用于后续的代码重构，可以极大地提升开发者的开发效率。

使用方法：在要查找的对象上，单击鼠标**右键 > Find Usages** 或使用快捷键**Alt +F7** （macOS为**Option +** **F7** ）。可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/naSgWEdNQz20-G3ivGvktw/zh-cn_image_0000002792863850.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D4CEB5DC3111636B1772CE73A6B72C2B67302718458F6BE6AFA734E1255B7F9)图标查看变量赋值位置，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/IcI7exRnSxmG8U_Bt-u4WQ/zh-cn_image_0000002821823731.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=36BF91808D5284346ADFBE48CF61111726CC786F81EA8D4D6990890163143B85)图标查看变量引用情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/C1otl-JkRS2-CGM2Y5NWew/zh-cn_image_0000002793023782.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF289F43279BBFEB48ED01B5F9C3652B178F65ACE52FD3B1121B283D93AEB370)

## 函数注释生成

DevEco Studio支持在函数定义处，快速生成对应的注释。在函数定义的代码块前，输入**"/**"+回车键**，快速生成注释信息。
> 说明
>
> C++文件同时支持使用**"//!"+回车** **键**快速生成注释。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/k_KJ7409S42YSzo3hk8-Tg/zh-cn_image_0000002821743739.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD04EDFC207DE8532DE5422C0BB1E53FC62B29299B27CC7681121726623D23C1)

## 代码查找

通过对符号、类或文件的即时导航来查找代码。检查调用或类型层次结构，轻松地搜索工程里的所有内容。通过连续点击**两次** **Shift**快捷键，打开代码查找界面，在搜索框中输入需要查找内容，下方窗口实时展示搜索结果。单击查找的结果可以快速打开所在文件的位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/QF4nl7O7Q1OyKo7YvF8jOw/zh-cn_image_0000002821823769.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9FCFE1812FA868CDD33B8760C5EFC56096F2B454BBF6CBFA14AC10B36B00EDE)

## 快速查阅API接口及组件参考文档

从DevEco Studio 6.0.2 Beta1开始，Show in API Reference新增快捷键功能。

在编辑器中调用ArkTS/JS API或组件时，支持在编辑器中快速、精准调取出对应的参考文档。

可在编辑器中，鼠标悬停在需要查阅的接口或组件，弹窗将显示当前接口/组件在不同API版本下的参数等信息，单击弹窗右下角**Show in API Reference** ；或选中接口或组件，右键点击**Show in API Reference** （或使用快捷键**Alt+A** ，macOS为**Option+A**），可以快速查阅更详细的API文档。
> 说明
>
> DevEco Studio集成了离线版API参考类文档，最新版本请参考官网[HarmonyOS API参考](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/development-intro-api)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/7DacGybMS4eMXpygSNg1BA/zh-cn_image_0000002821823745.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=2426172C66177D6F3CB56018E04933AFFAB47DF0D3E38DB6C0843C7CBFFF848A "单击放大")

在弹窗中可以查看：

1. 使用的API是否涉及权限申请或仅支持在测试框架下使用。
2. 使用的接口状态。**deprecated** 标签表示即将废弃的API接口，可使用**useinstead**标记的API进行替代，请开发时关注。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/wDnqqro1RhmZ4aA1OCJjOg/zh-cn_image_0000002792863882.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=92DB0114F21280B4C4EA99EA2635C03A7EDD69E0D709E448D0A595F87D94E811)

## Optimize Imports功能

使用编辑器提供的Optimize Imports，可以快速清除未使用的import，并根据设置的规则对import进行合并或排序。选择文件或目录，使用快捷键**Ctrl+Alt+O** （macOS为**Control+Option+O** ），或单击菜单栏**Code > Optimize Imports**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/PTG3GAlHTgO14Z0nt86qQA/zh-cn_image_0000002821823733.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=4881EADEDA9B26760C982E542E322EEBBC907EF49E353FE00589232643EC9418)

如需修改优化配置，进入**File > Settings** （macOS为****DevEco Studio > Preferences/Settings**** ）**> Editor > Code Style** ，选择开发语言（当前以ArkTS为例），在**Imports**标签页中，可选择在优化时是否需合并来自同一模块的import，是否需要对同一条import语句导入的元素进行排序，或对多条import语句按模块排序。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/ZEvSve-LQo-omYcCNwnToA/zh-cn_image_0000002793023828.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=D92B5C8506597859687F4FA436D87371CC1AECDF582DBD34D98E5D3D0F7691B4)

## API变更查询

从DevEco Studio 5.1.0 Release版本开始，DevEco Studio中支持查询、对比从某个选定的SDK版本开始，当前工程中使用到的ArkTS API是否存在行为变更，并提供相应适配指导链接，帮助开发者完成工程代码适配修改。

从DevEco Studio 5.1.1 Release版本开始，支持对C API的变更情况进行查询，提供跨版本查询能力。

从DevEco Studio 6.0.2 Beta1版本开始，新增扫描进度提示功能，以及变更接口在代码文件中具体位置需在Code Location中查看。

从DevEco Studio 6.1.0 Beta2版本开始，API变更查询接入CodeGenie快速问答功能，CodeGenie提供根据代码文件和变更文档输出非兼容API的修改建议，以及新增筛选API变更类型功能。

### 约束与限制

* 仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。
* API废弃情况不在API变更查询的扫描范围。


* ArkTS API函数调用过程中，当开发者使用的API存在泛型参数和包含extends或keyof关键字时，不支持变更查询。示例如下：

  ```screen
  // API定义
  interface ProgressInterface {
    <Type extends keyof ProgressStyleMap>(options: ProgressOptions<Type>): ProgressAttribute<Type>;   //包含extends或keyof关键字不支持变更查询
  }
  // API调用
  Progress({ value: 10, type: ProgressType.Capsule })
  .style({content:'Install'})
  ```


* 使用C++语法实现的API函数变更，不支持查询。示例如下：

  ```screen
  template <class _Rep, class _Period>
  cv_status condition_variable::wait_for(unique_lock<mutex>& __lk,const chrono::duration<_Rep, _Period>& __d)  //C++语法实现的API函数不支持查询
  ```

* C API扫描过程中，若存在与变更接口同名的函数，扫描结果可能会出现误报。
* 特殊调用方式下，不支持API变更查询。示例如下：

  ```screen
  // 反例：函数指针方式
  int (*sigptr)(int, const struct sigaction *__restrict, struct sigaction *__restrict) = &sigaction;
  sigptr(NULL,NULL);
  // 反例：回调方式
  callback(sigaction);
  // 反例：自定义宏
  #define MySig sigaction
  MySig(NULL,NULL);
  ```

### 操作步骤

**使用DevEco Studio 6.0.0 Release及以上版本，按以下步骤操作：**

1. 在菜单栏点击**Tools > API Change Assistant** ，编辑区下方的API Change Assistant页签中，支持按模块查看API变更情况，选择需要对比的SDK版本号范围，点击**Start Scan**开始扫描。同时，有进度条提示扫描进度。

   > 说明
   >
   > API变更查询以选择的起始版本为基线，查询当前工程中所使用的API是否存在行为变更。如选择的SDK版本为5.0.0(12) Release 到 6.0.0(20) Release，查询的是5.0.1(13) Beta3到6.0.0(20) Release版本相比5.0.0(12) Release的API变更。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/tOeor3BaSWqZztS5uBxqag/zh-cn_image_0000002793023826.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D1678484E9D8D71A49FF095E8CEC869158B28BC26EC50F30951E3CBB18A0374 "单击放大")

2. 点击扫描结果中的代码地址，跳转到相应的代码编写位置；点击蓝色高亮的变更描述，跳转至版本说明文档中查看详情；修改完后可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/KFHmrJywTb2NtOKEfCll0w/zh-cn_image_0000002821823771.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B327CA1B9775F6790DB085C4D1C38B357FC325F716012949213DC47963EAE4A)图标，标注已修改。同时，可通过如下入口搜索或筛选API变更扫描结果、导出扫描结果数据等。

   * **Search**：支持在Search框中输入API名称或文件路径，对扫描结果搜索。
   * **API Version**：通过选择API版本，对扫描结果筛选。
   * **Language**：通过ArkTS或C语言，对扫描结果筛选。
   * **API ID**：通过行为变更的API接口，对扫描结果筛选。
   * **API Change Type**：API变更类型，取值包括All、UX visual Layout Change（UX视觉布局变更）、UX Interaction Behavior Change（UX交互行为变更）、API Behavior Change（接口行为变更）、API Change Deprecation（接口废弃变更）、API Definition Change（接口定义变更）。
   * **Fix Status**：API变更扫描结果的修复情况，All表示所有，Fixed表示已修复，Unfixed表示未修复。通过修复情况，对扫描结果筛选。
   * **Scan Again**：重新扫描。
   * **Export**：将API变更扫描结果数据导出到本地。
   * **Settings**：设置在扫描API时，可使用的最大堆内存的大小，默认值为3072MB。当工程代码量较大导致扫描缓慢时，可以调整该参数。
   * **Code Location** ：变更接口在代码文件中的具体位置，点击可跳转至接口所在的代码行。点击位置右侧的**Quick Ask**可打开CodeGenie，在CodeGenie对话框点击发送，会根据代码文件和变更文档输出不兼容API修改建议；若文件中存在多处变更，CodeGenie根据文件中所有变更点输出不兼容API修改建议。

   > 说明
   >
   > 通过Quick Ask打开CodeGenie后，仅支持使用HarmonyOS Ask智能体进行快速问答。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/cT_K27jISxy9Z1rFrfQ93w/zh-cn_image_0000002821823761.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=581CA3E1D719D0DD954693982DF42BD13094DB4B6F7A388C0CA81ADFC0443705 "单击放大")

**使用DevEco Studio 6.0.0 Release以下版本，按以下步骤操作：**

1. 在菜单栏点击**Tools > API Change Assistant** ，编辑区下方的API Change Assistant页签中，支持按模块查看API变更情况，选择需要对比的SDK版本号范围，点击**Start Scan**开始扫描。

   > 说明
   >
   > API变更查询以选择的起始版本为基线，查询当前工程中所使用的API是否存在行为变更。如选择的SDK版本为5.0.0(12) Release 到 6.0.0(20) Release，查询的是5.0.1(13) Beta3到6.0.0(20) Release版本相比5.0.0(12) Release的API变更。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/yxvk9HGLRGm65qY0KpTyWg/zh-cn_image_0000002793023818.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=27CE7511193FC56A00F609EEF22D98FB4D3E45F6ED3FBA17B3FBD12818B08E16)

2. 点击Code Location中的代码地址，跳转到相应的代码编写位置；如需更多指导，可点击Guidance link中的链接，跳转至版本说明文档中查看详情。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/9RGf3gtlT2OrKEGI07gJSA/zh-cn_image_0000002821743743.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=62D3148FC56F0EAA04DC976C26360CADF6B5B141EC210AAB1694199FBE1DF3D4)

3. 点击**Export** ，选择API变更的存放位置后导出变更数据；点击**Scan Again** 可重新进行扫描。通过右侧**Settings**按钮，可以设置在扫描API时，可使用的最大堆内存的大小，默认值为3072MB，当工程代码量较大导致扫描缓慢时，可以调整该参数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/GeXcomCgSEK2DGAd--EgOg/zh-cn_image_0000002793023824.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=C865CE28D361D01A5D3A28C107DF06740CC1A3A9C24AFA1AA8C0C31A0859B33A)

## 父/子类快速跳转

编辑器支持快速跳转至当前接口、类、方法、属性的子类/父类。点击代码编辑区域左侧的Gutter Icons（装订线图标）可以跳转到对应的父/子接口或类。如有多个继承关系，在弹窗的文件列表中选择需要查看的接口/类即可。

* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/2JzLCXKPTcG-TzGLGVg8tQ/zh-cn_image_0000002821743745.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=22C453D76D4B65D8C7D38CFACFCF5F13293E9FFDB13DAD3CC21BBF0CD6DFABC7)Implemented：支持跳转到对应的实现类或子接口及其对应的属性/方法。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/_z4J4FV0Q5KltNac2ZI2_g/zh-cn_image_0000002793023820.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EC430FDC6489BB1822F1A8F8CC63D9F452255D99503D0A74883B6BADB0CFC3B)Implementing：支持跳转到对应的父接口或父接口的属性/方法。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/lcaaZJmlQlG0YarpNrk16Q/zh-cn_image_0000002821823765.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=487B278D387D4DC7D51C54B8DBB4308F8E7742FE89CE7D8A5509798D1A3DAFE4)Overridden：支持跳转到对应的子类或子类的属性/方法。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/EiW0WvdEQwecld4yAkjlTw/zh-cn_image_0000002792863828.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=3ACA3E2F890409D65F84514D05D9260C300D0F5BDC65D11157209023434945B5)Overriding：支持跳转到对应的父类或父类的属性/方法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/am-Oj0ccRIes9ZOJQJCT_w/zh-cn_image_0000002792863838.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=64F4389A85C43EB5732A9079066AE95B50F211B9229034D4CC167D4955FDC2CA "单击放大")

本功能默认开启，可以通过菜单栏进入**File > Settings** （macOS为****DevEco Studio > Preferences/Settings**** ）**> Editor > General > Gutter Icons**，通过勾选或取消勾选Implemented、Implementing、Overridden、Overriding四项可以开启或关闭该功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/UUF3rMhxQQitHjtFUGzW7A/zh-cn_image_0000002821823775.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=3335F98E2DA1F060C8696A2772618DEE2403812D64B5E1BE3D010206957B1F95)

## 查看接口/类的层次结构

编辑器支持查看当前接口/类父类或子类的层次结构。选中或将光标放置于类/接口名称处，使用**快捷键Ctrl+H** （macOS为**Control+H** ），或在菜单栏**Navigate** 页签下选择**Type Hierarchy**，在弹出的Hierarchy窗口中查看接口/类的继承关系结构。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/w5wF40vzRbyNu46frzG1AA/zh-cn_image_0000002792863878.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=139CD29FAAEBBDFEB298C9A9B663F53C5CCDC330CF7BFE339787B16E9AC58FB6)

Hierarchy窗口按钮功能：

|图标|功能|
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/9NghxJyMQeGKYNP0wIVPgA/zh-cn_image_0000002792863860.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC691F7563E994423F296D2EFB81423FED16B5BD90D1BF8D8C647D40BBC7B373 "单击放大")|显示所选类的父类和子类。 该功能不支持查看接口的继承关系。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/MCJG61YgQTKieKOvxdZquQ/zh-cn_image_0000002792863856.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=78C55EA61310172D6C1A2045E67850F5CD5AB91BFDB3E61DB546F668B2A37C3A "单击放大")|显示当前类/接口的父类。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/ZJGIA2R5RGO93XjMcP78nA/zh-cn_image_0000002821743757.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A7E3348C67E5B14FBE3A2822E0CD42000CF518C87D8698F48614BB8F9B2CA4E "单击放大")|显示当前类/接口的子类。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/P3ehDjj5Reaus0kgyERNfw/zh-cn_image_0000002792863868.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACD113E188203338E417C030E4FD6243816310AC8854FE9BEE3B16E13F90013D "单击放大")|按字母顺序对继承关系结构树中的所有同级元素进行排序。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/mwcWSq5tRY2j8jAt3BYufA/zh-cn_image_0000002821823751.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=843580244C532636207E69C84E73838B334C1C95483370C6C50038815466AC21 "单击放大")|更新所有的类/接口的继承关系结构。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/CIQcYyS2SkmU5azYDth82Q/zh-cn_image_0000002821743735.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFA11FC63C275F14999C1A0C6F3C120419845B20064692769AAB96E76C87E838 "单击放大")|默认双击结构树中类/接口名称时，编辑窗口将跳转至所选类/接口所在的代码位置。勾选该选项后，单击结构树中类/接口名称，即可跳转访问。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/AryLrG-6Tca2G9qyKKs-Qw/zh-cn_image_0000002821743759.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE732E2A1A0D50EA15E19960C8C2B383CEEC873206AFE266EF64F2CD749957C1 "单击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/liUvhU8WRoCNpMkXQLKQAg/zh-cn_image_0000002793023812.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=704524F325D5831F59A3196728429926E1FF65FAC411384A2A7259D9CC10013F "单击放大")|展开/折叠继承关系结构。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/a5KuqnMBQWu2Zs4cKBd1LQ/zh-cn_image_0000002793023836.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=06FDD2CFEFA76C9974DB553AD79741F1FB52149A38C52BE44EE0E524027A4335 "单击放大")|锁定当前Hierarchy窗口显示于编辑窗口上。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/yTrwI6bVS6SaARoI2N3Bwg/zh-cn_image_0000002793023792.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7D00373CE4998FE4AC3D75A84872AEFD24C22CCEB587C63A8FE27F6701F7B46 "单击放大")|将类/接口的继承关系结构导出到文本文件中。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/KBApZsACTEGG48hHUVxoBQ/zh-cn_image_0000002793023822.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=1075CAF5C6D208D8DB515846843DAEA72BCED3F724865624D70F049032176DFC "单击放大")|关闭工具窗口。|

## 查看ArkUI组件状态变量绑定关系

从26.0.0版本开始，编辑器支持查看状态变量绑定关系。选中或将光标放置于装饰器/变量属性定义处，点击右键选择**Show State Variable Binding Relationship**，在State Variables弹窗中查看ArkUI组件状态变量绑定关系。

当前支持查看以下状态变量绑定关系：

* @Provide和@Consume的绑定关系。
* LocalStorage、@LocalStorageProp、@LocalStorageLink三者间或任意两者间的绑定关系。
* AppStorage、@StorageProp、@StorageLink三者间或任意两者间的绑定关系。
* PersistentStorage、@StorageProp、@StorageLink三者间或任意两者间的绑定关系。
* @State、@Prop、@Link三者间或任意两者间的绑定关系。
* @Local和@Param的绑定关系。
* AppStorageV2全局UI的状态变量绑定关系。
* PersistenceV2持久化的状态变量绑定关系。
* V1的状态变量传递给V2的自定义组件状态变量时的绑定关系。
* V2的状态变量传递给V1的自定义组件状态变量时的绑定关系。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/li-8X7nhQae3NQ6_497zfA/zh-cn_image_0000002793023788.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8D5F4CAB440A85D4B0C4A0570CE049B0BF2A5D5B8A89E402860A678E49F3E31)

State Variables窗口按钮功能：

|图标|功能|
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/KUcNxGi_TsmhWwc4HT4nPg/zh-cn_image_0000002792863830.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8F76FAC3FDABA070C176616503143FAD2C604580305C740BE3C83C65FC4CBD8 "单击放大")|更新所有的状态变量关系。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/8O61s48WRBqnBxtoYeG-yQ/zh-cn_image_0000002821743763.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=A84578A9502EC8DCCBA3B7069F9540E3108EF4FEC3014BAAFFB2EE9B7F300371 "单击放大")|移动到上一个节点。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/0EHFDow2StuKwuuH8Gkglg/zh-cn_image_0000002792863876.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD14D943518B0339D5003F6957F4A5EFA8756B692B6CF5A7D0DB70AD0F790F52 "单击放大")|移动到下一个节点。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/6HfNTF-kS1213eYGw5HyLA/zh-cn_image_0000002821823773.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=692C7FC76924A846AEF54E8FBDDE0D438F7235CA40D77097E890742D1F662059 "单击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/00n9wjP7Qrq7AmBQUVGCzQ/zh-cn_image_0000002821743775.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA4000BF857BAC46DED2F007125A95CE4F2DE25F5B5D685183C1B13A4F6F6BA4 "单击放大")|展开/折叠状态变量关系。|

## 添加嵌入提示

从DevEco Studio 6.0.0 Beta2 版本开始，在编辑时启用Inlay Hints嵌入提示功能，可以提供有关参数名称、类型等代码说明信息，提升代码可读性。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/1BaPU4OnQRGu3ndLOQKF-Q/zh-cn_image_0000002821823757.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=66F894A71F356D08D21703FDBF8BE5ECB658D2A339A50C392451C29F0CA4AFB8)

进入**File > Settings** （macOS为**DevEco Studio > Preferences** **/Settings** ）**> Editor >** **Inlay Hints** ，配置勾选希望展示的变量名称、属性、参数、返回值类型，点击**OK**后生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/XoVQFbbGRUSJjem0q6UZ1Q/zh-cn_image_0000002792863844.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=472195072A2269356ADAB33A3D37C4DAD137FDABCA042B1566F3703DBE662CD4)

## Copy Reference

从DevEco Studio 6.0.0 Beta2 版本开始，在编辑页面选中代码行或类、方法、参数、变量等名称，右键选择**Copy / Paste Special > Copy Reference** ，将自动复制定义处的地址。复制成功的地址可以在双击**Shift**弹出的搜索框中进行搜索，帮助开发者快速找到该接口的定义位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/MG4fZymXTfKYIqpqlKaHQQ/zh-cn_image_0000002821743779.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D737DC61EFF40851E809F236FF4A675F8447288F5C0D6B718197B5E8E098D10)

