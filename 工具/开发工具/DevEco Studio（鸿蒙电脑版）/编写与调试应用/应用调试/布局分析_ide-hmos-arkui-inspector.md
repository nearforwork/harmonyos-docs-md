# 布局分析

开发者可以使用ArkUI 界面检查器，在鸿蒙电脑DevEco Studio上查看应用在真机上的UI显示效果，并通过查看多次操作后的界面状态，快速分析定位UI界面存在的问题。

ArkUI 检查器支持的功能包括：

* [查看设备上应用的UI显示效果](#section754645394618)。
* 在组件树上选择组件，UI界面自动框选对应组件，属性列表显示当前组件的属性信息。
* 在UI界面点击选择组件，组件树对应组件变化为选中状态，属性列表显示当前组件的属性信息。
* [UI组件源码跳转](#section44774145517)，选中UI组件后点击源码跳转按钮即可跳转至源码位置。
* [查看当前页面上所有组件显示区域](#section141101548183310)。
* 在组件树上选择自定义组件，属性列表显示当前组件配置的[状态变量信息以及影响组件](#section1267731618213)。

## 使用场景

针对界面较复杂的应用：

* 通过组件树查看组件的父子关系，检查是否存在冗余组件。
* 针对应用在真机上运行出现UI界面显示异常，尤其经过多次界面复杂操作后产生的界面错误以及后台逻辑错误，进行问题分析定位。

## 使用约束

* 已连接设备并运行应用或启动调试。
* 仅支持全屏应用。
* 不支持应用市场上架的发布签名应用。

## 操作步骤

1. 在DevEco Studio右侧边栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/969WGinJR4uYR3y6D_S_pQ/zh-cn_image_0000002798751180.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=55CC783255D06D551D4EE3FD92131B7D61221BBF445CD45DC0F172B2149DD2B2 "单击放大")图标展开ArkUI 界面检查器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/Y_lErj94QYmLxCJWG2gJkQ/zh-cn_image_0000002827191109.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2209A0698AC7E7BBEAD3E2E85B83BB67105DB743D487C9E1D017969A38F5927)
2. 在设备应用列表选择要查看的设备和设备上的进程。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/NdzYKBjWQ1iftrKhJRjsxg/zh-cn_image_0000002827031147.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=29683182917934389599CD216258908565A728B93D0C6AA655F27BC9D68FCE72)

3. ArkUI 界面检查器上方区域显示当前设备的UI界面，左下方区域为当前的组件树结构，右下方区域为选中组件的属性信息。 可以在左下方区域组件树上或在上方UI界面点击选择组件。当设备上UI发生变化时，可点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/-EhAQU13TieDIuGPsz1uYQ/zh-cn_image_0000002827191107.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA576304A796A1681FD57F8E36EB6A26057DCDECB054756069661B66CD1DF8BF "单击放大")按钮同步设备上的UI效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/qs9sKHQXQqih7G0ueINJ0g/zh-cn_image_0000002798591260.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=84150E390B9126C72EFC5AA624ACDE590AA1C01A020FFEB49DF5D6FE64FF1CB2)
4. 点击右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/PGtpOM9US0iDRkwO1oFPIw/zh-cn_image_0000002798591268.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=02A6EDA1C8B5DB66C5D1B9D29A1959A9BFC1935C3850D42788541E8CE4D7C56D)按钮，可断开与设备的连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/q33c1v-VRiy9Wc-vgxEEzQ/zh-cn_image_0000002827191111.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F6B5D2E0B73DF8F5B938CA2B3012206B50CA724ADABB1F23D5384107CD8EBF9)

## 显示组件信息

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/l0oY92KtSryL7LNQ7riXMQ/zh-cn_image_0000002798751178.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFF35F438CA6506274862C8451E49EDA03316765087320096220FF5D3289B24F)，勾选**显示统计数据** ，可显示组件树组件信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/M02THxTZTP26dwNaNazXcQ/zh-cn_image_0000002827031155.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A5A5F3465AB617090D2B751060541B78184020E24F2013D2687BB3E28D1F6C2)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/eFIJvpsRR1edbzz2OGujeQ/zh-cn_image_0000002798591266.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=2251712C65FEF5E479B573F2226301F0AD1BAC6325463FD3385100570BED7BD5)，勾选**显示隐藏组件** ，可显示隐藏的组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/38jCpYHcR0KbKnNm3S-kog/zh-cn_image_0000002827031157.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D33231952B08F2FA046201EC7459F7B2D31D92EE71AC80277A3F11F5B98DC43)

## UI组件源码跳转

1. 点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/JK9nyX9dRgKoJWrQt10Orw/zh-cn_image_0000002827031153.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=978BDD9180079F08B4C8D801D98BA21EACFB519BFF22948232433AB729A0CA1F)按钮，在菜单中点击**Application** 并选择相应模块，点击右侧编辑![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/geqQig9oTzi-7mxdjwENWA/zh-cn_image_0000002798591256.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D1D4866531F8C6622F345312A7986D30D3E1BEEF6290BE0776A1F72200EBA6E)按钮打开配置界面。在**通用** 中，勾选**启用源码行跳转** ，重新运行工程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/M168fZpRT5WNrCV3YPPCJg/zh-cn_image_0000002798751186.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=F641E16D7FFF399F5ADF9CF6770B4047003AF9AD38F711D18C551B0C129C4E09)
2. 在ArkUI 检查器中，选中要进行源码跳转的UI组件。点击右下方的源码跳转，即可跳转到UI组件源码位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/tjpCscjzRHOAJmD3G6RbrA/zh-cn_image_0000002827031145.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=EABFAC9DA070CBB4E58705533C9DFADE5AEF31CB6F2446F95608F8926AA9CA8C)

## 显示布局边框

点击组件树上方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/1zN3g1-IQn-O7gLN_KAeOw/zh-cn_image_0000002827191105.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=F190A24981E56C3E0B2938C4EE82C2E270406C476220BC634DFD9B68C57F06E9 "单击放大")按钮，可显示当前页面组件的布局信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/cj8-BLaLTKu_s4jK1MGb4Q/zh-cn_image_0000002798751182.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=823461C3D17C6BB11725E7291FF7D8DBED76DA89B2D33BDCDC07572E13FA2348)

## 查看UI组件的状态变量

点击组件，可以查看组件的状态变量，以及状态变量影响的下一层组件

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/fKGHhj0PTYiCWBdODxjpag/zh-cn_image_0000002798751184.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=E737EA098068E79C3925A423EAC4E6688BED29C46BD6C34C9773F8903F7D669D)

