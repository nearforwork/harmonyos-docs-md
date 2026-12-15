# 代码阅读

DevEco Studio支持使用多种语言进行应用/元服务的开发，包括ArkTS、JS和C/C++。在编写应用/元服务阶段，可以通过掌握代码编写的各种常用技巧，来提升编码效率。

## 代码高亮

支持对代码关键字、运算符、字符串、类、标识符、注释等进行高亮显示，您可以打开**File >** **Settings** （macOS为**DevEco Studio > Preferences/Settings** ）面板，在**Editor > Color Scheme** 自定义各字段的高亮显示颜色**。** 默认情况下，您可以在**Language Defaults**中设置源代码中的各种高亮显示方案，该设置将对所有语言生效；如果您需要针对具体语言的源码高亮显示方案进行定制，可以在左侧边栏选择对应的语言，然后取消"Inherit values from"选项后设置对应的颜色即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/Fekj2FtHSSu8ch3fBekUwA/zh-cn_image_0000002821823777.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=57EB87A3115644BB63E80DF59CB3638A6EC091C462CC06FF8A86014DA67E5C38)

## 代码跳转

在编辑器中，可以按住**Ctrl** 键（macOS为**Command**键），鼠标单击代码中引用的类、方法、参数、变量等名称，自动跳转到定义处。若单击定义处的类、变量等名称，当仅有一处引用时，可直接跳转到引用位置；若有多处引用，在弹窗中可以选择想要查看的引用位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/roToIcuYTtyEk8xw_Re5Zg/zh-cn_image_0000002792863874.gif?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=319A5DC9BCA41FBF6FDD054D79115D931C359B31B39F73A95DD02D9DA6953EB8)

## 跨语言跳转

DevEco Studio支持在声明或引用了Native接口的文件中（如d.ts）跨语言跳转其对应的C/C++函数，从而提升混合语言开发时的开发效率。您可以选中接口名称单击右键，在弹出的菜单中选择**Go To > Implementation(s)** （或使用快捷键**Ctrl+Alt+B** ，macOS为****Command**+Option+B**）实现跨语言跳转。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/c7nB13G-QQyj06e0yLe03w/zh-cn_image_0000002821743771.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=11FDFEA1A9B3EBF1396127A6ED6CF6AB4D66BA13649C35202FEDF376FA364AED)

## 代码格式化

代码格式化功能可以帮助您快速地调整和规范代码格式，提升代码的美观度和可读性。默认情况下，DevEco Studio已预置了代码格式化的规范，您也可以个性化的设置各个文件的格式化规范，设置方式如下：在**File > Settings > Editor > Code Style** （macOS为**DevEco Studio > Preferences/Settings > Editor > Code Style**）下，选择需要定制的文件类型，如ArkTS，然后自定义格式化规范即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/ZQMuNJFvSpC0N3R5qoH2gg/zh-cn_image_0000002792863880.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FC650C5FD80B608B2FD39A0CD2753F3163B04948E0C9F3B2244B7E3B1DBE63E)

在使用代码格式化功能时，您可以使用快捷键**Ctrl + Alt + L** （macOS为**Option+Command +L**） 快速对选定范围的代码进行格式化。

如果部分代码片段不需要进行自动的格式化处理，可以通过如下方式进行设置：

1. 在**File > Settings >Editor > Code Style** （macOS为**DevEco Studio > Preferences/Settings > Editor > Code Style** ），单击"Formatter"，勾选"Turn formatter on/off with markers in code comments"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/4Z1nnSFPQBGtoGDgi0yKOA/zh-cn_image_0000002793023804.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=62524BF5B5C938398D6053CE229A625BC4C219E2CF3B6036F9F9C8426D94B9AF)

2. 在不需要进行格式化操作的代码块前增加"//@formatter:off"，并在该代码块的最后增加"//@formatter:on"，即表示对该范围的代码块不需要进行格式化操作。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/DdydTsHiSiqn-bPHKIq-1g/zh-cn_image_0000002821743751.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=D24EB455DC64694068924E57818A2D1CF5D902272147995287D30D5C84020924)

若工程已配置code-linter.json5文件，选中code-linter.json5文件右键选择**Apply CodeLinter Style Rules** ，代码格式化规则将与已配置的code-linter.json5文件中相关规则保持一致。code-linter.json5文件配置请参考[配置代码检查规则](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-code-linter#section19310459444)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/_vLeEdTFQOu2EvmJxD0l6Q/zh-cn_image_0000002821823741.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DEDC2C9A68A7FBF588548F6F94F4699AE5FB66B1A73399C8BA08FB8B51BE40E)

## 代码折叠

支持对代码块的快速折叠和展开，既可以单击编辑器左侧边栏的折叠和展开按钮对代码块进行折叠和展开操作，还可以对选中的代码块单击鼠标右键选择折叠方式，包括折叠、递归折叠、全部折叠等操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/A4-tnAzGSAi5t7qWhdt4lw/zh-cn_image_0000002793023784.gif?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=37810E84507FCB19041261B9B6B1618E584153CC491C8B86DEF5B025C7F21CEC)

## 代码快速注释

支持对选择的代码块进行快速注释，使用快捷键**Ctrl+/** （macOS为**Command+/** ）进行快速注释。对于已注释的代码块，再次使用快捷键**Ctrl+/** （macOS为**Command+/**）取消注释。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/v-_aKsz0RO-IdM_Q31SNig/zh-cn_image_0000002821743783.gif?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DB7209ECC7C387CCF92A1AF5FE18A4A3732A9C9C48530DC68487BCBBC19226A)

## 代码结构树

使用快捷键**Alt + 7 / Ctrl + F12** （macOS为**Command+7**）打开代码结构树，快速查看文件代码的结构树，包括全局变量和函数，类成员变量和方法等，并可以跳转到对应代码行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/W66x2oMSTSKMLi-PRnNM_Q/zh-cn_image_0000002821743777.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF322006905C149A2CCA4FF1302C0ABEF0F9F5432DF58495FDABB4F5E8D0B84A)

## 代码引用查找

提供Find Usages代码引用查找功能，帮助开发者快速查看某个对象（变量、函数或者类等）被引用的地方，用于后续的代码重构，可以极大地提升开发者的开发效率。

使用方法：在要查找的对象上，单击鼠标**右键 > Find Usages** 或使用快捷键**Alt +F7** （macOS为**Option +** **F7** ）。可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/Is7TpJVGQKajG2MKP6wntA/zh-cn_image_0000002792863850.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CD29CA421133C05AFFEFE33783ACC7EEFB887A8F26071DE95E4DAD9BF104A99)图标查看变量赋值位置，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/1VYUhXmaTpqjhMx0-v6fpQ/zh-cn_image_0000002821823731.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FC1FE1EE14220D2D7D44C778AB86D79386680C80A24CE33981118008423BA36)图标查看变量引用情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/3G_ITmlhRcuySqehA_iYJA/zh-cn_image_0000002793023782.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=C43FE1B06DF47B6ACFDE65D842591C7EC716443F49B7F0ABE859F5E6C302C1CC)

## 函数注释生成

DevEco Studio支持在函数定义处，快速生成对应的注释。在函数定义的代码块前，输入**"/**"+回车键**，快速生成注释信息。
> 说明
>
> C++文件同时支持使用**"//!"+回车** **键**快速生成注释。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/FV2f2v0uRDC2MPiviOOCJQ/zh-cn_image_0000002821743739.gif?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3E712F21BB46C8EE5A32E3C7C06223BAC704D7B5FA2E7B9E764AEB4A17F6262)

## 代码查找

通过对符号、类或文件的即时导航来查找代码。检查调用或类型层次结构，轻松地搜索工程里的所有内容。通过连续点击**两次** **Shift**快捷键，打开代码查找界面，在搜索框中输入需要查找内容，下方窗口实时展示搜索结果。单击查找的结果可以快速打开所在文件的位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/_i8f-Cn1Tay39WpW7Z_cUw/zh-cn_image_0000002821823769.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=920471F1A945DF59A9EBCACA724620433C5CC8C6F86AE3F677CEA3085FF5CC03)

## 快速查阅API接口及组件参考文档

从DevEco Studio 6.0.2 Beta1开始，Show in API Reference新增快捷键功能。

在编辑器中调用ArkTS/JS API或组件时，支持在编辑器中快速、精准调取出对应的参考文档。

可在编辑器中，鼠标悬停在需要查阅的接口或组件，弹窗将显示当前接口/组件在不同API版本下的参数等信息，单击弹窗右下角**Show in API Reference** ；或选中接口或组件，右键点击**Show in API Reference** （或使用快捷键**Alt+A** ，macOS为**Option+A**），可以快速查阅更详细的API文档。
> 说明
>
> DevEco Studio集成了离线版API参考类文档，最新版本请参考官网[HarmonyOS API参考](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/development-intro-api)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/19I61HtsSAqpKbxkuMu-EQ/zh-cn_image_0000002821823745.gif?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=04B2152C6F2C736B0E4A44EA3A3006CBA1A147B2CF346499738EEBCD6FD385D1 "单击放大")

在弹窗中可以查看：

1. 使用的API是否涉及权限申请或仅支持在测试框架下使用。
2. 使用的接口状态。**deprecated** 标签表示即将废弃的API接口，可使用**useinstead**标记的API进行替代，请开发时关注。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/3H3_L4VGSpqdKPFk4RTdYg/zh-cn_image_0000002792863882.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3B9FA3D4E1F449B9048FA7E6754355094B4FC60725137E48FBE0F225BF1CB73)

## Optimize Imports功能

使用编辑器提供的Optimize Imports，可以快速清除未使用的import，并根据设置的规则对import进行合并或排序。选择文件或目录，使用快捷键**Ctrl+Alt+O** （macOS为**Control+Option+O** ），或单击菜单栏**Code > Optimize Imports**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/ZMm8azoZRTOT0iPVu93v8w/zh-cn_image_0000002821823733.gif?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=A95E0D5C5DF770D652A97AE239F13230CA04E8D6710401A5FE1713EB4AFA3849)

如需修改优化配置，进入**File > Settings** （macOS为****DevEco Studio > Preferences/Settings**** ）**> Editor > Code Style** ，选择开发语言（当前以ArkTS为例），在**Imports**标签页中，可选择在优化时是否需合并来自同一模块的import，是否需要对同一条import语句导入的元素进行排序，或对多条import语句按模块排序。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/bVa7E8T-RR6PBscmhevJug/zh-cn_image_0000002793023828.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=033E79A0B06940FF75B6DB707BBCFBA95B79DFC1A69A0CB2DB338E2ED88F905F)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/JBdr86cdT4Wp6dRjcnkz9g/zh-cn_image_0000002793023826.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=B99B8E51AB4395D5E6AA94AA5FA2A8FD7875872F959FD0688756A96AF5F2B11D "单击放大")

2. 点击扫描结果中的代码地址，跳转到相应的代码编写位置；点击蓝色高亮的变更描述，跳转至版本说明文档中查看详情；修改完后可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/tYE0Oq7ETkSXxjmrERtl-g/zh-cn_image_0000002821823771.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDCDDC2A179D607464E41B31A6659FAB48313ED8629F1DA3E35C14EC0E3F5423)图标，标注已修改。同时，可通过如下入口搜索或筛选API变更扫描结果、导出扫描结果数据等。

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/iQb6yXiEQ866d8MlsCV-Zw/zh-cn_image_0000002821823761.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7A8BE7C2ABAFE5C0DF730D5E0B2990A58445C45F4C80808A0A78E14CB94BB95 "单击放大")

**使用DevEco Studio 6.0.0 Release以下版本，按以下步骤操作：**

1. 在菜单栏点击**Tools > API Change Assistant** ，编辑区下方的API Change Assistant页签中，支持按模块查看API变更情况，选择需要对比的SDK版本号范围，点击**Start Scan**开始扫描。

   > 说明
   >
   > API变更查询以选择的起始版本为基线，查询当前工程中所使用的API是否存在行为变更。如选择的SDK版本为5.0.0(12) Release 到 6.0.0(20) Release，查询的是5.0.1(13) Beta3到6.0.0(20) Release版本相比5.0.0(12) Release的API变更。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/HRHNHeutR2658qvSlVwWkQ/zh-cn_image_0000002793023818.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=D638316D14074ACA51515023CFEA42577154F9A9D60B6EA72CEAA10171378BE2)

2. 点击Code Location中的代码地址，跳转到相应的代码编写位置；如需更多指导，可点击Guidance link中的链接，跳转至版本说明文档中查看详情。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/TZrgyY86TXi_YtVgISYbjA/zh-cn_image_0000002821743743.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDD43391821FF25FAE4CABA78585D74B6833E38820A4A9BD1B6DE9E172117D33)

3. 点击**Export** ，选择API变更的存放位置后导出变更数据；点击**Scan Again** 可重新进行扫描。通过右侧**Settings**按钮，可以设置在扫描API时，可使用的最大堆内存的大小，默认值为3072MB，当工程代码量较大导致扫描缓慢时，可以调整该参数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/LzRQDR5IQ2iTD9HGUI26rA/zh-cn_image_0000002793023824.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=6317FA9F22D8411AE61FA4C83E9EB0D4AD453ED71E2B3863A30A4F089FB03B4E)

## 父/子类快速跳转

编辑器支持快速跳转至当前接口、类、方法、属性的子类/父类。点击代码编辑区域左侧的Gutter Icons（装订线图标）可以跳转到对应的父/子接口或类。如有多个继承关系，在弹窗的文件列表中选择需要查看的接口/类即可。

* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/ggvDX-z3TTCc338ulUrrGw/zh-cn_image_0000002821743745.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF91BF4EE8DD70456BCF8241CF9D303B01632B8212F3830C8CB46766180DF4BC)Implemented：支持跳转到对应的实现类或子接口及其对应的属性/方法。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/OZuisE_7RtObktEfN3O_uQ/zh-cn_image_0000002793023820.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BC467B4B8BEED752829BD67742A6D661CB312AF7C90C205B8B04A00BBE46ADE)Implementing：支持跳转到对应的父接口或父接口的属性/方法。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/N7bFKtTPQ8mupmOFpXbOsw/zh-cn_image_0000002821823765.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD8250E412B6AC78B6721B816D31AA925E347E2BF25972F69D18F37B728F1669)Overridden：支持跳转到对应的子类或子类的属性/方法。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/vbLasDomT9qpm6e4pJ7skA/zh-cn_image_0000002792863828.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=39B2ADEA8D3F844FEF57831E8386AA93AB8D77705B9BD4723AE05352CBCFB9A0)Overriding：支持跳转到对应的父类或父类的属性/方法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/6VmDI2h2QcaOs-FjIXHjkA/zh-cn_image_0000002792863838.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=70492F2F0BE68838B374CFF002580D2241A2A804F31B18A2D1AE58F7FA9DA4B0 "单击放大")

本功能默认开启，可以通过菜单栏进入**File > Settings** （macOS为****DevEco Studio > Preferences/Settings**** ）**> Editor > General > Gutter Icons**，通过勾选或取消勾选Implemented、Implementing、Overridden、Overriding四项可以开启或关闭该功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/a7owr25NR6ScBjBX45rjAw/zh-cn_image_0000002821823775.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=10B2F588EBD323033CF17F42B4BC078823CDFCDA3A18D7E829FAB3F39795D9D2)

## 查看接口/类的层次结构

编辑器支持查看当前接口/类父类或子类的层次结构。选中或将光标放置于类/接口名称处，使用**快捷键Ctrl+H** （macOS为**Control+H** ），或在菜单栏**Navigate** 页签下选择**Type Hierarchy**，在弹出的Hierarchy窗口中查看接口/类的继承关系结构。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/be7IKV3uTLeN60x1_xifJw/zh-cn_image_0000002792863878.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=62B430A89F8FDDF6E83DDC5CCB4958028778ED724B6ED4EC604D1FDC8F673C1A)

Hierarchy窗口按钮功能：

|图标|功能|
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/wpu9JKDpRLS-82UV4kd-Sg/zh-cn_image_0000002792863860.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9E609A88EA538909AFFCDEE88AEDE67466FC6F7A0939A96F81EB63DD77083ED "单击放大")|显示所选类的父类和子类。 该功能不支持查看接口的继承关系。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/9IQFKB3cQdyAHxMw02Qo8Q/zh-cn_image_0000002792863856.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=A24B6DACA3F3B565D08F8051388E0FE8773A7927730D7B5865ECE2708DEE4EC9 "单击放大")|显示当前类/接口的父类。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/4gmrAXDrSlql1NVoW6Qgeg/zh-cn_image_0000002821743757.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=C13BE153F777EC234FE9F0C55EFB53F3C72BC6EF86AC7FA4817CB0230210C57C "单击放大")|显示当前类/接口的子类。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/k-4k9yA6SByC5juv5nX1pA/zh-cn_image_0000002792863868.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC04D46630CFF727F17F08BCCD85E2C9FDA14E49105A0F87175697ACF3127549 "单击放大")|按字母顺序对继承关系结构树中的所有同级元素进行排序。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/dYOY74AcS0Gl3XWH5q4jkQ/zh-cn_image_0000002821823751.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=999D648C6FF4BF276911EACB0D41F23E45823A45392170A9A1F0E0EF0E3B38E7 "单击放大")|更新所有的类/接口的继承关系结构。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/z8OGM0SkSliBUnfiBr8qHA/zh-cn_image_0000002821743735.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=F159ACD6AD92E28F3DE3CCFB9AD77CD999856F8159EB429159F4B710F0E57532 "单击放大")|默认双击结构树中类/接口名称时，编辑窗口将跳转至所选类/接口所在的代码位置。勾选该选项后，单击结构树中类/接口名称，即可跳转访问。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/smHgqYj5Ti6DSzVS7T-7Mw/zh-cn_image_0000002821743759.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E48DB7299458C8676F436028A04FA48AF73034659EDBCE51D7BB78D5C32BD6B "单击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/RldLcuhuT5-WNpOsl_VmbA/zh-cn_image_0000002793023812.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=A55DEF14AE49BF8D4BA64AB1C1DB236B4EA7633A92CA66AC01035E591E336F32 "单击放大")|展开/折叠继承关系结构。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/VEJrN2t9QQiI5VgW15ho0Q/zh-cn_image_0000002793023836.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=21D6D81E3611EBD57921AF0D2FB1D5CACE919BC9C32B857A7F0094E397C82A47 "单击放大")|锁定当前Hierarchy窗口显示于编辑窗口上。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/p6gsQQV4QEKCC5iG2JsQKQ/zh-cn_image_0000002793023792.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=191B851B9A3703513642E70A50CF8E36F013DD81B2E084E3EFB97C5A0BFCDCB0 "单击放大")|将类/接口的继承关系结构导出到文本文件中。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/AOYB_QhVSmCiu1L4wkkIFg/zh-cn_image_0000002793023822.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAD42FC3B217C3B773C26E827F1318F8061DC49FBD4320EFD1A1C66519070158 "单击放大")|关闭工具窗口。|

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/ZpvHbK1STpSkxKNB5xSHgQ/zh-cn_image_0000002793023788.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FF60C070C3F9672B97B9FE56679B94B06BD29E17CCCABB3DDDEAD466487301D)

State Variables窗口按钮功能：

|图标|功能|
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/9yoXqjFfRE6d9ouqSl2D6A/zh-cn_image_0000002792863830.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=301392195D32A4D2C1F1AD2EC0D00163BC83A63104F125B1E3CDCDDD8045FB74 "单击放大")|更新所有的状态变量关系。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/v_Fa9hyjRmK3d4uypTa1Mg/zh-cn_image_0000002821743763.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=16B6814A78C71D8BA5CDBBC7AEE25EA28A171EE1F51FA3E3A2DBD2EB22235590 "单击放大")|移动到上一个节点。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/slVOPOkzRDyzx_RyjnRzjw/zh-cn_image_0000002792863876.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=2464D5A484255FBF86B688A987C2CCC65287AA463D69ACB4F75111911A789C15 "单击放大")|移动到下一个节点。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/-XtGX0zdQmGj7mgGla9D-Q/zh-cn_image_0000002821823773.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=94A67CAEAE8DE52B8E69BC554B7301611D4C0260F22DBF22D63CB5D9CDC615FC "单击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/WofTOuhqSUaXsJQtLZHa-A/zh-cn_image_0000002821743775.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AF0C81696E4E4862F9B945A7C54235F09CAFF00FE67396D91B41ECBB3462C7F "单击放大")|展开/折叠状态变量关系。|

## 添加嵌入提示

从DevEco Studio 6.0.0 Beta2 版本开始，在编辑时启用Inlay Hints嵌入提示功能，可以提供有关参数名称、类型等代码说明信息，提升代码可读性。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/ObSaxRcMTCWS75bJnRUL8w/zh-cn_image_0000002821823757.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=74242494BB18B3BDCA63AD25C93BDE7DA7C5F939591CB01CEFC14F89C5C211A6)

进入**File > Settings** （macOS为**DevEco Studio > Preferences** **/Settings** ）**> Editor >** **Inlay Hints** ，配置勾选希望展示的变量名称、属性、参数、返回值类型，点击**OK**后生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/rVCj1zrxSQ2IGHaQcZLiJA/zh-cn_image_0000002792863844.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C973AEE9DDA30951672F87A152A089C17F8B39C11719925B13AA2CF7917906F)

## Copy Reference

从DevEco Studio 6.0.0 Beta2 版本开始，在编辑页面选中代码行或类、方法、参数、变量等名称，右键选择**Copy / Paste Special > Copy Reference** ，将自动复制定义处的地址。复制成功的地址可以在双击**Shift**弹出的搜索框中进行搜索，帮助开发者快速找到该接口的定义位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/7U7_po4LQyaIoFXZTRFLxg/zh-cn_image_0000002821743779.gif?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC0B8C5CB3BA9D4FDFC6114FEF3D4F92EFE7E8FDEE9DCD99365F2EAE1EE92E82)

