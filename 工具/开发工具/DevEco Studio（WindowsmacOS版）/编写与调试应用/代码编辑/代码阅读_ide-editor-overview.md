# 代码阅读

DevEco Studio支持使用多种语言进行应用/元服务的开发，包括ArkTS、JS和C/C++。在编写应用/元服务阶段，可以通过掌握代码编写的各种常用技巧，来提升编码效率。

## 代码高亮

支持对代码关键字、运算符、字符串、类、标识符、注释等进行高亮显示，您可以打开**File >** **Settings** （macOS为**DevEco Studio > Preferences/Settings** ）面板，在**Editor > Color Scheme** 自定义各字段的高亮显示颜色**。** 默认情况下，您可以在**Language Defaults**中设置源代码中的各种高亮显示方案，该设置将对所有语言生效；如果您需要针对具体语言的源码高亮显示方案进行定制，可以在左侧边栏选择对应的语言，然后取消"Inherit values from"选项后设置对应的颜色即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/OtGgEtoIT-C1pls2EXhpMg/zh-cn_image_0000002821823777.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACFFDC0EE3A8FC916C1278698E9315679B16631C311B10C869258174461A0EC7)

## 代码跳转

在编辑器中，可以按住**Ctrl** 键（macOS为**Command**键），鼠标单击代码中引用的类、方法、参数、变量等名称，自动跳转到定义处。若单击定义处的类、变量等名称，当仅有一处引用时，可直接跳转到引用位置；若有多处引用，在弹窗中可以选择想要查看的引用位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/L5EjXw1EQBaDxuFKnKcXSQ/zh-cn_image_0000002792863874.gif?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAA4FA1A46DB71BC3E6A6FB99C7D1C9A9A9695820C0DE2D0159A2B570E3C7D91)

## 跨语言跳转

DevEco Studio支持在声明或引用了Native接口的文件中（如d.ts）跨语言跳转其对应的C/C++函数，从而提升混合语言开发时的开发效率。您可以选中接口名称单击右键，在弹出的菜单中选择**Go To > Implementation(s)** （或使用快捷键**Ctrl+Alt+B** ，macOS为****Command**+Option+B**）实现跨语言跳转。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/bmCeRFB_SIKA1vbsKjDIOg/zh-cn_image_0000002821743771.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F27E24F009B0B05005AE20A007E78BD3D412B3FD35EB89B84004F14FAF47BAF)

## 代码格式化

代码格式化功能可以帮助您快速地调整和规范代码格式，提升代码的美观度和可读性。默认情况下，DevEco Studio已预置了代码格式化的规范，您也可以个性化的设置各个文件的格式化规范，设置方式如下：在**File > Settings > Editor > Code Style** （macOS为**DevEco Studio > Preferences/Settings > Editor > Code Style**）下，选择需要定制的文件类型，如ArkTS，然后自定义格式化规范即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/AG-5MKbSSsO9zbOUBmxUcw/zh-cn_image_0000002792863880.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FEB4CDD6931CE2CEBC297D16EBA93C8C89D4EDF9770E593F769C8722BD0624A)

在使用代码格式化功能时，您可以使用快捷键**Ctrl + Alt + L** （macOS为**Option+Command +L**） 快速对选定范围的代码进行格式化。

如果部分代码片段不需要进行自动的格式化处理，可以通过如下方式进行设置：

1. 在**File > Settings >Editor > Code Style** （macOS为**DevEco Studio > Preferences/Settings > Editor > Code Style** ），单击"Formatter"，勾选"Turn formatter on/off with markers in code comments"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/ekm2c9-MR3GudY4NGUXLKA/zh-cn_image_0000002793023804.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9EBD88F3760B5C406818C729F689920660BE79C35BAB6BA27A0EFB0BF2AE228)

2. 在不需要进行格式化操作的代码块前增加"//@formatter:off"，并在该代码块的最后增加"//@formatter:on"，即表示对该范围的代码块不需要进行格式化操作。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/O9r8wVLgQp-AH30Rusyh1w/zh-cn_image_0000002821743751.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD3D4CE37ED5FA5BA2E628C015620D19EBD78124FEB0D5FDF1348460CC6F67FA)

若工程已配置code-linter.json5文件，选中code-linter.json5文件右键选择**Apply CodeLinter Style Rules** ，代码格式化规则将与已配置的code-linter.json5文件中相关规则保持一致。code-linter.json5文件配置请参考[配置代码检查规则](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-code-linter#section19310459444)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/WgVMKGcYQjqusdvkgBqeQQ/zh-cn_image_0000002821823741.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=A783B7822439EAA5EE5C7C26BA9992689D1B2E78A3C48672E0AF4F668F2C9EFA)

## 代码折叠

支持对代码块的快速折叠和展开，既可以单击编辑器左侧边栏的折叠和展开按钮对代码块进行折叠和展开操作，还可以对选中的代码块单击鼠标右键选择折叠方式，包括折叠、递归折叠、全部折叠等操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/gFveupoYStyoAurid_5nMw/zh-cn_image_0000002793023784.gif?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=56BA2696621E91FBB0C91A2B3528DBDC8867D8815C201DA596307DA0732BD299)

## 代码快速注释

支持对选择的代码块进行快速注释，使用快捷键**Ctrl+/** （macOS为**Command+/** ）进行快速注释。对于已注释的代码块，再次使用快捷键**Ctrl+/** （macOS为**Command+/**）取消注释。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/sPbKG3FzTW683JzuVpJlSA/zh-cn_image_0000002821743783.gif?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=135130E45B3C5CA8194C1DCF1507BFE4758244B4C79BCA2541F302078F3059EC)

## 代码结构树

使用快捷键**Alt + 7 / Ctrl + F12** （macOS为**Command+7**）打开代码结构树，快速查看文件代码的结构树，包括全局变量和函数，类成员变量和方法等，并可以跳转到对应代码行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/RdI-5w1vSFGzrAY5XPcoww/zh-cn_image_0000002821743777.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=123345BA25BDC0060C17090142985E03AECFBDE459F612C074C416E6641DE85C)

## 代码引用查找

提供Find Usages代码引用查找功能，帮助开发者快速查看某个对象（变量、函数或者类等）被引用的地方，用于后续的代码重构，可以极大地提升开发者的开发效率。

使用方法：在要查找的对象上，单击鼠标**右键 > Find Usages** 或使用快捷键**Alt +F7** （macOS为**Option +** **F7** ）。可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/IlDbAAFITq2lKwE0_j1PaA/zh-cn_image_0000002792863850.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C07E9422E7CAB863E55B0373B726ED029CA6F116164ACD04F9B62F3F89AEEAD)图标查看变量赋值位置，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/wx5NpJvKQPevZafYRSkmVA/zh-cn_image_0000002821823731.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=D05201C018F251E740F3263A1AAEBB83D2EFAEB8FFC4F11FE2C7B08737485CA5)图标查看变量引用情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/O61-Bv7KRF-Wr4WWIaE--Q/zh-cn_image_0000002793023782.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=7979F61272562B35880E6D8D820A47217A4D969DD495C43CEAB7536084C3CE6B)

## 函数注释生成

DevEco Studio支持在函数定义处，快速生成对应的注释。在函数定义的代码块前，输入**"/**"+回车键**，快速生成注释信息。
> 说明
>
> C++文件同时支持使用**"//!"+回车** **键**快速生成注释。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/ENhP4hwNS92DCngy5u0bpw/zh-cn_image_0000002821743739.gif?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE23D31F811B884012B1B1A54F62843C614725CF5CE4751B3AAF9A0439BA3AA4)

## 代码查找

通过对符号、类或文件的即时导航来查找代码。检查调用或类型层次结构，轻松地搜索工程里的所有内容。通过连续点击**两次** **Shift**快捷键，打开代码查找界面，在搜索框中输入需要查找内容，下方窗口实时展示搜索结果。单击查找的结果可以快速打开所在文件的位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/GEs-y6iMSgeidPMm_uJisQ/zh-cn_image_0000002821823769.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=D846BB074362E8E752E70CED4B1A46F63AA93938F4D4D5A9520DD130F4855A03)

## 快速查阅API接口及组件参考文档

从DevEco Studio 6.0.2 Beta1开始，Show in API Reference新增快捷键功能。

在编辑器中调用ArkTS/JS API或组件时，支持在编辑器中快速、精准调取出对应的参考文档。

可在编辑器中，鼠标悬停在需要查阅的接口或组件，弹窗将显示当前接口/组件在不同API版本下的参数等信息，单击弹窗右下角**Show in API Reference** ；或选中接口或组件，右键点击**Show in API Reference** （或使用快捷键**Alt+A** ，macOS为**Option+A**），可以快速查阅更详细的API文档。
> 说明
>
> DevEco Studio集成了离线版API参考类文档，最新版本请参考官网[HarmonyOS API参考](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/development-intro-api)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/fMGWJZVUSQiu4S4ge8Z26g/zh-cn_image_0000002821823745.gif?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=6526AF560D995E1B061B0EE55B5640A46CB039825A93D85C5CDDFE8E17103422 "点击放大")

在弹窗中可以查看：

1. 使用的API是否涉及权限申请或仅支持在测试框架下使用。
2. 使用的接口状态。**deprecated** 标签表示即将废弃的API接口，可使用**useinstead**标记的API进行替代，请开发时关注。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/dLm7tzdhQyyXyAiY2KcgFA/zh-cn_image_0000002792863882.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0F9547F5B47FE47E1ABBE39274AFED760C1FFEC0BF90CCC1556A76251AD627B)

## Optimize Imports功能

使用编辑器提供的Optimize Imports，可以快速清除未使用的import，并根据设置的规则对import进行合并或排序。选择文件或目录，使用快捷键**Ctrl+Alt+O** （macOS为**Control+Option+O** ），或单击菜单栏**Code > Optimize Imports**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/M4ahtbCsRgOiyro5ZubK-w/zh-cn_image_0000002821823733.gif?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=6938FC8F45899D17F78076F0BE3F998234271E1BFDCCEDB2CBF170439FB81AFE)

如需修改优化配置，进入**File > Settings** （macOS为****DevEco Studio > Preferences/Settings**** ）**> Editor > Code Style** ，选择开发语言（当前以ArkTS为例），在**Imports**标签页中，可选择在优化时是否需合并来自同一模块的import，是否需要对同一条import语句导入的元素进行排序，或对多条import语句按模块排序。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/3_WI5gpFTfm8xNJ7pMmOPQ/zh-cn_image_0000002793023828.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9EC1FC1C6C7630EBCADD5CE5DD81BB492C5404898925F1AD243ABA9B4C0B008)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/SJH7FEZ6TZ6U8VzqtnBh6A/zh-cn_image_0000002793023826.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5F9ABBD908BD6B56AB3061B8F9B9D3B1E109C77AD105174390A819C98272C51 "点击放大")

2. 点击扫描结果中的代码地址，跳转到相应的代码编写位置；点击蓝色高亮的变更描述，跳转至版本说明文档中查看详情；修改完后可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/_qrfWJ83Rm6brU1RS6Qyng/zh-cn_image_0000002821823771.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=E40EA454D57411A94EA98BE2EE115C00E2890112400D40208AB70841376B15BD)图标，标注已修改。同时，可通过如下入口搜索或筛选API变更扫描结果、导出扫描结果数据等。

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/xAhVg0pAT1qaJJ1ztkLoLw/zh-cn_image_0000002821823761.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=1174F05693FF876B30A056D2773229E28F6E7296AA0888239722E45A43B9C117 "点击放大")

**使用DevEco Studio 6.0.0 Release以下版本，按以下步骤操作：**

1. 在菜单栏点击**Tools > API Change Assistant** ，编辑区下方的API Change Assistant页签中，支持按模块查看API变更情况，选择需要对比的SDK版本号范围，点击**Start Scan**开始扫描。

   > 说明
   >
   > API变更查询以选择的起始版本为基线，查询当前工程中所使用的API是否存在行为变更。如选择的SDK版本为5.0.0(12) Release 到 6.0.0(20) Release，查询的是5.0.1(13) Beta3到6.0.0(20) Release版本相比5.0.0(12) Release的API变更。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/Gd0XeBoGTFqqDeelaorWYg/zh-cn_image_0000002793023818.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=A14CC35873D82B0EF9133EA12B893C817B90B3AB984DBF157DE0EC12DEA64901)

2. 点击Code Location中的代码地址，跳转到相应的代码编写位置；如需更多指导，可点击Guidance link中的链接，跳转至版本说明文档中查看详情。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/H9z_NVr3R1yX9G0s5ylRaQ/zh-cn_image_0000002821743743.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=29D80147793A04AD0178E56BA68E990D7AB1DF5939EF9890AAE23D14D4D191C0)

3. 点击**Export** ，选择API变更的存放位置后导出变更数据；点击**Scan Again** 可重新进行扫描。通过右侧**Settings**按钮，可以设置在扫描API时，可使用的最大堆内存的大小，默认值为3072MB，当工程代码量较大导致扫描缓慢时，可以调整该参数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/LmePfzj0TCKjAegfemY7ew/zh-cn_image_0000002793023824.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=482CBCE5928EE054A740C13B7AAA4DFE1B4F73F4579E79EEE3DF252FAECD3EE8)

## 父/子类快速跳转

编辑器支持快速跳转至当前接口、类、方法、属性的子类/父类。点击代码编辑区域左侧的Gutter Icons（装订线图标）可以跳转到对应的父/子接口或类。如有多个继承关系，在弹窗的文件列表中选择需要查看的接口/类即可。

* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/FSCarrLWTJ6UC0n_vJhWQA/zh-cn_image_0000002821743745.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=952C0E394CF95A7D455B45D70C1129C0BC56B07B24F505641BBB3A827C0D28C1)Implemented：支持跳转到对应的实现类或子接口及其对应的属性/方法。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/m_Nk0KFITF2hsHg09X9K-g/zh-cn_image_0000002793023820.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAD34CD5730EE40086001EF591CDD8F26575780B504A1BD4AE08528604DE51E0)Implementing：支持跳转到对应的父接口或父接口的属性/方法。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/h2hGyZdQSECqvfwVTqjKnA/zh-cn_image_0000002821823765.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=742BF373DC66824F5A0DB8DADC20A69A127B0BFA042827BC5D1920813DB5B85C)Overridden：支持跳转到对应的子类或子类的属性/方法。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/voMOKylrQ1a8U6yEpcYqCQ/zh-cn_image_0000002792863828.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=123C1DF24FB3ADBADB3A299C710576E9F922D1615E1251BCC0C41DD514E4A126)Overriding：支持跳转到对应的父类或父类的属性/方法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/ZmlTArLBTJeLyad0YD1J-Q/zh-cn_image_0000002792863838.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C1C4AADDBBAC281FFF3E09F2ACF38AEB530DE461B58CD94E02E1B58EAAA5C19 "点击放大")

本功能默认开启，可以通过菜单栏进入**File > Settings** （macOS为****DevEco Studio > Preferences/Settings**** ）**> Editor > General > Gutter Icons**，通过勾选或取消勾选Implemented、Implementing、Overridden、Overriding四项可以开启或关闭该功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/ZygI5N79SdWML-xJIekAUw/zh-cn_image_0000002821823775.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=9697BE06EF4A74C43E8C906C17349C94A589F174B76F10579CCB9207887EEF05)

## 查看接口/类的层次结构

编辑器支持查看当前接口/类父类或子类的层次结构。选中或将光标放置于类/接口名称处，使用**快捷键Ctrl+H** （macOS为**Control+H** ），或在菜单栏**Navigate** 页签下选择**Type Hierarchy**，在弹出的Hierarchy窗口中查看接口/类的继承关系结构。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/DU9BoKVUR-2P-6mlDLrsjw/zh-cn_image_0000002792863878.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B71D4A710872774C06437B5D4848AF116319DED783B830E05DAB931B06ACC4C)

Hierarchy窗口按钮功能：

|图标|功能|
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/YB3dpGOyTz-XnpTmC37vDA/zh-cn_image_0000002792863860.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=307AA28084559AFC6DE6571FAC720AE3A85FFA0130121DFD3ECF6EE0FD4F41C3 "点击放大")|显示所选类的父类和子类。 该功能不支持查看接口的继承关系。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/PW1Vom2RTJ2RBHxrY714Ew/zh-cn_image_0000002792863856.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8EB5CA8B2AD0CE1447BC8AD419F7E63ED9A0DD76163DE30E528DFDCC47E39F8 "点击放大")|显示当前类/接口的父类。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/mt62mvARQ6qA99P6eznTOA/zh-cn_image_0000002821743757.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=48AD9345D03DED5654ABEF7B9EB372BCC3A36C6B48EFC70D2DD375F6093328CB "点击放大")|显示当前类/接口的子类。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/djQRf2gtSJCm9Mvd0lpHSw/zh-cn_image_0000002792863868.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=49ECAB7EDC6F7F3C45A80B50D356BEDBC03BEE93A9EE7457A4528217F1C9A0B1 "点击放大")|按字母顺序对继承关系结构树中的所有同级元素进行排序。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/-VSfQEwVQluYFqt5MluBDQ/zh-cn_image_0000002821823751.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=874B2C4B2D0A78473441F31A935CA2964DC3B0683139DFFEBA553CF9E3F1C945 "点击放大")|更新所有的类/接口的继承关系结构。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/i97cyv4SSRO4V09T_MS2ig/zh-cn_image_0000002821743735.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=76BF9AB854EA2507B504C5A577A50AE5DBE9541BCD968B66F67B79CB1232DD09 "点击放大")|默认双击结构树中类/接口名称时，编辑窗口将跳转至所选类/接口所在的代码位置。勾选该选项后，单击结构树中类/接口名称，即可跳转访问。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/ZfdnrmIeQT-Ym8_hsH6ZXA/zh-cn_image_0000002821743759.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F830B5696676C3833609B02276E02BC417E1818CED7CDD284167CE5A02F3F69 "点击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/Pb7p-pZ3SRScliaoBKOlhQ/zh-cn_image_0000002793023812.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=290B07C72838AE128330FF4E0A2655D5BA8A52D854EE19714A3D2584614B4326 "点击放大")|展开/折叠继承关系结构。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/ZkeBfJAMSPiiF0QXhMrnSg/zh-cn_image_0000002793023836.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED03F361006B119996F0F24FFB42C7208B60C91645E02FB288ED23E6F101AE0B "点击放大")|锁定当前Hierarchy窗口显示于编辑窗口上。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/i7fg4EvNSS6qdR9fInr_DA/zh-cn_image_0000002793023792.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=285D8DA63CEE51A154B4497EDFF06EDA06A62BFDF5EA692EE509E01F7F65CAEE "点击放大")|将类/接口的继承关系结构导出到文本文件中。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/25Rm2Ae8T4OH-lpZPLb2hg/zh-cn_image_0000002793023822.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=E34CCE986CB8B641E93B064FA60436B787E86180510AAEF1E9F6DE0BB2243300 "点击放大")|关闭工具窗口。|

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/BkoXx9RdROidvxZpr6IYrw/zh-cn_image_0000002793023788.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DCAC1D3DB2879254CAEB202BE79374EAF9229AAD0782BFFFBEC2012D1DA8B16)

State Variables窗口按钮功能：

|图标|功能|
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/1065uIVFQKOJy5MRKYiURQ/zh-cn_image_0000002792863830.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8A4FC154447CB545FA6E66233D03F403B42F5178840E46C2EDE76D1216C016B "点击放大")|更新所有的状态变量关系。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/XpkyS8lcSPWeFH5r2ouKHw/zh-cn_image_0000002821743763.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F07C816BC64AAD121E704D38C86CF8E6A767337629A52363B23AA2F5193276E "点击放大")|移动到上一个节点。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/EpFC64b3Rqi-6a1Q-JoiWw/zh-cn_image_0000002792863876.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=B22D26AD1E2C899AB8EA5617C189D25A29CDCC697A0A35DF2FAB9C5D979DD86B "点击放大")|移动到下一个节点。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/LY_05qM3Spu6VPMXBE54cA/zh-cn_image_0000002821823773.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6ABE0F77BDFC29E51048917BAAD3DC6E0DC05A4122BFE54E742AE2C4B30C30D "点击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/GbWSD2vgTJqbuKb7Bs9Y5w/zh-cn_image_0000002821743775.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F920409A0A149EAE5FC028F1F7504BCECF1525B10B3C45B81BF7DE99B01DCB4 "点击放大")|展开/折叠状态变量关系。|

## 添加嵌入提示

从DevEco Studio 6.0.0 Beta2 版本开始，在编辑时启用Inlay Hints嵌入提示功能，可以提供有关参数名称、类型等代码说明信息，提升代码可读性。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/svXUDQCMTHakdf-rArWb_A/zh-cn_image_0000002821823757.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=34D2A01810562C00886A789F02E36144E27363B470AAA9E8E32E1C718AC88078)

进入**File > Settings** （macOS为**DevEco Studio > Preferences** **/Settings** ）**> Editor >** **Inlay Hints** ，配置勾选希望展示的变量名称、属性、参数、返回值类型，点击**OK**后生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/F-jLIFxiT6qndG8ZeU0gzQ/zh-cn_image_0000002792863844.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=90C438CEDCAE549D48DE31FE493A87E1347907D053AB1CECA852C2119313937F)

## Copy Reference

从DevEco Studio 6.0.0 Beta2 版本开始，在编辑页面选中代码行或类、方法、参数、变量等名称，右键选择**Copy / Paste Special > Copy Reference** ，将自动复制定义处的地址。复制成功的地址可以在双击**Shift**弹出的搜索框中进行搜索，帮助开发者快速找到该接口的定义位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/ltnfsZ8XR7S8pA9YJltt5Q/zh-cn_image_0000002821743779.gif?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=B988B117972F749CC5652A1B758FCF6BD63810DEE9BA2ABC38FEB1EC2BE8CAC2)

