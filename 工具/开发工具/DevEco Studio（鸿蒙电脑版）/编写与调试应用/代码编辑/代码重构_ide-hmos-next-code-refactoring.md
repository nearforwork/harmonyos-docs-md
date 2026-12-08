# 代码重构

## ArkTS/TS代码重构

### 安全删除

编辑器支持安全删除功能，帮助开发者安全地删除代码中的标识符对象（变量、函数或类等）或删除指定文件。在删除前，编辑器会先在代码中搜索对该对象的引用，如果存在引用，编辑器将提示开发者进行必要的检查和调整。

**使用方式：** 在编辑器内选中需要删除的标识符对象，右键单击**重构** ，选择**安全删除** ，单击**确认** 后将自动检查当前对象在代码中被引用的情况，点击**查看引用** 可查看具体使用的代码内容，点击**删除**将直接删除该对象的定义。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/LAsl02MhTMe0PjoZOfJJwQ/zh-cn_image_0000002798591280.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F851A71610065D066720C31B376F718159FD6FF3E1CE5EDDB113D259BAAAA09)

### 代码重命名

代码编辑支持重命名功能，可以快速更改变量、函数、类、类成员等相关标识符及文件、文件夹的名称，并同步到整个工程中对其进行引用的位置。

**使用方式：** 选中需要重新命名的标识符（变量、类、接口、函数等），右键单击**重构 > 重命名** （或快捷键**Shift+F6** ），在弹框中输入新的标识符名称，点击**重命名**完成变量重命名。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/KKo5DROeT7yUbTfZciiznQ/zh-cn_image_0000002827191127.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7E69ED6AC247A5B92C81C684A663C3AE244BCF00C6CF7F184A7EFC7C7B7ADAF)

代码重命名支持预览功能。在**重命名** 弹窗中点击**预览**，编辑器左侧的预览列表中查看变量被引用的位置。
> 说明
>
> 若ArkTS文件中存在C++接口调用，使用Rename进行重命名时，C++文件中涉及的函数名也会被重命名。

### 代码提取

在编辑器中支持将函数内、类方法内等区域代码块或表达式，提取为新变量（Variable）、方法/函数（Method）、常量（Constant）、接口（Interface）、变量（Variable）或类型别名（Type Alias）。准确便捷地将所选区域代码从当前作用域内进行提取，提升编码效率。选中所需要提取的代码块，右键单击**重构**，选择需要提取的类型。

* 将选中的表达式提取为变量（Variable）。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/tveniqdCRWuhpWYCLJefYg/zh-cn_image_0000002798591288.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=A499A824EC36500C579CC8B7D7129000F2D38A80E7A7F221EC52ABF37176DF40)

* 将选中的单行表达式提取为常量（Constant）。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/ClWS8AEcSo6G8WYT1WAWDA/zh-cn_image_0000002827031169.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A8B6FE14678B19768C4756D79DC8DDA9237F17CD966539DE0915838F55734E5)

* 将选中颜色、字体、间距和图标提取为资源（Resource）。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/Yurv--lVQP67jj7CHP0gbw/zh-cn_image_0000002827031171.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=D72C18A5E44879B21DD981AC89D86494FE002275104B9585B4B65C4A18256D26)

* 将选中的代码块或完整语句提取为方法/函数（Method）。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/fyWFD-ABQ5OLyXLYhFAL3Q/zh-cn_image_0000002798591286.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBD8F840F9C3434C91CAAA3D9A3E2D388A1C1FA1FF66CE6E31BE0E3EE736F0D0)

  在ArkTS语言中，也支持将组件调用代码块提取为@Builder装饰器装饰方法，组件属性调用表达式则可提取为@Styles或@Extend装饰器装饰方法。选中需要提取的组件或属性，右键单击**重构** ，选择**提取函数**，组件私有属性可提取为@Extend装饰的方法，通用属性可提取为@Styles或@Extend装饰的方法。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/WkZzPLwTSTi0xVnrNBGK8Q/zh-cn_image_0000002798591282.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=697F31254D7BE76A23169D62071B106AA83345D9A2AB31C37301E06DE64D6C8F)
* 将选中的对象自变量提取为接口（Interface）。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/9RegXfsDRVibt6iBGprNZQ/zh-cn_image_0000002798591284.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=7676F98D05A036B7EF3932FD120581CD15E2FD6CB0F6413FD03CFE3EAD7A4415)

### 代码转换

编辑器内提供Convert重构能力，支持Convert between named imports and namespace imports等高频转换操作，辅助开发者高效重构代码，提升代码质量。

|功能|说明|使用方法|支持转换的源码类型|
|:----------------------------------------|:--------------------------------|:------------------------------------------------|:----------|
|Convert to class|将JS源码中的function转换为符合ES6标准的类|点击或选中function名，右键单击**重构> 转换**，在弹窗中选择转换的方式。|JS|
|Convert to anonymous function|将箭头函数转换为匿名函数|选中箭头函数赋值变量，右键单击**重构> 转换**，在弹窗中选择转换的方式。|JS/TS|
|Convert to named function|将箭头函数转换为普通函数|选中箭头函数赋值变量，右键单击**重构> 转换**，在弹窗中选择转换的方式。|JS/TS/ArkTS|
|Convert to arrow function|将匿名函数转换为箭头函数|选中匿名函数赋值变量，右键单击**重构 > 转换**，在弹窗中选择转换的方式。|JS/TS/ArkTS|
|Convert default export to named export|支持named export和default export相互转换|完整选中export default语句，右键单击**重构 > 转换**，在弹窗中选择转换的方式。|JS/TS/ArkTS|
|Convert named export to default export|支持named export和default export相互转换|完整选中export语句，右键单击**重构 > 转换**，在弹窗中选择转换的方式。|JS/TS/ArkTS|
|Convert named imports to namespace import|支持在命名import和命名空间import形态间转换|完整选中import语句，右键单击**重构 > 转换**，在弹窗中选择转换的方式。|JS/TS/ArkTS|
|Convert namespace import to named imports|支持在命名import和命名空间import形态间转换|完整选中命名空间import语句，右键单击**重构 > 转换**，在弹窗中选择转换的方式。|JS/TS/ArkTS|
|Convert to template string|将字符串转换为模板字面量|选中字符串或完整表达式，右键单击**重构 > 转换**，在弹窗中选择转换的方式。|JS/TS/ArkTS|
|Convert to optional chain expression|将判空逻辑转换为可选链式调用|选中连续判空表达式，右键单击**重构 > 转换**，在弹窗中选择转换的方式。|JS/TS/ArkTS|
[**表1**Refactor-Convert功能支持清单]

## C++代码重构

编辑器提供C++代码重构能力，当前支持交换if分支、添加using声明等使用场景下的重构能力，提升开发效率。

### 交换if分支

编辑器支持在选中if-else完整代码块的情况下，实现对if-else代码块的位置交换，并对条件取反。

**使用约束**

* 需要重构的代码块必须为完整的if-else代码结构，{}不能省略；
* if-else中的statement包含嵌套if-else语句时，只反转最外层的if-else语句。对于if() -else if()-else() 结构，仅支持对最后一层if-else结构进行交换；
* 不支持赋值语句的判断条件取反。

**使用方式**

编辑器内选择需要转换的代码区域，右键单击**重构** > **代码操作** ，选择**Swap if branches**，对原有if条件取反，并交换if-else原代码块顺序。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/YTVwGQ9-SeyzZELU5N1TDA/zh-cn_image_0000002827031177.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=9603A59D37A93BFEFDFBA2717AC08D7C2666136692EF8723FB7754D32A2A8123)

### 将语句转为原始字符串

编辑器提供重构能力，支持将带有 \n, \t, \", \\, \'五类转义字符的字符串转换为原始字符串。当前仅支持标准字符串，不支持 u8""等其他字符串。

在编辑器内选择字符串代码区域，右键单击**重构 > 代码操作** ，选择**Convert to raw string**，将语句转换为原始字符串。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/2eY2_xq0TaKoqYbUa57IEg/zh-cn_image_0000002798751202.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7168E308513D684506699423A5B8109B17951FC08298E19B20AC7267709E064)

### 定义构造函数

编辑器提供重构能力，支持为类的成员变量生成默认的构造函数。

**规格限制**

1. 不支持未初始化成员变量的类
2. 不支持在（class标识符，类名，大括号）以外的位置触发
3. 不支持类已存在有入参的构造函数

**使用方法：** 在类的定义的类名处，右键单击**重构** > **代码操作** ，选择**Define constructor**，为成员变量定义一个构造函数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/iDTYcxwXSMmQQi7_rXiLwA/zh-cn_image_0000002827191131.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=B143A1974EA384A16B4DE56F4439C82B64F02564C204F6660FDBD254BF25677C)

### 提取表达式到变量

在编辑器内，选中需要提取的表达式范围，右键单击**重构 > 代码操作** ，选择**Extract subexpression to variable**，支持提取表达式到变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/5uaIo06xQFy9JTMMvzcg0w/zh-cn_image_0000002827191129.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=15F8EA35CA3F8B9AD15ACA12DBA605C057A925425CFFF4C55B9B64E755A563C0)

### 移除namespace

光标停留在需要移除的namespace处，右键单击**重构 > 代码操作** ，选择**Remove using namespace, re-qualify names instead** 进行移除，可以避免命名冲突，提高代码可读性。![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/62C_HSquQxa7QVbfR-su3g/zh-cn_image_0000002827031175.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=615E2209F82189A707A0C90E72CF6F19967586A9A6A04A4E68603B8191539769)

### 添加using声明

编辑器内，光标停留在需要添加using声明处，右键单击**重构 > 代码操作** ，选择**Add using-declaration for ff and remove qualifier**完成使用using定义类型别名。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/Hy0DAX53QDq3jcOlKbJEQw/zh-cn_image_0000002798751204.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=1115466E7C2BAF005729868E41F9330C6DFF32917AFD908E40A586B89A63FF85)

### auto自动展开

在auto关键字处右键单击**重构 > 代码操作** ，选择**Replace with deduced type**，可以使用推断类型替换auto类型。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/fI_wlzE0TmueXCMxaB3Kvw/zh-cn_image_0000002798751206.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C9CBEC16FA2FA60CA0755DBA5CFDF01C8E795156EFD1370E66886AF3FF86155)

### 声明隐式成员

编辑器支持在类中声明隐式复制/移动成员。光标停留在需要生成的类处，右键单击**重构 > 代码操作** , 选择**Declare implicit copy/move members**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/m1H-mb0ySzCaEUeIB_vN1w/zh-cn_image_0000002827031173.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCB2DE92D5CFD89A52252C3025E1352D078EB9BBF2CB4FDDCAF5BBC3471D6C31)

