# 多设备地图导航界面

## 概述

本文从当前常见的多设备应用场景中，选取地图导航应用作为典型案例，详细介绍"一多"在实际开发中的应用。

地图导航应用的核心，是实现地图画布、地点搜索、路线规划与导航状态这四大模块间的流畅切换与稳定协同。既要保障用户在不同设备上打开应用时，获得连续一致的搜索与导航体验，避免搜索面板遮挡地图Logo、定位按钮和路线信息，同时也要充分利用折叠屏、平板和电脑的大窗口能力，获得更好的视觉观感与交互体验。

当前应用已适配的设备包括：直板机、双折叠（Mate X系列）、三折叠、阔折叠、平板和电脑。
> 说明
>
> 开发者在开发地图导航应用前，需要进行前置开发准备：
>
> * 申请位置权限，可参考[申请位置权限开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/location-permission-guidelines)；
> * 开通地图服务，可参考Map Kit指南中的[开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-config-agc)；
> * 若需体验实况窗功能，可参考Live View Kit（实况窗服务）中的[开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/liveview-preparations)。
>
> 在阅读本文前，建议开发者先了解[ArkUI（方舟UI框架）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkui)和[一次开发，多端部署概览](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-overview)相关知识。

下文将从UX设计、工程管理、页面开发三个角度，详细介绍地图导航应用在多设备开发中的最佳实践，为开发者提供可参考的落地思路。

* [UX设计](#section73614881015)：介绍地图导航应用在不同设备上的交互逻辑和通用设计要点，可供同类地图导航应用开发者直接参考复用。
* [工程管理](#section1220019261104)：推荐"一多"应用采用分层架构，通过清晰的目录结构组织地图容器、地点探索、实况窗和产品入口。
* [移动端页面](#section141711741141)、[电脑端页面](#section65701625122313)：按照实际应用开发流程，以页面为基本单元，分别讲解移动端、电脑端页面在窗口适配、页面开发、交互开发及功能开发等环节的设计思路与具体实现方法。

## UX设计

出行导航类场景通常包含查询地点信息、路线建议、导航、打车等核心功能，用户可以通过悬浮面板体验到面板与底层地图间的交互，围绕此核心场景，此类应用有如下特点：

* 手机使用底部半模态面板，其他设备上使用侧边半模态面板。
* 面板支持多档位高度滑动调节。
* 面板默认高度，需要依据屏幕尺寸的不同而有所区分，充分发挥屏幕尺寸优势。
* 折叠屏&平板上侧边的半模态面板支持用户自行拖拽至左侧或右侧位置。
* 建议折叠屏和平板等宽屏设备上，Tab放置在半模态面板内。

地图导航应用的UX设计可参考[出行导航类](https://developer.huawei.com/consumer/cn/doc/design-guides/travel-and-navigation-0000001957391017)多设备响应式设计指南，设计参考图如下所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/HgonliSlQieJVGAyXPdixw/zh-cn_image_0000002835547371.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=35552D3AEFE27DD5512F32EF53E5DEDDF8C3547ABF2544B5D9EF6D6568BEB0EA "单击放大")

## 工程管理

考虑到"一多"工程代码的复用性和可维护性，推荐开发者使用分层架构组织代码工程。分层架构将项目工程划分为产品定制层（products）、基础特性层（features）和公共能力层（commons）三个层级，各层级权责清晰、各司其职，为开发者提供了一套清晰、高效且可扩展的设计架构。关于分层架构的具体设计细节，可参考[分层架构设计](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-layered-architecture-design)。

### 创建工程

建议开发者参考[多设备工程部署与发布](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-ide)相关内容，掌握分层架构工程的创建与配置方法后，创建出模板项目工程。然后根据地图导航应用的开发需求进行针对性修改，确保工程架构贴合实际业务需求。

### 工程结构

在创建"一多"工程时，开发者会面临工程结构目录的划分问题。考虑到复用性和可维护性，本文以地图导航应用为例，提供推荐的参考方案。

HarmonyOS的分层架构主要包括三个层次：产品定制层、基础特性层和公共能力层，为开发者构建了一个清晰、高效、可扩展的设计架构。更多详情请参考[分层架构设计](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-layered-architecture-design)的逻辑设计。

地图导航应用根据一多推荐的commons、features、products的"三层工程架构"划分目录。各层级设计如下：

* commons层：集中存放窗口管理、断点工具、定位状态、地图状态和公共常量等需要被不同页面依赖引用的内容，实现代码复用并减少冗余。


* features层：地图容器、地点探索和实况窗能力相互独立，根据业务职责划分为三个业务模块：地图容器（mapcontainer）、地点探索（poiexplore）和实况窗（maplive）。
* products层：多设备地图导航应用需要适配的设备包括直板机、双折叠（Mate X系列）、三折叠、阔折叠、平板和电脑。由于电脑界面布局与其他设备有一定差异。因此单独创建"pc"的HAP包作为电脑设备应用入口；直板机、双折叠（Mate X系列）、三折叠、阔折叠、平板界面布局整体相似，部分差异可以通过"一多"的[自适应布局](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-adaptive-layout)和[响应式布局](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout)进行适配，为此创建名为"default"的HAP包作为这些设备的应用入口。

工程结构如下：

```screen
├──commons                                // 公共能力层
│  └──multitravelbase                     // 公共基础模块
│     └──src
│        └──main
│           ├──ets
│           │  ├──constants               // 公共常量
│           │  ├──model                   // 跨模块共享状态和数据模型
│           │  └──utils                   // 日志、位置、窗口、地图场景、资源文本等公共工具
│           └──resources                  // 公共资源
├──features                               // 基础特性层
│  ├──mapcontainer                        // 地图容器模块
│  │  └──src
│  │     └──main
│  │        ├──ets
│  │        │  ├──model                   // 地图视口、边距等地图容器模型
│  │        │  ├──pages                   // 地图主界面页面入口
│  │        │  ├──view                    // 地图画布、面板容器、PC装饰工具栏等视图
│  │        │  └──viewmodel               // 地图主界面状态管理
│  │        └──resources                  // 地图容器资源
│  ├──maplive                             // 实况窗模块
│  │  └──src
│  │     └──main
│  │        ├──ets
│  │        │  ├──constants               // 实况窗常量
│  │        │  └──viewmodel               // 实况窗控制逻辑
│  │        └──resources                  // 实况窗资源
│  └──poiexplore                          // 兴趣点探索模块
│     └──src
│        └──main
│           ├──ets
│           │  ├──constants               // 兴趣点探索常量
│           │  ├──model                   // 首页展示、地点详情、搜索和路线规划数据模型
│           │  ├──view                    // 首页、搜索、详情、路线规划等视图
│           │  └──viewmodel               // 搜索、地点详情和路线规划视图模型
│           └──resources                  // 兴趣点探索资源
└──products                               // 产品定制层
   ├──default                             // 默认（手机/平板）产品
   │  └──src
   │     └──main
   │        ├──ets
   │        │  ├──defaultability          // 默认产品入口
   │        │  └──pages                   // 默认产品页面
   │        └──resources                  // 默认产品资源
   └──pc                                  // 电脑产品
      └──src
         └──main
            ├──ets
            │  ├──pages                   // 电脑产品页面
            │  └──pcability               // 电脑产品入口
            └──resources                  // 电脑产品资源
```

## 移动端页面

本章将介绍如何针对直板机、双折叠（Mate X系列）、三折叠、阔折叠和平板设备，使用"一多"的布局能力，实现地图导航应用页面层级"一套代码、多端适配"。同时，介绍上述移动设备的窗口适配方案，以及各页面的交互开发和功能开发。

### 窗口适配

* 窗口模式 多设备地图导航示例，根据适配的设备，涉及全屏模式、分屏模式、悬浮窗模式、自由窗口模式，可参考[窗口模式](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-mode)。其中分屏模式与悬浮窗通常无特殊设计，可通过系统方式进入。应用监听窗口尺寸变化，[通过断点刷新UI](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout#section175001836203617)，将自动适配全屏、分屏、悬浮窗、自由窗口模式下的布局。


* 窗口方向 通过设置[setPreferredOrientation()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setpreferredorientation9)设置应用窗口方向，在地图导航应用中，[Orientation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-e#orientation9)参数设置为FOLLOW_DESKTOP，使应用跟随桌面的旋转策略。在该旋转策略下，在类直板机上推荐仅竖屏显示，在双折叠展开态、三折叠展开态、平板等大屏幕场景下推荐四方向旋转并受控制中心的旋转开关控制。具体说明可参考[为应用配置旋转策略](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-direction#section714419371037)。


* 窗口沉浸式 为了更好的视觉观感，地图导航应用通常将底部的地图画布设置为全局沉浸。根据UX设计，需要实现不同窗口模式（全屏、分屏、悬浮窗）下窗口的沉浸式，可参考[窗口沉浸式](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-immersive)。全屏、分屏和悬浮窗的沉浸式均可通过[setWindowLayoutFullscreen()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setwindowlayoutfullscreen9)实现，并进行动态安全区避让。

### 地图容器页

地图容器页是地图导航应用的基础页面，负责承载地图画布、操作按钮和业务内容面板。多设备效果图如下：

|-------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**横向（/纵向）断点**|**sm/md**|**sm/lg**|**md**|**lg、xl**|
|地图容器|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/7tKX8BWcQ565FliDTxN8tg/zh-cn_image_0000002807107664.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=900E538636F8F903CDE2E1BEABFA7ADD7712B19E476F9092797D196042F7B555 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/3Cba1jXYSH2pAP9pqzSF8w/zh-cn_image_0000002806947742.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A67B3137829D56910C103CB25489AF264E5C96C6EC0814ADFCBB81DEEA8F824 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/iK8nXIG0QuKbesoRaWDmmg/zh-cn_image_0000002835547327.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=88EAD1732E877B8B50D5C8E7D0A7AE29BDA2508D1B8E228B4F7F41FDF26B6C6B "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/W5-fGBH0Q_WuIdDLFBiztA/zh-cn_image_0000002835547333.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CD6BCD7446E8C7536035F542671DB8FE8E029B9F05F7609FB1602B67EA1BB7F "单击放大")|

**界面开发**

在移动端的地图容器页，信息面板覆盖在地图画布上，主要包含以下区域：

|--------|------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**区域编号**|**简介**|**实现方案**|
|1|地图画布|使用[Map Kit（地图服务）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-kit-guide)的[MapComponent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-mapcomponent#mapcomponent)创建地图，并通过[MapComponentController](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/map-map-mapcomponentcontroller#mapcomponentcontroller)更新定位、标记和路线。|
|2|信息面板|自定义信息面板承载业务内容，使用[Stack](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-stack)组件覆盖在地图上展示。|

在不同设备形态下，可以将设备的窗口断点映射为地图面板不同布局，屏蔽业务对设备类型的直接感知。覆盖式布局再根据断点细分为底部面板、底部Mini面板和悬浮面板。

|------------|-------------|----------|-------------------------------|
|**设备或窗口场景**|**横向（/纵向）断点**|**内容面板形态**|**设计说明**|
|直板机、Pura X内屏|sm/lg|底部面板|三档高度，地图横向空间有限，面板从底部展开，保留地图主要信息。|
|Pura X外屏|sm/md|底部Mini面板|两档高度，小方形屏需减少面板遮挡，优先展示核心信息。|
|双折叠、三折叠、平板|md、lg、xl|悬浮面板|面板悬浮在地图侧边，可同时查看信息面板与地图点位。|

**交互开发**

地图容器页主要处理容器级交互，不承载具体业务页面的交互逻辑，包含以下交互：

* 面板档位/位置切换：底部面板支持上下拖动切换高度档位，悬浮面板除了支持高度档位切换外，还支持左右拖动切换吸附位置。面板交互完成后，地图容器根据面板高度、侧边位置和可见状态重新计算地图可视区域，使地图Logo、定位控件和路线内容避开面板区域。

底部面板通过[PanGesture](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-gestures-pangesture)监听上下拖动，悬浮面板通过PanGesture监听上下和左右拖动；面板高度或位置变化后，地图容器重新计算地图Padding，并调用Map Kit的MapComponentController.[setPadding()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#setpadding)更新地图可视区域。

面板档位/位置切换示意图如下所示（以首页为例）：

|-------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**横向（/纵向）断点**|**sm/md**|**sm/lg**|**md**|**lg、xl**|
|低档位|/|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/MtWbt63ZReSfS2Zg3EMWeA/zh-cn_image_0000002807107642.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE713FF347D9B808CE72D1A8725A47DBFE9803A94C2701DADE4761B68B98333D "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/UE71iprTS-2ZZn2tuJWWgA/zh-cn_image_0000002835547387.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=90843DD4E65498EBF6C0044CE35AC77FCBD28BAD3FFF3728B10BECA1AC5D9EE3 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/KR4yZ09zQPW_Xu74MsBf0Q/zh-cn_image_0000002807107626.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B4DCD494A26099428A84F5336AB808A671D0F6A6B94C38C8738DFD66666F861 "单击放大")|
|中档位|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/r175UPEoSTWu8gu_rAZhkA/zh-cn_image_0000002835387383.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5993D7AEEA8F61B84CE8512A91EBA566E6865C485171096ECBDD6B92E7FDEBF "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/30fBqxmQRRaOljHsAft-7g/zh-cn_image_0000002807107656.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF65647DD50DF021C5D5E15D20331906F58A4F8DED51D879B9B3BD1F8FB257F8 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/wL6FMo8cTBGwcQzOUM_4Xw/zh-cn_image_0000002835387373.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5939218E64EC48628A6A1E73CFCF7274A1D0C610760ACBC18C2559A9D4D711D "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/uFkHhtK6TLecxGUpQ-l1-w/zh-cn_image_0000002835547367.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=A60A26B099FB7746B975DF378D53050B03C868A693A8A05D2B892CAE72BEEC2A "单击放大")|
|高档位|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/xJF-ISM4QYmME83jr7JyPg/zh-cn_image_0000002835387403.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E09F4BDFF17DF3FB764D77B1AAEF60666188ECE741EFAD8BE5DF121A1A5D63F "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/EbhDmzoBRx-tjSeX4Qai2w/zh-cn_image_0000002807107618.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD082B3A3117A839A19CAA68CA9EA8FF28B2DDB0DDC19942C371053B23BE7335 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/MzRnTtdQTzyNfSbHlvT-gw/zh-cn_image_0000002807107660.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC8F5A8A258051208E1C2086AADA55A58AD528DFD1005FC7FF89F35C86CFC644 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/4aAcg-ziT6eUsqyXxGUZHg/zh-cn_image_0000002807107608.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=D86FCB2A1A3B34F7FA44FD21112571CCFD029E66A2E328FFE4122473F33C75D1 "单击放大")|
|位置切换|/|/|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/dAzqYjrrRHGPEU2hSIctRA/zh-cn_image_0000002807107662.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCF14CA4EDC6FC27F1C52A4CBFF70EBFA405EBA663CFA52C5662FC1A8EF59D5E "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/jytu1Ks0QCavaMqN5TA9Aw/zh-cn_image_0000002806947718.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C6ECFD3168FCE80D40FC08AA1C81FC963D72E9D8771DE55BEE3F161535D4527 "单击放大")|

**功能开发**

地图容器页负责地图实例和地图基础能力的初始化，同时统一维护地图与业务面板之间的状态联动。首页、地点搜索、地点详情和路线规划等业务页面只更新业务状态，地图容器根据当前状态统一刷新地图内容，避免地图标记、选中地点和路线绘制分散在各个业务页面中处理。

地图容器页功能开发流程如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/Nkc5C64aSwe36WDua9uypw/zh-cn_image_0000002835387419.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=804D577745BCE9A3927FBAA3BAA359A1BCFEC84598CEACF4833906409C3E0FF2 "单击放大")

地图容器页主要包含以下功能：

* 创建地图组件：使用[Map Kit（地图服务）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-kit-guide)的[MapComponent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-mapcomponent#mapcomponent)创建地图实例，并通过回调获取[MapComponentController](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/map-map-mapcomponentcontroller#mapcomponentcontroller)，为后续定位、标记、路线绘制和地图避让提供控制入口。获取MapComponentController后，开启我的位置、复位按钮、实时路况和建筑物显示等地图基础能力；其中，复位按钮用于快速回到当前位置，底部面板场景下可隐藏缩放控件，避免控件与面板重叠。
* 设置当前位置：定位成功后，地图容器通过MapComponentController.[setMyLocation()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#setmylocation)设置当前位置，并在坐标转换后通过MapComponentController.[animateCamera()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#animatecamera)移动地图镜头，保证用户进入页面后能快速看到当前位置附近的地图内容。
* 更新业务状态：业务页面更新当前地图状态、选中地点、搜索结果和路线数据，地图容器监听状态变化，并统一触发地图内容刷新。
* 刷新地图内容：地图容器根据当前业务场景区分首页、搜索结果、地点详情和路线规划等场景。

### 首页

首页是用户进入应用后的默认业务面板，主要承载搜索入口、常用出行功能、地点推荐和快捷操作。该页面的目标是让用户快速发起搜索或选择目的地，同时尽量不破坏地图浏览体验。多设备效果图如下：

|-------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**横向（/纵向）断点**|**sm/md**|**sm/lg**|**md**|**lg、xl**|
|面板类型|底部Mini面板|底部面板|悬浮面板|悬浮面板|
|首页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/TuLcTd47Si-Ea6OIiGBSKA/zh-cn_image_0000002806947714.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=005CE2275EED648DF4C4BD7D20006780B90A2E34D186543A045029467FC11019 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/i6vVBQrQTqKNn97I5j7j-g/zh-cn_image_0000002806947700.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=734620004E7E6A08BE986BD8794B385FF399818A0F11A987F9C6FB018811E43A "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/79EoVASiQbe_DA9y9XHXlg/zh-cn_image_0000002806947728.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=22EFE1CF511AE2B06CAE8E7B7A6AE91ECFB5BA3B69C1B2FFD976A1E8802751FA "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/bCTuxJBeRUKzZm3_-4yfuQ/zh-cn_image_0000002807107624.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=72293F1D877C09F470279C566850E348D1A87F632A8C4B48B2E7FE18A0495845 "单击放大")|

**界面开发**

在直板机和Pura X内屏上，首页内容放在底部面板中，低档位优先露出搜索入口和核心功能，高档位展示更多推荐内容。在Pura X外屏上，Mini面板减少内容密度，只保留搜索和关键操作。在双折叠、三折叠和平板上，首页面板以悬浮方式展示在地图侧边，用户可以一边浏览推荐地点，一边观察地图点位。

首页主要包含以下区域：

|--------|------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**区域编号**|**简介**|**实现方案**|
|1|搜索入口|使用[TextInput](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-textinput)组件实现搜索框，结合搜索图标、清除图标和提交事件完成地点搜索入口。|
|2|出行功能区|使用网格容器[Grid](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid)实现，展示出行功能入口，通过[columnsTemplate](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid#columnstemplate)设置宫格列数。同时，根据面板的档位切换缩略展示或者全部展示。|
|3|常用地点区|使用响应式组件Column组件实现，以卡片形式展示。|
|4|景点推荐区|使用响应式组件[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)展示推荐地点，并通过属性[listDirection](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list#listdirection)实现横向浏览。|
|5|底部Tab栏|使用[HdsTabs](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs)组件实现透明材质的底部页签。|

**交互开发**

首页主要包含以下交互：

* 搜索入口交互：用户点击搜索框时，通过点击事件触发回调自动将面板提升到高档位；以直板机为例，点击搜索框面板自动升高示意图如下： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/BNhj7Ct0SNCbsk_t0uhl4Q/zh-cn_image_0000002807107638.gif?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=29CE475DCEA0E016041411BC09183D6D7784CC6C80DBADD201B40F8FD76C62CA "单击放大")

### 地点搜索页

地点搜索页用于承接用户输入关键字后的结果展示。地图导航应用中，搜索结果列表和地图标记须保持一致：列表展示的地点需要同步显示在地图上，用户选择列表项后，地图也应聚焦到对应位置。效果图如下所示：

|-------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**横向（/纵向）断点**|**sm/md**|**sm/lg**|**md**|**lg、xl**|
|面板类型|底部Mini面板|底部面板|悬浮面板|悬浮面板|
|默认面板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/Cjx4RVFAQuiGgt-O9XgPOw/zh-cn_image_0000002806947724.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=A92A17B4117CCC315416571862EBDDC6BFD5A89AB3F1762FAF02A64C4786ECE8 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/BFUa7OW5RYWrr3OYQYp-1g/zh-cn_image_0000002806947750.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F3DAF41153764159747671D4DCB122F701B068101702CF8B47861F845BA9C1A "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/MIhlgcT1R7q8wIlZzW2i9Q/zh-cn_image_0000002807107646.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD8344EAC0BE4062E3620A33CEFF95BA00B0219077F60057FDD7BC5235FD2B3E "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/HpGltwe3Rq-gKVrG_b4AXw/zh-cn_image_0000002835547331.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B47E7D66F2E0C02B5F946A165B5446DC60590782AF3126D0E12316F2D77E315 "单击放大")|

**界面开发**

在底部面板场景中，搜索结果随面板档位展开：中档位下展示主要结果，高档位展示更完整的列表。在Mini面板场景中，结果信息应简化，避免类方屏上地图被过度遮挡。在悬浮面板场景中，搜索结果列表固定在地图侧边，用户可以同时查看列表和标记点。地点搜索页主要包含以下区域：

|--------|------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**区域编号**|**简介**|**实现方案**|
|1|搜索输入区|复用搜索栏中的[TextInput](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-textinput)展示搜索词，并通过提交事件重新发起地点搜索。|
|2|结果列表|使用List组件展示搜索结果，高档位中支持纵向滚动浏览。|
|3|地图标记|使用MapComponentController.[addMarker()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#addmarker)添加搜索结果标记，并通过[MarkerOptions](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-common#markeroptions)配置标记的图标、位置和标题。|

### 地点详情页

地点详情页连接地点搜索和路线规划，是用户确认目的地、查看地址信息并发起导航的中间页面。该页面应在有限空间中优先展示地点名称、地址和导航入口，在宽屏空间中补充更多详情信息。多设备效果图如下：

|-------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**横向（/纵向）断点**|**sm/md**|**sm/lg**|**md**|**lg、xl**|
|面板类型|底部Mini面板|底部面板|悬浮面板|悬浮面板|
|地点详情页（含长截图）|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/xn2Ml2_vRDuCPLeeeV-NrQ/zh-cn_image_0000002835387405.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CD20670BD170D503D147098061B4A3092490672B7DD948DB371A070030040C6 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/g3ymV_UESvyvCyC9Cem_Fw/zh-cn_image_0000002806947704.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=571E009D5DF1FD89AEA1EC9197D958256FA03635B8A5A4C187B8DBF7239D642D "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/BNTv4omZQZeXIP8FewVbIw/zh-cn_image_0000002835387411.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=71EFEC850079C53443A9CC0E361328457C1A6E4F3C8597C025C59C3634B2EDA5 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/B0jjvjA6RNGhotuZGpyM3g/zh-cn_image_0000002806947716.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD78D6170BB1D943D05B258DF406F6AF24D4A25A9F40CBB17D7E5F261E2A446E "单击放大")|

**界面开发**

在直板机和Pura X内屏上，详情页通过底部面板展示，低档位保留地点名称和路线按钮，高档位展示完整详情。在Pura X外屏上，详情内容需要控制层级，避免占用过多地图区域。在双折叠、三折叠和平板上，详情面板浮在地图侧边，用户可以同时确认地点详情和地图位置。

地点详情页主要包含以下区域：

|--------|-------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**区域编号**|**简介**|**实现方案**|
|1|地点基础信息区|将地点名称、营业状态、距离、地址、入口标签和地点图片组织在详情内容顶部，通过固定内边距、固定行高和[maxLines](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text#maxlines)控制首屏信息密度，保证底部面板、悬浮面板和侧栏中都能优先展示核心地点信息。|
|2|扩展内容区|将门票推荐、问答和推荐地点等内容放在同一个[Scroll](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-scroll)容器中；当面板为高档位或电脑端侧栏时允许纵向滚动，非高档位时关闭内容滚动，将上下拖动优先交给面板档位切换。|
|3|底部操作区|将收藏、分享、路线和导航操作固定在页面底部，详情内容区通过[layoutWeight](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-size#layoutweight)占据剩余高度，底部操作区保持固定高度并结合安全区避让，保证关键操作始终可触达。|

### 路线规划页

路线规划页是地图导航应用的核心业务页面。用户选择目的地后，页面需要展示起终点、出行方式、路线方案列表，并在地图上同步绘制路线。该页面既要保障路线信息清晰，也要保留足够地图空间观察路线走向。多设备效果图如下：

|-------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**横向（/纵向）断点**|**sm/md**|**sm/lg**|**md**|**lg、xl**|
|面板类型|底部Mini面板|底部面板|悬浮面板|悬浮面板|
|路线规划页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/2J746p2yTT2or6I8RRxErA/zh-cn_image_0000002835387367.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=789925CB521D79B2B6223F718CA8DA4A60A4956A8104D76AEF3C130CB2660EDE "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/zXlHFLMDRkiD9uZB7Fidyw/zh-cn_image_0000002835547365.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=21D228DEB7ED6987D76C27AD8FCF93A218403D379793F1B509E5E333E88AF4C1 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/ehpVoYpASiKBrL7GCff4_w/zh-cn_image_0000002835547349.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=474B91F34A3DC0A923271DBA0C7127001F5D896B66439F334CE2B3A7B60DE3F5 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/_0xSnMPqQL-C-9Wkw61z3g/zh-cn_image_0000002835387399.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F2450CE08F7C6BF9D5E4427A2E57F55275AFDB6134D3C85710B7AD1FB8DFF17 "单击放大")|

**界面开发**

在底部面板场景中，路线规划页中档位优先展示起终点、当前路线摘要和路线列表。在Mini面板场景中，路线信息需要聚焦起终点，减少多方案列表对地图的遮挡。在悬浮面板场景中，路线页面板位于地图侧边，用户可以同时查看路线摘要和地图走向。

路线规划页的具体信息和实现方案如下表所示：

|--------|-------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**区域编号**|**简介**|**实现方案**|
|1|地图路线区|调用MapComponentController.[addPolyline()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#addpolyline)绘制路线折线，并通过MapController.animateCamera()将地图镜头聚焦于路线图。|
|2|起终点信息|使用[TextInput](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-textinput)组件展示起点和终点，其中终点回显当前选中的地点名称。|
|3|出行方式区|使用[Scroll](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-scroll)容器横向展示出行方式入口，并通过选中态区分当前出行方式。|
|4|路线方案列表|面板处于高档位时使用List组件纵向展示路线方案，面板处于中档位或Mini面板时使用横向卡片展示前3条路线。|
|5|底部交互按钮区|将收藏、分享和开始导航按钮固定在页面底部，底部操作区保持固定高度并结合安全区避让，保证关键操作始终可触达。|
|6|返回按钮|使用[Stack](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-stack)组件，将返回按钮叠放在地图画布上方，使得地图容器聚焦于路线信息。|

**交互开发**

路线规划页主要包含以下交互：

* 返回地点详情：用户点击返回按钮时，页面通过按钮点击事件触发返回逻辑，调用路线清理回调并将地图状态恢复为地点详情状态，同时通过页面路由退栈NavPathStack.[pop()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation#pop11)返回上一页。路线清理后，地图侧重新展示当前地点标记，避免路线折线继续停留在详情场景中。

  以直板机为例，返回清除路线并恢复地点标记的示意图如下：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/gmopVn-iTjGUA5yvXPSJdg/zh-cn_image_0000002835547361.gif?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=03365D7482C0FA91117C72D07210E018915F6C25E3D7E2378549D4C11269BB1D "单击放大")

**功能开发**

路线规划页主要负责路线请求、路线结果处理和地图路线同步：

* 路线请求：页面进入时将地图状态切换为路线规划状态，并清理旧路线；随后优先使用当前定位作为起点，如果当前定位尚未就绪，则等待定位结果。起点坐标会通过map.[convertCoordinateSync()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-functions#convertcoordinatesync)完成坐标系转换，再使用Map Kit的navi.[getDrivingRoutes()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-navi-api#getdrivingroutes)发起驾车路线规划，通过[DrivingRouteParams](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-navi-api#drivingrouteparams)传入起点origins、终点destination等参数。
* 路线结果处理：路线规划成功后，页面保存路径[RouteResult](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-navi-api#routeresult).routes，并从首条路线的信息steps中提取[RouteRoad](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-navi-api#routeroad)数据，用于地图侧绘制路线；同时通过路线步骤中的duration和distance汇总总耗时与总距离，并在路线列表中展示不同路线方案。
* 路线地图同步：路线道路数据准备完成后，页面通过路线就绪回调将RouteRoad传递给地图容器。地图容器将[RouteRoad](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-navi-api#routeroad).polyline转换为路线点位集合，调用MapComponentController.[addPolyline()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#addpolyline)接口绘制路线折线，并通过[MapPolylineOptions](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-common#mappolylineoptions)配置折线样式和箭头纹理；随后根据路线点位计算东北角和西南角边界，传入map.[newLatLngBounds()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-functions#newlatlngbounds)生成镜头更新对象，并调用MapComponentController.[animateCamera()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#animatecamera)将路线完整展示在当前地图可视区域内。

### 实况窗

导航类应用退到后台后，用户仍希望查看距离、车辆信息或导航状态。实况窗可以在通知中心和胶囊区域展示关键状态，减少用户频繁回到应用的操作。
> 说明
>
> 阅读本章节前，开发者需熟悉[Live View Kit简介](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/liveview-introduction)及[实况窗支持对接的场景](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/liveview-introduction#实况窗支持对接的场景)，并进行[开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/liveview-preparations)。下面将详细介绍实况窗在"一多"开发中的实践。

**界面开发**

实况窗页支持卡片和胶囊两种形态，卡片形态的实况窗展示在通知中心，状态栏的实况窗表现为胶囊形态。点击实况胶囊后，可展示实况卡片。在直板机和折叠屏上，可以进行以下设计：

|---|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|场景|实况卡片|实况胶囊|
|效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/vLXYfVIBTFmwGshlXYnR3Q/zh-cn_image_0000002806947706.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3DA0DD166F6239AD816EE15F3BF4201EA3C890A33A8983538253CC9FF3208B2 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/u9ebEmYURziD3A-fMIrDUw/zh-cn_image_0000002835547381.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6EF6598A019DE7C9CE8F3B9279B69D4BF767CE2E73759F299773C2DA6817BD4 "单击放大")|

实况窗各场景的具体信息和实现方案如下表所示：

|----|----|---------------------------------------------------------------------------------------------------------------------------------------------------|
|区域编号|简介|实现方案|
|1|卡片形态|实况窗默认支持多端效果，本应用实现效果为[导航模板](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/liveview-create-locally#导航模板)，实况窗拉起时展示在通知中心，点击实况胶囊后展示在状态栏。|
|2|胶囊形态|实况胶囊默认支持多端效果，本应用实现效果为文本胶囊[TextCapsule](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/liveview-liveviewmanager#textcapsule)。|

## 电脑端页面

本章介绍如何基于现有移动端界面开发方案，实现代码逻辑与布局复用，高效完成地图导航应用在电脑设备上的界面开发。电脑端的地图导航应用大部分交互逻辑与移动端应用类似，本章只展示两者的差异。

### 窗口适配

* 窗口模式 地图导航应用在电脑端上支持全屏和自由窗口两种模式，具体实现可参考[窗口模式](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-mode)。应用内使用响应式组件，即可根据窗口大小，自动适配全屏和自由窗口模式下的布局

* 窗口沉浸式 据UX设计规范，需要实现全屏和自由窗口下的沉浸式效果，具体实现可参考[窗口沉浸式](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-immersive)。全屏模式下，通过window.[setWindowLayoutFullscreen()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setwindowlayoutfullscreen9)实现沉浸式。自由窗口模式下，通过向[window.setWindowDecorVisible()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setwindowdecorvisible11)传入false隐藏标题栏，仅保留右上角三键，使页面内容延伸至标题栏区域，实现沉浸式显示效果。

### 地图容器页

电脑端地图容器页与移动端功能一致，信息面板固定在侧边栏，面板右侧承载地图画布和电脑端装饰工具栏。效果图如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/Hl1NtMZMSZShB2ABG047zQ/zh-cn_image_0000002806947746.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B16E5A1E558FC3611ADDE2CCE0DFB32AA2A5C0DD0F23E411F63A811F200E763 "单击放大")

**界面开发**

电脑端地图容器页使用嵌入式布局组织侧边栏、地图画布和工具栏，主要包含以下区域：

|--------|------|------------------------------------------------------------------------------------------------------------------------------------------------|
|**区域编号**|**简介**|**实现方案**|
|1|固定侧栏|使用[SideBarContainer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer)容器固定侧边栏宽度，容器内部复用信息面板承载业务页面。|
|2|地图画布|同[地图容器页](#section1728173982316)地图画布区域的布局实现方案一致。|
|3|地图操作区|使用[Stack](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-stack)组件，在地图主区域叠加工具栏区域。|

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/hJytAtjAQV63h_pfzit35A/zh-cn_image_0000002835387413.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=25775ADA744D656B919FCCB14DB74989205E88F04D76EE3117D31D20A07340A7 "单击放大")

### 首页

电脑端首页固定展示在侧栏中，地图主区域保持完整可浏览状态。运行效果如下所示：

**界面开发**

电脑端首页固定展示在侧栏中，主要包含以下区域：

|--------|------|-----------------------------------------|
|**区域编号**|**简介**|**实现方案**|
|1|搜索入口|同移动端[首页](#section1813183410226)的布局实现方案一致。|
|2|出行功能区|同移动端[首页](#section1813183410226)的布局实现方案一致。|
|3、4|地点推荐区|同移动端[首页](#section1813183410226)的布局实现方案一致。|

### 地点搜索页

电脑端地点搜索页在侧栏中展示搜索结果列表，在地图主区域同步展示搜索结果标记。运行效果如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/9HPoMrGxT9mk-32YaJb_Vg/zh-cn_image_0000002806947720.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=416FEB133A3AF49453710D6AEDC0AEC7EEA09295BCA832E868EB587218D3117E "单击放大")

**界面开发**

|--------|------|---------------------------------------------|
|**区域编号**|**简介**|**实现方案**|
|1|搜索输入区|同移动端[地点搜索页](#section12545345162216)的布局实现方案一致。|
|2|结果列表|同移动端[地点搜索页](#section12545345162216)的布局实现方案一致。|
|3|地图标记|同移动端[地点搜索页](#section12545345162216)的布局实现方案一致。|

### 地点详情页

电脑端地点详情页固定在侧栏中，用户可以在确认地点信息的同时查看地图中的目的地位置。运行效果如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/Ef4Uk1LwTSaS4Zs5XLBjvQ/zh-cn_image_0000002835387387.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0299C1FAE921C96FF2E76DDA876412F759758F1DF3BBE9A6BFBE8ACC929C2BF "单击放大")

**界面开发**

电脑端地点详情页主要包含以下区域：

|--------|-------|--------------------------------------------|
|**区域编号**|**简介**|**实现方案**|
|1|地点基础信息区|同移动端[地点详情页](#section6685652152210)的布局实现方案一致。|
|2|扩展内容区|同移动端[地点详情页](#section6685652152210)的布局实现方案一致。|
|3|底部操作区|同移动端[地点详情页](#section6685652152210)的布局实现方案一致。|

### 路线规划页

电脑端路线规划页在侧栏中展示起终点和路线方案，在地图主区域展示完整路线走向。运行效果如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/r0U8rHQWSLOCHM-MC7VyDQ/zh-cn_image_0000002807107610.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A0AC2C48198AEF33D5D68FF6EDC2083C0C01FB73C0A8016F7988E7413BE9383 "单击放大")

**界面开发**

电脑端路线规划页主要包含以下区域：

|--------|------|---------------------------------------------------|
|**区域编号**|**简介**|**实现方案**|
|1|起终点信息|除返回按钮的位置，同移动端[路线规划页](#section35318452315)的布局实现方案一致。|
|2|出行方式区|除返回按钮的位置，同移动端[路线规划页](#section35318452315)的布局实现方案一致。|
|3|路线方案列表|使用纵向List列表展示路线方案，展示路线策略、总距离和总耗时。|
|4|地图路线区|同移动端[路线规划页](#section35318452315)的布局实现方案一致。|

## 示例代码

[多设备地图导航界面](https://gitcode.com/HarmonyOS_Samples/multi-travel-navigation)

