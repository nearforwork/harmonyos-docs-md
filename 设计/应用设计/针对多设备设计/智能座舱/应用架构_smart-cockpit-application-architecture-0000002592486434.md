# 应用架构

应用架构是应用对外呈现的基础结构，是系统风格的体现形式之一。通常情况下，三方应用一级界面建议跟车载鸿蒙自研应用保持类似架构，并遵循人因建议的最小图标、字号、热区大小等，保证应用整体体验一致性和操作的易用性，同时在多尺寸与比例的屏幕下要做好响应式布局，避免内容被不同屏幕截断而影响实际使用体验。典型应用架构包括：一级界面框架、侧边栏、内容区。

## 一级界面框架

从车载场景高效操作的角度，建议全屏状态的一级界面框架由侧边栏 + 内容区构成，应用需进行适配调整。界面也需要灵活适配多屏幕比例，避免由于写死某一比例而导致界面显示内容被截断，详细规格请参阅[响应式布局方法](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/EDHKDi5ZR5-iABeRUGMIvg/zh-cn_image_0000002636135284.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=CAD9C20F3DC5D5F36F2928E7EDE6101F2263D17402135AF05257A8328788789A "点击放大")

应用界面需要适配多屏幕比例下的分屏状态，根据断点栅格调整界面布局，若分屏内的窗口宽度 < 8栅格或4栅格，需把应用TAB从侧边挪移至底部，下图建议如下布局自适应，详细规格请参阅[布局基础-断点系统](https://developer.huawei.com/consumer/cn/doc/design-guides/design-layout-basics-0000001795579413#section525952492)、[响应式应用架构](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-structure-0000001748539684#section19123151211225)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/672F9BZtRu2-JXcHozIozA/zh-cn_image_0000002623350033.jpg?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=2311EE2C1A123D7DC48B9B81C3AEA9808CEA03CDE62F525B6CF218AFB8432283 "点击放大")

侧边栏布局建议TAB图标和名称左右布局，同时可以聚合应用名、搜索框等应用需要放置的功能组件入口，但需要注意部分屏幕左下角可能会被方向盘遮挡，该区域需谨慎放置重要功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/OqrY8Y3rQdGckbxiyaRkUA/zh-cn_image_0000002592750606.jpg?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=61EEA76C25B090303583E8DD1512ADA850D3E8FC3A23A8AED8D991F56C6418F7 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/qXLgT1ZpSlSmgd3xcQWWpw/zh-cn_image_0000002623190155.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A8D7D2D7414E20B86C4B4E2ED7E1AD45CC206C81AAD7F0BD98261B1A4EAC034 "点击放大")

推荐（侧边栏布局）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/i6Fa4dcKRVi650Nh9OjPJw/zh-cn_image_0000002592910518.jpg?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5E79031EEA3634932151CDEFAEB9CF65C3878F0BA3DFF8EB269849C14819887 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/-0zdUGqeQnq1FpZoBZvLig/zh-cn_image_0000002623350035.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=33DD777437035FD3B75C21260DBE4516D7396266126993203BF78DB104021781 "点击放大")

不推荐（应用直接采用手机布局横向拉宽，极大影响TAB页签操作易用性）

## 内容区

内容区主要承载应用生态的各类图文视频等内容，分为效率型和沉浸型，如下提供几种建议布局，具体以生态APP自身应用布局为准。效率型内容区建议采用宫格/列表组合搭配布局，显示效率更高，支持横纵滑动与自适应；也可以继续增加分栏，提高操作效率。下图仅为示意，具体以APP实际功能布局为准。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/rCsf20mlRXGj8-oet77abA/zh-cn_image_0000002592750608.jpg?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8DE36C68F0EDEC5379D056603DC402390239C102174C2E17FE15D56DDDFE42B "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/fW-ZAOkVRxSDk3mPHnupqg/zh-cn_image_0000002623190157.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=C770207A13EE184BBFB8945083369195786B25793D758BA7ED16E9BE70FE037F "点击放大")

推荐（宫格/列表布局）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/3kuvqjqWTbuui1ItdN8Okg/zh-cn_image_0000002592910520.jpg?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5FC00D0D7C16A6BC500447B55B7307BF5858799E8EDFA3FFA3B86D1DBAD7151 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/JYD8vVnpSsCm175R_Fi1Mg/zh-cn_image_0000002623350037.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=449A4294C467745DF2670FBF47918BA5D3175079191CD609582658C975783C83 "点击放大")

推荐（双分栏）

沉浸型内容区可采用多种沉浸方式布局，增强整体视觉美感，下图仅为示意，具体以APP实际功能布局为准。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/qoIkjgyPS064OcuguZTFFA/zh-cn_image_0000002592750610.jpg?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4D004BDCCE40334E3BDD3EA735C582E27B97FF2150022EB2E5F2A2124885437 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/LbM2ThzvTfO5q3TMlXqHTg/zh-cn_image_0000002623190159.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=94EA3AD30A2139FFEC5C756F0FFF2DA0404A862A8EE455EC01F0DF8A310A1E7E "点击放大")

推荐（沉浸布局）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/D2O1IpgrQ-qLFEMrskyfFA/zh-cn_image_0000002592910522.jpg?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FB3B1DA29B1F6B4B0365F15F69659A1F88DB6F2C3E9DF88CBA756F7491524FB "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/hufR5z7LQySQrRZnudITug/zh-cn_image_0000002623350039.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8FB124701BF067AC466B689FE641F50567E891B01213337E2BE1EA1A0E4CBC0 "点击放大")

不推荐（若采用列表形态，需做好分栏分列处理，不建议一列直接拉宽适配宽度）

