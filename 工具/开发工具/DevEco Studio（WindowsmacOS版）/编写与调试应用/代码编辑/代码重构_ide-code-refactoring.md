# 代码重构

## ArkTS/TS代码重构

### Refactor-Extract代码提取

在编辑器中支持将函数内、类方法内等区域代码块或表达式，提取为新方法/函数（Method）、常量（Constant）、接口（Interface）、变量（Variable）或类型别名（Type Alias）。准确便捷的将所选区域代码从当前作用域内进行提取，提升编码效率。选中所需要提取的代码块，右键单击**Refactor**，选择需要提取的类型。
> 说明
>
> Refactor-Extract代码提取为类型别名（Type Alias）能力仅TS语言支持。

方法/函数（Method）支持选中代码块或完整语句进行提取：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/2V8zIoYpRtGLpRB6avQiBA/zh-cn_image_0000002810591780.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0F95814415E23A6744F89ACD17E41ADC8C1873AACEF6CA129C7CFD434AE5941 "单击放大")

在ArkTS语言中，支持将组件调用代码块提取为@Builder装饰器装饰的方法，组件属性调用表达式可提取为@Styles或@Extend装饰器装饰的方法。

**使用方式** ：选中需要提取的组件或属性，右键单击**Refactor** ，选择**Extract Method...**，组件私有属性可提取为@Extend装饰的方法，通用属性可提取为@Styles或@Extend装饰的方法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/FHJumjvJTKS--DLbrsru0g/zh-cn_image_0000002838711721.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=41C92595045B1AC70023A04BBE02BEE959DD42FCF13EAC07AD9DB5311A74C4A8 "单击放大")

常量（Constant）支持选中单行表达式进行提取：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/MXNwZ-gHT96MkqTy4FB8ug/zh-cn_image_0000002838711715.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B79807EB5B15F52B42D52A88FE274703868FD5BAAB1A55AA11402EA34A4FE10 "单击放大")

接口（Interface）支持选中对象自变量进行提取：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/ykBBj_uSSpi12N8lKc5EDg/zh-cn_image_0000002810431782.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=64F70B046D58B568219744D8EB0445E7C9D5E78C235228E6884EE6BE40F6A36C "单击放大")

支持选中表达式提取为变量（Variable）：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/cDbqmGhZTkmwehdiM35kJw/zh-cn_image_0000002810591784.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=B52F96AD196CB86F4718F68B8B9027CD8821C4B676DF8E155B162D26DF84ADF1 "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/ETk1AMgBSXKgnjxJq_5gPg/zh-cn_image_0000002838711719.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E48453F72F24C32965579D38B93C52B31CB8C8A526A59ACAF4A20DCD5D04064)

代码编辑支持筛选并过滤不需要rename的引用位置。在**Rename...** 弹窗中点击**Preview** ，在弹出预览窗口中，用户选中无需Rename的选项，单击右键菜单**Exclude** **/Remove** 进行过滤/删除，完成筛选后点击左下角**Refactor**，重新执行Rename操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/851YjmjoSmWvkse5sGIXKw/zh-cn_image_0000002838711717.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C5BF2AECC2506468C3077D5629E4BA46A16B7D1CD8161AF0C6C5C8DEC686FE0)
> 说明
>
> 若ArkTS文件中存在C++接口调用，使用Rename进行重命名时，C++文件中涉及的函数名也会被重命名。

### Move File

在文件中单击右键，选择**Refactor > Move File...** ，在弹窗中输入或点击**...** 选择指定的目录，点击**Refactor** ，可将当前文件移动至该目录下。勾选**Search for references** ，可查找并更新工程中对该文件的引用；勾选**Open in editor**，可在编辑器中查看移动的文件。

从26.0.0版本开始，针对跨模块移动文件场景优化了移动符号的导入方式，移入、移出模块时Index.ets会适配改动。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/HGQOU3QBRD-E-xZb_2bFCA/zh-cn_image_0000002810591790.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=14CB95554A3D1EC9167681791B2B9D44D275E994C02FD45689C4AE5405E4BCB0)

### Safe Delete

编辑器支持Safe Delete功能，帮助您安全地删除代码中的标识符对象（变量、函数或类等）或删除指定文件。在删除前，编辑器将先在代码中搜索对该对象的引用，如果存在引用，编辑器将提示您进行必要的检查和调整。

**使用方式** ：在编辑器内选中需要删除的标识符对象或在工程目录选择待删除的文件，右键单击**Refactor** ，选择**Safe Delete** ，单击**OK** 将自动检查当前对象在代码中被引用的情况，点击**Open in Find Window** 可查看具体使用的代码内容，点击**Refactor** **Anyway**将直接删除该对象的定义。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/qgl475G3Smm9dCpF8ueTTQ/zh-cn_image_0000002838591695.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=452976478066673E68121B0A27751747BEEA36F4649FEF0DB2BDD60916BA7C7A)

## C++代码重构

编辑器提供C++代码重构能力，当前支持展开宏、交换if分支、移动函数体到声明处等使用场景下的重构能力，提升开发效率。

### 展开宏

支持在当前宏引用处展开宏。将光标移动至需要展开的宏，右键单击**Refactor** ，选择**Inline**，展开此处引用的宏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/y6-9Cv8xSauyJGAmzDex2w/zh-cn_image_0000002838591697.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DDFC45ABE541C08A30BEF115F031094C916E0D3F4196827FEEC2FCF7F145835)

### 交换if分支

编辑器支持在选中if-else完整代码块的情况下，实现对if-else代码块的位置交换，并对条件取反。

**约束与限制**

* 需要重构的代码块必须为完整的if-else代码结构，{}不能省略；
* if-else中的statement包含嵌套if-else语句时，只反转最外层的if-else语句。对于if() -else if()-else() 结构，仅支持对最后一层if-else结构进行交换；
* 不支持赋值语句的判断条件取反。

**使用方式**

编辑器内选择需要转换的代码区域，右键单击**Refactor** ，选择**Swap If Branches**，对原有if条件取反，并交换if-else原代码块顺序。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/z3AvUG3BTNqcKlt-mu_Lkw/zh-cn_image_0000002838711709.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CF8075E7494FB26BE216C5C7BCEB3E31A7DEED54B4C5A2FD47C6B71E63B9E90 "单击放大")

### 移动函数体到声明处

编辑器支持将函数体从源文件移动到头文件中，提高代码可读性。编辑器内选中函数名，右键单击**Refactor** ，选择**Move to Declaration**，源文件中的函数实现将移动至头文件中。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/wx0N8ihMSQKABWBC2WH2ng/zh-cn_image_0000002838591709.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A4321EC500F4D125FD57573DEA4218117576A8FA28B510FA32A5452419E3DC8)

### 移动函数体到实现处

在编辑器内将光标放在或选中函数名，右键单击**Refactor** ，选择**Move to Implementation**，选择移动到的文件，将函数定义移动到该文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/NabIiQquQneasN0Q2O9dJA/zh-cn_image_0000002810591786.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=1660FE897B68374D1A76B8FF3C6F5B5EF7D658AF71E7EF8E64758AEACADA61AC)

### 将语句转为原始字符串

编辑器提供重构能力，支持将带有 \n, \t, \", \\, \'五类转义字符的字符串转换为原始字符串。当前仅支持标准字符串，不支持 u8""等其他字符串。

在编辑器内选择字符串代码区域，右键单击**Refactor** ，选择**Convert To Raw String**，将语句转换为原始字符串。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/8Xd0NGDHR--6PYSPDuEdug/zh-cn_image_0000002810431780.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=54C3E3DE9C697AE47BC4B4DEEBBEE42DE772F0154B0FF4A67BF5101360AC0D7F "单击放大")

### 定义构造函数

编辑器提供重构能力，支持为类的成员变量生成默认的构造函数。

**规格限制**

1. 不支持未初始化成员变量的类
2. 不支持在（class标识符，类名，大括号）以外的位置触发
3. 不支持类已存在有入参的构造函数

**使用方法：** 在类的定义的类名处，右键单击**Generate** **...** ，选择**Constructor** ，在弹框中点击**Define**，为成员变量定义一个构造函数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/esdren08Sc21pYwjRFNS7w/zh-cn_image_0000002838711713.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=6306A080527C1CEC07846A5965F2A52150E7CCA063C9BB20ADF143453CF6583D)

### 提取表达式到变量

在编辑器内，选中需要提取的表达式范围，右键单击**Refactor** ，选择**Extract Variable**，支持提取表达式到变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/NRNMAB5ASVeu6HAkQ2zWNg/zh-cn_image_0000002810591788.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CF672101C0C413C133D91A63A41DBAEB41D5F0DDBD415BCA11B307DD0245657 "单击放大")

### 移除namespace

光标停留在需要移除的namespace处，右键单击**Refactor** ，选择**Remove Using Namespace**进行移除，可以避免命名冲突，提高代码可读性。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/-ZRaWMe-TpGKsKt6bT9sXw/zh-cn_image_0000002810591776.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5E7ADCA141F0795DBCA5A844EBB8AE90F4257B82DB0034CDA535170813B423D)

### 添加using声明

编辑器内，光标停留在需要添加using声明处，右键单击**Refactor** ，选择**Add Using**完成使用using定义类型别名。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/DvX_vn7rQR2DQScj7nJLPA/zh-cn_image_0000002810591782.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=91CF73A15EB7CDB356A1FCB1737D13E5D4430D3B911CF990F809FB5A9692D710)

### auto自动展开

在auto关键字处右键单击**Refactor** ，选择**Expand Auto Type**，可以使用推断类型替换auto类型。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/Rt7_08vPSJKNPCMI1i_6YA/zh-cn_image_0000002838711723.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EB334566532EB87789662575FB95CCDACAC7381AA6127E893610DB9F8AD8A89)

### 声明隐式成员

编辑器支持在类中声明隐式复制/移动成员。光标停留在需要生成的类处，右键单击**Generate** ..., 选择**Copy/Move Members**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/jq_S-k9gQGekcySQ6yJHuQ/zh-cn_image_0000002810431786.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=193CB6E85AA93F1BAB8AC92BD6E4512817011826B7BC0C1F4167884B37941C5D)

