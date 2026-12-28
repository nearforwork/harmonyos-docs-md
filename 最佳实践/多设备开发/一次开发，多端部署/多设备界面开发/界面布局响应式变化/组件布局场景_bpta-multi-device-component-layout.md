# 组件布局场景

## 概述

HarmonyOS的ArkUI框架基于声明式UI范式，提供了一套响应式组件体系。该体系通过断点机制与组件的属性绑定对应关系，使开发者能够为不同窗口尺寸区间预定义差异化的布局参数（如columns/span）和样式表现（如字体大小/边距）。当检测到窗口尺寸跨越断点时，触发组件实例的布局重计算和样式切换，实现从手机竖屏到横屏、折叠屏折叠状态切换以及窗口分屏等场景布局转换的实时适配，实现"一次开发，多端部署"的全景体验。

ArkUI框架常用的响应式组件及能够实现的布局场景的对应关系如下表：

|响应式组件|布局场景|响应式布局方式|
|:--------------------------|:------|:------|
|List|重复列表|重复布局|
|WaterFlow|重复瀑布流|重复布局|
|Swiper|重复轮播视图|重复布局|
|Grid|重复网格|重复布局|
|SideBarContainer|侧边栏|分栏布局|
|Navigation|单/双栏|分栏布局|
|Navigation+SideBarContainer|三分栏|分栏布局|
|Tabs|底部/侧边导航|挪移布局|
|GridRow/GridCol|插图和文字组合|挪移布局|
|GridRow/GridCol|单列列表|缩进布局|

下文将介绍响应式组件如何在一多适配体系中动态调整属性，以适应不同的显示需求。本文仅介绍响应式组件中常用的属性。

## List

|属性|说明|
|:--------------------------------------------------------------------------------------------------|:---------------------------|
|[lanes](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list#lanes9)|设置不同断点对应List组件布局的列数或行数，及列间距。|

重复列表布局效果如下图，实现方案和示例代码请参考[列表布局](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-page-layout#列表布局)。

|横向断点|sm|md|lg|
|:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|布局效果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/QNGCdqLsSLyxtsq8cuMn3Q/en-us_image_0000003600141543.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=E459214C4F60F345BA6BD8B09F9880BA851802B9BC531C09E4C84DF70864B6FB)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/QZ5vx7aASfGhTnci_XDmkA/en-us_image_0000003600201085.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=863EE3DB785B2366F78678BD420005B26410F7FE4358BDB1F61658BC0C14932A)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/1T01fXvTSnm4fUBzGRUbAw/en-us_image_0000003600081597.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0A82B89C2C80A9A68FCECFF7D142B21C5BC78A369780C6142434313351B1647)|

## WaterFlow

|属性|说明|
|:----------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|[WaterFlowLayoutMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-waterflow#waterflowlayoutmode12枚举说明)|优先考虑视窗内布局信息或涉及动态切换列数时，建议使用SLIDING_WINDOW模式，详情请参考[动态切换列数](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-layout-development-create-waterflow#动态切换列数)。|
|[columnsTemplate](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-waterflow#columnstemplate)|设置不同断点下瀑布流布局的列数。|
|[columnsGap](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-waterflow#columnsgap)|设置不同断点下列间距。|
|[itemConstraintSize](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-waterflow#itemconstraintsize)|设置不同断点下WaterFlow所有子组件的约束尺寸。|

重复瀑布流布局效果如下图，实现方案和示例代码请参考[瀑布流布局](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-page-layout#瀑布流布局)。

|横向断点|sm|md|lg|
|:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/_wkYouzYSrCtI6iURMtV_g/en-us_image_0000003600141544.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0FB626965D9254CB15C84151B6DF5D6A0FE52531AC50CA84B20A82DE3D24C3C)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/O2_MYEStShKtMOw3_qBG8w/en-us_image_0000003600201086.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=897EF87955CD156F99779BF5B75DE2C6910E75CAA2B7B9A86EA216C3CF60AA8C)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/-m8rh_fURXmUqXknRfgdEw/en-us_image_0000003600081598.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=46C5A32A2A3F416A3022459EB3A172B63295C7866DA907D0FB93678156840F08)|

## Swiper

|属性|说明|
|:------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------|
|[index](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper#index)|设置不同断点下默认展示的子组件索引值。|
|[indicator](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper#indicator)|设置不同断点下是否显示导航点指示器和不同样式。|
|[displayCount](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper#displaycount8)|设置不同断点下Swiper视窗内元素显示的个数。|
|[nextMargin](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper#nextmargin10)|设置不同断点下的后边距，用于露出后一项的一小部分。|
|[prevMargin](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper#prevmargin10)|设置不同断点下的前边距，用于露出前一项的一小部分。|
|[onChange](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper#onchange)|根据不同断点，设置索引值。例如lg横向断点下展示3张图片，即当displayCount=3时，当前显示索引为index的图片组（包含index, index+1, index+2），此时返回最右侧索引应为index+2。|

重复轮播布局效果如下图，实现方案和示例代码请参考[轮播布局](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-page-layout#轮播布局)。

|横向断点|sm|md|lg|
|:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/D3U1-0PnREONQ2yp0Yil6A/en-us_image_0000003600141545.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=892C9C03F7ED55D8F08C28BF7E22AB9CE76004E8FBA04F10523DF2CCADC5CD28)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/BkhAf3yGRNuvOdO9etPAuQ/en-us_image_0000003600201087.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=410693C36410D33D1B8BC2EE7AC4DE04080E9136C160D22D345C4D3875743C18)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/If3Hah6xTbirEWYgqME4_w/en-us_image_0000003600081599.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EB3E9BAE012346DEE5EAC8F04AC96BEF4E36B9BA739CDFA487AD9DE5B3F1889)|

## Grid

|属性|说明|
|:---------------------------------------------------------------------------------------------------------------------|:---------------|
|[columnsTemplate](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid#columnstemplate)|设置不同断点下网格布局列的数量。|
|[rowsTemplate](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid#rowstemplate)|设置不同断点下网格布局行的数量。|
|[columnsGap](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid#columnsgap)|设置不同断点下的列间距。|
|[rowsGap](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid#rowsgap)|设置不同断点下的行间距。|

重复网格布局效果如下图，实现方案和示例代码请参考[网格布局](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-page-layout#网格布局)。

|横向断点|sm|md|lg|
|:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/IsFyROi9Tm6ra1CYDwUvjg/en-us_image_0000003600141546.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=373DAD4F047B6DD74B6CE6D786A94ED2EF9115EF9089F3EE0481CA76035F4D11)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/kPBGH4XWTyuHOksn6z7dqw/en-us_image_0000003600201088.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFDD4F3B0039A63D9CC04B8CA4178965E54E895188ECA975EE83044BBB1B35DA)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/FcG_syvpTpG9X3eKcftP_Q/en-us_image_0000003600081600.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A8CDEFF49E4A1D303AED5E8FC2C043B534DF8DDE91E0BCCCAE9651DED18712B)|

## SideBarContainer

|属性|说明|
|:-----------------------------------------------------------------------------------------------------------------------------------------------|:----------------|
|[showSideBar](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer#showsidebar)|设置不同断点下侧边栏是否默认显示。|
|[SideBarContainerType](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer#sidebarcontainertype枚举说明)|设置不同断点下容器内侧边栏样式。|
|[sideBarWidth](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer#sidebarwidth)|设置不同断点下侧边栏的宽度。|
|[minSideBarWidth](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer#minsidebarwidth)|设置不同断点下侧边栏最小宽度。|
|[maxSideBarWidth](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer#maxsidebarwidth)|设置不同断点下侧边栏最大宽度。|

侧边栏布局效果如下图，实现方案和示例代码请参考[侧边栏](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-page-layout#侧边栏)。

|横向断点|sm|md|lg|
|:---|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/COjDTyvHQQi_Ew-Y7W0NrA/en-us_image_0000003600141547.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA9456A5E9CB8619AB7DF0B14E3657AFFC4FD131CD28B30E2B91F151A9252562)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/PAmOr-45TtWHwMWGIAmaSQ/en-us_image_0000003600201089.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=62AF2798DE670B953AA7BE45C4B3BACBE9C2F95C2BF4FF818E022C28E59B760F)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/mww2uJAtSH6zRBzaREyd2g/en-us_image_0000003600081601.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED794A605E962FC17490000CE9976E527489CFCDB2D702523475B4092D499AB3)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/hWzZPHDaT52xlg02l2jYug/en-us_image_0000003600141548.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=18E248B77C4D507AD3C2A247FE90E6096F88D1E42DE304B0B00F724EBADBC106)|

## Navigation

|属性|说明|
|:---------------------------------------------------------------------------------------------------------------------------|:---------------------|
|[mode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation#mode9)|设置不同断点下导航栏的显示模式：单栏或双栏。|
|[navBarWidth](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation#navbarwidth9)|设置不同断点下导航栏的宽度。|

单/双栏布局效果如下图，实现方案和示例代码请参考[单栏与双栏](https://developer.huawei.com/consumer/cn/doc/doccenter-multi-device/bpta-multi-device-page-layout#section631723412132)。

|横向断点|sm|md|lg|
|:---|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|布局说明|导航栏和内容区单栏显示|导航栏和内容区分栏显示 导航栏宽度50%|导航栏和内容区分栏显示 导航栏宽度50%|
|布局效果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/8CeizBziQCqqT_w4yX2_3Q/en-us_image_0000003600201090.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=E32F2D9B77144C11547FAE4BCF51EB5A05E4102531E364FD8A521F35D2536EE1)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/yqIo1fyWSJWHqxYDudtBLw/en-us_image_0000003600081602.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=E01EBF588DA27597D7A3CB8835A5FFB1857C4193DBC13BA2A0A7F2C00E36FBE5)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/BCSj-cKGSmeblzWE9RmcBg/en-us_image_0000003600141549.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=88046F6F84C496E85FD3595DE61BE8B77E0905D4C81352B9D2BF4B89053477CD)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/-rDw59uOTIWPzGMueE1_Pg/en-us_image_0000003600201091.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=29254BB1DB27F04A6115E2327AFFCDB81ADF54B384B9A9221EDDB98E1A386DFF)|

## SideBarContainer+Navigation

|SideBarContainer属性|说明|
|:---------------------------------------------------------------------------------------------------------------------------------|:----------------|
|[showSideBar](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer#showsidebar)|设置不同断点下侧边栏是否默认显示。|
|[sideBarWidth](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer#sidebarwidth)|设置不同断点下侧边栏的宽度。|
|[minSideBarWidth](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer#minsidebarwidth)|设置不同断点下侧边栏最小宽度。|
|[maxSideBarWidth](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer#maxsidebarwidth)|设置不同断点下侧边栏最大宽度。|

|Navigation属性|说明|
|:---------------------------------------------------------------------------------------------------------------------------|:---------------------|
|[mode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation#mode9)|设置不同断点下导航栏的显示模式：单栏或双栏。|
|[navBarWidth](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation#navbarwidth9)|设置不同断点下导航栏的宽度。|

三分栏布局效果如下图，实现方案和示例代码请参考[三分栏](https://developer.huawei.com/consumer/cn/doc/doccenter-multi-device/bpta-multi-device-page-layout#section5436540101314)。

|横向断点|sm|md|lg|
|:---|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|布局效果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/j6OvRQweT0u6-9VXjUEtJQ/en-us_image_0000003600081603.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=6972C8A25A5AAAB245FFAC03DED1C020E243F31E3C70343ABF4922AC1B9B6695)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/-2yQF8TbTg-8q2yxHyH4FQ/en-us_image_0000003600141550.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=8685FE938AAB42AC30147C341108213F86DEFF08278C82475E8C9DD0019E4FC4)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/OqWszow4Q4Cz3cu-t4DGLA/en-us_image_0000003600201092.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C76F59948DFFA564922D94CB1A95E935CD4D29E674DB34C587075E41DB19943)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/YXAaOespT_6RhiuoCjqJZg/en-us_image_0000003600081604.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F4E17D4D88BA3AE96E486B6882F6D03699F8DEB4564CC6B8CF1BE709291DC44)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/ixUqKdOtSqmTaaYDYwNdLA/en-us_image_0000003600141551.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=549EFD0B0655A9430DE673E4239A50697519FD2174BEB2C66DA5C4B77592B059)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/OsDStD3NRQ2SzbGh7r5Pug/en-us_image_0000003600201093.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=9163CEFB7CE2171D0F7241C5F6524B427E5EAAA2AAC6E4DCE23FC3E716DF392D)|

## Tabs

|属性|说明|
|:------------------------------------------------------------------------------------------------------------------|:---------------------------------------------|
|[vertical](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-tabs#vertical)|设置不同断点下Tabs为横向或纵向。|
|[barPosition](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-container-tabs#barposition9)|设置不同断点下Tabs的页签位置。|
|[barMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-tabs#barmode)|设置不同断点下TabBar的布局模式，以及Scrollable模式下TabBar的布局样式。|
|[barWidth](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-tabs#barwidth)|设置不同断点下TabBar的宽度。|
|[barHeight](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-tabs#barheight)|设置不同断点下TabBar的高度。|

底部/侧边导航布局效果如下图，实现方案和示例代码请参考[底部与侧边导航](https://developer.huawei.com/consumer/cn/doc/doccenter-multi-device/bpta-multi-device-page-layout#section498443175014)。

|横向断点|sm|md|lg|
|:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|布局效果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/e4gPvUd5TBug5xFVt1frrw/en-us_image_0000003600081605.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E93BAB9A8169E3A49994013E65FABD87942114896ED23F637378305A3158483)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/2xpSDmQXR3i1dhplWsSbMw/en-us_image_0000003600141552.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=35865AB1ACEF62C3E5E96221371549D10C6EDBE4124B0CE104892540211FA5F4)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/PH58AFdiTBOjg5frp9U4dw/en-us_image_0000003600201094.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=E47FFA71FE732E39EF76965BD37AB786A38FB3CAD5329F6D3FD56C856962EEAA)|

## GridRow/GridCol

栅格系统由容器组件GridRow和子组件GridCol组成，通过调整不同的属性可以实现挪移布局和缩进布局。

|GridRow属性|说明|
|:----------------------------------------------------------------------------------------------------------------------------------------------|:------------------|
|[GridRowOptions对象说明](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-container-gridrow#gridrowoptions对象说明)的columns|设置不同断点下栅格容器划分的布局列数。|
|[GridRowOptions对象说明](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-container-gridrow#gridrowoptions对象说明)的breakpoints|设置断点的划分阈值与横向断点一致。|

|GridCol属性|说明|
|:-----------------------------------------------------------------------------------------------------------------------------------------|:-----------------|
|[GridColOptions对象说明](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-container-gridcol#gridcoloptions对象说明)的span|设置不同断点下栅格子组件的占用列数。|
|[GridColOptions对象说明](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-container-gridcol#gridcoloptions对象说明)的offset|设置不同断点下栅格子组件的偏移列数。|
|[GridColOptions对象说明](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-container-gridcol#gridcoloptions对象说明)的order|设置不同断点下栅格子组件的序号。|

**挪移布局**

插图和文字组合布局效果如下图，实现方案和示例代码请参考[插图和文字组合布局](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-page-layout#插图和文字组合布局)。

|横向断点|sm|md|lg|
|:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|布局效果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/4GbCrVH-RWaQm2sVwyrQSA/en-us_image_0000003600081606.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=15486D5625E4F22760AC87CDF169E8B09A40CCDCB3B7F251BBE78AC3F3DB2E6B)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/okVYjiZkQrWXfM8Wex1fOQ/en-us_image_0000003600141553.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=B79C8D96D7E474A11132DAB5DE72C38919BFAE06BE05E6AF2F3B17E884433DEF)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/UDaqsZIFQRa28R83_BXjMA/en-us_image_0000003600201095.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=341AD3BDF6FD64C9FD9219974BEB5F816E2080778C88AEB8BCEFAF19B954BAFC)|

**缩进布局**

单列列表布局效果如下图，实现方案和示例代码请参考[缩进布局](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-page-layout#缩进布局)。

|横向断点|sm|md|lg|
|:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|布局效果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/Sx49ZbPWRUSOnZPso7Xm2A/en-us_image_0000003600081607.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D746B3BEDBABAD441A39BA84CE472DD1D5E370AE6E12462FF65EAB9580F8FEB)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/CmZwTVOURpeaYS0lcAiYlA/en-us_image_0000003600141554.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=30A12341E6DDCCABA6921850CFFC74949ED3D12FFEDC1ABCA80B011FA0AAECF2)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/yk4BZ_07SPyCakDTisRxsg/en-us_image_0000003600201096.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=507E112E83AE782E9D071BBA48B4A49C08FFA5041D75842A70293DA0EDA0F8BF)|

## 示例代码

* [基于一多能力实现响应式布局](https://gitcode.com/harmonyos_samples/ResponsiveLayout)

