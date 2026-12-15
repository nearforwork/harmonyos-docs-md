# UI Design Kit简介

UI Design Kit（UI设计套件）是华为提供的符合HarmonyOS Design System规范的UI界面开发套件集合。通过提供多样式的扩展组件、丰富的光影效果，支撑开发者高效构建高端精致的界面（参见[HarmonyOS设计理念](https://developer.huawei.com/consumer/cn/doc/design-guides/design-concepts-0000001795698445)），确保应用在HarmonyOS全场景设备上达成一致的视觉体验与设计品质，遵循[HarmonyOS设计规范](https://developer.huawei.com/consumer/cn/doc/design-guides/general_overview-0000001929599380)。

|**扩展组件**|**光影效果**|**多设备适配**|
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/BUUI-D8dQHGEsxdmc-Hfpw/zh-cn_image_0000002834465369.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B6208A1ADBB9AB897C99E27CA31F07A04F2D0A3EDE0D044D29563CADE2FC3A8) 多样化的组件样式|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/7y2r_CwVSa-XiNklZhtrLg/zh-cn_image_0000002806145620.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=85BC047E4CD0D7954D7FF5959662366FA90AE6CA1580877EA8915A86AE82E9B2) 丰富UI界面光影|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/jwpj_zg9SAqokZ8O6A6u5A/zh-cn_image_0000002834385377.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CF6EAC6F99695CADE437D7A9F64874D73BAE9793F561CD6BBB0697195FE58F8) 全场景一致体验|

## 功能全景

### 增强型UI组件

|组件分类|组件描述|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/NW1mhRYoT_2f2WXYKt1IYg/zh-cn_image_0000002805985688.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=313C6ED49AF2810AE85A6F159434B2CCB9FD2033F117369ECAEB234C32B07847) **[组件导航（HdsNavigation/HdsNavDestination）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-navigation-dynamic-blur)**|提供HdsNavigation组件作为路由导航的根视图容器，HdsNavDestination作为子页面的根容器，实现灵活跳转操作；扩展标题栏交互，支持动态模糊与菜单气泡。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/Cd48Rl6xTomAFxMgehFVKA/zh-cn_image_0000002834465371.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D8D88E98C8F46805D0CA6E13C205D05F5AE5EFE9A3968B99E6F6B326256FA24) **[侧边栏（HdsSideBar）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-sidebar-overlay-mode)与[侧边栏菜单（HdsSideMenu）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-side-menu)**|侧边栏：提供可显隐的侧边栏容器，支持自定义内容区。 侧边栏菜单：配套菜单组件支持一、二级菜单样式及新消息红点提醒。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/Za0tXh3oQGO6MM90_y38Pw/zh-cn_image_0000002806145622.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=B793DE8E3E17F902B713E69991A6CB43A6C885B04307FCF2E382151BE8B504A3) **[底部页签（HdsTabs）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-hds-tabs-split-line)**|支持视图切换，提供分割线动态显隐、背景模糊、图标出血及半屏居中布局等增强样式。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/pW6iYmDXS2mPTXhinpCkyA/zh-cn_image_0000002834385379.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AE629F11153294ED3404A5E6C2985C2A971144D46C66E8A0DEE8F9908C5AFA3) **[即时操作（HdsSnackBar）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-snackbar-resident-notification)与[核心操作栏（HdsActionBar）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-actionbar-main-buttons)**|即时操作：提供非模态通知组件，支持图文展示与快速操作按钮，用于轻量化交互反馈。 核心操作栏：组合多个按钮，支持主按钮展开/收起的联动动效。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/PFVvG_8JQJSoItifAMIAqg/zh-cn_image_0000002805985690.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B658E96B37C6EA1A95B3233EE7C25AAE6BD425E83BE4CD6C4E63B28AB0572AC) **[列表（HdsListItem）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-set-hds-slide-horizon-listitem)**|封装高端卡片样式，内置横滑删除动效，适配多设备系统风格。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/boixtpyVSFW5xF1g8b6sGg/zh-cn_image_0000002834465373.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=83A360BAC3FAEE47E8CB6ECEBDC239E762BEF5AEDD423D0E56AF8509C42307FC) **[应用内多窗（MultiWindowEntryInAPP）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-multiwindowentryinapp)**|单应用多窗口入口，支持自定义图标、背板颜色与大小，实现多窗并行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/WRDmwe7ZSeG5lmefX3iFIg/zh-cn_image_0000002806145624.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=952249228432133424154D3C8219957AE234E8428425FA1A4A955768EE22B7E5) **[颜色选择器（HdsColorPicker）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-color-picker-favorites)**|提供颜色选择与收藏管理功能的组件，支持网格、光谱和滑块三种颜色选择模式。|

### HDS沉浸视效

|光效功能|功能描述|
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/CmEDj_nITUOpgM8sRb2tjQ/zh-cn_image_0000002834385381.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=F602DA4CBB53A242F449F486645808324258D0925EBEFC4E04B91DD40E8BE86D) **[物理光感系统](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-visual-effect-point-light)**|提供点光源、边缘流光及背景流光。特有"自带背景双边流光"接口，完美适配胶囊组件与屏幕边缘发光场景。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/sHg2luBpSNypqoIhbs5GKQ/zh-cn_image_0000002805985692.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=27944647611025E0761F4EFAD4AB5556AF42F26787B59AEB477C177A1DD5370D) **[按压交互阴影](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-visual-effect-background-color)**|提供按压阴影接口，自动计算组件在按压交互时的背景色变化效果，增强触控真实感。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/8VMbqKFITb29ZfDC-RFvig/zh-cn_image_0000002834465375.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABAE4ADDE09448FBB06ADBEAC04CA3933D26FCF87ADE703ED99021CAA4E8108D) **[沉浸光感材质](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-hds-component-material)**|提供HDS标题栏组件和底部页签组件的沉浸光感材质能力。提升组件层次感和空间感，带来更具沉浸式的视觉和交互反馈。|

### 资源与图标能力

|能力分类|能力说明|
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/yP9aJUKtQ3yODVszmnYxOg/zh-cn_image_0000002806145626.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=34D8D9E01ACD63D581BE743DFC5D09019EFDE7C91EAC2007337B8248B307B043) **[应用图标处理](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-layered-process)**|支持单层或分层图标的合成、剪切、缩放及描边，提供高效的批量处理能力。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/Yi-UXBj3SQqvWiaRzZ1lCg/zh-cn_image_0000002834385383.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F0D915DE962EF028C094BC6A566305B77A8DD4E4A0453B63E71E0F25133EF5D) **[自定义 Symbol](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-custom-symbol-res-register)**|支持注册应用侧图标与动效资源，配合 ArkUI 组件展示，保持系统级视觉一致性。|

## 与ArkUI基础能力的关系

UI Design Kit的导航、页签、列表、光效、应用交互等能力是基于ArkUI以下能力维度的扩展。

|能力维度|ArkUI基础能力|UI Design Kit能力|
|:-------|:--------|:-------------------------------------------|
|组件导航|基础跳转|**沉浸式体验**：动态模糊标题栏、半模态样式、标题栏自定义区域、文字/图片双类型图标等|
|底部页签|基础切换|**视觉增强**：分割线动态显隐、页签栏模糊、图标出血设计、半屏居中对齐|
|列表交互|普通展示|**高端动效：** 内置横滑删除、统一样式卡片、多设备适配|
|光影视觉|基础平面/材质|**增强视效**：提供点光源、流光、按压阴影等系统级沉浸渲染能力|
|应用交互|单窗口|**多窗并行**：提供应用内多窗组件，支持自定义背板、图标与文字样式|
|Symbol图标|依赖系统预置|**解耦灵活：** 应用内注册自定义Symbol，不需提前预置系统|

## 约束与限制

### 支持的国家和地区

UI Design Kit当前仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

### 支持的设备

|UI Design Kit提供的能力|支持的设备类型|
|:------------------------------------------------------------------------------------------------------------------|:-----------------------------------|
|[图标处理](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-layered-process)|Phone、Tablet、PC/2in1、TV、Car|
|[组件导航](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-navigation-dynamic-blur)|Phone、Tablet、PC/2in1、TV、Car|
|[侧边栏样式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-sidebar-overlay-mode)|Phone、Tablet、PC/2in1、TV、Car|
|[侧边栏菜单样式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-side-menu)|Phone、Tablet、PC/2in1、TV、Car|
|[底部页签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-hds-tabs-split-line)|Phone、Tablet、PC/2in1、Car|
|[即时操作](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-snackbar-resident-notification)|Phone、Tablet、PC/2in1、TV、Car|
|[核心操作栏](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-actionbar-main-buttons)|Phone、Tablet、PC/2in1、TV、Car|
|[列表](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-set-hds-slide-horizon-listitem)|Phone、Tablet、PC/2in1、Wearable、TV、Car|
|[应用加载自定义Symbol](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-custom-symbol-res-register)|Phone、Tablet、PC/2in1|
|[HDS视效](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-visual-effect-point-light)|Phone、Tablet、PC/2in1|
|[应用内多窗](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-multiwindowentryinapp)|Phone、Tablet|
|[沉浸光感材质](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-hds-component-material)|Phone、Tablet|
|[颜色选择器](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-color-picker-favorites)|Phone、Tablet|

### 能力限制

**HdsNavigation/HdsNavDestination：** 横屏且导航栏为[Stack模式](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation#navigationmode9枚举说明)时，不支持合并工具栏到菜单栏。标题栏默认采用层叠布局（位于内容区上层）。

### 规格限制

* **图标批量处理接口：** 最大并发数为 10，单次最大处理量 500 个。
* **Symbol资源注册接口：** 仅支持注册 1 组图标资源与动效参数资源，最大支持 10 个自定义图标与动效参数资源注册。

## 模拟器支持情况

本Kit支持模拟器开发，但与真机存在部分能力差异，具体差异如下：

* 通用差异：请参见"[模拟器与真机的差异](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-emulator-specification#section1227613205203)"。
* 不支持HDS沉浸视效，包括点光源效果、按压阴影、双边边缘流光、背景流光、自带背景的双边流光和沉浸光感材质。

