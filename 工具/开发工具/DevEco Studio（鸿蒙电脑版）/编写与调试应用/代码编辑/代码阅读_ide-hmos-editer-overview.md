# 代码阅读

鸿蒙电脑DevEco Studio支持使用多种语言进行应用/元服务的开发，包括ArkTS、JS和C/C++。在编写应用/元服务阶段，可以通过掌握代码编写的各种常用技巧，来提升编码效率。

## 代码高亮

支持对代码的关键字、运算符、字符串、类、标识符、注释等进行高亮显示。通过切换主题，代码高亮的颜色也会随之变化。开发者可以在**文件** **> 设置** **>** **应用程序 > 外观** 中切换**主题** ，当前支持**深色模式** 和**浅色模式**两种，选择主题之后，代码会有不同的高亮显示效果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/dkX242Z_SPKLX6gteB19Qg/zh-cn_image_0000002838367133.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=769911B003C12D7A0216FBDB35B06E4D2346755D9C9B8C444C0054603AC168A8)

## 代码跳转

支持对代码中引用的类、方法、参数、变量等名称跳转到定义处、实现处以及引用位置。

### 跳转到定义位置

在编辑器中，可以按住**Ctrl** 键，鼠标单击代码中引用的类、方法、参数、变量等名称，会自动跳转到定义位置；也可以在名称处点击鼠标右键，在弹框中选择**转到** > **转到定义** （或单击快捷键**Ctrl+B**），跳转到定义位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/eWdZLgyHQpibrA_kUv_Ppw/zh-cn_image_0000002838447143.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=055F085C11FDA4BFB97604F126D5AA1C724F476CF6F7C2C579F9F7CD6B89CBEC "单击放大")

### 跳转到实现位置

在编辑器中，选中引用的类、方法、参数、变量等名称后单击鼠标右键，在弹窗中选择**转到 > 转到实现** （或使用快捷键**Ctrl+Alt+B**）跳转到实现位置 。若变量名有多个实现，在弹窗中可选择想要查看的实现位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/zbf-2qRgRjGgeNigTEEkyw/zh-cn_image_0000002838367125.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C2054E11FD71E016C6CDC7DEB75F58841A4DA578B3AF6E87EF3E150F8B10A8F)

### 跳转到引用位置

在编辑器中，选中引用的类、方法、参数、变量等名称后单击鼠标右键，在弹框中选择**转到 >转到引用** （或使用快捷键**Ctrl+Shift+B**），可以跳转到变量被引用位置。若有多处引用，在弹窗中可选择想要查看的引用位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/KCQhtWuHTZGXtDhyqRGX4g/zh-cn_image_0000002838367135.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=73C21E88BF8FB33D35F734099B7368C81F634C0E1994ADCDDE472A916A7DBBC3 "单击放大")

## 跨语言跳转

支持在声明或引用了Native接口的文件中（如d.ts）跨语言跳转至其对应的C++函数，从而提升混合语言开发的开发效率。开发者可以选中接口名称单击右键，在弹出的菜单中选择**转到 >转到实现** （或使用快捷键**Ctrl+Alt+B**）实现跨语言跳转。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/KIuz-DN5S3KHHNi2b7LcQQ/zh-cn_image_0000002810167204.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=D18B5A011E885F15D02577E5F70D4DD775DB363F06D27845991A102D01F5F153 "单击放大")

## 代码格式化

代码格式化功能可以帮助开发者快速地调整和规范代码格式，提升代码的美观度和可读性。默认情况下，DevEco Studio已预置了代码格式化的规范，也可以个性化设置各个文件的格式化规范，设置方式如下：在**文件 >** **设置** **> 扩展** 下，选择**ArkTS** /**JavaScript** /**Type** **Script**，然后自定义格式化规范即可。

若想要快速对整个文件的代码进行格式化，可以点击鼠标右键，在弹框中选择**格式化文档** （或使用快捷键**Ctrl+Shift+L** ） ；若想要对选定范围的代码进行格式化，可以选中代码并点击鼠标右键，在弹窗中选择**格式化选中内容**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/KehWi2KYSsKd0D4ZlrW4CQ/zh-cn_image_0000002838447139.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6CB6B548DCBE2ADA43712B3D4660B0185DF4B8CCC63C07DC9B75B413AEF76B3 "单击放大")

## 代码折叠

单击编辑器左侧边栏的折叠和展开按钮对代码块进行快速折叠和展开操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/nRVLuH56Twy_gy5mhaL-HQ/zh-cn_image_0000002838447123.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=C55FF2E0EC35DD1856166453B08F2784F91C42C20857579EDB9996872C20400F "单击放大")

## 代码快速注释

支持对选择的代码块进行快速注释，使用快捷键**Ctrl+/** 进行快速注释，对于已注释的代码块，再次使用快捷键**Ctrl+/**取消注释。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/zvg-GEX1TlGvXWm2IE8VCw/zh-cn_image_0000002838447117.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=748801A17DCCE8B2A142D858A36B601734AD9A5679B7F7E17BE573EE71D45C3C "单击放大")

## 代码查找

### 在文件中查找

支持开发者在当前文件中快速查找目标代码，操作步骤如下：

1. 打开目标文件，使用快捷键**Ctrl+F**打开查找界面。
2. 输入需要查找的代码字符串，支持通过大小写匹配、全字符匹配或正则匹配缩小搜索范围。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/CEzkP4u7RrONIKCfvIj7Og/zh-cn_image_0000002810167212.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF795CECC33242682A4A42C12B78EC1F6D7D7D288811D8F13E711A0766E2821F)

> 说明
>
> 点击搜索框左侧箭头（或使用快捷键Ctrl+R）展开查找界面，在上面输入框和下面输入框分别输入代码字符串和替换的字符串，点击替换逐个替换文件中字符串，点击替换全部替换文件中所有字符串。

### 在项目中查找

支持在整个项目中查找特定的文本或代码片段，操作步骤如下：

1. 在左侧菜单栏中点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/7wfk62ByR5-ZOqGmDzULzQ/zh-cn_image_0000002838447125.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=830EA1A69ED42B12CC11572A59C929664201E358C703064A9529E08CA4601A95 "单击放大")打开查找界面，在搜索框中输入查找内容后，编辑器会在项目中匹配并显示所有搜索结果，点击查找界面右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/7blHrFVYRpafHgGygIOn5w/zh-cn_image_0000002838447141.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B36C9D93D0B3F8A0BEDA16A4C569D85462592B43035A48E8995291AACA29C3A "单击放大")收起搜索结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/eiQjHIFKQZaj3G13ECyNuw/zh-cn_image_0000002838367129.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA81D1D34DB6EB8F9790649EE3AF22E9476F25143071FF1C40F47CFB9D09E37C)
2. 支持通过文件类型和搜索范围过滤搜索结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/VUnPZdSlRci32y39-IplrQ/zh-cn_image_0000002810167202.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=09C4BCAFBC3CE80B518B3D9D0BAB4AF3EFD46B69F5460C2C86DEC82ECB616D36)

3. 点击搜索框右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/zIEEx3InQZSvI4hk7mthTQ/zh-cn_image_0000002810327194.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAEAB503908EC4C2D1BC4D415BD0CA3974D0A10AD7B749D6DC738D7374615B11)支持替换操作，选择**替换全部** 替换所有匹配内容。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/aa_wT9oiQMCxULGDS9i5Fg/zh-cn_image_0000002810327178.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B99957687FEF97AB216DC6D1023257BA180097DA9EEB9BA1718129E96BA53D8)

### 全局查找

支持文件名、符号、命令及文本的全局查找。通过连续点击**两次** **Shift**快捷键，打开代码查找界面，在搜索框中输入需要查找内容，下方窗口实时展示搜索结果。单击查找的结果可以快速打开所在文件的位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/SS8qPgAISduzUUNhXD-JQw/zh-cn_image_0000002838367131.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA753E2211F5C5B01EFCDE69AF1D7FAA8FBF3D0E5247CF31D8C959A52B27339A)

## 函数注释生成

DevEco Studio支持在函数定义处，快速生成对应的注释。在函数定义的代码块前，输入**"** **/**** **"+回车键**，快速生成注释信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/bV6Aa4DoQAG9x8PNr09sEQ/zh-cn_image_0000002838447137.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=78CA8DC5E994274A63D63AC1E34F60232F3A56A272AE18B4EE816E417E422F61)

## 文件引用查找

DevEco Studio提供对文件或文件夹的查找引用，可以帮助开发者快速查看某个文件或文件夹被引用的位置，便于后续进行代码重构。

选中文件或文件夹，单击鼠标右键选择**查找用法**。在左侧搜索窗口查看文件被引用的位置，点击引用位置自动跳转到对应文件中。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/ZmorzuRPTHqE6dbrlKKf2A/zh-cn_image_0000002838367109.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A1C8DC1EE029FC3374C383DFB7AD43064D1C199726181BD1DAB73BA95D6A156)

## 字体设置

编辑器支持开发者设置字体，选择**文件** **> 设置** (或使用快捷键Ctrl+Alt+S打开)，在设置界面点击**编辑器 > 字体**，设置字体大小、字体样式和制表符大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/GzGgZlO5Sxyq8hngObAJwA/zh-cn_image_0000002838367123.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7FEBE29231149C3D1AAEDC4328E5870DA31C036DE72B986EB911A7B0F3EEBE1)

