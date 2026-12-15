# 应用架构

应用架构是应用对外呈现的基础结构，是系统风格的体现形式之一。通常情况下，三方应用一级界面建议跟车载鸿蒙自研应用保持类似架构，并遵循人因建议的最小图标、字号、热区大小等，保证应用整体体验一致性和操作的易用性，同时在多尺寸与比例的屏幕下要做好响应式布局，避免内容被不同屏幕截断而影响实际使用体验。典型应用架构包括：一级界面框架、侧边栏、内容区。

## 一级界面框架

从车载场景高效操作的角度，建议全屏状态的一级界面框架由侧边栏 + 内容区构成，应用需进行适配调整。界面也需要灵活适配多屏幕比例，避免由于写死某一比例而导致界面显示内容被截断，详细规格请参阅[响应式布局方法](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/EDHKDi5ZR5-iABeRUGMIvg/zh-cn_image_0000002636135284.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=B798DB5F5E712C8D9A7ADE928EAE23E7AE588F3A2EBA687F62D5340C7C2F1210 "点击放大")

应用界面需要适配多屏幕比例下的分屏状态，根据断点栅格调整界面布局，若分屏内的窗口宽度 < 8栅格或4栅格，需把应用TAB从侧边挪移至底部，下图建议如下布局自适应，详细规格请参阅[布局基础-断点系统](https://developer.huawei.com/consumer/cn/doc/design-guides/design-layout-basics-0000001795579413#section525952492)、[响应式应用架构](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-structure-0000001748539684#section19123151211225)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/672F9BZtRu2-JXcHozIozA/zh-cn_image_0000002623350033.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=04B4C182A38D032C42BA3E2DE5C50CC7C50E9670175D71DDD643204EBF8FFF3D "点击放大")

侧边栏布局建议TAB图标和名称左右布局，同时可以聚合应用名、搜索框等应用需要放置的功能组件入口，但需要注意部分屏幕左下角可能会被方向盘遮挡，该区域需谨慎放置重要功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/OqrY8Y3rQdGckbxiyaRkUA/zh-cn_image_0000002592750606.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BFE1A83D1BC28B93E5107D4FBD7F26433339D01534E5A8A1C05968D65DC7138 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/qXLgT1ZpSlSmgd3xcQWWpw/zh-cn_image_0000002623190155.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=C87E087D76C60627D3A5DB2DF2A143684C8CA5C6771CBE0B9A2525F3D574CD5E "点击放大")

推荐（侧边栏布局）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/i6Fa4dcKRVi650Nh9OjPJw/zh-cn_image_0000002592910518.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=A13757402B2EA9AC6C633AB5349BB9665BB2C430F5F15AF920AF6EB3A150763D "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/-0zdUGqeQnq1FpZoBZvLig/zh-cn_image_0000002623350035.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=93480A8B28D47DC0C930AA0BE9D2224A5A69E204217902E5BB10C1004C736A33 "点击放大")

不推荐（应用直接采用手机布局横向拉宽，极大影响TAB页签操作易用性）

## 内容区

内容区主要承载应用生态的各类图文视频等内容，分为效率型和沉浸型，如下提供几种建议布局，具体以生态APP自身应用布局为准。效率型内容区建议采用宫格/列表组合搭配布局，显示效率更高，支持横纵滑动与自适应；也可以继续增加分栏，提高操作效率。下图仅为示意，具体以APP实际功能布局为准。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/rCsf20mlRXGj8-oet77abA/zh-cn_image_0000002592750608.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC5493BD022CD1C8491AFC6E7D8850F7986D29EFA27CA09E23BED4A4DC6F69DE "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/fW-ZAOkVRxSDk3mPHnupqg/zh-cn_image_0000002623190157.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=61BB17D9BE491A1538E01D5A6A2159516141ABBA7EADDF65464A9C2FC2A2BF16 "点击放大")

推荐（宫格/列表布局）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/3kuvqjqWTbuui1ItdN8Okg/zh-cn_image_0000002592910520.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6E1B25DF9B21AA7829391C4E7F4A3B8C05758C5926306791AAA30A704491F91 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/JYD8vVnpSsCm175R_Fi1Mg/zh-cn_image_0000002623350037.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=98FA18E9C9A75E116922283D944411F5B3834081BCB72FBBC583A4612A051621 "点击放大")

推荐（双分栏）

沉浸型内容区可采用多种沉浸方式布局，增强整体视觉美感，下图仅为示意，具体以APP实际功能布局为准。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/qoIkjgyPS064OcuguZTFFA/zh-cn_image_0000002592750610.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=6056661E5B66CD12CFBF9927B2AD1AA3B2C5A63ED3A1A6226D2425A3FF942828 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/LbM2ThzvTfO5q3TMlXqHTg/zh-cn_image_0000002623190159.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=B234D55B9B5453FD44F6131348689B391C5AA3D04E59F98545F9584F0032DF28 "点击放大")

推荐（沉浸布局）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/D2O1IpgrQ-qLFEMrskyfFA/zh-cn_image_0000002592910522.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=AACF6286EF69A7E5E425A30285F6E7F3E6CA709486886BC6CB8A1BDDA6A88F0C "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/hufR5z7LQySQrRZnudITug/zh-cn_image_0000002623350039.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EE526B7D007E6CF8F04C80CB8301579D3F3FEEBB74D4FF3238A800AA2FFEDD9 "点击放大")

不推荐（若采用列表形态，需做好分栏分列处理，不建议一列直接拉宽适配宽度）

