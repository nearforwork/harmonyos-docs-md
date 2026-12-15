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

1. 在DevEco Studio右侧边栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/OpfghKRDRaShdG0O4M1qiw/zh-cn_image_0000002798751180.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=13BFC4C275D3865FD9CA8C834D7C2217A103267E1137FEC962FA41415D8D65CE "单击放大")图标展开ArkUI 界面检查器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/116D4odGTludqWDOn4VjoQ/zh-cn_image_0000002827191109.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=81A7C26FB87E62338AE2DBCCA766E5128A6F3D1A2447DB8F6DB781EABB0697F6)
2. 在设备应用列表选择要查看的设备和设备上的进程。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/RJqFXB2pQb-f4VM_OUwL3A/zh-cn_image_0000002827031147.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F1525425C0BECF3DBB111138E049F7314DCD8F282E536C7E8CB2B42C13C2590)

3. ArkUI 界面检查器上方区域显示当前设备的UI界面，左下方区域为当前的组件树结构，右下方区域为选中组件的属性信息。 可以在左下方区域组件树上或在上方UI界面点击选择组件。当设备上UI发生变化时，可点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/23EPrX1vT8WlfWYNwt3u-A/zh-cn_image_0000002827191107.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=F44309A307262D63A17D42D87D354FB23E323B02267F92F28A3744601477B23B "单击放大")按钮同步设备上的UI效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/BVhyU7fNRFOCmVfCRNNLJQ/zh-cn_image_0000002798591260.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=36DD3E639EB152DBFC0A9DD320C9C3BDE330C8E7600A94FEBB45FCF3D029507C)
4. 点击右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/OqZAc_5jQNifL6_xwY1ISQ/zh-cn_image_0000002798591268.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C824E025AA1DCDB9E9AC7FED9425C005E16C79143E011A126E72496386E61DD)按钮，可断开与设备的连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/2NloSvUSSbuHINzae7BkPQ/zh-cn_image_0000002827191111.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=A12D9153A1860D2D3D05934FDA3F8350691D31979C009B7397915B27BCAEC972)

## 显示组件信息

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/IJktKeZ6SN27oZY4DQXgqw/zh-cn_image_0000002798751178.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC588AFC0F5E34E52E5FE772F9FF9E55BCD5CCCE13D2B4F3DA580733D0DCACEC)，勾选**显示统计数据** ，可显示组件树组件信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/4uL0tiYkRE6cX_D7clWrGA/zh-cn_image_0000002827031155.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4126F2329FFA1FDE0D2BE45F41A44CF814B45BAFA496026202563897279CCEC)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/LgP0HFP8RsSVswTZWTWAfA/zh-cn_image_0000002798591266.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D221E88DDFDB094162AAAF04B2CFDDEB44EA76411CE4616C60EF1E6652D6814)，勾选**显示隐藏组件** ，可显示隐藏的组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/nMfDv4XtQfaQeFbu6CKbNg/zh-cn_image_0000002827031157.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1822FE868182BACD051960264E93B530319A20FDE71E9D7F8652E4972EB6DC2)

## UI组件源码跳转

1. 点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/GIn8Sl7tR6eTwLcGGDR95w/zh-cn_image_0000002827031153.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=82B08E08920D126A36693103C595ABC4C073F22C0F09711A9670F958A10F5F91)按钮，在菜单中点击**Application** 并选择相应模块，点击右侧编辑![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/AuLq_WZPQa6hGFQa3SuQFQ/zh-cn_image_0000002798591256.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=A787604E2D30AB3A316A2D5D2D3330D67888A2C7263648292487EA8AE0791823)按钮打开配置界面。在**通用** 中，勾选**启用源码行跳转** ，重新运行工程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/C28SuPfcTBCjHNv9mI50LQ/zh-cn_image_0000002798751186.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4CF3712FA222E12470AB61973D82F4416DDAA720FAB7B11B203FF0610CA6B2B)
2. 在ArkUI 检查器中，选中要进行源码跳转的UI组件。点击右下方的源码跳转，即可跳转到UI组件源码位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/T3pkQhzxQBqXgVJwFZ18Dg/zh-cn_image_0000002827031145.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B1D67B93E23B0A750FA4F7F38E11D03E758FA2FCFDCE39327D6C5DF00D09A24)

## 显示布局边框

点击组件树上方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/NFCPehOsRL2KLkzu9HlQAw/zh-cn_image_0000002827191105.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C4CFED7CB14EDDA0CB7669DBA93A6C575282E3264C7023FF041599E00FE5E85 "单击放大")按钮，可显示当前页面组件的布局信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/_XqXNoTESG-88E2cz4A9Dg/zh-cn_image_0000002798751182.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2F9C9A7F8E4ED182E78FB6F44A99F20734B9ADF2FAC5191A46E0830886C4E80)

## 查看UI组件的状态变量

点击组件，可以查看组件的状态变量，以及状态变量影响的下一层组件

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/iJ1LnWbrQU6C9sBR9fZPzg/zh-cn_image_0000002798751184.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=793A27A0231ECF4F19C4AD71C78853A5A2272530D44688A406F9D78F2C6F0774)

