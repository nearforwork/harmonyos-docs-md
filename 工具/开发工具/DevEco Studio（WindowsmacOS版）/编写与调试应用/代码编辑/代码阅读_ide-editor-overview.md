# 代码阅读

DevEco Studio支持使用多种语言进行应用/元服务的开发，包括ArkTS、JS和C/C++。在编写应用/元服务阶段，可以通过掌握代码编写的各种常用技巧，来提升编码效率。

## 代码高亮

支持对代码关键字、运算符、字符串、类、标识符、注释等进行高亮显示，您可以打开**File >** **Settings** （macOS为**DevEco Studio > Preferences/Settings** ）面板，在**Editor > Color Scheme** 自定义各字段的高亮显示颜色**。** 默认情况下，您可以在**Language Defaults**中设置源代码中的各种高亮显示方案，该设置将对所有语言生效；如果您需要针对具体语言的源码高亮显示方案进行定制，可以在左侧边栏选择对应的语言，然后取消"Inherit values from"选项后设置对应的颜色即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/PFnD4zNzROyfa29hiZQKGw/zh-cn_image_0000002821823777.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=39026A2BB01E0038957FE2131BC12D1696E028ECC6C67B8F0E36396F3F4C9C60)

## 代码跳转

在编辑器中，可以按住**Ctrl** 键（macOS为**Command**键），鼠标单击代码中引用的类、方法、参数、变量等名称，自动跳转到定义处。若单击定义处的类、变量等名称，当仅有一处引用时，可直接跳转到引用位置；若有多处引用，在弹窗中可以选择想要查看的引用位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/rXEXV3JrQBi6vslyCIArYw/zh-cn_image_0000002792863874.gif?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE733A0050E546B5064D50014D764BF7054B77E9B5B82E06CB5A3E683FCE1CB4)

## 跨语言跳转

DevEco Studio支持在声明或引用了Native接口的文件中（如d.ts）跨语言跳转其对应的C/C++函数，从而提升混合语言开发时的开发效率。您可以选中接口名称单击右键，在弹出的菜单中选择**Go To > Implementation(s)** （或使用快捷键**Ctrl+Alt+B** ，macOS为****Command**+Option+B**）实现跨语言跳转。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/FYnMcXMaSvSaPsD9Yu2KJQ/zh-cn_image_0000002821743771.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B1AD41592E59826C05FB92FCBCE646E6B37CF49A78D0CC978354EEA70D2AAC7)

## 代码格式化

代码格式化功能可以帮助您快速地调整和规范代码格式，提升代码的美观度和可读性。默认情况下，DevEco Studio已预置了代码格式化的规范，您也可以个性化的设置各个文件的格式化规范，设置方式如下：在**File > Settings > Editor > Code Style** （macOS为**DevEco Studio > Preferences/Settings > Editor > Code Style**）下，选择需要定制的文件类型，如ArkTS，然后自定义格式化规范即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/2bowPwx-SrOfIfyX_WV9zQ/zh-cn_image_0000002792863880.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=79A40BCCA0F23D4398665D85CA450D3BA24C7FC9F29AA1B08A27E315A3DBF5CB)

在使用代码格式化功能时，您可以使用快捷键**Ctrl + Alt + L** （macOS为**Option+Command +L**） 快速对选定范围的代码进行格式化。

如果部分代码片段不需要进行自动的格式化处理，可以通过如下方式进行设置：

1. 在**File > Settings >Editor > Code Style** （macOS为**DevEco Studio > Preferences/Settings > Editor > Code Style** ），单击"Formatter"，勾选"Turn formatter on/off with markers in code comments"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/d3vdNDLGQYKbzxUferN1fQ/zh-cn_image_0000002793023804.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=A01C5266B272FCE07946AEB20C817EB7A50FE8A55B4D7A2A65494D81F42C35A6)

2. 在不需要进行格式化操作的代码块前增加"//@formatter:off"，并在该代码块的最后增加"//@formatter:on"，即表示对该范围的代码块不需要进行格式化操作。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/yvrXBhGJSSmohIGpEnjR5A/zh-cn_image_0000002821743751.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=C487C31914E7CD40021B0ADAF5F9CB15071921BBD1E098C25E4422AF519CF95F)

若工程已配置code-linter.json5文件，选中code-linter.json5文件右键选择**Apply CodeLinter Style Rules** ，代码格式化规则将与已配置的code-linter.json5文件中相关规则保持一致。code-linter.json5文件配置请参考[配置代码检查规则](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-code-linter#section19310459444)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/Z0AP9Lg8RGukcGQ9HMo0dQ/zh-cn_image_0000002821823741.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=88C652E457B9868E45E5E28D402A6EF55C2305A1BB61BCA4A152ADE9F6EB164A)

## 代码折叠

支持对代码块的快速折叠和展开，既可以单击编辑器左侧边栏的折叠和展开按钮对代码块进行折叠和展开操作，还可以对选中的代码块单击鼠标右键选择折叠方式，包括折叠、递归折叠、全部折叠等操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/oi0APz8KSlmPXTRfOQqvIA/zh-cn_image_0000002793023784.gif?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=E52B288E8B5269B9762EBA4A5BD261B65B1CEE4AB7E83CDAF6B725548EB6D7B6)

## 代码快速注释

支持对选择的代码块进行快速注释，使用快捷键**Ctrl+/** （macOS为**Command+/** ）进行快速注释。对于已注释的代码块，再次使用快捷键**Ctrl+/** （macOS为**Command+/**）取消注释。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/DWY0oY1wQSWinwLmB3ca7w/zh-cn_image_0000002821743783.gif?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=2162E517AE31C81E0285A0205CB00C9E083005D6A050A12EA61E318B5C4B8176)

## 代码结构树

使用快捷键**Alt + 7 / Ctrl + F12** （macOS为**Command+7**）打开代码结构树，快速查看文件代码的结构树，包括全局变量和函数，类成员变量和方法等，并可以跳转到对应代码行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/yPkMDZaqTHat2743-Lgu4w/zh-cn_image_0000002821743777.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=E25B3472A2241DABE1417DA8D3436021297317D49FE097CA9DDA8625A61FC998)

## 代码引用查找

提供Find Usages代码引用查找功能，帮助开发者快速查看某个对象（变量、函数或者类等）被引用的地方，用于后续的代码重构，可以极大地提升开发者的开发效率。

使用方法：在要查找的对象上，单击鼠标**右键 > Find Usages** 或使用快捷键**Alt +F7** （macOS为**Option +** **F7** ）。可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/hG89SSU2Q7WjbNwas3gdCg/zh-cn_image_0000002792863850.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=654D1B8A22454DF66DE2EC78095B7F39BF3A9FCCF98DC8588F22336203DB6BCC)图标查看变量赋值位置，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/-uwMa4UDQXujqK9Y6Cwl8w/zh-cn_image_0000002821823731.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF5A5D4D973AD10F656232F742F131DF6C58378143C973807977962BD6620253)图标查看变量引用情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/jfeYvxdeTUiKf-lHt-NNGw/zh-cn_image_0000002793023782.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=81D24BA1DC00EFA5D78CD2CBF779127761FA356D40BA5B8D8209924B1DB3D02A)

## 函数注释生成

DevEco Studio支持在函数定义处，快速生成对应的注释。在函数定义的代码块前，输入**"/**"+回车键**，快速生成注释信息。
> 说明
>
> C++文件同时支持使用**"//!"+回车** **键**快速生成注释。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/E9-aXD4PSvqLRukj489jKw/zh-cn_image_0000002821743739.gif?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2D0AAB9F1D77E9FD484EF258695F432436915C6FC6AA84EB7951DD4FF05EF84)

## 代码查找

通过对符号、类或文件的即时导航来查找代码。检查调用或类型层次结构，轻松地搜索工程里的所有内容。通过连续点击**两次** **Shift**快捷键，打开代码查找界面，在搜索框中输入需要查找内容，下方窗口实时展示搜索结果。单击查找的结果可以快速打开所在文件的位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/pobFwjUrR-WM9tB9Xedeuw/zh-cn_image_0000002821823769.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F7487EA7242D1C54EA314B0474776AEF6C664895F7FEEB75D5B532F70AD708D)

## 快速查阅API接口及组件参考文档

从DevEco Studio 6.0.2 Beta1开始，Show in API Reference新增快捷键功能。

在编辑器中调用ArkTS/JS API或组件时，支持在编辑器中快速、精准调取出对应的参考文档。

可在编辑器中，鼠标悬停在需要查阅的接口或组件，弹窗将显示当前接口/组件在不同API版本下的参数等信息，单击弹窗右下角**Show in API Reference** ；或选中接口或组件，右键点击**Show in API Reference** （或使用快捷键**Alt+A** ，macOS为**Option+A**），可以快速查阅更详细的API文档。
> 说明
>
> DevEco Studio集成了离线版API参考类文档，最新版本请参考官网[HarmonyOS API参考](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/development-intro-api)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/ZDdD97PrQWG1U3_skojFFA/zh-cn_image_0000002821823745.gif?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E1494B6B70BC02E0B6BAFD492AEEDCC2E3F7E00A5A58BD0E33A5E6DF1E09DCC "单击放大")

在弹窗中可以查看：

1. 使用的API是否涉及权限申请或仅支持在测试框架下使用。
2. 使用的接口状态。**deprecated** 标签表示即将废弃的API接口，可使用**useinstead**标记的API进行替代，请开发时关注。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/5Zo09kTzQRCC95Dojv4FNg/zh-cn_image_0000002792863882.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E4921A565016086E4F8FE7385314777878B4F76CC1FE4C001CD05BD64A4CFBC)

## Optimize Imports功能

使用编辑器提供的Optimize Imports，可以快速清除未使用的import，并根据设置的规则对import进行合并或排序。选择文件或目录，使用快捷键**Ctrl+Alt+O** （macOS为**Control+Option+O** ），或单击菜单栏**Code > Optimize Imports**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/SKylEXDGSp2ookO1pbahqw/zh-cn_image_0000002821823733.gif?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=946F15C87D0DFA31FE4FF4016A5DA16BA602A5A01AF789F0FC5333CD69C1D764)

如需修改优化配置，进入**File > Settings** （macOS为****DevEco Studio > Preferences/Settings**** ）**> Editor > Code Style** ，选择开发语言（当前以ArkTS为例），在**Imports**标签页中，可选择在优化时是否需合并来自同一模块的import，是否需要对同一条import语句导入的元素进行排序，或对多条import语句按模块排序。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/fyhifPymQk2Lsy6tu81BhQ/zh-cn_image_0000002793023828.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=A85171AB4F0593981144C464B6145429A784BD047E2734786B1147D672EFD295)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/_1ZLoQDPRmiApuOVl9QFqg/zh-cn_image_0000002793023826.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1EF71859DD4C491AAE5B6543F9D8E032CE49E84BB3B3501ECDD986AD3C50C0C "单击放大")

2. 点击扫描结果中的代码地址，跳转到相应的代码编写位置；点击蓝色高亮的变更描述，跳转至版本说明文档中查看详情；修改完后可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/5-U79kYwTz6za1kMFzcjNQ/zh-cn_image_0000002821823771.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=28FCA8CEB1A472987BB75A31424756750BD5DC6E5A78AA7D0A98B372693933B7)图标，标注已修改。同时，可通过如下入口搜索或筛选API变更扫描结果、导出扫描结果数据等。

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/OGQ2JdCJS96faG6OZhKrEQ/zh-cn_image_0000002821823761.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D22A5C14D7407B00250029C7E8805165C81BD1219280E723C3E6341AEB2E088 "单击放大")

**使用DevEco Studio 6.0.0 Release以下版本，按以下步骤操作：**

1. 在菜单栏点击**Tools > API Change Assistant** ，编辑区下方的API Change Assistant页签中，支持按模块查看API变更情况，选择需要对比的SDK版本号范围，点击**Start Scan**开始扫描。

   > 说明
   >
   > API变更查询以选择的起始版本为基线，查询当前工程中所使用的API是否存在行为变更。如选择的SDK版本为5.0.0(12) Release 到 6.0.0(20) Release，查询的是5.0.1(13) Beta3到6.0.0(20) Release版本相比5.0.0(12) Release的API变更。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/79l1H7JnR9eRPC2Fq1qO7Q/zh-cn_image_0000002793023818.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA85DD7D1C884336266DFD61530EBAE2C0D5B2008049A1C89965BAD9801BFE22)

2. 点击Code Location中的代码地址，跳转到相应的代码编写位置；如需更多指导，可点击Guidance link中的链接，跳转至版本说明文档中查看详情。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/yy5E3-p9R825R6HPoH2jYQ/zh-cn_image_0000002821743743.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E5A749ACCEFD706EABFB81CC428210BB7D0A4EBC677601C05E259578D2F039A)

3. 点击**Export** ，选择API变更的存放位置后导出变更数据；点击**Scan Again** 可重新进行扫描。通过右侧**Settings**按钮，可以设置在扫描API时，可使用的最大堆内存的大小，默认值为3072MB，当工程代码量较大导致扫描缓慢时，可以调整该参数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/z1RQpTWPR4iXsdvPJJrubQ/zh-cn_image_0000002793023824.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=95D6490CB24CCF8FB1010507641010C2F7C8AEEDA7FD4C56389E1C0805C29906)

## 父/子类快速跳转

编辑器支持快速跳转至当前接口、类、方法、属性的子类/父类。点击代码编辑区域左侧的Gutter Icons（装订线图标）可以跳转到对应的父/子接口或类。如有多个继承关系，在弹窗的文件列表中选择需要查看的接口/类即可。

* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/lTgCol4TS02N8B2RvXNSLA/zh-cn_image_0000002821743745.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F7C746397ABD47100914DB8DC22A86B3FB14F53E908FC287FA152E9A5E2A600)Implemented：支持跳转到对应的实现类或子接口及其对应的属性/方法。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/KdpjcxXwR66dNAVcdEPh3A/zh-cn_image_0000002793023820.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=7757B86A734A87E51D2378EF660D5ABBC405984AF33B0383F21400BCC7B342DE)Implementing：支持跳转到对应的父接口或父接口的属性/方法。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/F0Nmol5wSx-O4I8v7D0-RA/zh-cn_image_0000002821823765.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=F851F18F77C5A8D1005DB67D6AAFBC3ED4E65D4E145DA358C02B380E9499A8AD)Overridden：支持跳转到对应的子类或子类的属性/方法。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/R-TTX19BSNa2-q-_yV-8aQ/zh-cn_image_0000002792863828.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E734A1E6D3D560B7958CBF1ABA780F49E544368E7E412140C3245F83C8161A0)Overriding：支持跳转到对应的父类或父类的属性/方法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/81MYmLqASAeSdE8fYwQWgw/zh-cn_image_0000002792863838.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=37AACCBA59230F7FBA1553FBDFB76ABC3252C3D3ECDEEBAEB786A2B5D51F8C69 "单击放大")

本功能默认开启，可以通过菜单栏进入**File > Settings** （macOS为****DevEco Studio > Preferences/Settings**** ）**> Editor > General > Gutter Icons**，通过勾选或取消勾选Implemented、Implementing、Overridden、Overriding四项可以开启或关闭该功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/VMWJbi-kTEe3Rq2AYevJ0A/zh-cn_image_0000002821823775.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=A97E9298D07C65CF78536B827007428CB3D7269D8283D14B772C84D37E9EE808)

## 查看接口/类的层次结构

编辑器支持查看当前接口/类父类或子类的层次结构。选中或将光标放置于类/接口名称处，使用**快捷键Ctrl+H** （macOS为**Control+H** ），或在菜单栏**Navigate** 页签下选择**Type Hierarchy**，在弹出的Hierarchy窗口中查看接口/类的继承关系结构。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/al4P-HxORgqT6bX-hNm6nw/zh-cn_image_0000002792863878.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=E498894D5A646659B07D6BD5A2FB5FF833758E3306BABEBA103902BA3EFBC2B5)

Hierarchy窗口按钮功能：

|图标|功能|
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/wmPumDgpR2OwBxuvol8q5Q/zh-cn_image_0000002792863860.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFC22392B869701A38542B66A2A8366EA55822777B26B83E58549B93E5F864C7 "单击放大")|显示所选类的父类和子类。 该功能不支持查看接口的继承关系。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/RvGcPtnzQTOO4p_cX3_gIg/zh-cn_image_0000002792863856.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=E52C16F58FD2A1F3A828E25480C57247AB9205FFFFFCFB4FE3A1FF61777B7FED "单击放大")|显示当前类/接口的父类。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/y34dNlWxS6W6mq6TLH3R1g/zh-cn_image_0000002821743757.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9E5596BAC7F4625715F848DE7D48391970429B1CFB100B4AA88C7D345A85C69 "单击放大")|显示当前类/接口的子类。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/CYAb0Tj8QmaexBQLUVU9aQ/zh-cn_image_0000002792863868.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=42DEA74DF733EAD9CB209795C30316025DCFF79F33B760FCB40AFD46E10108E3 "单击放大")|按字母顺序对继承关系结构树中的所有同级元素进行排序。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/Pry9QGf2RTSyBbTHIPM2iQ/zh-cn_image_0000002821823751.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=45B87055A99CCF0AF25A38B32A4FC5DB4F00E19C8E715E1A1307A08D9E1CEF77 "单击放大")|更新所有的类/接口的继承关系结构。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/RlXCQFlfTx-TC489tRrCmA/zh-cn_image_0000002821743735.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=A845247EFFBF31DD1F25D585CA3CEC62BAB7304D052B772D220CD56A5CB04114 "单击放大")|默认双击结构树中类/接口名称时，编辑窗口将跳转至所选类/接口所在的代码位置。勾选该选项后，单击结构树中类/接口名称，即可跳转访问。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/j16kM-ROR4qeBTpJo0vcsg/zh-cn_image_0000002821743759.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C881BB5F67A0025B4C9D3FBB79FC9ADA50B6AA2F2C5163BF1B5F05424E36F2E "单击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/3UZj90b-SIOFHQ0HHZnPGA/zh-cn_image_0000002793023812.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFFCB9791DDEBE80BAA1EB5B58E9DF4C283E4E194ACD5D629EC7F58516210345 "单击放大")|展开/折叠继承关系结构。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/beNoOdmtQ_2iBYy2YAvzWQ/zh-cn_image_0000002793023836.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E4626A04D46A531D3CBBAB7BF40746B21B9E521F0487EB9E93F8ACE92779332 "单击放大")|锁定当前Hierarchy窗口显示于编辑窗口上。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/8KAvdhlXT3yFSfARXrBo7w/zh-cn_image_0000002793023792.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=052AE5447F97C32A4ED924F2EFAE102E810985A0EE7EF18D37BB84BC5825BD1F "单击放大")|将类/接口的继承关系结构导出到文本文件中。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/EvzIhye6T5-Ic8Dn9bEfqQ/zh-cn_image_0000002793023822.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=1903548A7A2D44B0408A2D9C23660564E34975F3D56275BB53BBC75828D36B34 "单击放大")|关闭工具窗口。|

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/owklsx3ASk2hacg14rxqBQ/zh-cn_image_0000002793023788.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=99F5E253F1C7E4C66B17CCAC61BEA34C6BECE3F967585DB840A08F087C8BE647)

State Variables窗口按钮功能：

|图标|功能|
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/TJhS1cdeS0aE3g-yg65XHg/zh-cn_image_0000002792863830.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=79D387245620F4482FB5B525A3874C3D084F55C486A70F363B41B4DDE02EDE98 "单击放大")|更新所有的状态变量关系。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/QXdtGFFITiadbj_lf02YeQ/zh-cn_image_0000002821743763.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E6FC36F1B21AC444009B2F8248F88C7898A950D18EB7C5296F5BEA43BDB7497 "单击放大")|移动到上一个节点。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/ET04KZXwRnuYdJz8aO-YAw/zh-cn_image_0000002792863876.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=96A394E4F0BD3E0E6F470051FDA24D20177F7E1A5824D505720A589FD3DA20C9 "单击放大")|移动到下一个节点。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/CcaNEfG8RayGe99HzpOY7g/zh-cn_image_0000002821823773.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F6132DB97C7A8802C8BE50335A1853C6D9DDD1260A235F772E15D988344F954 "单击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/cwTUKDwpSa2gxvon5yBowA/zh-cn_image_0000002821743775.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=401A81467E534CFD13C215E5586651FE8186E54C4B32A31236200054B22EAD3D "单击放大")|展开/折叠状态变量关系。|

## 添加嵌入提示

从DevEco Studio 6.0.0 Beta2 版本开始，在编辑时启用Inlay Hints嵌入提示功能，可以提供有关参数名称、类型等代码说明信息，提升代码可读性。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/qv3lBRgnTtC01TcHH_MwyQ/zh-cn_image_0000002821823757.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=635BC0DAE5347C6BECDAFB2362B1342F29A3FEA81DDA5117DE1030E9F9C2254F)

进入**File > Settings** （macOS为**DevEco Studio > Preferences** **/Settings** ）**> Editor >** **Inlay Hints** ，配置勾选希望展示的变量名称、属性、参数、返回值类型，点击**OK**后生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/f973UGeBRDiyjRqHQqogPw/zh-cn_image_0000002792863844.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=56F45E0C2C42C1BD162E6F50B3B9696B4A2CA1C2B8FCDD87DAE95B5613EE25C5)

## Copy Reference

从DevEco Studio 6.0.0 Beta2 版本开始，在编辑页面选中代码行或类、方法、参数、变量等名称，右键选择**Copy / Paste Special > Copy Reference** ，将自动复制定义处的地址。复制成功的地址可以在双击**Shift**弹出的搜索框中进行搜索，帮助开发者快速找到该接口的定义位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/JhdG0WEhRPahEa_8bVlx5A/zh-cn_image_0000002821743779.gif?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1E980F9ED41F6103F9B84A520EEB73834DB8443BF786B6BEEB05796886A4606)

