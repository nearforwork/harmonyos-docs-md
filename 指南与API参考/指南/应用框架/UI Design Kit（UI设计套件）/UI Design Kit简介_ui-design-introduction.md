# UI Design Kit简介

UI Design Kit（UI设计套件）是华为提供的符合HarmonyOS Design System规范的UI界面开发套件集合。通过提供多样式的扩展组件、丰富的光影效果，支撑开发者高效构建高端精致的界面（参见[HarmonyOS设计理念](https://developer.huawei.com/consumer/cn/doc/design-guides/design-concepts-0000001795698445)），确保应用在HarmonyOS全场景设备上达成一致的视觉体验与设计品质，遵循[HarmonyOS设计规范](https://developer.huawei.com/consumer/cn/doc/design-guides/general_overview-0000001929599380)。

|**扩展组件**|**光影效果**|**多设备适配**|
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/t7m1fqIBSr28YNKgV7agOA/zh-cn_image_0000002797992012.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1D805B6BC872E58E785A3C739A5FE87F3826E98728D9DF06F38704EF56D5FA3) 多样化的组件样式|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/kI0qXT50SxmKxTZl_3Qubw/zh-cn_image_0000002826631881.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF02160F1339B24B073AFBA568BF63DCD3FB1A4593AA5BB49CB24E63315484A4) 丰富UI界面光影|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/64gjpxOXSzGqke_NzT2CMg/zh-cn_image_0000002826511941.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AF0C2D11893344906F8FAD1F2EC49BFB941FBC48B34A11D0F41DB73C2BAA50F) 全场景一致体验|

## 功能全景

### 增强型UI组件

|组件分类|组件描述|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/vRwdWNGnToqzucjuZBabBQ/zh-cn_image_0000002798151942.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=830AB0B924A7A4FC91E06007ACDF8F6E4618CFEA2A5A82E8BFB4FCFB8A9CF772) **[组件导航（HdsNavigation/HdsNavDestination）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-navigation-dynamic-blur)**|提供HdsNavigation组件作为路由导航的根视图容器，HdsNavDestination作为子页面的根容器，实现灵活跳转操作；扩展标题栏交互，支持动态模糊与菜单气泡。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/HjvQAVsrRXiE2kSBhn2viQ/zh-cn_image_0000002797992014.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9421F0F2DEDB260C0AC58AB75A3C6B69337DF73A1F6322FB7D1F760898537E9) **[侧边栏（HdsSideBar）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-sidebar-overlay-mode)与[侧边栏菜单（HdsSideMenu）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-side-menu)**|侧边栏：提供可显隐的侧边栏容器，支持自定义内容区。 侧边栏菜单：配套菜单组件支持一、二级菜单样式及新消息红点提醒。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/ygTa-wCYRMaRI4vwOXrvYQ/zh-cn_image_0000002826631883.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=37A2119BB5FA798800E2E96654A026B54B353A57AE856BE5E8CCE7650048B7D0) **[底部页签（HdsTabs）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-hds-tabs-split-line)**|支持视图切换，提供分割线动态显隐、背景模糊、图标出血及半屏居中布局等增强样式。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/7Bb_XJ3CS9eSLUEUwsCGIw/zh-cn_image_0000002826511943.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=F489E2CFAAE8AB387F32DF9410197095A65230085849040DBF8F1CF6B85B413F) **[即时操作（HdsSnackBar）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-snackbar-resident-notification)与[核心操作栏（HdsActionBar）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-actionbar-main-buttons)**|即时操作：提供非模态通知组件，支持图文展示与快速操作按钮，用于轻量化交互反馈。 核心操作栏：组合多个按钮，支持主按钮展开/收起的联动动效。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/LU4XXnWzTTe4VeUsYYKLeg/zh-cn_image_0000002798151944.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=A07938DC1DFFF5C1DE1EEB9AEBE62A0636B262754EC775E47534C0B015FE601D) **[列表（HdsListItem）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-set-hds-slide-horizon-listitem)**|封装高端卡片样式，内置横滑删除动效，适配多设备系统风格。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/2fBme6DGSXeBI74jrUVwFg/zh-cn_image_0000002797992016.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A7503758CBFE50B62E66A03064C27DCBD601BBDDE987096779991808675D8F9) **[应用内多窗（MultiWindowEntryInAPP）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-multiwindowentryinapp)**|单应用多窗口入口，支持自定义图标、背板颜色与大小，实现多窗并行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/8SDYPqHETl-zzLh6xuicqQ/zh-cn_image_0000002826631885.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=682382E35F20F21CACA895B71032C3C6A4CD2115717A8CE78133A1AF09C85B62) **[颜色选择器（HdsColorPicker）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-color-picker-favorites)**|提供颜色选择与收藏管理功能的组件，支持网格、光谱和滑块三种颜色选择模式。|

### HDS沉浸视效

|光效功能|功能描述|
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/j1fQBXDqQDikEj6Fhq6Yyw/zh-cn_image_0000002826511945.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=564EB50B3CA7C4766C7F011CCD4BBBC40F880DE57763CA6D47020E361A162C21) **[物理光感系统](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-visual-effect-point-light)**|提供点光源、边缘流光及背景流光。特有"自带背景双边流光"接口，完美适配胶囊组件与屏幕边缘发光场景。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/zcL7E5cHRNq_B7T3Z4QDmw/zh-cn_image_0000002798151946.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=98BA4CAD69188A749DEAAEE984ACF6C5CCE2A1ABDCAB63710DCC4DF7F5D5D66A) **[按压交互阴影](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-visual-effect-background-color)**|提供按压阴影接口，自动计算组件在按压交互时的背景色变化效果，增强触控真实感。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/oZ1cXeqrT-68Rpqr5vQJtg/zh-cn_image_0000002797992018.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=B45D7426121FCB7E2B0B3EF85803AA76C1328066943DEDB92E0664823B84D5A6) **[沉浸光感材质](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-hds-component-material)**|提供HDS标题栏组件和底部页签组件的沉浸光感材质能力。提升组件层次感和空间感，带来更具沉浸式的视觉和交互反馈。|

### 资源与图标能力

|能力分类|能力说明|
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/39OrjXMRR3WnKQ0UeqQn4Q/zh-cn_image_0000002826631887.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A3DA43F81A2CBD6D4FCAB6D1DCA00E9ED93EEC1D6038A90C5A25BE899A8E396) **[应用图标处理](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-layered-process)**|支持单层或分层图标的合成、剪切、缩放及描边，提供高效的批量处理能力。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/aDBgpGomReiTWIlavX4urA/zh-cn_image_0000002826511947.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C803876E17241051A1886EDD4B733C991ABD46E10C1618AE9AED41F0A5E4509) **[自定义 Symbol](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-custom-symbol-res-register)**|支持注册应用侧图标与动效资源，配合 ArkUI 组件展示，保持系统级视觉一致性。|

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

