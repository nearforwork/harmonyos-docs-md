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
|布局效果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/vYEeypwbTbaw_D8W3T6ccA/zh-cn_image_0000002321147982.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=85AA10282C0CB1B451E60ADD21C266421AA950AD6303F4D54F5F2889BAF71CAF "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/Jj0HLtV0TQi4McMJjUuOvA/zh-cn_image_0000002355266521.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD6E29E295586B0D9C94075FE9F6C3324C040E9F46D894AEE3FA09ACBE372CA4 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/z_hFTVjYTtSOAzUtSwVRHA/zh-cn_image_0000002321307802.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A7909384C0B2CA14FD8B0E5A972C4FA8E33D3D0BC155EA38212D9F771DF4F61 "点击放大")|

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
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/uscAkr2-QJGRqjKM_wz6PA/zh-cn_image_0000002355146665.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F631142E10F4001B9F6AF278AD3F536E46CB2044FCBE64C3D5FD41279A574CF "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/7-xYb0EKSFO20Z3ciK4XxA/zh-cn_image_0000002321147986.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=69F91D94035D9C501C82450A82E3020B31792AA742C232A2076C51FA06133991 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/ct6DwqrAQKqsK0skc1g7ag/zh-cn_image_0000002355266525.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=56F624ED5A3628650C6ADA0E6790D06FDB10C020411A2016EEF02EC9BAA65FEC "点击放大")|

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
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/L_KUZbjaQgq0LFAIcMNIbA/zh-cn_image_0000002321307814.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=C421351A14418D44C1D51C3BDFE2FE6687876EBEF09C4073181713B066847B5D "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/ZHNI7T83Qcuiu0Ov7T9B_w/zh-cn_image_0000002355146681.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B8C87643EFC0EF44CD199ECF14D6B207C8C0E0A36E6E255452FEDF108641FC3 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/OvpbXG6rS3uodu6RKnut6Q/zh-cn_image_0000002321147998.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCBBA6D8811A60B50AB5C7D7C33F39A34B368B77198EC05B5D92F4078457CA52 "点击放大")|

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
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/kzkMlFoOTy-IUIL2r_9HzA/zh-cn_image_0000002355266549.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=14C3545B474AA0F78A4AB127E6027408994C49504A736ABC07B69CD74CBAF374 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/t9b9imaQR9mC4ORd_rKm9g/zh-cn_image_0000002321307858.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2A8648AC1EE45CA788EFFAFAA5511291B4F5301D3D707C2F0B2C517DD3DBD9F "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/fXFry8HBRuSQBd-9GzwE0g/zh-cn_image_0000002355146725.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=31AAE6FCAFDF3B03EA2321C4A40C1E89D10C7CF5DF5843FA5088753DC9673E31 "点击放大")|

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
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/OYQ_-9AMS_2cTgvhszdqxA/zh-cn_image_0000002321148054.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=9EEC255E35FFF9E680E433FBBCB9F9A78E28A5B0B1BCA4C920DFDA048FE31103 "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/AN7CJltbTzCU75OcnDIsTg/zh-cn_image_0000002355266589.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=82891D2F6A3BAF99E5C0D4DC28952C95073EDDD37BB6A6778436BF3973857322 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/f3o1ooPxTs6QEaCZtmeJUA/zh-cn_image_0000002321307870.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=F14E1DB825F2B4E2A1A1FDEFF0A9CA796418C76EAC36E65ACC9EF0D47B65F024 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/aHaiQ25qR42j8zCjQ54fqg/zh-cn_image_0000002355146741.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A3F6EC4787A9DFE0E30BD0E9CAA53E8CA19D1875AC42C1BB6712D41484FC1E4 "点击放大")|

## Navigation

|属性|说明|
|:---------------------------------------------------------------------------------------------------------------------------|:---------------------|
|[mode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation#mode9)|设置不同断点下导航栏的显示模式：单栏或双栏。|
|[navBarWidth](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation#navbarwidth9)|设置不同断点下导航栏的宽度。|

单/双栏布局效果如下图，实现方案和示例代码请参考[单/双栏](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-page-layout#section631723412132)。

|横向断点|sm|md|lg|
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|布局说明|导航栏和内容区单栏显示|导航栏和内容区分栏显示 导航栏宽度50%|导航栏和内容区分栏显示 导航栏宽度50%|
|布局效果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/RellCSAgTv-ky-TXr_rfmQ/zh-cn_image_0000002321148066.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=71401DF562B647E15DC3EBF48CD78561C269274409E4037577333CEF3380C595 "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/mbtDOeKcQ7KPhU8R5WFj9g/zh-cn_image_0000002355266597.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=57EAAF318218C418C6B588CC43A5231E6363525F50C2E3E40B1E6A8C3AB86215 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/vWUsAfN8SpqMGHAbpPjoqg/zh-cn_image_0000002321307874.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=C498C6E9A464A62D3E2F4D6040B05D3171CD3456CDD835FFA700A59B8DE3F399 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/PPHnZIgLTBaS6PmftJwQMw/zh-cn_image_0000002355146753.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC3D9437CEF49984AAF0BCB81B53205E0E78E2898EB5B40B9E16C186E7396E64 "点击放大")|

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
|布局效果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/mVctGkEeSMCEYsNBxTa-SA/zh-cn_image_0000002321148086.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AAC12E61E5E334B4E21CC4FAE0CB69A606EEB19A66BF9EDE94D23424C1187B8 "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/6kOW0YMBRLSgrto1dB-LfA/zh-cn_image_0000002355266609.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=D026DE2FA26DAB1361B6076DF57BBA2981C63339A6A598443C8FF4540D3CF3DA "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/NMcz8z6jRQ2ed3SsWon47g/zh-cn_image_0000002321307890.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=665DB2BE54C71DD17235694832A0ABD889C8136D2A0ACF06B2B6A48F5F29B547 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/BYpL8nZpQ5O7ySc8pFDfDQ/zh-cn_image_0000002355146765.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=F604EE0BE60C4E16D6F8F22C6AEA66D1608D70FDE0DD66BC3F2B5D6F98EE4F2B "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/NjuMHfGeSiCMNV0GIcQnLQ/zh-cn_image_0000002321148106.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=D181E423FAA5A0FC5420D3AE9D929FEFA313B520EF5515834F29F86F1E13853E "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/WnE9ZzKsS5yzFOoshTi4fg/zh-cn_image_0000002355266625.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=36A6625E62C9D47CD960934A953633515FB702B40699F7EF4632413FB2097447 "点击放大")|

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
|布局效果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/TYJexAaEQgSyFBpay3vZSA/zh-cn_image_0000002321307914.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB214045B8DEDBF9CCACBDA934C6B56137B67C0B5134C67920A2DDB66F56897E "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/Zvj0R-RUTdCchrPJ9l5YRw/zh-cn_image_0000002355146781.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=188811276CD0812CB5558EE028E58B965E1E526549A9A9F30BE15DE17CA1C6A5 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/N-qgyggkQoivusdUVTsgFA/zh-cn_image_0000002321148118.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCB52948A256CA28EBA26E2DB2E3E4E58273F883A54E603233862ECC50816DF2 "点击放大")|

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
|布局效果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/iiXVGdf8Sq2sMu43S0Kb1w/zh-cn_image_0000002355266629.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DC570FB2657991729F007B30B93B9CFCA83B37D04B006BD3CEDD301EE898813 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/7RQXfJSyT1mHSls3pl1DLw/zh-cn_image_0000002321307922.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=B96E4643AF6B98690142C7D8E554EB9C449EE6FBD4932DCD8758BF14C55C7F83 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/Rnjpl1WCRqmDu4oiSrcGzg/zh-cn_image_0000002355146789.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD906D6F254CD032836DA0A3F681C7A319DD1E20DA120BF8A479853A918EF431 "点击放大")|

**缩进布局**

单列列表布局效果如下图，实现方案和示例代码请参考[缩进布局](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-page-layout#section74801750591)。

|横向断点|sm|md|lg|
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|布局效果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/0YTrz6I2SVKeKG64D5nMkA/zh-cn_image_0000002321148130.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC96D2F81EE44D3A35A1DF8F2771E5C33BC7C0DB56DD715F7D354507CA0911BC "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/KlWWZWxqQzev4DEymUUceQ/zh-cn_image_0000002355266649.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=92B47924C1840B9CC5F8CDBCC38E088F5427F8B85BDA1BEDDE202C600EC2E3B8 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/8AXTG8-dSxOsCRGpG5c-uw/zh-cn_image_0000002321307930.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=4451D0369427CFDA6C5AD05AF7753819AC6B70E917D51CB52DEAC98AD4FA7130 "点击放大")|

## 示例代码

* [基于一多能力实现响应式布局](https://gitcode.com/harmonyos_samples/ResponsiveLayout)

