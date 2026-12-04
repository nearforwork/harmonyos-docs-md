# 应用架构

应用架构是应用对外呈现的基础结构，是系统风格的体现形式之一。通常情况下，三方应用一级界面建议跟车载鸿蒙自研应用保持类似架构，并遵循人因建议的最小图标、字号、热区大小等，保证应用整体体验一致性和操作的易用性，同时在多尺寸与比例的屏幕下要做好响应式布局，避免内容被不同屏幕截断而影响实际使用体验。典型应用架构包括：一级界面框架、侧边栏、内容区。

## 一级界面框架

从车载场景高效操作的角度，建议全屏状态的一级界面框架由侧边栏 + 内容区构成，应用需进行适配调整。界面也需要灵活适配多屏幕比例，避免由于写死某一比例而导致界面显示内容被截断，详细规格请参阅[响应式布局方法](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/EDHKDi5ZR5-iABeRUGMIvg/zh-cn_image_0000002636135284.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1A01C4B1DD9D2BFC526C17BB865856CCDA57134071C5C82F48661E182E6CAF2 "点击放大")

应用界面需要适配多屏幕比例下的分屏状态，根据断点栅格调整界面布局，若分屏内的窗口宽度 < 8栅格或4栅格，需把应用TAB从侧边挪移至底部，下图建议如下布局自适应，详细规格请参阅[布局基础-断点系统](https://developer.huawei.com/consumer/cn/doc/design-guides/design-layout-basics-0000001795579413#section525952492)、[响应式应用架构](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-structure-0000001748539684#section19123151211225)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/672F9BZtRu2-JXcHozIozA/zh-cn_image_0000002623350033.jpg?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC2B30EB21CBD6DE7A8730E9D4E0B395BFEE9D77F79EA52CC29A35EA53CB4DFE "点击放大")

侧边栏布局建议TAB图标和名称左右布局，同时可以聚合应用名、搜索框等应用需要放置的功能组件入口，但需要注意部分屏幕左下角可能会被方向盘遮挡，该区域需谨慎放置重要功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/OqrY8Y3rQdGckbxiyaRkUA/zh-cn_image_0000002592750606.jpg?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E7798BBA7D39BA7C876C4686F7CEC4C577866A813AE2D85503DFF09499A2364 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/qXLgT1ZpSlSmgd3xcQWWpw/zh-cn_image_0000002623190155.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3F70ABC5E6D8B9E71B4E48754E7299058D4C0F632A06ED7BD7CB0A954EFF07C "点击放大")

推荐（侧边栏布局）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/i6Fa4dcKRVi650Nh9OjPJw/zh-cn_image_0000002592910518.jpg?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=956717AC155D65C87C9943020EE4AD2146C8BBCB6289B99D1D960727620AA4D1 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/-0zdUGqeQnq1FpZoBZvLig/zh-cn_image_0000002623350035.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=4491E0DC3D19D04E66DC7D91366C38970E4C716005DA1DF77D3887D94E92D95F "点击放大")

不推荐（应用直接采用手机布局横向拉宽，极大影响TAB页签操作易用性）

## 内容区

内容区主要承载应用生态的各类图文视频等内容，分为效率型和沉浸型，如下提供几种建议布局，具体以生态APP自身应用布局为准。效率型内容区建议采用宫格/列表组合搭配布局，显示效率更高，支持横纵滑动与自适应；也可以继续增加分栏，提高操作效率。下图仅为示意，具体以APP实际功能布局为准。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/rCsf20mlRXGj8-oet77abA/zh-cn_image_0000002592750608.jpg?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=1567FB297CFC64B5A61DB23AE038F1157D94493C7918616F38B456B3E64E902D "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/fW-ZAOkVRxSDk3mPHnupqg/zh-cn_image_0000002623190157.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AB111FC4BB2768FD268DF9A894B807A7FB8A389A3D8682CFDB26B14F7257356 "点击放大")

推荐（宫格/列表布局）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/3kuvqjqWTbuui1ItdN8Okg/zh-cn_image_0000002592910520.jpg?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=4ADEB9BB820DF3AD9CDACE7F0B382B3FFCDBC3196A16D413EACBA659B689DEA6 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/JYD8vVnpSsCm175R_Fi1Mg/zh-cn_image_0000002623350037.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=13B5D21D8CFD24F18368D3D2D8D45A00AC12C2281BFDED4F713F761381018F88 "点击放大")

推荐（双分栏）

沉浸型内容区可采用多种沉浸方式布局，增强整体视觉美感，下图仅为示意，具体以APP实际功能布局为准。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/qoIkjgyPS064OcuguZTFFA/zh-cn_image_0000002592750610.jpg?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9ABF85A3EFD6E6A3D626E85830A4E4DAD4D2BA18C19E1BB09872B1C263F9202 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/LbM2ThzvTfO5q3TMlXqHTg/zh-cn_image_0000002623190159.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3D4F02EEB9358C1F27D9974D64F41421A00B8C87941FB4069579E9664FDE3B8 "点击放大")

推荐（沉浸布局）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/D2O1IpgrQ-qLFEMrskyfFA/zh-cn_image_0000002592910522.jpg?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD885F10EF13900051BFC450D103334701D1D72F4052C6C34F3355E6890E6EB2 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/hufR5z7LQySQrRZnudITug/zh-cn_image_0000002623350039.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=1391D33D85F33FFAD98FFA0C6585ECB3B06CCF514B55F5B22B94B8A4DFADBA89 "点击放大")

不推荐（若采用列表形态，需做好分栏分列处理，不建议一列直接拉宽适配宽度）

