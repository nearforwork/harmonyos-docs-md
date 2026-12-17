# 代码生成/补全

## 代码自动补全

提供代码的自动补全能力，编辑器工具会分析上下文，并根据输入的内容，提示可补全的类、方法、字段和关键字的名称等，支持模糊匹配。

自动补全功能默认按最短路径进行排序，如仅需按照最近使用过的类、方法、字段和关键字等名称提供补全内容排序，可以在**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> Editor > General > Code Completion** 中勾选"Sort suggestions by recently used"。
> 说明
>
> 若已勾选代码补全按最近使用排序但未生效，请检查**Code Completion**页面，确保"Sort suggestions alphabetically"已取消勾选。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/OqsN5pKzS02VOT0vr1IdGA/zh-cn_image_0000002793023770.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=14565D5A90A868979F030EE62091370E553A18765E0A6F64204D5FCC30AE75B5)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/g_cpxPAaR1yQMPJCjZa36w/zh-cn_image_0000002821823721.gif?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FD1BC5A7C9C6E7E4B07E5DC4644887A285D1BD370EAA6A23C61A2D3FD3C5E98)

## 快速覆写父类

DevEco Studio提供Override Methods，辅助开发者根据父类模板快速生成子类中的方法，提升开发效率。将光标放于子类定义位置，使用**快捷键Ctrl+O** （macOS为**Control+O** ），或右键单击**Generate** ...，选择**Override Methods** ，指定需要覆写的对象（方法、变量等），点击**OK**将自动生成该对象的覆写代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/9U1Ehwd1RT6WcV2IZ9zOVQ/zh-cn_image_0000002793023766.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=07E77F6EF39544ECB30C363CBD9AB17ABF709BA1FB8EF232ACB96814F25896B9)

## 快速生成构造器

编辑器支持为类快速生成一个对应的构造函数。

在类中使用**快捷键Alt+Insert** （macOS为**Command+N** ），或单击鼠标右键选择**Generate** ...，在弹窗中选择**Constructor** ，选择一个或多个需要生成构造函数的参数，点击**OK** 。若选择**Select None**，则生成不带参数的构造器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/dnmE4s0mQHKvd4oFnpTiqA/zh-cn_image_0000002821823717.gif?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FF79B36C77E79720D0A0914DC7F40470D08D6EFD84D29C914A18C9584CC856B)

## 快速生成get和set方法

编辑器支持为类成员变量或对象属性快速生成get和set方法。

将光标放置在当前类中，单击右键选择**Generate...>Getter and Setter** ，或者使用快捷键**Alt+Insert** （macOS为**Command+N** ），在菜单中选择**Getter and Setter**，快速生成get()和set()方法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/oaN0iqUeTIKnuMz-ERhcOg/zh-cn_image_0000002793023768.gif?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=A16CE90480C81B6B6DB4472AD584320B566926D4843DD806CEEDD24E487FC64F)

## 快速生成声明信息到Index文件

编辑器支持将HSP和HAR模块中变量、方法、接口、类等需要对外暴露的信息，通过**Generate...>Declarations**功能，批量在Index.ets文件中进行声明，便于其他模块调用。

在HSP或HAR模块内的文件编辑界面，单击右键选择**Generate...>** **Declarations** ，或者使用快捷键**Alt+Insert** （macOS为****Command+N**** ），在菜单中选择**Declarations**，按住快捷键Ctrl并选择需要声明的变量名、方法名、接口名、类名等，即可在模块的Index.ets文件中批量生成相应的声明信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/GZX-vAqdSdKZriRz_K2PNA/zh-cn_image_0000002821823719.gif?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=61EA23813AEAD58890ABF165EE3586741B00426313A496F24994EC1656C65F3F)

