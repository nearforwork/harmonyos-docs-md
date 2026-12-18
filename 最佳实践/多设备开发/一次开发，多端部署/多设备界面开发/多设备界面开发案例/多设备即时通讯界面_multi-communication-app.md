# 多设备即时通讯界面

## 概述

本文从当前常见的多设备应用场景中，选取即时通讯行业应用作为典型案例，详细介绍"一多"在实际开发中的应用。

即时通讯应用的核心功能是用户交互，主要功能模块包含对话聊天、通讯录和社交圈等交互功能。开发者在开发"一多"应用时，经常面临多端适配问题。本文针对即时通讯应用的常见多端适配问题，提供解决方案。

应用当前已适配的设备包括：直板机、双折叠（Mate X系列）、三折叠、阔折叠、平板和电脑。
> 说明
>
> 阅读本文前，开发者需熟悉[ArkUI（方舟UI框架）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkui)和[一次开发，多端部署概览](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-overview)相关知识。

下文将从UX设计、工程管理、页面开发三个角度，介绍即时通讯应用在多设备开发中的最佳实践。

* [UX设计](#ux设计)：介绍即时通讯应用的交互逻辑和通用设计要点，对于类似的设计要点，开发者可以直接参考。

* [工程管理](#工程管理)：推荐"一多"项目采用分层架构，明确各层逻辑。同时，介绍即时通讯应用适用的三层架构配置。

* [移动端页面](#移动端页面)和[电脑端页面](#电脑端页面)：遵循实际应用开发流程，以页面为基本单元，逐项讲解各页面在窗口适配、页面开发的设计思路与实现方法。

## UX设计

即时通讯应用的UX设计可参考社交通讯类多设备响应式设计指南的[社交通讯类](https://developer.huawei.com/consumer/cn/doc/design-guides/responsive-design-examples2-0000001793536901)章节，设计参考图如下所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/FYJ-YLYCRM6wmwyBxNucqQ/zh-cn_image_0000002838771665.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=1832AF569238D2A320DBC297D5648C8B1FE8A4407870A85C460165342BB0812F)

## 工程管理

考虑到"一多"工程代码的复用性和可维护性，推荐开发者使用分层架构组织代码工程。分层架构将项目工程划分为产品定制层（products）、基础特性层（features）和公共能力层（common）三个层级，各层级权责明确且功能独立，为开发者提供了一套清晰、高效且可扩展的设计架构。关于分层架构的具体设计细节，可参考[分层架构设计](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-layered-architecture-design)。

### 创建工程

建议开发者参考[多设备工程部署与发布](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-ide)相关内容，掌握分层架构工程的创建与配置方法后，创建出模板项目工程。然后根据即时通讯应用的开发需求进行针对性修改，确保工程架构贴合实际业务需求。

### 工程结构

即时通讯应用根据推荐的分层架构按照products、features、common三个层级组织代码工程。每个层级的设计如下：

* products层：即时通讯应用需要适配的设备包括直板机、双折叠（Mate X系列）、三折叠、阔折叠、平板和电脑。由于电脑设备的界面布局与其他设备差异较大，因此在products层单独创建名称为"pc"的HAP包作为电脑端的应用入口；而直板机、双折叠（Mate X系列）、三折叠、阔折叠和平板设备上的界面布局整体相似，部分差异可以通过"一多"的[自适应布局](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-adaptive-layout)和[响应式布局](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout)进行适配，因此在products层创建一个名称为"default"的HAP包作为这些设备的应用入口。

* features层：即时通讯应用主要包含三个核心业务模块，分别是消息（message）、社交（social）和用户详情（user）。在features层为三个业务模块分别创建对应的HAR包，供products层按需引用。三个业务模块相对独立，互不依赖，便于后续维护与迭代。

* common层：为实现代码复用、减少冗余，在common层集中存放公共常量、路由跳转工具以及窗口管理工具等需要被多个模块共用的基础能力，供其他模块统一调用。

工程结构如下：

```screen
├──common
│  └──commonmultidevicecommunication
│     └──src/main
│        ├──ets
│        │  ├──constants                      // 公共常量定义
│        │  ├──model                          // 公共model定义
│        │  ├──utils                          // 工具类
│        │  └──view                           // feature公共业务组件
│        └──resources                         // 公共资源
├──features
│  ├──commonui                                // products公共业务组件模块
│  │  └──src/main
│  │     ├──ets
│  │     │  └──view                           // products公共业务组件
│  │     └──resources                         // 静态路由表资源
│  ├──message                                 // 消息模块
│  │  └──src/main
│  │     ├──ets
│  │     │  ├──model                          // 消息模块数据模型
│  │     │  ├──view                           // 消息模块组件
│  │     │  └──viewmodel                      // 消息模块视图模型
│  │     └──resources                         // 消息模块资源
│  ├──social                                  // 社交模块
│  │  └──src/main
│  │     ├──ets
│  │     │  ├──model                          // 社交模块数据模型
│  │     │  ├──view                           // 社交模块组件
│  │     │  └──viewmodel                      // 社交模块视图模型
│  │     └──resources                         // 社交模块资源
│  └──user                                    // 个人主页模块
│     └──src/main
│        ├──ets
│        │  ├──model                          // 个人主页模块数据模型
│        │  ├──view                           // 个人主页模块组件
│        │  └──viewmodel                      // 个人主页模块视图模型
│        └──resources                         // 个人主页模块资源
└──products
  ├──default                                  // 手机/平板设备
  │  └──src/main
  │     ├──ets
  │     │  ├──entryability                    // 入口类
  │     │  ├──entrybackupability              // 应用数据备份恢复自定义拓展类
  │     │  └──pages                           // 入口页面
  │     └──resources                          // 资源文件
  └──pc                                       // PC设备
    └──src/main
       ├──ets
       │  ├──pages                           // 入口页面
       │  ├──pcability                       // 入口类
       │  └──pcbackupability                 // 应用数据备份恢复自定义拓展类
       └──resources                          // 资源文件
```

## 移动端页面

本章介绍如何针对直板机、双折叠（Mate X系列）、三折叠、阔折叠和平板设备上的即时通讯应用，使用"一多"布局能力，实现页面层级"一套代码、多端适配"的目标。同时，介绍这些设备上的窗口适配方案。

### 窗口适配

* 窗口模式

  适配设备支持全屏、分屏、悬浮窗和自由窗口模式，具体参见[窗口模式](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-mode)。其中，分屏模式与悬浮窗通常无特殊设计，可通过系统方式进入。应用内监听窗口尺寸变化，[通过断点刷新UI](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout#通过断点刷新ui)，即可自动适配全屏、分屏、悬浮窗、自由窗口模式下的布局。
* 窗口方向

  可以通过[setPreferredOrientation()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setpreferredorientation9)设置窗口方向显示类型。窗口方向包含四种类型，分别是竖屏、横屏、反向竖屏和反向横屏。相关内容可参考[窗口方向](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-direction)。在即时通讯应用中，通过module.json5配置文件，建议设置为FOLLOW_DESKTOP。
* 窗口沉浸式

  根据UX设计，需要实现不同窗口模式（全屏、分屏、悬浮窗、自由窗口）下的沉浸式效果，可参考[窗口沉浸式](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-immersive)。推荐开发者使用组件级的沉浸方案[实现沉浸式效果](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-immersive#实现沉浸式效果)，同时需要进行动态安全区避让，确保沉浸式显示效果。自由窗口模式下使用[setWindowDecorVisible()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setwindowdecorvisible11)设置隐藏标题栏，仅保留右上角三键。此时，应用页面拓展至标题栏区域，实现沉浸式显示效果。

### 消息页

即时通讯应用消息页主要用于展示消息列表、消息详情，满足用户聊天需求。根据功能设计，将消息页相关内容划分为5个区域，效果如下：

|横向断点|sm|md|lg|
|:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|消息页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/-Qc79J1NQ3-MJZte-1DTIg/zh-cn_image_0000002810491734.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A47FD86DD35ACE348955315BCB24B6F01BD6B9120C8F0A1E8E785F5789AC7EE)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/yXwqmzJjRJKkzlsMurPbcQ/zh-cn_image_0000002810651726.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=08C04CE81CC01CC9EE1770AAEFF7145FB38A1D1577C7911CEED49131A7F22855)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/AS7MTlPMQheVPXqJwJeYcA/zh-cn_image_0000002838651645.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=B43EBC350A7EFB2C5B40E25B4AB75AC6A1019D8C4F7346B8C66E485C5FFA9D90)|

**界面开发**

具体介绍及实现方案如下表所示：

|区域编号|简介|实现方案|
|:---|:-----|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|1|顶部标题栏|使用响应式组件[HdsNavDestination（导航子页面容器）](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdsnavdestination)设置[titleBar](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdsnavigation#titlebar)属性实现。在不同的设备宽度下组件自适应占满一屏。|
|2|消息列表|使用响应式组件[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)实现。通过[响应式环境变量](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/responsive-env-system-property)监听窗口尺寸布局断点（[WindowSizeLayoutBreakpointInfo](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-observer#windowsizelayoutbreakpointinfo22)）变化，动态调整列表边距。|
|3|底部导航栏|使用响应式组件[HdsTabs（底部页签）](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs)实现。通过[barFloatingStyle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs#barfloatingstyle)属性设置页签悬浮样式。|
|4|消息详情|使用响应式组件[Scroll](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-scroll)实现。通过设置[layoutWeight](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-size#layoutweight)属性，当设备高度小于内容高度时，可滑动查看消息信息。|
|5|消息输入区域|使用沿水平方向布局容器组件[Row](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-row)嵌套媒体组件[image](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/components-image)实现。通过设置[layoutWeight](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-size#layoutweight)属性，消息输入框在不同断点下自适应拉伸。|

### 通讯录页

即时通讯应用通讯录页主要用于展示通讯录列表、联系人主页，满足查看联系人需求。根据功能设计，将通讯录页相关内容划分为5个区域，效果如下：

|横向断点|sm|md|lg|
|:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|通讯录页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/bdNGV1C9SXKPs8BTqIca3g/zh-cn_image_0000002838771667.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCC1C5EED7EFBFF0249FEFE15543FD3F18DC78A2031D568F74C16E915BFF5B2C)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/h_eX9vvlRfSCxpgvz-tUtQ/zh-cn_image_0000002810491736.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB856F88E99292A00A7958C056B1395AE61CA51BA9697C1278E43A1A7BA4B1D7)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/HEnPhVx_QseQliyKZWdi_A/zh-cn_image_0000002810651728.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=49C4DDCA3907AEE29B0ECF23AC8261342997A5D5346DCBB84161E415D5BD0C42)|

**界面开发**

具体介绍及实现方案如下表所示：

|区域编号|简介|实现方案|
|:---|:----|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|1|顶部标题栏|使用响应式组件[HdsNavDestination（导航子页面容器）](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdsnavdestination)设置[titleBar](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdsnavigation#titlebar)属性实现。在不同的设备宽度下组件自适应占满一屏。|
|2|搜索栏|使用沿水平方向布局容器组件[Row](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-row)实现。通过设置[layoutWeight](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-size#layoutweight)属性，搜索框在不同断点下自适应拉伸。通过监听断点变化，实现响应式排列。|
|3|通讯录列表|使用堆叠容器[Stack](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-stack)嵌套响应式组件[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)和[AlphabetIndexer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-alphabet-indexer)实现。通过监听断点变化，动态调整列表边距。|
|4|底部导航栏|使用响应式组件[HdsTabs（底部页签）](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs)实现。通过[barFloatingStyle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs#barfloatingstyle)属性设置页签悬浮样式。|
|5|联系人主页|使用响应式组件[Scroll](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-scroll)嵌套网格容器[Grid](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid)实现。通过Grid的[aspectRatio](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-layout-constraints#aspectratio)约束和设置image组件[objectFit](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-image#objectfit)，使得Grid保持3列并横向自适应一屏。|

### 朋友圈页

即时通讯应用朋友圈页主要用于展示朋友圈列表，满足查看朋友动态分享的需求。根据功能设计，将朋友圈页相关内容划分为3个区域，效果如下：

|横向断点|sm|md|lg|
|:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|朋友圈页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/RWoMi7MIR9y_A5bh8qKZyw/zh-cn_image_0000002838651647.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=E422D30C637DE691254F56463BE10F03CA8147AA7E0060D9056CAEB5E3BC08AC)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/OPH0jx7oQ1Gmkhv57lgfmg/zh-cn_image_0000002838771669.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E006E252BE9508766004C1802136F36859445B2B9399DC135D3C0CBBF84BD05)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/GlhkG-ktRoK7Buz-Jj4Cqg/zh-cn_image_0000002810491738.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2F2322CC2FE09A5C832A86E3C89698FBA0EA5069B2FF384B51921253DF70E0F)|

**界面开发**

具体介绍及实现方案如下表所示：

|区域编号|简介|实现方案|
|:---|:----|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|1|顶部标题栏|使用响应式组件[HdsNavDestination](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdsnavdestination)设置[titleBar](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdsnavigation#titlebar)属性实现。在不同的设备宽度下组件自适应占满一屏。|
|2|朋友圈列表|使用响应式组件[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)嵌套网格容器[Grid](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid)实现。通过Grid的[aspectRatio](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-layout-constraints#aspectratio)约束和设置image组件[objectFit](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-image#objectfit)，使得Grid保持3列并横向自适应一屏。|
|3|底部导航栏|使用响应式组件[HdsTabs（底部页签）](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs)实现。通过[barFloatingStyle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs#barfloatingstyle)属性设置页签悬浮样式。|

## 电脑端页面

本章介绍如何基于现有移动端界面开发方案，实现布局复用，高效完成电脑设备上即时通讯应用的界面开发。

### 消息页

即时通讯应用消息页主要用于展示消息列表、消息详情，满足用户聊天需求。根据功能设计，将消息页相关内容划分为5个区域，效果如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/rwzqNSKqTsmUtnPmLAmLGg/zh-cn_image_0000002810651730.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6F9E54C765342E3BD21EFD0B59A08713F5D2D4098C8BE6991110B2EB4DC191F)

**界面开发**

具体介绍及实现方案如下表所示：

|区域编号|简介|实现方案|
|:---|:--------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|1|顶部标题栏|复用移动端设备布局方案，同移动端[消息页](#消息页)对应区域的布局实现方案一致。|
|2|消息列表|复用移动端设备布局方案，同移动端[消息页](#消息页)对应区域的布局实现方案一致。|
|3|消息详情|复用移动端设备布局方案，同移动端[消息页](#消息页)对应区域的布局实现方案一致。|
|4|消息输入区域|复用移动端设备布局方案，同移动端[消息页](#消息页)对应区域的布局实现方案一致。|
|5|电脑设备左侧导航栏|使用侧边栏容器[SideBarContainer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer)实现。通过设置[showSidebar](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer#showsidebar)属性，确保侧边栏固定显示。|

### 通讯录页

即时通讯应用通讯录页主要用于展示通讯录列表、联系人主页，满足查看联系人需求。根据功能设计，将通讯录页相关内容划分为5个区域，效果如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/v9O-nvi4QleeuDWweYqUzA/zh-cn_image_0000002838651649.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=5359598B8BD82F18C45CE8D251165A8BF40A77496D99A1DDC663CD135DEC51A2)

**界面开发**

具体介绍及实现方案如下表所示：

|区域编号|简介|实现方案|
|:---|:--------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|1|顶部标题栏|复用移动端设备布局方案，同移动端[通讯录页](#通讯录页)对应区域的布局实现方案一致。|
|2|搜索栏|复用移动端设备布局方案，同移动端[通讯录页](#通讯录页)对应区域的布局实现方案一致。|
|3|通讯录列表|复用移动端设备布局方案，同移动端[通讯录页](#通讯录页)对应区域的布局实现方案一致。|
|4|联系人主页|复用移动端设备布局方案，同移动端[通讯录页](#通讯录页)对应区域的布局实现方案一致。|
|5|电脑设备左侧导航栏|使用侧边栏容器[SideBarContainer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer)实现。通过设置[showSideBar](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer#showsidebar)属性，确保侧边栏固定显示。|

### 朋友圈页

即时通讯应用朋友圈页主要用于展示朋友圈列表，满足查看朋友动态分享的需求。根据功能设计，将朋友圈页相关内容划分为3个区域，效果如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/3vEz_fgfRGqeJ48Mr2iTSg/zh-cn_image_0000002838771671.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAD8D6E668FA5EDE48D6C5B188F09E6CE453A16FF193455FBF0022EDA8582A94)

**界面开发**

具体介绍及实现方案如下表所示：

|区域编号|简介|实现方案|
|:---|:--------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|1|电脑设备左侧导航栏|使用侧边栏容器[SideBarContainer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer)实现。通过设置[showSidebar](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer#showsidebar)属性，确保侧边栏固定显示。|
|2|系统自由多窗操作栏|使用[setWindowDecorVisible()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setwindowdecorvisible11)设置隐藏标题栏，仅保留右上角三键。|
|3|朋友圈列表|复用移动端设备布局方案，同移动端[朋友圈页](#朋友圈页)对应朋友圈列表布局实现方案一致。|

## 示例代码

* [多设备即时通讯界面](https://gitcode.com/HarmonyOS_Samples/MultiDeviceCommunication)

