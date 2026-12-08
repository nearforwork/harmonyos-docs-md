# 代码重构

## ArkTS/TS代码重构

### Refactor-Extract代码提取

在编辑器中支持将函数内、类方法内等区域代码块或表达式，提取为新方法/函数（Method）、常量（Constant）、接口（Interface）、变量（Variable）或类型别名（Type Alias）。准确便捷的将所选区域代码从当前作用域内进行提取，提升编码效率。选中所需要提取的代码块，右键单击**Refactor**，选择需要提取的类型。
> 说明
>
> Refactor-Extract代码提取为类型别名（Type Alias）能力仅TS语言支持。

方法/函数（Method）支持选中代码块或完整语句进行提取：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/O5Wwyt53RqabrGguOrPbVA/zh-cn_image_0000002792864024.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD047635DDF8E1E0DC3E052AC68BB1FAED153CD2D1A95D8AD521261CB166557B "单击放大")

在ArkTS语言中，支持将组件调用代码块提取为@Builder装饰器装饰的方法，组件属性调用表达式可提取为@Styles或@Extend装饰器装饰的方法。

**使用方式** ：选中需要提取的组件或属性，右键单击**Refactor** ，选择**Extract Method...**，组件私有属性可提取为@Extend装饰的方法，通用属性可提取为@Styles或@Extend装饰的方法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/2-Tw-hCVSEGGSjHOIOL6qQ/zh-cn_image_0000002821743933.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=B269E84D222315F480353DF0E8F27671664ABDC1638D69C4BF65774B8BAB8851 "单击放大")

常量（Constant）支持选中单行表达式进行提取：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/Pus124uCQ52P72twNcFSKA/zh-cn_image_0000002821823931.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BA2CD1AF1F15AA261934C61C1B34AAAE99E9C7408684C56D4224091721320F6 "单击放大")

接口（Interface）支持选中对象自变量进行提取：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/1UWIPC_BTmCvjZBpn7pNWw/zh-cn_image_0000002821743931.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=84FE08E69724684F3D67D0CB34B1DE0553B18E22FD11318399FB77C9587B4C6A "单击放大")

支持选中表达式提取为变量（Variable）：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/3u0d5caxTj2uH2Qbm4Fuig/zh-cn_image_0000002821823927.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=326D767A1321BF39BEB08D7BB44C7620C8C912CDE956358AD30AB22BF0E62830 "单击放大")

### Refactor-Convert代码转换

编辑器内提供Convert重构能力，支持Convert between named imports and namespace imports等高频转换操作，辅助开发者高效重构代码，提升代码质量。

|功能|说明|使用方法|支持转换的源码类型|
|:----------------------------------------|:--------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------|
|Convert to class|将JS源码中的function转换为符合ES6标准的类|点击或选中function名，右键单击**Refactor** > **Convert** ，或使用快捷键**Ctrl+Alt+Shift+R** （macOS为**Option+Shift+Command+R**），在弹窗中选择转换的方式。 > 说明 > 若当前工程中已引用该方法，执行Convert to class后，在Find Usages中可查看引用的具体位置，点击**Do Refactor**可忽略冲突并执行转换；也可以逐条修改引用位置的代码后，重新执行上述操作。|JS|
|Convert to anonymous function|将箭头函数转换为匿名函数|选中箭头函数赋值变量，右键单击**Refactor** > **Convert** ，或使用快捷键**Ctrl+Alt+Shift+R** （macOS为**Option+Shift+Command+R**），在弹窗中选择转换的方式。|JS/TS|
|Convert to named function|将箭头函数转换为普通函数|选中箭头函数赋值变量，右键单击**Refactor** > **Convert** ，或使用快捷键**Ctrl+Alt+Shift+R** （macOS为**Option+Shift+Command+R**），在弹窗中选择转换的方式。|JS/TS/ArkTS|
|Convert to arrow function|将匿名函数转换为箭头函数|选中匿名函数赋值变量，右键单击**Refactor** > **Convert** ，或使用快捷键**Ctrl+Alt+Shift+R** （macOS为**Option+Shift+Command+R**），在弹窗中选择转换的方式。|JS/TS/ArkTS|
|Convert default export to named export|支持named export和default export相互转换|完整选中export default语句，右键单击**Refactor** > **Convert** ，或使用快捷键**Ctrl+Alt+Shift+R** （macOS为**Option+Shift+Command+R**），在弹窗中选择转换的方式。|JS/TS/ArkTS|
|Convert named export to default export|支持named export和default export相互转换|完整选中export语句，右键单击**Refactor** > **Convert** ，或使用快捷键**Ctrl+Alt+Shift+R** （macOS为**Option+Shift+Command+R**），在弹窗中选择转换的方式。|JS/TS/ArkTS|
|Convert named imports to namespace import|支持在命名import和命名空间import形态间转换|完整选中import语句，右键单击**Refactor** > **Convert** ，或使用快捷键**Ctrl+Alt+Shift+R** （macOS为**Option+Shift+Command+R**），在弹窗中选择转换的方式。|JS/TS/ArkTS|
|Convert namespace import to named imports|支持在命名import和命名空间import形态间转换|完整选中命名空间import语句，右键单击**Refactor** > **Convert** ，或使用快捷键**Ctrl+Alt+Shift+R** （macOS为**Option+Shift+Command+R**），在弹窗中选择转换的方式。|JS/TS/ArkTS|
|Convert to template string|将字符串转换为模板字面量|选中字符串或完整表达式，右键单击**Refactor** > **Convert** ，或使用快捷键**Ctrl+Alt+Shift+R** （macOS为**Option+Shift+Command+R**），在弹窗中选择转换的方式。|JS/TS/ArkTS|
|Convert to optional chain expression|将判空逻辑转换为可选链式调用|选中连续判空表达式，右键单击**Refactor** > **Convert** ，或使用快捷键**Ctrl+Alt+Shift+R** （macOS为**Option+Shift+Command+R**），在弹窗中选择转换的方式。|JS/TS/ArkTS|
[**表1**Refactor-Convert功能支持清单]

### Refactor-Rename代码重命名

代码编辑支持Rename功能，可以快速更改变量、方法、对象属性等相关标识符及文件、模块的名称，并同步到整个工程中对其进行引用的位置。

**使用方式** ：选中需要重新命名的标识符（变量、类、接口、自定义组件等），右键单击**Refactor** ，选择**Rename...** （或使用**快捷键Shift+F6** ），在弹框中输入新的标识符名称，并在**Scope** 中选择替换的范围，点击**Refactor**完成重新命名。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/7xKHLG9VRoKYqeMjsn01Vw/zh-cn_image_0000002821823929.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=261024A852EFFC1B7B488CDC3A94003097FED0DD5187D3870BCC5F3C1E38E9A2)

代码编辑支持筛选并过滤不需要rename的引用位置。在**Rename...** 弹窗中点击**Preview** ，在弹出预览窗口中，用户选中无需Rename的选项，单击右键菜单**Exclude** **/Remove** 进行过滤/删除，完成筛选后点击左下角**Refactor**，重新执行Rename操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/07Jl8HAWRnqk9_-BdVy7Cw/zh-cn_image_0000002821743929.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E550E710A57C73EFD0E0E50D542373A4126AF9CB5BDAF4829F6C81B76F5CAD1)
> 说明
>
> 若ArkTS文件中存在C++接口调用，使用Rename进行重命名时，C++文件中涉及的函数名也会被重命名。

### Move File

在文件中单击右键，选择**Refactor > Move File...** ，在弹窗中输入或点击**...** 选择指定的目录，点击**Refactor** ，可将当前文件移动至该目录下。勾选**Search for references** ，可查找并更新工程中对该文件的引用；勾选**Open in editor**，可在编辑器中查看移动的文件。

从26.0.0版本开始，针对跨模块移动文件场景优化了移动符号的导入方式，移入、移出模块时Index.ets会适配改动。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/n_81ardjRCqTyP-4iDb32A/zh-cn_image_0000002793023988.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA79709732D6913AFCFE88249EA06615E804996478A05C634C1B711212DB93EB)

### Safe Delete

编辑器支持Safe Delete功能，帮助您安全地删除代码中的标识符对象（变量、函数或类等）或删除指定文件。在删除前，编辑器将先在代码中搜索对该对象的引用，如果存在引用，编辑器将提示您进行必要的检查和调整。

**使用方式** ：在编辑器内选中需要删除的标识符对象或在工程目录选择待删除的文件，右键单击**Refactor** ，选择**Safe Delete** ，单击**OK** 将自动检查当前对象在代码中被引用的情况，点击**Open in Find Window** 可查看具体使用的代码内容，点击**Refactor** **Anyway**将直接删除该对象的定义。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/DZAjF6vdRxapD16InSkTQg/zh-cn_image_0000002793023986.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E4DF1FF66103E98C7FFB15BB9F93B79C85099D5008D4ECF791CBE19C63B895D)

## C++代码重构

编辑器提供C++代码重构能力，当前支持展开宏、交换if分支、移动函数体到声明处等使用场景下的重构能力，提升开发效率。

### 展开宏

支持在当前宏引用处展开宏。将光标移动至需要展开的宏，右键单击**Refactor** ，选择**Inline**，展开此处引用的宏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/Xk8xZmg5QnSyFBDDaDdLhg/zh-cn_image_0000002793023982.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B6BF9377AA9827BADF637AA26323B4D6232DFADA8141A4197F5B8D97ECC4528)

### 交换if分支

编辑器支持在选中if-else完整代码块的情况下，实现对if-else代码块的位置交换，并对条件取反。

**约束与限制**

* 需要重构的代码块必须为完整的if-else代码结构，{}不能省略；
* if-else中的statement包含嵌套if-else语句时，只反转最外层的if-else语句。对于if() -else if()-else() 结构，仅支持对最后一层if-else结构进行交换；
* 不支持赋值语句的判断条件取反。

**使用方式**

编辑器内选择需要转换的代码区域，右键单击**Refactor** ，选择**Swap If Branches**，对原有if条件取反，并交换if-else原代码块顺序。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/ByezsD0ySFKLhNvmirVVfg/zh-cn_image_0000002792864026.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=26D10F6AA0C88A406DD636E01B0C5D601380BA3D47EEE0E76AA0A86121E9345A "单击放大")

### 移动函数体到声明处

编辑器支持将函数体从源文件移动到头文件中，提高代码可读性。编辑器内选中函数名，右键单击**Refactor** ，选择**Move to Declaration**，源文件中的函数实现将移动至头文件中。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/ScJsD-WUQju9YJ4dT3p-3g/zh-cn_image_0000002821743927.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=78A5691A34ADBA6604CC3F54CAA8D7ECE56461B0278714459B74FCF80D58CC0F)

### 移动函数体到实现处

在编辑器内将光标放在或选中函数名，右键单击**Refactor** ，选择**Move to Implementation**，选择移动到的文件，将函数定义移动到该文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/rcw6dxHgT2GaS0KxxfdZPA/zh-cn_image_0000002821823935.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=08B310F0EC8A921F51A93DF23BE3F27804624C9749CE5A4A708C71DEAE5303DD)

### 将语句转为原始字符串

编辑器提供重构能力，支持将带有 \n, \t, \", \\, \'五类转义字符的字符串转换为原始字符串。当前仅支持标准字符串，不支持 u8""等其他字符串。

在编辑器内选择字符串代码区域，右键单击**Refactor** ，选择**Convert To Raw String**，将语句转换为原始字符串。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/skfRhTEQSLi2zJlhS2hNLQ/zh-cn_image_0000002792864028.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=916580803567C6590072639011A38FD2487B8AEC87751C0A7A91588A231C66BB "单击放大")

### 定义构造函数

编辑器提供重构能力，支持为类的成员变量生成默认的构造函数。

**规格限制**

1. 不支持未初始化成员变量的类
2. 不支持在（class标识符，类名，大括号）以外的位置触发
3. 不支持类已存在有入参的构造函数

**使用方法：** 在类的定义的类名处，右键单击**Generate** **...** ，选择**Constructor** ，在弹框中点击**Define**，为成员变量定义一个构造函数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/lUIjpB54Tp2L0K8G7ku-NQ/zh-cn_image_0000002792864022.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=56A460EA98C2F3795B1F65A3F6CAC6AC8922076E8BDB7F5E59C1C538BF2B25EE)

### 提取表达式到变量

在编辑器内，选中需要提取的表达式范围，右键单击**Refactor** ，选择**Extract Variable**，支持提取表达式到变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/usnv2DI4TmKycQ9E3k-MEQ/zh-cn_image_0000002792864020.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=91CE0469915722ECC0073639EEDDCD6F3C91989646623466C68A6099C9076F4B "单击放大")

### 移除namespace

光标停留在需要移除的namespace处，右键单击**Refactor** ，选择**Remove Using Namespace**进行移除，可以避免命名冲突，提高代码可读性。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/DPOZb99lTxmL2DE6qfH2nw/zh-cn_image_0000002793023984.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=38E656A7F53EB1CEA0CAB04090BACC5FBE63C8FD892E40686B491DF28B5E715C)

### 添加using声明

编辑器内，光标停留在需要添加using声明处，右键单击**Refactor** ，选择**Add Using**完成使用using定义类型别名。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/siRSaJgnQxGC4o86Cb5ATw/zh-cn_image_0000002821823933.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA1D943FBC69AE76144A39F6DFC2A9AA24F686FA1B8838FAF00E4B6E5F21A682)

### auto自动展开

在auto关键字处右键单击**Refactor** ，选择**Expand Auto Type**，可以使用推断类型替换auto类型。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/MBYdt04OTzebpnd5N-0DWw/zh-cn_image_0000002821743925.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=64694E3C2E4F0367B4E51DA349FBA604B69C953CBF83AA4BC94B70E3DA4182E8)

### 声明隐式成员

编辑器支持在类中声明隐式复制/移动成员。光标停留在需要生成的类处，右键单击**Generate** ..., 选择**Copy/Move Members**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/HmIhg-8tSGS89oA1zXWVYw/zh-cn_image_0000002793023990.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8541C4BEDFE3AABF6E529B92B4F6B499992946A223496B79DDA4C5A5D2BB789)

