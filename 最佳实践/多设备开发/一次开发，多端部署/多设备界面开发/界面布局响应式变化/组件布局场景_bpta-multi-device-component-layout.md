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

重复列表布局效果如下图，实现方案和示例代码请参考[列表布局](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-page-layout#section122004555383)。

|横向断点|sm|md|lg|
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|布局效果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/wg8jvuFGRGyOigdOsYmD5w/zh-cn_image_0000002829205055.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F76201ECF389828FFB0F46CF9539A2DF01A12685DF87F294055A9193C14FCDF "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/ts0IMVRhSxWgl5uQIooXnw/zh-cn_image_0000002829085099.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF4799792BFB6DA944247B3B9244A4CE89CABDC3CDFE95AC2E597AD91E66C010 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/mJSc0EqFQz63GNBgfwAIaQ/zh-cn_image_0000002829205039.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC554820AACD88D5AE70E859DBEE3CABE63A2726B5D23EFDE7C642EE5CF6A226 "单击放大")|

## WaterFlow

|属性|说明|
|:----------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|[WaterFlowLayoutMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-waterflow#waterflowlayoutmode12枚举说明)|优先考虑视窗内布局信息或涉及动态切换列数时，建议使用SLIDING_WINDOW模式，详情请参考[动态切换列数](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-layout-development-create-waterflow#动态切换列数)。|
|[columnsTemplate](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-waterflow#columnstemplate)|设置不同断点下瀑布流布局的列数。|
|[columnsGap](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-waterflow#columnsgap)|设置不同断点下列间距。|
|[itemConstraintSize](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-waterflow#itemconstraintsize)|设置不同断点下WaterFlow所有子组件的约束尺寸。|

重复瀑布流布局效果如下图，实现方案和示例代码请参考[瀑布流布局](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-page-layout#section4502451713)。

|横向断点|sm|md|lg|
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/M-gCPhXAQGOAEA7faKcnBg/zh-cn_image_0000002829085127.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=00CF387859B4808D4A2FE8174D4ACBFB91C5748A68265CBFF41E5B6404A97C6D "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/dO0O6YKcQpekBkBhs4JBzQ/zh-cn_image_0000002829205061.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=16685EB4BC853043D427602A4DEB42103CA85F8C9F023D4194C8B35E199A8EBC "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/rbQpcV3MSOi_Xuxxyx0xPA/zh-cn_image_0000002829085121.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=C74D3EA5611DFAB25BADFD39F6A1C35BF8BB4F8A3083A3C95F4C1F6F093D4AF0 "单击放大")|

## Swiper

|属性|说明|
|:------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------|
|[index](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper#index)|设置不同断点下默认展示的子组件索引值。|
|[indicator](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper#indicator)|设置不同断点下是否显示导航点指示器和不同样式。|
|[displayCount](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper#displaycount8)|设置不同断点下Swiper视窗内元素显示的个数。|
|[nextMargin](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper#nextmargin10)|设置不同断点下的后边距，用于露出后一项的一小部分。|
|[prevMargin](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper#prevmargin10)|设置不同断点下的前边距，用于露出前一项的一小部分。|
|[onChange](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper#onchange)|根据不同断点，设置索引值。例如lg横向断点下展示3张图片，即当displayCount=3时，当前显示索引为index的图片组（包含index, index+1, index+2），此时返回最右侧索引应为index+2。|

重复轮播布局效果如下图，实现方案和示例代码请参考[轮播布局](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-page-layout#section17659141914012)。

|横向断点|sm|md|lg|
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/26TBXuAPTq2dDmC8o1w12Q/zh-cn_image_0000002800685188.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F8F918D81EEAB1C67BEA377A9759F0F4789EBE73D4871A479CE72AA71877B22 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/mx3TOV6dRIO2K6G4iAyuvg/zh-cn_image_0000002800685196.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=736951666757C83DBD031B9362CB0C01A4E8FB22FBCE4AD06CE559F8B6D432EB "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/jWLr_vH-Rt-hVmN2YuMiEA/zh-cn_image_0000002829205045.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EA81C8988FBF6B903E27335333F5C60920F4346BBB57F008959C1757232CD1E "单击放大")|

## Grid

|属性|说明|
|:---------------------------------------------------------------------------------------------------------------------|:---------------|
|[columnsTemplate](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid#columnstemplate)|设置不同断点下网格布局列的数量。|
|[rowsTemplate](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid#rowstemplate)|设置不同断点下网格布局行的数量。|
|[columnsGap](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid#columnsgap)|设置不同断点下的列间距。|
|[rowsGap](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid#rowsgap)|设置不同断点下的行间距。|

重复网格布局效果如下图，实现方案和示例代码请参考[网格布局](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-page-layout#section1373617413916)。

|横向断点|sm|md|lg|
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/HMFIudqaR6CPa-OqLKa6BQ/zh-cn_image_0000002800685198.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE7EAED8DF1577406B66674CB12163181E1C46A39023AA524E5898F7DBD88547 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/Z6Fk8ft7QhCaVWF0naoS4g/zh-cn_image_0000002829085107.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E41A67256DA6AA5E3765B2D4BD7CF9CD282A20E7A3C8BE9797A2253D129A838 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/-SX17y0GSwu4QlxlwebF1A/zh-cn_image_0000002829205041.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B3B716B2A61EB71131AB09144C7A8F7B2537FF4E6ED9D9C38002F5ECA3C5789 "单击放大")|

## SideBarContainer

|属性|说明|
|:-----------------------------------------------------------------------------------------------------------------------------------------------|:----------------|
|[showSideBar](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer#showsidebar)|设置不同断点下侧边栏是否默认显示。|
|[SideBarContainerType](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer#sidebarcontainertype枚举说明)|设置不同断点下容器内侧边栏样式。|
|[sideBarWidth](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer#sidebarwidth)|设置不同断点下侧边栏的宽度。|
|[minSideBarWidth](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer#minsidebarwidth)|设置不同断点下侧边栏最小宽度。|
|[maxSideBarWidth](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer#maxsidebarwidth)|设置不同断点下侧边栏最大宽度。|

侧边栏布局效果如下图，实现方案和示例代码请参考[侧边栏](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-page-layout#section10393142415418)。

|横向断点|sm|md|lg|
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/2K5l_RgaS3OXsmq1JcCyZQ/zh-cn_image_0000002800685210.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A2580D3C4AFA3F785A9EAF71439D93679B4DF8EB97F1628E8FB61B2B20B9463 "单击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/_veWY5iFRHuQE7kAi6jVyQ/zh-cn_image_0000002800525230.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CFF6CA0BC5B7080F579C100D0031207D80330192695CE7244332959229CFE1C "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/RR1du6BkTCicZA2R1_LSCA/zh-cn_image_0000002829085109.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B9361B5505B0C2FF3DBEE7BE0ACB53C2CFDFB5E606A77CFA27DD91C0EAF6F19 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/1rdhbn3rQVK13eK4rzvQ_w/zh-cn_image_0000002800525262.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=76D209007A23C374E6F8924AB5FA4F0A08345924CEEB03863D0BCDA51AD43657 "单击放大")|

## Navigation

|属性|说明|
|:---------------------------------------------------------------------------------------------------------------------------|:---------------------|
|[mode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation#mode9)|设置不同断点下导航栏的显示模式：单栏或双栏。|
|[navBarWidth](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation#navbarwidth9)|设置不同断点下导航栏的宽度。|

单/双栏布局效果如下图，实现方案和示例代码请参考[单/双栏](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-page-layout#section631723412132)。

|横向断点|sm|md|lg|
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|布局说明|导航栏和内容区单栏显示|导航栏和内容区分栏显示 导航栏宽度50%|导航栏和内容区分栏显示 导航栏宽度50%|
|布局效果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/iQpLxjcTTcei-_hH91s8yA/zh-cn_image_0000002800685186.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=0696FFEF32D74B4DB134B2BC7A66FE23433B7EB29963518EBF3E1E01ABEEFC7B "单击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/IO7GiBZXT1awc7RgE1uLkw/zh-cn_image_0000002829205053.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=327CE666D181D4C31BE77F99DC029A438F93B8551A8733525A49921BE9443260 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/h1e7ns8aR-KUUEXStGn9kw/zh-cn_image_0000002829085111.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CA30BF60883D762B66255001E643321378DACFBAE2352AE99988A4F6854540A "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/8QJk0kyeRmChS2tmWxa4Zg/zh-cn_image_0000002829205047.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDB457F7CA14ED455FF3F100D3E1E509085A0E2C01A503BE75EBD154170A9C6B "单击放大")|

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

三分栏布局效果如下图，实现方案和示例代码请参考[三分栏](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-page-layout#section5436540101314)。

|横向断点|sm|md|lg|
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|布局效果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/Yn6ObQ1KQ0SVYTr3-nCIMg/zh-cn_image_0000002800525234.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F923B3B9A355EA385ECB4C7FAE8B745CCEE5E5A1967F75607D12DE6F0F9BDE7 "单击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/t7VfBF7HQMO6XbV8hyTM1g/zh-cn_image_0000002800525244.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=6564F17B74590DCF3EF08D8A8C5B0CDDFF37A6E3CDDA372664C63528B4C6E14F "单击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/o5obCGKKSC-9Kj5OqdBOuw/zh-cn_image_0000002800525250.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEB49E0C22E9689089633B1D404D37C6EB89F19E76F8E057F02741B803ED3E19 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/7cEBT79kRJmwFKS-GkqEvg/zh-cn_image_0000002800525256.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE6FB98414C5186299423D519E8CA731EA8ACEBB9925E1CD7D7DA564EEBA51FE "单击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/R57aQ_96QvCMG9FdY29pFQ/zh-cn_image_0000002800525232.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC302FE6F84DDBD3C3D059364DDBD77BEA7CE45DA65237D293FCC362EEFB2839 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/JaYy-8xBQpuZ_EJAl7_wkw/zh-cn_image_0000002829205067.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=C387F0D09A9966C681148DCC74C6230CAFD9C397CD6A262FA047C26F7EC2A0C9 "单击放大")|

## Tabs

|属性|说明|
|:---------------------------------------------------------------------------------------------------------------|:---------------------------------------------|
|[vertical](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-tabs#vertical)|设置不同断点下Tabs为横向或纵向。|
|[barPosition](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-tabs#tabsoptions15)|设置不同断点下Tabs的页签位置。|
|[barMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-tabs#barmode)|设置不同断点下TabBar的布局模式，以及Scrollable模式下TabBar的布局样式。|
|[barWidth](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-tabs#barwidth)|设置不同断点下TabBar的宽度。|
|[barHeight](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-tabs#barheight)|设置不同断点下TabBar的高度。|

底部/侧边导航布局效果如下图，实现方案和示例代码请参考[底部/侧边导航](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-page-layout#section498443175014)。

|横向断点|sm|md|lg|
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|布局效果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/l4wphHJHSumhWgXnSBA6gA/zh-cn_image_0000002829205049.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD2817495433C05AD88259A63B1D5845DD7C800CB575F9E0A24F5DBC7A02035E "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/BxlchUf9RaqXfxSfGhfUqA/zh-cn_image_0000002829085113.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=59D6DCF52640A3FD90B9A9776950D19AFBACE170A1797175094FB980EA53286E "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/FmzEdd4aQGCzgSlzgLFJ0Q/zh-cn_image_0000002800685204.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FCD4E9B76E94304D5A9300645154A62800C6991533AAA91F2E2C43430A4680B "单击放大")|

## GridRow/GridCol

栅格系统由容器组件GridRow和子组件GridCol组成，通过调整不同的属性可以实现挪移布局和缩进布局。

|GridRow属性|说明|
|:-----------------------------------------------------------------------------------------------------------------------|:------------------|
|[columns](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-gridrow#gridrowoptions对象说明)|设置不同断点下栅格容器划分的布局列数。|
|[breakpoints](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-gridrow#gridrowoptions对象说明)|设置断点的划分阈值与横向断点一致。|

|GridCol属性|说明|
|:------------------------------------------------------------------------------------------------------------------|:-----------------|
|[span](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-gridcol#gridcoloptions对象说明)|设置不同断点下栅格子组件的占用列数。|
|[offset](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-gridcol#gridcoloptions对象说明)|设置不同断点下栅格子组件的偏移列数。|
|[order](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-gridcol#gridcoloptions对象说明)|设置不同断点下栅格子组件的序号。|

**挪移布局**

插图和文字组合布局效果如下图，实现方案和示例代码请参考[插图和文字组合布局](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-page-layout#section12847170175118)。

|横向断点|sm|md|lg|
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|布局效果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/doxAEXDIQQiS-Peqc3vDVg/zh-cn_image_0000002829205059.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=52EF6CC92A250EACE5A90F392D263F40BAD15EF3BD91C41A8C57EE87474E8974 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/5ItcAv7fSH2ILGh1JBE41Q/zh-cn_image_0000002800525228.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDC6A955241C0751A6E1AF4DCCC9F79371C6B1F03CD1AFEFD5CFA9664DAA2974 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/L1445oKoS3aFU_TEodsNgw/zh-cn_image_0000002829205073.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=C849CCDFFC31CD41FDC4E63EA7ED649BCAB15CD1FA57866570E058853DE4A5D8 "单击放大")|

**缩进布局**

单列列表布局效果如下图，实现方案和示例代码请参考[缩进布局](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-page-layout#section74801750591)。

|横向断点|sm|md|lg|
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|布局效果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/4elDDo93RVqgNAxqtAAfAg/zh-cn_image_0000002800685208.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=17780ADDE74E211306E5EAD774E31630A6C0C5F62C7E98729DF654083C961069 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/xmoat39PRc-4RxBS6gtVtw/zh-cn_image_0000002800685202.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBC085E21716AEC6F24FF7D9AAE74AF0CAE68BC8A6EE80C6AE258D0E81387FEA "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/RMcRKs3hSJmLtptap8qO2w/zh-cn_image_0000002800525242.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2B867A29F506A05291B8E25B0CDBF882AC5C7F7A9D00629F191B64295CEDEED "单击放大")|

## 示例代码

* [基于一多能力实现响应式布局](https://gitcode.com/harmonyos_samples/ResponsiveLayout)

