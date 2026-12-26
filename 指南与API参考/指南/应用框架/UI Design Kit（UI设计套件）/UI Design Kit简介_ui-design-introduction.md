# UI Design Kit简介

UI Design Kit（UI设计套件）是华为提供的符合HarmonyOS Design System规范的UI界面开发套件集合。通过提供多样式的扩展组件、丰富的光影效果，支撑开发者高效构建高端精致的界面（参见[HarmonyOS设计理念](https://developer.huawei.com/consumer/cn/doc/design-guides/design-concepts-0000001795698445)），确保应用在HarmonyOS全场景设备上达成一致的视觉体验与设计品质，遵循[HarmonyOS设计规范](https://developer.huawei.com/consumer/cn/doc/design-guides/general_overview-0000001929599380)。

|**扩展组件**|**光影效果**|**多设备适配**|
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/tVhqTsUhStSU0XGamIBong/zh-cn_image_0000002815738260.png?HW-CC-KV=V1&HW-CC-Date=20261225T101710Z&HW-CC-Expire=31536000000&HW-CC-Sign=912AAEA56B0116F02684847AECC664DB02113ECCB8E3CD37934A1565CB77723C) 多样化的组件样式|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/Snu678CCT_GvcuCVR5-UjQ/zh-cn_image_0000002815578290.png?HW-CC-KV=V1&HW-CC-Date=20261225T101710Z&HW-CC-Expire=31536000000&HW-CC-Sign=F90E7E8C3D9A745B814DFC8C2EFC0F983699D047473F8A1FA19ECDCA93383EB4) 丰富UI界面光影|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/dP_NWPxBQXGwFEJ64TvPvg/zh-cn_image_0000002843858033.png?HW-CC-KV=V1&HW-CC-Date=20261225T101710Z&HW-CC-Expire=31536000000&HW-CC-Sign=56ACD99270A618C931B82864B5650F35F361FA6E46DB2F062B390A33BFE7DF81) 全场景一致体验|

## 功能全景

### 增强型UI组件

|组件分类|组件描述|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/CClCz-pEQjSSc9l26Mv-_g/zh-cn_image_0000002843778053.png?HW-CC-KV=V1&HW-CC-Date=20261225T101710Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B5C118A1212F39DA1CB2BF0397D2ED1A0EF0A95A6C3F9A985E30F0C786F1A0D) **[组件导航（HdsNavigation/HdsNavDestination）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-navigation-dynamic-blur)**|提供HdsNavigation组件作为路由导航的根视图容器，HdsNavDestination作为子页面的根容器，实现灵活跳转操作；扩展标题栏交互，支持动态模糊与菜单气泡。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/DLJaL2OwRtiYlyPRbBYczw/zh-cn_image_0000002815738262.png?HW-CC-KV=V1&HW-CC-Date=20261225T101710Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FC31A6E1335C0172A7E36E52A90DB4C33A817C71EAD90E28530325F1C25674C) **[侧边栏（HdsSideBar）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-sidebar-overlay-mode)与[侧边栏菜单（HdsSideMenu）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-side-menu)**|侧边栏：提供可显隐的侧边栏容器，支持自定义内容区。 侧边栏菜单：配套菜单组件支持一、二级菜单样式及新消息红点提醒。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/Hh3Xh9rgS2eLCVXl3hjuQg/zh-cn_image_0000002815578292.png?HW-CC-KV=V1&HW-CC-Date=20261225T101710Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C85ECB82A14E4D583C28655DF30730A4BAA5399C81037D8ACAB196C1FE54BB0) **[底部页签（HdsTabs）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-hds-tabs-split-line)**|支持视图切换，提供分割线动态显隐、背景模糊、图标出血及半屏居中布局等增强样式。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/oxF3-zlRR5G2sNsGSnfOYA/zh-cn_image_0000002843858035.png?HW-CC-KV=V1&HW-CC-Date=20261225T101710Z&HW-CC-Expire=31536000000&HW-CC-Sign=E856116E1746D0CF9CD9DD07C645F3A8064B95903AA959C1BB6725945A1C3AD8) **[即时操作（HdsSnackBar）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-snackbar-resident-notification)与[核心操作栏（HdsActionBar）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-actionbar-main-buttons)**|即时操作：提供非模态通知组件，支持图文展示与快速操作按钮，用于轻量化交互反馈。 核心操作栏：组合多个按钮，支持主按钮展开/收起的联动动效。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/yIeqwnS0RjybGRFPirlIkg/zh-cn_image_0000002843778055.png?HW-CC-KV=V1&HW-CC-Date=20261225T101710Z&HW-CC-Expire=31536000000&HW-CC-Sign=F91B0623B2BDE3635882D8ECF7918445D346BA88B1A08DC33C562AC90ED9CE0E) **[列表（HdsListItem）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-set-hds-slide-horizon-listitem)**|封装高端卡片样式，内置横滑删除动效，适配多设备系统风格。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/0ruk0uRAQCyY0NcpZ8SIQg/zh-cn_image_0000002815738264.png?HW-CC-KV=V1&HW-CC-Date=20261225T101710Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1ACBB63C5A05FB983AB77B893E20A43C182D6BBE25CC9EA50324A68AA639878) **[应用内多窗（MultiWindowEntryInAPP）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-multiwindowentryinapp)**|单应用多窗口入口，支持自定义图标、背板颜色与大小，实现多窗并行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/xHlJzGcrQvKSsvm-J47yRQ/zh-cn_image_0000002815578294.png?HW-CC-KV=V1&HW-CC-Date=20261225T101710Z&HW-CC-Expire=31536000000&HW-CC-Sign=388B6A853A3103B8DBF59216C0AEEF5C493E0EDE1298692751B9573A802B5C60) **[颜色选择器（HdsColorPicker）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-color-picker-favorites)**|提供颜色选择与收藏管理功能的组件，支持网格、光谱和滑块三种颜色选择模式。|

### HDS沉浸视效

|光效功能|功能描述|
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/KQ4zyb3sQWqoIamm0af81g/zh-cn_image_0000002843858037.png?HW-CC-KV=V1&HW-CC-Date=20261225T101710Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A4A8FC6E00E27C4C2461047BFF388D213D1C24FA3225DAFED2270D86E42FC18) **[物理光感系统](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-visual-effect-point-light)**|提供点光源、边缘流光及背景流光。特有"自带背景双边流光"接口，完美适配胶囊组件与屏幕边缘发光场景。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/Y5HOnF4fSYqa70X5S0OiAg/zh-cn_image_0000002843778057.png?HW-CC-KV=V1&HW-CC-Date=20261225T101710Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9210900FDBDEC3B40D85FFC65CCEAA04CB478D8E9596331A2894D1363CB4D02) **[按压交互阴影](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-visual-effect-background-color)**|提供按压阴影接口，自动计算组件在按压交互时的背景色变化效果，增强触控真实感。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/B-aeAVp3S-eSUotTAdM1Kg/zh-cn_image_0000002815738266.png?HW-CC-KV=V1&HW-CC-Date=20261225T101710Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C4C7F3E21914BEC296DB3266C655BE9991E12D19779126B14FFEA50F91DFBC9) **[沉浸光感材质](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-hds-component-material)**|提供HDS标题栏组件和底部页签组件的沉浸光感材质能力。提升组件层次感和空间感，带来更具沉浸式的视觉和交互反馈。|

### 资源与图标能力

|能力分类|能力说明|
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/1Zi6OjIoQrWNP0gYGaGOSA/zh-cn_image_0000002815578296.png?HW-CC-KV=V1&HW-CC-Date=20261225T101710Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA042E7A64E67CB5DF47DDA06E45E7185D0981ECA2005534A73573930D173999) **[应用图标处理](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-layered-process)**|支持单层或分层图标的合成、剪切、缩放及描边，提供高效的批量处理能力。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/fMsjNZOxSpSmPA8OcafMOw/zh-cn_image_0000002843858039.png?HW-CC-KV=V1&HW-CC-Date=20261225T101710Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC91ADED0C6C4033B544BD82FD38285368109B7C53BF934BDC84CA63247B03FA) **[自定义 Symbol](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-custom-symbol-res-register)**|支持注册应用侧图标与动效资源，配合 ArkUI 组件展示，保持系统级视觉一致性。|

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

