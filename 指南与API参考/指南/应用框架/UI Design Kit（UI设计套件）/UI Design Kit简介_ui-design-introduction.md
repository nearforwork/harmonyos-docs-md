# UI Design Kit简介

UI Design Kit（UI设计套件）是华为提供的符合HarmonyOS Design System规范的UI界面开发套件集合。通过提供多样式的扩展组件、丰富的光影效果，支撑开发者高效构建高端精致的界面（参见[HarmonyOS设计理念](https://developer.huawei.com/consumer/cn/doc/design-guides/design-concepts-0000001795698445)），确保应用在HarmonyOS全场景设备上达成一致的视觉体验与设计品质，遵循[HarmonyOS设计规范](https://developer.huawei.com/consumer/cn/doc/design-guides/general_overview-0000001929599380)。

|**扩展组件**|**光影效果**|**多设备适配**|
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/Ut0-sIXQTOeCW12qS1j43w/zh-cn_image_0000002810524158.png?HW-CC-KV=V1&HW-CC-Date=20261218T083431Z&HW-CC-Expire=31536000000&HW-CC-Sign=990F95E49C2C420D6CD3965728E25895E3ACA036F1B3BDFB62A341666D5794E2) 多样化的组件样式|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/QNGZ8HSdSLCyHEulU5hzWg/zh-cn_image_0000002838484091.png?HW-CC-KV=V1&HW-CC-Date=20261218T083431Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCBF02A4E1ECA88C14DE7E95C74DFD34C9C31F0DD76CE438399979A797A19448) 丰富UI界面光影|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/xGG6G-JBQIGpipTvoifM_g/zh-cn_image_0000002810364164.png?HW-CC-KV=V1&HW-CC-Date=20261218T083431Z&HW-CC-Expire=31536000000&HW-CC-Sign=110B7E9D29B45DA81A566B567492FC97A317DB9F9F1D1A217909068D1011C8BA) 全场景一致体验|

## 功能全景

### 增强型UI组件

|组件分类|组件描述|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/C0sxG4NFTJ-k7mReTZ0Yug/zh-cn_image_0000002838524061.png?HW-CC-KV=V1&HW-CC-Date=20261218T083431Z&HW-CC-Expire=31536000000&HW-CC-Sign=419EE06315663AA21E3F6B4786034755F5A6F3076BB2718A3D4D674EF6312A6B) **[组件导航（HdsNavigation/HdsNavDestination）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-navigation-dynamic-blur)**|提供HdsNavigation组件作为路由导航的根视图容器，HdsNavDestination作为子页面的根容器，实现灵活跳转操作；扩展标题栏交互，支持动态模糊与菜单气泡。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/rDU_Hq34Spaiy4ycZ1capA/zh-cn_image_0000002810524160.png?HW-CC-KV=V1&HW-CC-Date=20261218T083431Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F089FDCBBBCB833052F8E1A55C596A6D87B7535D720FE4861A9E2733854BBE1) **[侧边栏（HdsSideBar）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-sidebar-overlay-mode)与[侧边栏菜单（HdsSideMenu）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-side-menu)**|侧边栏：提供可显隐的侧边栏容器，支持自定义内容区。 侧边栏菜单：配套菜单组件支持一、二级菜单样式及新消息红点提醒。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/DtGlCb6eQsWW3tONP76KMQ/zh-cn_image_0000002838484093.png?HW-CC-KV=V1&HW-CC-Date=20261218T083431Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD4415FC86BFD7E550F07C06C7714B179215373C6E5D44D9B8DC58A0FD7997EC) **[底部页签（HdsTabs）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-hds-tabs-split-line)**|支持视图切换，提供分割线动态显隐、背景模糊、图标出血及半屏居中布局等增强样式。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/eTpZ06PWSkiDfrRb9Bxk6A/zh-cn_image_0000002810364166.png?HW-CC-KV=V1&HW-CC-Date=20261218T083431Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFD8C4244ED34C43B0EC457401B7A814260D0102C077E8BB263BCA45A220B056) **[即时操作（HdsSnackBar）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-snackbar-resident-notification)与[核心操作栏（HdsActionBar）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-actionbar-main-buttons)**|即时操作：提供非模态通知组件，支持图文展示与快速操作按钮，用于轻量化交互反馈。 核心操作栏：组合多个按钮，支持主按钮展开/收起的联动动效。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/0gGVdY9aRm-Q-CTlik2ZaA/zh-cn_image_0000002838524063.png?HW-CC-KV=V1&HW-CC-Date=20261218T083431Z&HW-CC-Expire=31536000000&HW-CC-Sign=F31A5676EA4D5A0225A08574A5253D3E3666453DDDE83088B5231D3B0CA7ACBD) **[列表（HdsListItem）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-set-hds-slide-horizon-listitem)**|封装高端卡片样式，内置横滑删除动效，适配多设备系统风格。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/Ds3pWiUXR2-H4432n0ZBuQ/zh-cn_image_0000002810524162.png?HW-CC-KV=V1&HW-CC-Date=20261218T083431Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCA2C3713A377AE2193445EEB3AA65B2D2BD9E623A3F0ECA61AC4B36846454EF) **[应用内多窗（MultiWindowEntryInAPP）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-multiwindowentryinapp)**|单应用多窗口入口，支持自定义图标、背板颜色与大小，实现多窗并行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/y9jrdV3sTfC0AnfX3LdehQ/zh-cn_image_0000002838484095.png?HW-CC-KV=V1&HW-CC-Date=20261218T083431Z&HW-CC-Expire=31536000000&HW-CC-Sign=69B367E45F55E68E7D55DAEA49AA247E329E4ADF643197ED64BC9249D4067F17) **[颜色选择器（HdsColorPicker）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-color-picker-favorites)**|提供颜色选择与收藏管理功能的组件，支持网格、光谱和滑块三种颜色选择模式。|

### HDS沉浸视效

|光效功能|功能描述|
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/h6Y9hBF9Q2yckWpezbRVEQ/zh-cn_image_0000002810364168.png?HW-CC-KV=V1&HW-CC-Date=20261218T083431Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DF8AFC7D0A1A14B8C6273017C216C037B59F1718CF7B667CA44C2FC9FF79CE7) **[物理光感系统](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-visual-effect-point-light)**|提供点光源、边缘流光及背景流光。特有"自带背景双边流光"接口，完美适配胶囊组件与屏幕边缘发光场景。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/BFXcg31NRpW3fX7q3x_b6g/zh-cn_image_0000002838524065.png?HW-CC-KV=V1&HW-CC-Date=20261218T083431Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A60992D6EFFB73B9845F9D1E141BBC8AE3AAF86B64CC82EB985380AB00BBE21) **[按压交互阴影](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-visual-effect-background-color)**|提供按压阴影接口，自动计算组件在按压交互时的背景色变化效果，增强触控真实感。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/zRAMl1L5RT207Qh4t7ULjg/zh-cn_image_0000002810524164.png?HW-CC-KV=V1&HW-CC-Date=20261218T083431Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF48EF68B3B31ACCF3E583238EAB38F23D47A055ACFC131E892ADC9D432CE8A6) **[沉浸光感材质](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-hds-component-material)**|提供HDS标题栏组件和底部页签组件的沉浸光感材质能力。提升组件层次感和空间感，带来更具沉浸式的视觉和交互反馈。|

### 资源与图标能力

|能力分类|能力说明|
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/WjtQBCj3ThWZs2s7g4ygpw/zh-cn_image_0000002838484097.png?HW-CC-KV=V1&HW-CC-Date=20261218T083431Z&HW-CC-Expire=31536000000&HW-CC-Sign=8017D90A413687D0E3A5DA6E2CC05C282FEEDE78DD3924FCDC65D5F4A1406D3A) **[应用图标处理](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-layered-process)**|支持单层或分层图标的合成、剪切、缩放及描边，提供高效的批量处理能力。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/kvYNWfeiRvGD1h3tSRXgGw/zh-cn_image_0000002810364170.png?HW-CC-KV=V1&HW-CC-Date=20261218T083431Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AF73A9FFCA2952C980EEA94C84E3337E3B45756FAF1D4672936C06A9E18A4B6) **[自定义 Symbol](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-custom-symbol-res-register)**|支持注册应用侧图标与动效资源，配合 ArkUI 组件展示，保持系统级视觉一致性。|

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

