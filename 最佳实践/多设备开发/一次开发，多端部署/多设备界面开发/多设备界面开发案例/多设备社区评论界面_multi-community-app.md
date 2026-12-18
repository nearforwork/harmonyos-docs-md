# 多设备社区评论界面

## 概述

本文从当前常见的多设备应用场景中，选取社区评论应用作为典型案例，详细阐述"一多"理念在实际开发中的应用。社区评论应用的核心功能包括关注首页和热点页查看。基于这些核心功能，案例实现了关注页、热点页、社交详情、图片详情图片查看和输入评论等典型页面。文章重点介绍关键布局能力及对应实现。当前应用已适配的设备包括：直板机、双折叠（Mate X系列）、三折叠、阔折叠、平板和电脑。
> 说明
>
> 阅读本文前，建议开发者先了解[ArkUI（方舟UI框架）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkui)和[一次开发，多端部署概览](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-overview)相关知识。

下文将从UX设计、工程管理、页面开发三个方面，系统介绍多设备社区评论在实际开发中的最佳实践，为开发者提供可借鉴的实现思路。

* [UX设计](#ux设计)：介绍多设备社区评论应用的交互逻辑与通用的设计要点，开发者可直接参考同类设计要点。

* [工程管理](#工程管理)：介绍"一多"工程所需配置，并推荐采用结构更清晰的三层架构。

* [移动端页面](#移动端页面)和[电脑端页面](#电脑端页面)：遵循实际应用开发流程，以页面为基本单元，依次讲解窗口适配、页面开发的设计思路与实现方法。

## UX设计

应用的UX设计可参考[社交通讯类](https://developer.huawei.com/consumer/cn/doc/design-guides/responsive-design-examples2-0000001793536901)的多设备响应式设计指南，设计参考图如下所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/-xkxOSKzTeqOoZ63ZR3RwQ/zh-cn_image_0000002810491740.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=E070CE2D0E4E33AE8C22D574C2DA1B456BE99FA7ED8F6D8DA8BD98DF5F1A55B4)

## 工程管理

为确保"一多"工程代码的复用性与可维护性，建议开发者采用分层架构组织代码工程。该架构将项目划分为产品定制层（products）、基础特性层（features）和公共能力层（common）三个层级，各层级权责明确且功能独立，为开发者提供了清晰、高效且可扩展的设计方案。关于分层架构的具体设计细节，可参考[分层架构设计](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-layered-architecture-design)。

### 创建工程

建议开发者参考[多设备工程部署与发布](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-ide)相关内容，掌握分层架构工程的创建与配置方法后，创建模板项目工程。根据多设备社区评论的开发需求进行针对性修改，确保工程架构贴合实际业务需求。

### 工程结构

多设备社区评论应用采用推荐的分层架构，将代码工程按products、features、common三个层级组织。各层级设计如下：

* products层：多设备社区应用需要适配的设备包括直板机、双折叠（Mate X系列）、三折叠、阔折叠、平板和电脑。由于电脑界面布局与其他设备差异较大，因此单独创建名为"pc"的HAP包作为电脑设备的应用入口；直板机、双折叠（Mate X系列）、三折叠、阔折叠及平板设备上的界面布局整体相似，部分差异可以通过"一多"的[自适应布局](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-adaptive-layout)和[响应式布局](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout)进行适配，为此创建名为"default"的HAP包作为这些设备的应用入口。

* features层：包含两个核心业务模块------社交模块（socialcommunity）和内容模块（contentcommunity）以及公共业务组件模块（commoncommunityui）。为各模块分别创建对应HAR包，供products层按需引用。各模块相对独立，互不依赖，便于后续维护与迭代。

* common层：为实现代码复用并减少冗余，集中存放公共常量、日志工具类及窗口管理工具等基础能力，供其他模块统一调用。

工程结构如下：

```screen
├──common
│  └──commonmulticommunityapplication
│     └──src/main
│        ├──ets
│        │  ├──constants                      // 公共常量定义
│        │  ├──model                          // 公共model定义
│        │  ├──utils                          // 工具类
│        │  └──view                           // feature公共业务组件
│        └──resources                         // 公共资源
├──features
│  ├──commoncommunityui                       // products公共业务组件模块
│  │  └──src/main
│  │     ├──ets
│  │     │  ├──view                           // products公共业务组件
│  │     │  └──viewmodel                      // products公共视图模型
│  │     └──resources                         // 公共业务组件模块资源
│  ├──contentcommunity                        // 内容社区模块
│  │  └──src/main
│  │     ├──ets
│  │     │  ├──model                          // 帖子数据模型
│  │     │  ├──view                           // 帖子组件
│  │     │  └──viewmodel                      // 帖子视图模型
│  │     └──resources                         // 帖子模块资源
│  └──socialcommunity                         // 社交社区模块
│     └──src/main
│        ├──ets
│        │  ├──model                          // 关注者/评论数据模型
│        │  ├──view                           // 关注者/评论组件
│        │  └──viewmodel                      // 关注者/评论视图模型
│        └──resources                         // 社交模块资源
├──products
│  ├──default                                 // 手机/平板设备
│  │  └──src/main
│  │     ├──ets
│  │     │  ├──entryability                   // 入口类
│  │     │  ├──entrybackupability             // 应用数据备份恢复自定义拓展类
│  │     │  └──pages                          // 入口页面
│  │     └──resources                         // 资源文件
│  └──pc                                      // 电脑设备
│     └──src/main
│        ├──ets
│        │  ├──pages                          // 入口页面
│        │  ├──pcability                      // 入口类
│        │  └──pcbackupability                // 应用数据备份恢复自定义拓展类
│        └──resources                         // 资源文件
└──oh-package.json5                           // 工程依赖声明
```

## 移动端页面

本章介绍如何针对直板机、双折叠（Mate X系列）、三折叠、阔折叠及平板设备上的多设备社区评论，利用"一多"布局能力，实现页面层级"一套代码、多端适配"的目标。同时，阐述这些设备上的窗口适配方案。

### 窗口适配

* 窗口模式

  适配设备支持全屏、分屏、悬浮窗和自由窗口模式，具体参见[窗口模式](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-mode)。其中，分屏模式与悬浮窗无需特殊设计，可通过系统方式进入。应用内监听窗口尺寸变化，[通过断点刷新UI](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout#通过断点刷新ui)，即可自动适配全屏、分屏、悬浮窗和自由窗口模式下的布局。
* 窗口方向

  在[module.json5配置文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)中将orientation字段设置为follow_desktop（跟随桌面的旋转模式），详情可参考[为应用配置旋转策略](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-direction#为应用配置旋转策略)。
* 窗口沉浸式

  根据UX设计，需实现不同窗口模式（全屏、分屏、悬浮窗、自由窗口）下的沉浸式效果，可参考[窗口沉浸式](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-immersive)。推荐开发者使用[实现沉浸式效果](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-immersive#实现沉浸式效果)中的组件级沉浸方案（组件设置页面沉浸），同时进行动态安全区避让，确保沉浸式显示效果。自由窗口模式下，使用[setWindowDecorVisible](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setwindowdecorvisible11)把参数设置为false，隐藏标题栏，仅保留右上角三键，使应用页面延伸至标题栏区域，实现沉浸式显示效果。

### 关注页

社区评论应用首页作为业务入口。根据功能设计，关注页相关内容划分为4个区域，效果图如下：

|横向断点|sm|md|lg|
|:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|关注页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/cQTSGsxNRs-gfxlQ4w515Q/zh-cn_image_0000002810651732.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7B9D3DFD049761410A73E36A04FA213FBFBABD19D084E9682FCA1D381D1CD6B)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/zKZwoFteSr6cTouhNTPcyg/zh-cn_image_0000002838651651.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=38E54842610137F57C8A6BD537010809AF328200B68B9D1C461B6F72001BD64A)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/NhVoTIj8Tfa7dEQAdi0RgQ/zh-cn_image_0000002838771673.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=E79EEF2ECD4E0C79DD3665A8640AD1B30BB01D6BF86CE8F8890908F711975940)|

**界面开发**

具体介绍及实现方案如下表所示：

|区域编号|简介|实现方案|
|:---|:----------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|1|顶部页签栏|使用堆叠容器[Stack](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-stack)嵌套自定义组件实现。通过点击或左右滑动切换"关注"与"发现"页签的内容。|
|2|全部关注(顶部/侧边)|使用响应式组件[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)实现。|
|3|社交内容列表|使用响应式组件[WaterFlow](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-waterflow)瀑布流容器实现。通过设置[columnsTemplate](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-waterflow#columnstemplate22)布局列数，以实现在不同设备上展示不同列数。|
|4|底部导航栏|使用响应式组件[HdsTabs (底部页签)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs)实现。通过[barFloatingStyle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs#barfloatingstyle)属性设置页签悬浮样式。|

### 热点页

热点页用于展示当前实时热点内容。根据功能设计，热点页相关内容划分为3个区域，效果图如下：

|横向断点|sm|md|lg|
|:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|热点页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/0eIG6s3DR2CGZepbbC4vzA/zh-cn_image_0000002810491742.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A1D8DA7D6A58808EFA413189A1ECBD90D3A29169AABE8A289A79B2AC8C023D7)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/j68CYGHYQAStN4tflJKpKw/zh-cn_image_0000002810651734.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=57C222B4F05AFBACE7F665CE40CCFF0E3B790548F42AB247E33BDC69590ACFF8)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/MViY5IpJRZGkMEUCugOTpw/zh-cn_image_0000002838651653.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=90E1FE4F534B9DB28D662566B7DF06D3CB9A46F686077E274277223E68D396FF)|

**界面开发**

具体介绍及实现方案如下表所示：

|区域编号|简介|实现方案|
|:---|:----|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|1|顶部页签栏|使用堆叠容器[Stack](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-stack)嵌套自定义组件实现。通过点击或左右滑动切换"实时"与"本地"页签的内容。|
|2|社交内容区|使用响应式组件[WaterFlow](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-waterflow)瀑布流容器实现。通过设置[columnsTemplate](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-waterflow#columnstemplate22)布局列数，以实现在不同设备上展示不同列数。|
|3|底部导航栏|使用响应式组件[HdsTabs (底部页签)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs)实现。通过[barFloatingStyle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs#barfloatingstyle)属性设置页签悬浮样式。|

### 社交详情页

根据功能设计，社交详情页相关内容划分为4个区域，效果图如下：

|横向断点|sm|md|lg|
|:----|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|社交详情页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/3IMhCyh1QE-0N9-95N-1CA/zh-cn_image_0000002838771675.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E34CC49356B618B6CC455434AD57C5F0BBDBC4AE0E18B631D00662F17DD31FE)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/xCVSqYpnRnmXqcHwZZIZnA/zh-cn_image_0000002810491744.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=431D57B5A059375A83495A611FF8CFBDAB361F5CF57393CCB99F73FDFE17FFE5)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/NVwPVIRpQwiHbRyPslAICA/zh-cn_image_0000002810651736.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=20C9EB4E298957408B5C4FA38B6D020B84A5F65135622D2257E8C0F23AE85F15)|

**界面开发**

具体介绍及实现方案如下表所示：

|区域编号|简介|实现方案|
|:---|:----------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|1|顶部标题栏|使用响应式组件[NavDestination](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navdestination)设置[title](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navdestination#title)属性实现。在不同的设备宽度下组件自适应占满一屏。|
|2|社交内容区+图片展示区|常用基础组件+使用嵌套网格容器[Grid](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid)实现。通过设置[columnsTemplate](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-waterflow#columnstemplate22)布局列数，以实现在不同设备上展示不同列数。|
|3|社交评论区|使用可滚动的容器组件[Scroll](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-scroll)实现。|
|4|底部互动栏|使用响应式组件[HdsTabs (底部页签)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs)实现。通过[barFloatingStyle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs#barfloatingstyle)属性设置页签悬浮样式。|

### 图片详情页

根据功能设计，图片详情页相关内容单独一个区域，效果图如下：

|横向断点|sm|md|lg|
|:----|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|图片详情页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/FYyTtpHIRU2Lu_VZJcGZfQ/zh-cn_image_0000002838651655.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E382CFB85156B188C884BBA696DD8F176D6A9DFF29518BB45644792179B001A)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/VJZF21mzRRegLXRHZ9mDIw/zh-cn_image_0000002838771677.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1D622C29B3BE86F98B04730FC0E77305770A1DFE56F56BBC62479ECC9284652)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/J4sRBOBzQbiuxcKxW7eb9Q/zh-cn_image_0000002810491746.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C7336AAE90382FBC4AAC4CFD54ADDA7E704D990A4A5664997439CE28D81C4A3)|

**界面开发**

具体介绍及实现方案如下表所示：

|区域编号|简介|实现方案|
|:---|:----|:--------------|
|1|图片展示页|图片自适应并占据整个页面展示。|

## 电脑端页面

本章介绍如何基于现有移动端界面开发方案，实现代码逻辑与布局复用，高效完成电脑设备上多设备社区的界面开发。

### 关注页

社区评论应用首页作为业务入口，关注页相关内容划分为4个区域，效果图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/THmxvvpCSC6PqCXPxNJcFw/zh-cn_image_0000002810651738.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=0279428433C762DD4FD7B50FD6726DFF460D5D996D80CA56DE4CC4E4914FC4EF)

**界面开发**

具体介绍及实现方案如下表所示：

|区域编号|简介|实现方案|
|:---|:--------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|1|顶部页签栏|同移动端[关注页](#关注页)对应区域的布局实现方案一致。|
|2|全部关注|同移动端[关注页](#关注页)对应区域的布局实现方案一致。|
|3|社交内容列表|同移动端[关注页](#关注页)对应区域的布局实现方案一致。|
|4|电脑设备左侧导航栏|使用侧边栏容器[SideBarContainer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer)实现。通过设置[showSideBar](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer#showsidebar)属性，确保侧边栏固定显示。|

### 热点页

热点页用于展示当前实时热点内容。根据功能设计，热点页相关内容划分为3个区域，效果图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/JozsZ0NwSKy5lZ8yH0u8Yg/zh-cn_image_0000002838651657.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=757C04B33DDB505E639F1DDCBCCB296E535D801CC694B18F71125C041DFB40FC)

**界面开发**

具体介绍及实现方案如下表所示：

|区域编号|简介|实现方案|
|:---|:----------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|1|顶部页签栏|同移动端[热点页](#热点页)对应区域的布局实现方案一致。|
|2|社交内容区+社区评论区|同移动端[热点页](#热点页)对应区域的布局实现方案一致。|
|3|电脑设备左侧导航栏|使用侧边栏容器[SideBarContainer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer)实现。通过设置[showSideBar](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer#showsidebar)属性，确保侧边栏固定显示。|

### 社交详情页

根据功能设计，社交详情页相关内容划分为5个区域，效果图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/PSuekOc8T7OaA_ywmWthcw/zh-cn_image_0000002838771679.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6BC68F184BE528232625908A03213E9B66DCAC61976194651788AA652396426)

**界面开发**

具体介绍及实现方案如下表所示：

|区域编号|简介|实现方案|
|:---|:----------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|1|顶部标题栏|同移动端[社交详情页](#社交详情页)对应区域的布局实现方案一致。|
|2|社交内容区+图片展示区|同移动端[社交详情页](#社交详情页)对应区域的布局实现方案一致。|
|3|社交评论区|同移动端[社交详情页](#社交详情页)对应区域的布局实现方案一致。|
|4|底部互动栏|同移动端[社交详情页](#社交详情页)对应区域的布局实现方案一致。|
|5|电脑设备左侧导航栏|使用侧边栏容器[SideBarContainer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer)实现。通过设置[showSideBar](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer#showsidebar)属性，确保侧边栏固定显示。|

### 图片详情页

图片详情页相关内容划分为1个区域，效果图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/aSSLDZmuTQyaN8x1Elp6gg/zh-cn_image_0000002810491748.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D283F340691D37B97894358E17D4C8C4E152B53E5A14F0739BFE8ABDA0160F4)

**界面开发**

具体介绍及实现方案如下表所示：

|区域编号|简介|实现方案|
|:---|:----|:--------------------------------|
|1|图片展示页|同移动端[图片详情页](#图片详情页)对应区域的布局实现方案一致。|

## 示例代码

* [多设备社区评论界面](https://gitcode.com/HarmonyOS_Samples/MultiCommunityApplication)

