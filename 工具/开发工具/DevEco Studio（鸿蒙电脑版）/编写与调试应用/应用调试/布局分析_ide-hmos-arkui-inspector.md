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

## 约束与限制

* 已连接设备并运行应用或启动调试。
* 仅支持全屏应用。
* 不支持应用市场上架的发布签名应用。

## 操作步骤

1. 在DevEco Studio右侧边栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/3AVpBy2fTk2VKpk6LmUgog/zh-cn_image_0000002838447093.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=A121FE3DB54454FF08E448471115204B0DC98050F4DB68A0AC03DC5FA5C00162 "单击放大")图标展开ArkUI 界面检查器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/t73ed7EqT9yIS1j4QVGphQ/zh-cn_image_0000002838447087.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=55C7ED52B3AE5EDFD95F868E893C70D2FE7E03767254BB6D708FE6834BB98915)
2. 在设备应用列表选择要查看的设备和设备上的进程。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/oHz8vL2DQX6j1-IySD50sA/zh-cn_image_0000002810167164.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8475CBBA367A3F7CB32409CB33C549A780435C511EA6411E2654DA3FA0C7550)

3. ArkUI 界面检查器上方区域显示当前设备的UI界面，左下方区域为当前的组件树结构，右下方区域为选中组件的属性信息。 可以在左下方区域组件树上或在上方UI界面点击选择组件。当设备上UI发生变化时，可点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/b11ehNrCQ6Sql09eXOFelg/zh-cn_image_0000002838367079.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=89DAC827F915263B3F305B66BA192F542C11533DE674BC261AA2B1411C0DA2BF "单击放大")按钮同步设备上的UI效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/8GbrIEMkSA2oPIvIfNXGAg/zh-cn_image_0000002810167170.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A9D65719ECD7B30F2FD571C5F3CB0917C00A4E1CB1631D271C2DA75A9885968)
4. 点击右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/62GR-_aKQw24QWQBJBTAhg/zh-cn_image_0000002810327140.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=820B0C5BB0F4F81641002DAAAB62BD0E4A69FA932747766B5AF9D213A0064F82)按钮，可断开与设备的连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/47I__15nQo-ak3dhlspPRA/zh-cn_image_0000002838447099.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DBE267911C527E8340E3E37E0AC62ABE0DD89649C07F7B642C31FEF67A21C63)

## 显示组件信息

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/-EtkxdW7TRqDt-k_V3_BXw/zh-cn_image_0000002810327152.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=2656B34AD83CA9EEB71B8B403283006F913E399261967B3410E06C4F54347CF0)，勾选**显示统计数据** ，可显示组件树组件信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/b7YTnBsTTuyzHeFsAEJLAA/zh-cn_image_0000002838367087.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FE8F58EC3FD5B12E57C370EC17E17C4DD831416F4CB7A86D9DA0E9C4072D3E7)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/Xk2lckMjQrmQroaIwVeupQ/zh-cn_image_0000002838367077.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9E66E1EE7E58218FD3F1DD54019C99D8654D41CA55920AA958FF2FD1CC11EC5)，勾选**显示隐藏组件** ，可显示隐藏的组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/efL4dbWMRjmS739k5hMOXg/zh-cn_image_0000002838447085.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2A92F8B73E2BA2592C3B4568967FA0B2163247185246544705D9FAF4D606EC1)

## UI组件源码跳转

1. 点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/LlCQvdaAQUyvKogqy5pVzg/zh-cn_image_0000002838447089.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CF3C67F37B335C2376001BCB3079C92DEDD3088EBC42F64C5FC9EE344057474)按钮，在菜单中点击**Application** 并选择相应模块，点击右侧编辑![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/29f8AxzkRcm4LPOEeA9Otg/zh-cn_image_0000002838367075.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=6672E80B45EC4BBDFFA510FEF311B0BCF24ABFCE22EC2C7D6A23E76ACF98D95E)按钮打开配置界面。在**通用** 中，勾选**启用源码行跳转** ，重新运行工程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/I-Rsfa-yTR-lBOriIjbXUw/zh-cn_image_0000002838367071.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=30D0FAFB4BA146D42AD3A6EE5AA21B76AA43C7C16694070E77F167576464E468)
2. 在ArkUI 检查器中，选中要进行源码跳转的UI组件。点击右下方的源码跳转，即可跳转到UI组件源码位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/celv0J-5RvylJmVVCDq0uQ/zh-cn_image_0000002810167154.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D039C88B38499105DC9428CE7E16F2730BFE9FE3EE736F575A4F1C061DEF3C9)

## 显示布局边框

点击组件树上方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/dFKkYoKuRM6ic9TTLPQ2jg/zh-cn_image_0000002810327138.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7AC33928989AE02C128F0DC494150F7A6D481C76F59ED2EFE2C1032E779C203 "单击放大")按钮，可显示当前页面组件的布局信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/meE3AyRoQa63QR59fxlGCQ/zh-cn_image_0000002810167156.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B47F132D3297CE2320CB39090F1CD09CA572A81F1D7F29D2CF15A8B4B279B07)

## 查看UI组件的状态变量

点击组件，可以查看组件的状态变量，以及状态变量影响的下一层组件

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/xCN6NXdGTUuLLYW3e0JpWg/zh-cn_image_0000002838367081.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A5CC342B5F2A7E25BF1AECF776BEABFC1E3E78D6B6ED7B7BADD7023FA22D02B)

