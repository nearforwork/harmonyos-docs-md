# 代码阅读

DevEco Studio支持使用多种语言进行应用/元服务的开发，包括ArkTS、JS和C/C++。在编写应用/元服务阶段，可以通过掌握代码编写的各种常用技巧，来提升编码效率。

## 代码高亮

支持对代码关键字、运算符、字符串、类、标识符、注释等进行高亮显示，您可以打开**File >** **Settings** （macOS为**DevEco Studio > Preferences/Settings** ）面板，在**Editor > Color Scheme** 自定义各字段的高亮显示颜色**。** 默认情况下，您可以在**Language Defaults**中设置源代码中的各种高亮显示方案，该设置将对所有语言生效；如果您需要针对具体语言的源码高亮显示方案进行定制，可以在左侧边栏选择对应的语言，然后取消"Inherit values from"选项后设置对应的颜色即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/ZoWow6IKS-exHBY2wkwyMg/zh-cn_image_0000002821823777.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=24ABDA07F0397A738777B7138B0D0B03A59AEBBC60F4380CE11B90F78E7EC401)

## 代码跳转

在编辑器中，可以按住**Ctrl** 键（macOS为**Command**键），鼠标单击代码中引用的类、方法、参数、变量等名称，自动跳转到定义处。若单击定义处的类、变量等名称，当仅有一处引用时，可直接跳转到引用位置；若有多处引用，在弹窗中可以选择想要查看的引用位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/RYODAIr8QbK56KbC_z9GgQ/zh-cn_image_0000002792863874.gif?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=97A9A57F1E1201B570BF3548B04627B1E4818BA97D7F536602D4672FDF0C8949)

## 跨语言跳转

DevEco Studio支持在声明或引用了Native接口的文件中（如d.ts）跨语言跳转其对应的C/C++函数，从而提升混合语言开发时的开发效率。您可以选中接口名称单击右键，在弹出的菜单中选择**Go To > Implementation(s)** （或使用快捷键**Ctrl+Alt+B** ，macOS为****Command**+Option+B**）实现跨语言跳转。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/7U23R5zGQQmIMk7kIbHSOw/zh-cn_image_0000002821743771.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2CAE242CE110CB34C8E9E7314085C7190CCCCCC67F3F6ECEA7623E134DCCBCF)

## 代码格式化

代码格式化功能可以帮助您快速地调整和规范代码格式，提升代码的美观度和可读性。默认情况下，DevEco Studio已预置了代码格式化的规范，您也可以个性化的设置各个文件的格式化规范，设置方式如下：在**File > Settings > Editor > Code Style** （macOS为**DevEco Studio > Preferences/Settings > Editor > Code Style**）下，选择需要定制的文件类型，如ArkTS，然后自定义格式化规范即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/bnr-XFM3RvuECBOjCROHzw/zh-cn_image_0000002792863880.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=D842477DB68CB6162493A507D00BCFBD8907ECBB22C1EA3EABC841513AED6FF6)

在使用代码格式化功能时，您可以使用快捷键**Ctrl + Alt + L** （macOS为**Option+Command +L**） 快速对选定范围的代码进行格式化。

如果部分代码片段不需要进行自动的格式化处理，可以通过如下方式进行设置：

1. 在**File > Settings >Editor > Code Style** （macOS为**DevEco Studio > Preferences/Settings > Editor > Code Style** ），单击"Formatter"，勾选"Turn formatter on/off with markers in code comments"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/cnEwJB-6QgyPOPBMUkgLlg/zh-cn_image_0000002793023804.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6E81EF504BFF4EA1931CF18FC0C1575330739948EB348C779A7566433CF9466)

2. 在不需要进行格式化操作的代码块前增加"//@formatter:off"，并在该代码块的最后增加"//@formatter:on"，即表示对该范围的代码块不需要进行格式化操作。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/skOK1pXtSQivAVoPqdzXmA/zh-cn_image_0000002821743751.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=E47E0F23F6D64AAF1BFBFCD5B232ABBA2413E91DCA66AB26DB6AD4CDBC86E8F0)

若工程已配置code-linter.json5文件，选中code-linter.json5文件右键选择**Apply CodeLinter Style Rules** ，代码格式化规则将与已配置的code-linter.json5文件中相关规则保持一致。code-linter.json5文件配置请参考[配置代码检查规则](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-code-linter#section19310459444)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/H63qQFU0TpqwxsU8sZB4vg/zh-cn_image_0000002821823741.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=E54BC036F2D70273B2526B709FCB5A1388866F9FF3F500F1B93E5C1823221084)

## 代码折叠

支持对代码块的快速折叠和展开，既可以单击编辑器左侧边栏的折叠和展开按钮对代码块进行折叠和展开操作，还可以对选中的代码块单击鼠标右键选择折叠方式，包括折叠、递归折叠、全部折叠等操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/B05OLhCVRY2pPE1uYJgYdg/zh-cn_image_0000002793023784.gif?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=A55B7A59838130F166A3664F0350EE3C039463C02304C9A578980F9408BB7F1E)

## 代码快速注释

支持对选择的代码块进行快速注释，使用快捷键**Ctrl+/** （macOS为**Command+/** ）进行快速注释。对于已注释的代码块，再次使用快捷键**Ctrl+/** （macOS为**Command+/**）取消注释。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/XMIa2jelTiKsU4KDsQDDiQ/zh-cn_image_0000002821743783.gif?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=EEFD07291CE8A62A21047BD22F807B521DC9F0C9D826A7DC16B91E496E322CC6)

## 代码结构树

使用快捷键**Alt + 7 / Ctrl + F12** （macOS为**Command+7**）打开代码结构树，快速查看文件代码的结构树，包括全局变量和函数，类成员变量和方法等，并可以跳转到对应代码行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/5AGJwux6QEOZ2KwArVpyKA/zh-cn_image_0000002821743777.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=58954921BD65802582D4DE95081B930ACB0C2176766A30FD1F89724930239C2D)

## 代码引用查找

提供Find Usages代码引用查找功能，帮助开发者快速查看某个对象（变量、函数或者类等）被引用的地方，用于后续的代码重构，可以极大地提升开发者的开发效率。

使用方法：在要查找的对象上，单击鼠标**右键 > Find Usages** 或使用快捷键**Alt +F7** （macOS为**Option +** **F7** ）。可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/Jc9nCpLPS_iznymTJvw5eQ/zh-cn_image_0000002792863850.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FFCE376B19CDD0CE3C77ED63252DDA152DF5B3F9246164B83BB3E601E9F960A)图标查看变量赋值位置，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/v4SfWFy5RyuADvtOPgg5Fw/zh-cn_image_0000002821823731.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=741C295AAAE61BB8A497330CA319AE0158D949812A2D1FB6ADC555A7BA4A0E20)图标查看变量引用情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/N8v7ZBJ2QE6H6iZX5raIWg/zh-cn_image_0000002793023782.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=D17DAE89A51214A1EC1C9846A29AE81AC567168F24F7E85BC586138FAFEDA0E4)

## 函数注释生成

DevEco Studio支持在函数定义处，快速生成对应的注释。在函数定义的代码块前，输入**"/**"+回车键**，快速生成注释信息。
> 说明
>
> C++文件同时支持使用**"//!"+回车** **键**快速生成注释。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/i9FX9LJpQduO1UWdCoIekA/zh-cn_image_0000002821743739.gif?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6EE5477050F23F792DFC32FBCD00F731525A41179BFA74BEAF4CC8FFA18FDDD)

## 代码查找

通过对符号、类或文件的即时导航来查找代码。检查调用或类型层次结构，轻松地搜索工程里的所有内容。通过连续点击**两次** **Shift**快捷键，打开代码查找界面，在搜索框中输入需要查找内容，下方窗口实时展示搜索结果。单击查找的结果可以快速打开所在文件的位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/w0TCZSSmQKWdt9x9UFJ9-w/zh-cn_image_0000002821823769.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A7BF90F7EF3D1B244D0F103C8C7DA5C90A58BF047832DCC938020F7F5AB23E8)

## 快速查阅API接口及组件参考文档

从DevEco Studio 6.0.2 Beta1开始，Show in API Reference新增快捷键功能。

在编辑器中调用ArkTS/JS API或组件时，支持在编辑器中快速、精准调取出对应的参考文档。

可在编辑器中，鼠标悬停在需要查阅的接口或组件，弹窗将显示当前接口/组件在不同API版本下的参数等信息，单击弹窗右下角**Show in API Reference** ；或选中接口或组件，右键点击**Show in API Reference** （或使用快捷键**Alt+A** ，macOS为**Option+A**），可以快速查阅更详细的API文档。
> 说明
>
> DevEco Studio集成了离线版API参考类文档，最新版本请参考官网[HarmonyOS API参考](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/development-intro-api)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/2MK3HDEoQnK0COXTpCuJlg/zh-cn_image_0000002821823745.gif?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF43821F29F99A424BB72B89E35FF54936D69C5528CC21A545E489BE610A567C "单击放大")

在弹窗中可以查看：

1. 使用的API是否涉及权限申请或仅支持在测试框架下使用。
2. 使用的接口状态。**deprecated** 标签表示即将废弃的API接口，可使用**useinstead**标记的API进行替代，请开发时关注。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/C7pCWTK4Rh-1Agetzfi9-w/zh-cn_image_0000002792863882.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=61405EC139529431AE77BE651B12CF8D1722542F4F1D0B6045EA3041891C22E6)

## Optimize Imports功能

使用编辑器提供的Optimize Imports，可以快速清除未使用的import，并根据设置的规则对import进行合并或排序。选择文件或目录，使用快捷键**Ctrl+Alt+O** （macOS为**Control+Option+O** ），或单击菜单栏**Code > Optimize Imports**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/zAbazZVzTLCl5K4tqOwUnA/zh-cn_image_0000002821823733.gif?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD29FFE847805A0EAA550160F4012C121E927A1AE659FF50F831F3F374922CB3)

如需修改优化配置，进入**File > Settings** （macOS为****DevEco Studio > Preferences/Settings**** ）**> Editor > Code Style** ，选择开发语言（当前以ArkTS为例），在**Imports**标签页中，可选择在优化时是否需合并来自同一模块的import，是否需要对同一条import语句导入的元素进行排序，或对多条import语句按模块排序。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/k_AH1KykRayNk7UNiKTwEQ/zh-cn_image_0000002793023828.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EC063002CBA948CC5A1D03DAE8729E5F5F30CCCE341850C223606E281A08F6B)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/_B6Um3SfQvWBsnFJkVu3DA/zh-cn_image_0000002793023826.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB1252D0D934DD5FB90B158882ED264C2428171C8B09C1C2D9BED44BE383E6DB "单击放大")

2. 点击扫描结果中的代码地址，跳转到相应的代码编写位置；点击蓝色高亮的变更描述，跳转至版本说明文档中查看详情；修改完后可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/ID7u8TWHSbK3-g1ijWOXzg/zh-cn_image_0000002821823771.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=7974D7374966E6EB0936BDBC6F537A273130BA1406EE742FBE1DF040E52E6BF1)图标，标注已修改。同时，可通过如下入口搜索或筛选API变更扫描结果、导出扫描结果数据等。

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/djhYJ8O-QR2IKMpDwRV-iA/zh-cn_image_0000002821823761.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=856EB52A30A79C216A21A8EB9C6D45903D4C7AFE830DB2F7186AD59BE20D5CCA "单击放大")

**使用DevEco Studio 6.0.0 Release以下版本，按以下步骤操作：**

1. 在菜单栏点击**Tools > API Change Assistant** ，编辑区下方的API Change Assistant页签中，支持按模块查看API变更情况，选择需要对比的SDK版本号范围，点击**Start Scan**开始扫描。

   > 说明
   >
   > API变更查询以选择的起始版本为基线，查询当前工程中所使用的API是否存在行为变更。如选择的SDK版本为5.0.0(12) Release 到 6.0.0(20) Release，查询的是5.0.1(13) Beta3到6.0.0(20) Release版本相比5.0.0(12) Release的API变更。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/okdxbn_-SwmsmX3YvLbMAA/zh-cn_image_0000002793023818.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F919E7CD51578CF42CA423A8CFC2A9E3C1E515A2E6A82CFD2614E3E7C093E5C)

2. 点击Code Location中的代码地址，跳转到相应的代码编写位置；如需更多指导，可点击Guidance link中的链接，跳转至版本说明文档中查看详情。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/1ANgQKSxQQKZfvlSX0jKiQ/zh-cn_image_0000002821743743.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E4C47A38131CDF9A962B35986922FCAF2EE4320AF2BE9571FCD374D8F8F3BAE)

3. 点击**Export** ，选择API变更的存放位置后导出变更数据；点击**Scan Again** 可重新进行扫描。通过右侧**Settings**按钮，可以设置在扫描API时，可使用的最大堆内存的大小，默认值为3072MB，当工程代码量较大导致扫描缓慢时，可以调整该参数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/O63ZqlHXQc255LcUDhSxqQ/zh-cn_image_0000002793023824.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=B505D20DB9EE03C93AD8E3D7758270ECFCC79CAD47E805C93025A41F84B7A1EB)

## 父/子类快速跳转

编辑器支持快速跳转至当前接口、类、方法、属性的子类/父类。点击代码编辑区域左侧的Gutter Icons（装订线图标）可以跳转到对应的父/子接口或类。如有多个继承关系，在弹窗的文件列表中选择需要查看的接口/类即可。

* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/n3yOKNpHS1OV9sQ2Kpt1vg/zh-cn_image_0000002821743745.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=911EA1212573C283C4518E64240C595A3452BF661F0FDD33E11BEDB37A02138C)Implemented：支持跳转到对应的实现类或子接口及其对应的属性/方法。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/4pzAVg4WS5WjydRs2flNsw/zh-cn_image_0000002793023820.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=6284E81926DEC1A52364FECB3DF00B89B0EFEA00CA7711BE3DABDD0D9351E437)Implementing：支持跳转到对应的父接口或父接口的属性/方法。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/dV0CDf74TR6y7mA9bzMMVQ/zh-cn_image_0000002821823765.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=88A086210C50E76250F1C4BFB7871B0A54DC2528E31A4C941A4C9E80D0D7654B)Overridden：支持跳转到对应的子类或子类的属性/方法。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/7gWPGAQVTxCVgXUjhpwlCg/zh-cn_image_0000002792863828.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=A31327F31C293D5F51064605DF5B0C51E531308D25F2A421BD83742853D9C00A)Overriding：支持跳转到对应的父类或父类的属性/方法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/dL0_JpfsTbOiXGAYrmhbsg/zh-cn_image_0000002792863838.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D6A4A1DD23330691BCCE7A1C24164495F41642BFF5187123869BF48BE22CBEE "单击放大")

本功能默认开启，可以通过菜单栏进入**File > Settings** （macOS为****DevEco Studio > Preferences/Settings**** ）**> Editor > General > Gutter Icons**，通过勾选或取消勾选Implemented、Implementing、Overridden、Overriding四项可以开启或关闭该功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/L_2_bUtmTwe5_YHsUsKxdg/zh-cn_image_0000002821823775.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA3E3E4D105B2DF480B2282EC87F1A0DFCA960CC5587E6C79E094315DB07943D)

## 查看接口/类的层次结构

编辑器支持查看当前接口/类父类或子类的层次结构。选中或将光标放置于类/接口名称处，使用**快捷键Ctrl+H** （macOS为**Control+H** ），或在菜单栏**Navigate** 页签下选择**Type Hierarchy**，在弹出的Hierarchy窗口中查看接口/类的继承关系结构。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/AD5J9yVuTMmzWNpRFMxWgQ/zh-cn_image_0000002792863878.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=2471343519FA5F34CC2560DE06A0AA2DEE48A4E06646518F689D738ED85CE296)

Hierarchy窗口按钮功能：

|图标|功能|
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/V5TkJr07Ra-nThDgeFciwA/zh-cn_image_0000002792863860.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=D40B9E9BCB163DC6A6390C64D1AB7856C5C8F9E9F8878DD05D699B1CCEE37C97 "单击放大")|显示所选类的父类和子类。 该功能不支持查看接口的继承关系。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/ja64PLMpSgmdYGS-I0UAVQ/zh-cn_image_0000002792863856.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=E98CA2A22A63763508653024D0019A106D9EAACBC89F41F9F72DF89AE87F01BD "单击放大")|显示当前类/接口的父类。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/UrXKX3OITx-KRqrtKImUZg/zh-cn_image_0000002821743757.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B46E41D2E928DE9CEBA2BACDBA592C63C9D27D8968E8F3F6851EF761472A5CB "单击放大")|显示当前类/接口的子类。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/hE8XWq8xSC2GkZ5LTMvuyA/zh-cn_image_0000002792863868.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6A9F0F3533BCCBF08113617CA35E346F7C300A586DE1711C723680922F30852 "单击放大")|按字母顺序对继承关系结构树中的所有同级元素进行排序。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/A8DlYwQ2RVyPcXSo8vhxRw/zh-cn_image_0000002821823751.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=217EB6526A4D0CEC04F4E4425B9022F486884B2775C6A7D2E7E40CBA29CCFF42 "单击放大")|更新所有的类/接口的继承关系结构。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/q2DCdYOiQu6fRgjM3o2gtg/zh-cn_image_0000002821743735.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EEAFC378825B04DA22DF5DA24C26DF12362AD0A7F7412E711359CB87BDC02E9 "单击放大")|默认双击结构树中类/接口名称时，编辑窗口将跳转至所选类/接口所在的代码位置。勾选该选项后，单击结构树中类/接口名称，即可跳转访问。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/ckyhFUadRzaLK0yKE2-TIg/zh-cn_image_0000002821743759.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=E07C033079FC3B8CFF661B632AF1E05749CBBCE0176133DB5201AB97982788FA "单击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/ChkdzXpjT_eSmHr4ScEv3w/zh-cn_image_0000002793023812.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A5EFFB16379057D0CF158F78B3194143146A371457CE2E0AF521383D2C275BF "单击放大")|展开/折叠继承关系结构。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/PP3-9cgrQGWO8eCXPjxRag/zh-cn_image_0000002793023836.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE0C1E61040FD3ECC8FE05CA46769AEEA991EEAC6F14330AC337162BE232FE46 "单击放大")|锁定当前Hierarchy窗口显示于编辑窗口上。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/NYtHwLELQ02oLDBof6EA7w/zh-cn_image_0000002793023792.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=243738AB27DD0C53EF0B7275B034CF4A1231BC93D799B6E82B60BBD54DD1BD01 "单击放大")|将类/接口的继承关系结构导出到文本文件中。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/NFfLlB1KQ-S2FB45u2nEbA/zh-cn_image_0000002793023822.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E523BF430C0D8408E612F3B647FE828AEDD1471B49B18E116E9F07A7A6013AB "单击放大")|关闭工具窗口。|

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/s3MHDeCAS8O17xMtPKLgZQ/zh-cn_image_0000002793023788.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9B90448237F560BB386555D631E7284C400B0A3F9DEB3833DA387B2193FAD4B)

State Variables窗口按钮功能：

|图标|功能|
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/grLGc9pTSKC7UIj8KJ0BsQ/zh-cn_image_0000002792863830.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD81E2CE4161C5917F0A954D01AA374D5FC1CF3147F5F59880D20D218A1769FB "单击放大")|更新所有的状态变量关系。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/57-LT-uIS8OTYHLNM1-6kw/zh-cn_image_0000002821743763.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=C840449457C10DAC6ED6F1F764580CC163489AD9683D58443F469A7E2B8E08EC "单击放大")|移动到上一个节点。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/YIIK2cI5Qb6cJuvcCJXG9A/zh-cn_image_0000002792863876.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB6AEC3F858BEF6354B7252B48CC8EDCAFB9F35E4F71169CC68CD267BE6F373E "单击放大")|移动到下一个节点。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/pOLFQpCHSe6t4kemQlKhIQ/zh-cn_image_0000002821823773.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=39573AEA243DB3E16C4E5B80A82F8FA7775064C9C62DC5251A0A3A5EF7B316B8 "单击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/RGq9vZM0ReW4xTJZubKfYQ/zh-cn_image_0000002821743775.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF9B60422919EAFAA66E3AFED42C57B37214266154B16EBD9BF5D9DA0B4795DC "单击放大")|展开/折叠状态变量关系。|

## 添加嵌入提示

从DevEco Studio 6.0.0 Beta2 版本开始，在编辑时启用Inlay Hints嵌入提示功能，可以提供有关参数名称、类型等代码说明信息，提升代码可读性。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/y5rMtjqHQgmqio5wWGNJYQ/zh-cn_image_0000002821823757.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=94DC466658909AD00B3F203D15D27B7EEBC6EDD8C93AF12FFAC3A0B4D7DA3D48)

进入**File > Settings** （macOS为**DevEco Studio > Preferences** **/Settings** ）**> Editor >** **Inlay Hints** ，配置勾选希望展示的变量名称、属性、参数、返回值类型，点击**OK**后生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/fQO4rm7qS_WIRMqFeKGUFw/zh-cn_image_0000002792863844.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=88E47657DCE7BCD5A76612015FB48398796FB948B49CF8DB42A593ED4FDCAE8C)

## Copy Reference

从DevEco Studio 6.0.0 Beta2 版本开始，在编辑页面选中代码行或类、方法、参数、变量等名称，右键选择**Copy / Paste Special > Copy Reference** ，将自动复制定义处的地址。复制成功的地址可以在双击**Shift**弹出的搜索框中进行搜索，帮助开发者快速找到该接口的定义位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/7zdgbm80Teuxu_760JDBww/zh-cn_image_0000002821743779.gif?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CD1A0A2107C0A7649C3DE53D024E814E4331E61534C67D4F86B5EAFA8610499)

