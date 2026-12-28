# 多设备设置界面

## 概述

本文从当前常见的多设备应用场景中选取设置应用作为典型案例，详细阐述"一多"理念在实际开发中的应用。设置应用主要展示导航页列表及内容页在不同设备上的呈现方式，并介绍路由跳转功能。

当前应用已适配的设备包括：直板机、双折叠（Mate X系列）、三折叠、阔折叠、平板和电脑。

下文将从UX设计、工程管理、移动端页面和电脑端页面四个角度，介绍"一多"设置应用在开发过程中的最佳实践。
> 说明
>
> 阅读本文前，建议开发者先了解[ArkUI（方舟UI框架）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkui)和[一次开发，多端部署概览](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-overview)相关知识。

* [UX设计](#ux设计)：介绍设置应用的交互逻辑与通用设计要点，开发者可直接参考。

* [工程管理](#工程管理)：介绍"一多"工程所需配置，并推荐采用结构更清晰的三层架构。

* [移动端页面](#移动端页面)和[电脑端页面](#电脑端页面)：遵循实际应用开发流程，以页面为基本单元，依次讲解窗口适配、页面开发及功能开发的设计思路与实现方式。

## UX设计

设计参考图如下所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/U1DKfovPSuyCYAxBn7mByQ/en-us_image_0000003600081741.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2D12F5D3DE21E2ACF030277A4CA25F47DF5235180382AA1C04E478FD47BA315)

## 工程管理

为确保"一多"工程代码的复用性与可维护性，推荐开发者采用分层架构组织代码工程。该架构将项目划分为产品定制层（products）、基础特性层（features）和公共能力层（common）三个层级，各层级权责明确且功能独立，为开发者提供了清晰、高效且可扩展的设计方案。关于分层架构的具体设计细节，可参考[分层架构设计](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-layered-architecture-design)。

### 创建工程

建议开发者参考[多设备工程部署与发布](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-ide)相关内容，掌握分层架构工程的创建与配置方法后，创建模板项目工程。根据设置应用的开发需求进行针对性修改，确保工程架构贴合实际业务需求。

### 工程结构

应用采用推荐的分层架构，代码工程按 products、features、common 三个层级组织。各层级设计如下：

* products层：应用需适配的设备包括直板机、双折叠（Mate X系列）、三折叠、阔折叠、平板及电脑。由于电脑界面布局与其他设备差异较大，因此单独创建名为"pc"的包作为电脑设备的应用入口；直板机、双折叠（Mate X系列）、三折叠、阔折叠及平板设备的界面布局整体相似，部分差异可通过"一多"[适应性布局](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-adaptive-layout)和[响应式布局](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout)适配，为此创建名为"default"的包作为这些设备的应用入口。

* features层：包含一个核心业务模块------网络连接（multisettinglink）。模块对应创建HAR包，供products层按需引用。

* common层：为实现代码复用并减少冗余，集中存放公共常量、日志工具类及窗口管理工具等基础能力，供其他模块统一调用。

工程结构如下：

```screen
├──common                                          // 公共模块层
│  └──multisettingbase                             // 公共能力模块
│     ├──src/main/ets                              // 代码区
│     │  ├──model                                  // 数据模型
│     │  ├──utils                                  // 工具类
│     │  └──view                                   // 公共视图组件
│     └──src/main/resources                        // 资源目录
├──features                                         // 功能模块层
│  └──multisettinglink                             // 网络连接功能模块
│     ├──src/main/ets                              // 代码区
│     │  ├──model                                  // 数据模型
│     │  ├──view                                   // 视图组件
│     │  └──viewmodel                              // 视图模型
│     └──src/main/resources                        // 资源目录
└──products                                        // 产品层
   ├──default                                      // 手机/平板设备入口
   │  ├──src/main/ets                              // 代码区
   │  │  ├──common                                 // 公共常量
   │  │  ├──entryability                           // 应用入口能力
   │  │  ├──entrybackupability                     // 备份能力
   │  │  ├──pages                                  // 页面
   │  │  ├──view                                   // 视图组件
   │  │  └──viewmodel                              // 视图模型
   │  └──src/main/resources                        // 资源目录
   └──pc                                           // 电脑设备入口
      ├──src/main/ets                              // 代码区
      │  ├──common                                 // 公共常量
      │  ├──pages                                  // 页面
      │  ├──pcability                              // 电脑应用入口能力
      │  ├──pcbackupability                        // 电脑备份能力
      │  ├──view                                   // 视图组件
      │  └──viewmodel                              // 视图模型
      └──src/main/resources                        // 资源目录
```

## 移动端页面

本章介绍如何针对直板机、双折叠（Mate X系列）、三折叠、阔折叠、平板设备上的设置应用，利用"一多"布局能力，实现页面层级"一套代码、多端适配"的目标。同时，阐述这些设备上的窗口适配方案。

### 窗口适配

* 窗口模式

  适配设备支持全屏、分屏、悬浮窗和自由窗口模式，具体参见[窗口模式](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-mode)。其中，分屏模式与悬浮窗无需特殊设计，可通过系统方式进入。应用内监听窗口尺寸变化，[通过断点刷新UI](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout#通过断点刷新ui)，自动适配全屏、分屏、悬浮窗和自由窗口模式下的布局。
* 窗口方向

  通过[module.json5配置文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)，将[abilities标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#abilities标签)的orientation属性设置为跟随桌面的旋转模式（follow_desktop）。
* 窗口沉浸式

  根据UX设计，需实现不同窗口模式（全屏、分屏、悬浮窗、自由窗口）下的沉浸式效果，可参考[窗口沉浸式](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-immersive)。推荐开发者使用组件级沉浸方案（组件设置页面沉浸）[实现沉浸式效果](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-immersive#实现沉浸式效果)，同时需进行动态安全区避让，确保沉浸式显示效果。自由窗口模式下，使用[setWindowDecorVisible()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setwindowdecorvisible11)隐藏标题栏，仅保留右上角三键，使应用页面延伸至标题栏区域，实现沉浸式显示效果。

### 导航与详情页

设置应用导航与详情页主要展示列表按钮以及对应详情页，点击导航按钮实现详情页跳转。根据功能设计，应用首页相关内容划分为6个区域，效果图如下：

|横向断点|sm|md|lg、xl|
|:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|首页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/D7CbfLr_SiyJjDtt4pFMgA/en-us_image_0000003600141688.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=C89388951452ACFA36BEA5DD2D40479D68993A7990F1C4E048D833AFF8C96C17)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/C6kQxR1USDS8BcG66QYSSg/en-us_image_0000003600201230.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=28C451E98C0DA27F8941E2A4AEF1E38D1578ED2F238732C88B309287939BD353)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/CyHoHARSQ0-02-tY_Rnqtg/en-us_image_0000003600081742.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBB42B0C084A761C1124CE29E5E9CABB00D77CD9E2894EC3A1E1F543FA421EC8)|

**界面开发**

具体介绍及实现方案如下表所示：

|区域编号|简介|实现方案|
|:---|:----------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|1|导航页标题栏|使用[HdsNavigation（导航根视图容器）](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdsnavigation)实现，通过[titleMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdsnavigation#titlemode)属性设置为小标题模式，并设置[titleBar](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdsnavigation#titlebar)实现模糊样式及沉浸光感样式。|
|2|搜索栏|使用[Search](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-search)组件实现，支持文本输入功能。|
|3|导航按钮列表|列表基于[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件实现，自定义单个按钮组件，支持传入不同参数展示不同样式，并通过系统路由表实现点击跳转至对应目标页。|
|4|内容页标题栏|使用[HdsNavDestination（导航子页面容器）](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdsnavdestination)实现，通过[titleMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdsnavigation#titlemode)属性设置为小标题模式，并设置[titleBar](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdsnavigation#titlebar)实现模糊样式、沉浸光感样式及标题栏按钮。|
|5|WLAN页设置按钮列表|列表基于[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件实现，自定义单个按钮组件，支持传入不同参数展示不同样式，开关按钮使用[Toggle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-toggle)实现。|
|6|WLAN列表|列表基于[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件实现，自定义WLAN组件显示WLAN信息及图标。|

**路由跳转**

通过[HdsNavigation（导航根视图容器）](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdsnavigation)、[NavPathStack](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation#navpathstack10)对象、[HdsNavDestination（导航子页面容器）](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdsnavdestination)及系统路由表实现页面路由跳转。

* HdsNavigation组件用于展示导航按钮列表，按钮通过点击事件调用NavPathStack对象的[pushPathByName()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation#pushpathbyname10)方法跳转至指定页面。

* HdsNavDestination组件用于构建HdsNavigation组件的子页面，组件中需声明@Builder对外实例化方法，用于注册系统路由表。

* 在系统路由表中注册子页面实例化方法、源码所在路径及唯一标识符，系统路由表文件路径为entry/src/main/resources/base/profile/router_map.json。

更多内容参考[Navigation页面路由](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-navigation-jump)。

## 电脑端页面

本章介绍如何基于现有移动端界面开发方案，实现代码逻辑与布局复用，高效完成电脑设备上设置应用的界面开发。

### 导航与详情页

设置应用导航与详情页主要展示列表按钮及对应详情页，点击导航按钮实现详情页跳转。根据功能设计，应用首页相关内容划分为6个区域，效果图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/CEzUzOyYRSGeeHMD6x8lCA/en-us_image_0000003600141692.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=47C0A81E437A23626982DAAC8C8A924F77CFB25AB83047BA2000DD87F39C4B7D)

**界面开发**

具体介绍及实现方案如下表所示：

|区域编号|简介|实现方案|
|:---|:----------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|1|导航页标题栏|使用[setWindowDecorVisible()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setwindowdecorvisible11)隐藏标题栏，并通过自定义组件实现标题功能。|
|2|搜索栏|复用移动端导航与详情页对应区域的布局实现方案。|
|3|导航按钮列表|复用移动端导航与详情页对应区域的布局实现方案。|
|4|内容页标题栏|复用移动端导航与详情页对应区域的布局实现方案。|
|5|WLAN页设置按钮列表|复用移动端导航与详情页对应区域的布局实现方案。|
|6|WLAN列表|复用移动端导航与详情页对应区域的布局实现方案。|

**路由跳转**

同移动端页面-[导航与详情页](#导航与详情页)-路由跳转。

## 示例代码

[多设备设置界面](https://gitcode.com/HarmonyOS_Samples/NavigationSettings)

