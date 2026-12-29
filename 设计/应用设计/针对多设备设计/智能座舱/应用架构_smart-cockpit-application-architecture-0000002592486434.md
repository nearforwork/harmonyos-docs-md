# 应用架构

应用架构是应用对外呈现的基础结构，是系统风格的体现形式之一。通常情况下，三方应用一级界面建议跟车载鸿蒙自研应用保持类似架构，并遵循人因建议的最小图标、字号、热区大小等，保证应用整体体验一致性和操作的易用性，同时在多尺寸与比例的屏幕下要做好响应式布局，避免内容被不同屏幕截断而影响实际使用体验。典型应用架构包括：一级界面框架、侧边栏、内容区。

## 一级界面框架

从车载场景高效操作的角度，建议全屏状态的一级界面框架由侧边栏 + 内容区构成，应用需进行适配调整。界面也需要灵活适配多屏幕比例，避免由于写死某一比例而导致界面显示内容被截断，详细规格请参阅[响应式布局方法](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/EDHKDi5ZR5-iABeRUGMIvg/zh-cn_image_0000002636135284.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=7645D3F85CB12D4CEC8EB2AFC41F3121F72B731534E8D01CA50CEC6E87A283C9 "点击放大")

应用界面需要适配多屏幕比例下的分屏状态，根据断点栅格调整界面布局，若分屏内的窗口宽度 < 8栅格或4栅格，需把应用TAB从侧边挪移至底部，下图建议如下布局自适应，详细规格请参阅[布局基础-断点系统](https://developer.huawei.com/consumer/cn/doc/design-guides/design-layout-basics-0000001795579413#section525952492)、[响应式应用架构](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-structure-0000001748539684#section19123151211225)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/672F9BZtRu2-JXcHozIozA/zh-cn_image_0000002623350033.jpg?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=396B5E08540EB9802B0947A7B917DB238D4FE44DE74C705637F1A550312F200F "点击放大")

侧边栏布局建议TAB图标和名称左右布局，同时可以聚合应用名、搜索框等应用需要放置的功能组件入口，但需要注意部分屏幕左下角可能会被方向盘遮挡，该区域需谨慎放置重要功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/OqrY8Y3rQdGckbxiyaRkUA/zh-cn_image_0000002592750606.jpg?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=09A32A0B33D041E047FCC090474BB8C4077A6D4ACB9D6C878E7B418F3FB8258E "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/qXLgT1ZpSlSmgd3xcQWWpw/zh-cn_image_0000002623190155.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=E119E47FD3A4C0F109E6D4BEA64DEE90FCD78B4F38FE63A372D1783ED72C79B2 "点击放大")

推荐（侧边栏布局）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/i6Fa4dcKRVi650Nh9OjPJw/zh-cn_image_0000002592910518.jpg?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=79596C43461D0B34B3AE57D5CD04052199F9EBC8546C19946732AABE312DF0B8 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/-0zdUGqeQnq1FpZoBZvLig/zh-cn_image_0000002623350035.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3D2B35F1E3186443AECF3974E8047D8AB34436693F2A28E8388587B0C739928 "点击放大")

不推荐（应用直接采用手机布局横向拉宽，极大影响TAB页签操作易用性）

## 内容区

内容区主要承载应用生态的各类图文视频等内容，分为效率型和沉浸型，如下提供几种建议布局，具体以生态APP自身应用布局为准。效率型内容区建议采用宫格/列表组合搭配布局，显示效率更高，支持横纵滑动与自适应；也可以继续增加分栏，提高操作效率。下图仅为示意，具体以APP实际功能布局为准。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/rCsf20mlRXGj8-oet77abA/zh-cn_image_0000002592750608.jpg?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F86F6C031A760B46907757E0D4AE801F54A2DC4BA6624594794B10DF90254CA "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/fW-ZAOkVRxSDk3mPHnupqg/zh-cn_image_0000002623190157.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=3597B785F75C6E7F59BE284C0E886F3B877D64BEE1CEE840C8D84CFCE4E0BA43 "点击放大")

推荐（宫格/列表布局）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/3kuvqjqWTbuui1ItdN8Okg/zh-cn_image_0000002592910520.jpg?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EB471128B2234514740379BD5BFE32F71270EFE25746052E5C1C2868425980E "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/JYD8vVnpSsCm175R_Fi1Mg/zh-cn_image_0000002623350037.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=16C50C9C358B4C6DA515FE2CD79D95AC7A0DD8D1B0C042829FA51236CEF4AD4D "点击放大")

推荐（双分栏）

沉浸型内容区可采用多种沉浸方式布局，增强整体视觉美感，下图仅为示意，具体以APP实际功能布局为准。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/qoIkjgyPS064OcuguZTFFA/zh-cn_image_0000002592750610.jpg?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=13656CB933597C069663C150C46A607F1BF94F6D56627221CACAD78E01F017B9 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/LbM2ThzvTfO5q3TMlXqHTg/zh-cn_image_0000002623190159.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=53D4008826ECDD334422352EC495447E8DD479086F5B85D7B4DBFD6D16D57047 "点击放大")

推荐（沉浸布局）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/D2O1IpgrQ-qLFEMrskyfFA/zh-cn_image_0000002592910522.jpg?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=E57D0607EC1D65665D92DE70033ED007E6473D748180A481D0CD78B6FB428CC9 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/hufR5z7LQySQrRZnudITug/zh-cn_image_0000002623350039.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=D14A99C08ADAB3E6B223193BECDED8B27D866C493798D0C4B82803E3FCEDF025 "点击放大")

不推荐（若采用列表形态，需做好分栏分列处理，不建议一列直接拉宽适配宽度）

