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

1. 在DevEco Studio右侧边栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/QGELXrzZT1ms6lqd5OFx_Q/zh-cn_image_0000002838447093.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DBAE2F8DEB77B57D0B8C726BC3BFC7833E9C45D7C3BC73662A2F55D326E7E3D "单击放大")图标展开ArkUI 界面检查器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/srHjN3bqQfqb2-ZLJU3uhw/zh-cn_image_0000002838447087.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=A339C3AFF5EBAE84BD0B10A5CD93E314EA2E33318912686F9E9483E03D2A74D8)
2. 在设备应用列表选择要查看的设备和设备上的进程。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/-X5GtqD2RY-XFXklZzMgTA/zh-cn_image_0000002810167164.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D25DBFA47665FF2E693E9287EF20C1A879BED1339171E961D752E6B1FF762E6)

3. ArkUI 界面检查器上方区域显示当前设备的UI界面，左下方区域为当前的组件树结构，右下方区域为选中组件的属性信息。 可以在左下方区域组件树上或在上方UI界面点击选择组件。当设备上UI发生变化时，可点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/OO1qJZE0TdSig-pifgXZgA/zh-cn_image_0000002838367079.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA783AACA1696AC4D6D199DD1B229BAB8FC05516F9B0B4431E8F76554E23CF49 "单击放大")按钮同步设备上的UI效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/cxrlcUthRm-9b06PlXP9GA/zh-cn_image_0000002810167170.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E5A39AC125D2519864180C55AFAE1BE0307D29820C022D8109F896014FA5F46)
4. 点击右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/WnvdJ0M4RoqOq6BRIEPlGQ/zh-cn_image_0000002810327140.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=C58AE9938C978DFA5081F9664687780CB6677C590054A908256605020348ED4E)按钮，可断开与设备的连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/z-aHjQR3Q5OZguzOX8KZYg/zh-cn_image_0000002838447099.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3AB82284188FB80536C2FFD118BFD05CB5B791EA55712F42D3EF4BD310309A4)

## 显示组件信息

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/-FfNT1KMT2G7LGv7b0Az6g/zh-cn_image_0000002810327152.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=D09D807A51DDC4642DD94668597DFF8735A1F573594CC85D0820C70C3F797884)，勾选**显示统计数据** ，可显示组件树组件信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/AhD_SadlSDyNEroFmNTKNA/zh-cn_image_0000002838367087.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE6378954FF09247E85CDB152DC10A15746028452C3C479A020C14ED5E31C24E)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/UmcHDSKlTbG-PMmN8GZiRQ/zh-cn_image_0000002838367077.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAA45FFF7F6B4B5C6744D86E07156147E1E4A6AB54A68AD542897627B7D78D21)，勾选**显示隐藏组件** ，可显示隐藏的组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/ybu5yS0mQiu5vI-CM_D7ow/zh-cn_image_0000002838447085.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=6738C1CC4F8E3993576D70B806AEE38422259F468077FEC67D7D7DF0F08E3E14)

## UI组件源码跳转

1. 点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/NEMF5FL8SwyerWE-jAM7WQ/zh-cn_image_0000002838447089.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BBD0C3FC22E9E0C1FD42BE9EC90C38FB1952AD2CD4649AC6CCBA1BA19A6577A)按钮，在菜单中点击**Application** 并选择相应模块，点击右侧编辑![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/YuwJjXukTLKwKeatgjXp0g/zh-cn_image_0000002838367075.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=65717A96D2ED6C721DB5F43082AEF16CFC934339DB1D0932F2195A2C5B9A2A9C)按钮打开配置界面。在**通用** 中，勾选**启用源码行跳转** ，重新运行工程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/Dg-mSN-lRoqJRxsXECZb1Q/zh-cn_image_0000002838367071.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=1AAC5DDAECD14151D801B1CE288859FA681E429893864AEE1F3A915123766778)
2. 在ArkUI 检查器中，选中要进行源码跳转的UI组件。点击右下方的源码跳转，即可跳转到UI组件源码位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/hSSY42nqSdSuJ-nKM9Sjkg/zh-cn_image_0000002810167154.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=A87364BB91D9DC60BCEA702CA109E6933D9860E575255AEC8F521B8DA6CF1868)

## 显示布局边框

点击组件树上方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/eryU40kXSxqHSEjDTZWggQ/zh-cn_image_0000002810327138.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=283F26F3412CA0074DE0BD409E1456364CA08816DBA7C97A012DF2886AA48455 "单击放大")按钮，可显示当前页面组件的布局信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/8uN4Vo0ETl6UXyx5xjQKBA/zh-cn_image_0000002810167156.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=C20BC2C1F03A95CEC60DA3C4A6E5069FB12B235A35259DB974D3FE46F1864428)

## 查看UI组件的状态变量

点击组件，可以查看组件的状态变量，以及状态变量影响的下一层组件

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/wG8ITS0PRfujs-aU4cTiMg/zh-cn_image_0000002838367081.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCCE21E910F8D972C3CFE570849ED65CA22B4ED8E0FA29EBEBABD3511B4FB866)

