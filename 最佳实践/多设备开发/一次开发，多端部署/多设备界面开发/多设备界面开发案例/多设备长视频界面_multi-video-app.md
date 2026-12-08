# 多设备长视频界面

## 概述

本文从当前常见的多设备应用场景中，选取长视频应用作为典型案例，详细介绍"一多"在实际开发中的应用。

长视频应用的核心是沉浸式播放与用户交互，主要功能涵盖视频推荐、视频搜索、视频详情、评论互动、全屏播放等。本文围绕上述核心功能，选取推荐页、搜索页及视频详情页作为典型页面进行开发实践。开发过程遵循多设备开发的"差异性"、"一致性"、"灵活性"和"兼容性"原则，助力开发者快速掌握"一多"开发能力，高效实现长视频应用相关功能。

目前该应用已适配设备包括：直板机、双折叠（Mate X系列）、三折叠、阔折叠、平板、电脑和智慧屏。
> 说明
>
> 阅读本文前，建议开发者先了解[ArkUI（方舟UI框架）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkui)和[一次开发，多端部署概览](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-overview)相关知识。

下文将从UX设计、工程管理、页面开发三个方面，系统介绍长视频应用在实际开发中的最佳实践，为开发者提供可借鉴的实现思路。

* [UX设计](#section17797105112306)：介绍长视频应用的交互逻辑和通用设计要点，可供同类长视频应用开发者直接参考复用。
* [工程管理](#section189781175313)：基于分层架构搭建"一多"应用代码工程，以清晰的目录结构明确各层逻辑，同时针对长视频业务场景提供适配的工程配置方案。
* [移动端页面](#section7318163817529)、[电脑端页面](#section6171185373615)和[智慧屏端页面](#section67231377369)：按照实际应用开发流程，以页面为基本单元，分别讲解移动端、电脑端、智慧屏端页面在窗口适配、页面开发、交互开发及功能开发等环节的设计思路与具体实现方法。

## UX设计

长视频应用的UX设计可参考影音娱乐类多设备响应式设计指南的[长视频](https://developer.huawei.com/consumer/cn/doc/design-guides/responsive-design-examples1-0000001957369849#section10309114311327)章节，设计参考图如下所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/lWYbMMrWTq2tDOZ9cA_Btw/zh-cn_image_0000002800685828.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFA328C0E9AF2BB6FA60A0BBCB31317394BA1C5E09A8E5BB7550376C66131918 "单击放大")

## 工程管理

为提升"一多"工程代码的复用性和可维护性，推荐开发者使用分层架构组织代码工程。分层架构将项目工程划分为产品定制层（products）、基础特性层（features）和公共能力层（common），各层级权责明确且功能独立，为开发者提供了一套清晰、高效且可扩展的设计架构。关于分层架构的具体设计细节，可参考[分层架构设计](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-layered-architecture-design)。

### 创建工程

开发者可先参考[多设备工程部署与发布](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-ide)相关内容，掌握分层架构工程的创建与配置方法，并完成分层架构模板工程的搭建。后续再结合长视频应用的实际开发需求进行针对性调整，使工程架构与业务场景保持一致。

### 工程结构

长视频应用基于推荐的分层架构，按products、features、common三个层级组织代码工程。各层级设计如下：

* products层：长视频应用需要适配的设备包括直板机、双折叠（Mate X系列）、三折叠、阔折叠、平板、电脑和智慧屏。由于智慧屏和电脑的界面布局与其他设备差异较大，因此在products层分别创建名称为"tv"和"pc"的HAP包，作为智慧屏和电脑的应用入口。直板机、双折叠（Mate X系列）、三折叠、阔折叠和平板的界面整体布局相似，部分差异可以通过"一多"的[自适应布局](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-adaptive-layout)和[响应式布局](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout)进行适配，因此在products层创建名称为"default"的HAP包作为这类设备统一的应用入口。
* features层：长视频应用主要包含推荐（multivideorecommended）、搜索（multivideosearch）和视频详情（multivideodetail）三个核心业务模块。在features层为三个业务模块分别创建对应的HAR包，供products层按需引用。各业务模块相对独立，互不依赖，便于后续工程的维护与迭代。
* common层：为实现代码复用、减少冗余，在common层创建一个基础（multivideobase）能力HAR包，统一封装公共常量、媒体播放工具以及窗口管理工具等多模块共用的基础能力，便于上层模块直接调用。

工程结构如下：

```screen
├──common                                         // 公共能力层
│  ├──multivideobase/src/main/ets                 // 公共能力ArkTS源码
│  │  ├──constants
│  │  └──utils
│  └──base/Index.ets                              // 公共能力对外导出接口
├──features                                       // 基础特性层
│  ├──multivideorecommended/src/main/ets          // 推荐模块ArkTS源码
│  │  ├──constants
│  │  ├──model
│  │  ├──utils
│  │  ├──view
│  │  └──viewmodel
│  ├──multivideorecommended/src/main/resources    // 推荐模块资源文件
│  ├──multivideorecommended/Index.ets             // 推荐模块对外导出接口
│  ├──multivideosearch/src/main/ets               // 搜索模块ArkTS源码
│  │  ├──constants
│  │  ├──model
│  │  ├──view
│  │  └──viewmodel
│  ├──multivideosearch/src/main/resources         // 搜索模块资源文件
│  ├──multivideosearch/Index.ets                  // 搜索模块对外导出接口
│  ├──multivideodetail/src/main/ets               // 视频详情模块ArkTS源码
│  │  ├──constants
│  │  ├──model
│  │  ├──utils
│  │  ├──view
│  │  └──viewmodel
│  ├──multivideodetail/src/main/resources         // 视频详情模块资源文件
│  └──multivideodetail/Index.ets                  // 视频详情模块对外导出接口
└──products                                       // 产品定制层
   ├──default/src/main/ets                        // 直板机、双折叠（Mate X系列）、三折叠、阔折叠产品ArkTS源码
   │  ├──constants
   │  ├──defaultability
   │  ├──model
   │  ├──pages
   │  ├──view
   │  └──viewmodel
   ├──default/src/main/resources                 // 直板机、双折叠（Mate X系列）、三折叠、阔折叠产品资源文件
   ├──pc/src/main/ets                            // 电脑产品ArkTS源码
   │  ├──constants
   │  ├──model
   │  ├──pages
   │  ├──pcability
   │  ├──view
   │  └──viewmodel
   ├──pc/src/main/resources                      // 电脑产品资源文件
   ├──tv/src/main/ets                            // 智慧屏产品ArkTS源码
   │  ├──constants
   │  ├──tvability
   │  ├──pages
   │  └──view
   └──tv/src/main/resources                      // 智慧屏产品资源文件
```

## 移动端页面

本章介绍如何针对直板机、双折叠（Mate X系列）、三折叠、阔折叠和平板设备，使用"一多"布局能力，实现长视频应用页面层级"一套代码、多端适配"。同时，介绍上述设备的窗口适配方案，以及各页面的交互开发和功能开发方案。

### 窗口适配

* 窗口模式 长视频应用在移动端设备上支持全屏、分屏、悬浮窗和自由窗口四种模式，具体实现可参考[窗口模式](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-mode)。其中，分屏与悬浮窗模式无需特殊设计，可直接通过系统能力进入。应用内监听窗口尺寸变化，[通过断点刷新UI](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout#section175001836203617)，即可自动适配各类窗口模式下的布局。

* 窗口方向 应用内可通过[window.setPreferredOrientation()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setpreferredorientation9)设置窗口显示方向，具体说明可参考[窗口方向](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-direction)。在长视频应用中，仅在视频详情页进行全屏播放切换时，执行特定的窗口方向设置，相关实现逻辑可参考[视频详情页 & 全屏播放页案例](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-direction#section0224819173914)。除该场景外，应用统一采用跟随桌面的旋转模式（参考[其他方向类型](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/window-rotation#其他方向类型)中的FOLLOW_DESKTOP），建议在HAP包的module.json5文件中[abilities标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#abilities标签)下配置orientation属性为follow_desktop。

* 窗口沉浸式 根据UX设计规范，需要在多种窗口模式（全屏、分屏、悬浮窗）下实现沉浸式效果，具体实现可参考[窗口沉浸式](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-immersive)。在全屏、分屏和悬浮窗模式下，均可通过[window.setWindowLayoutFullscreen()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setwindowlayoutfullscreen9)实现沉浸式，并配合动态安全区避让，确保显示效果完整。

### 推荐页

推荐页主要用于推荐精选内容，满足用户观看需求。按照功能设计，将应用推荐页相关内容划分为6个区域，效果图如下所示。

|横向（/纵向）断点|sm/md|sm/lg|md|lg、xl|
|:---------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|推荐页-精选页Tab|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/8e-jJleNTgSLxX-bcWL_2w/zh-cn_image_0000002800685860.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C3E502C394560437FEE5AE3C5490B19F31C2F884F2ED61A954EF8012A94FCF2 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/rrhoTLnJRcus1pyO8Pl3KA/zh-cn_image_0000002829205741.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=7286EC11CBFE4C679FF89504F8854DFD3AE1C36BB409DFF7CE19B16A2BDD9CF9 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/oCrYFmL4RFGmylqXkS0HVg/zh-cn_image_0000002829085795.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=018A2F4FFC9F579B86108E14B54FBA1E39A40DC41ACDE5FA252BBC258BD4A387 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/sHb419CmS5WDU8BPO0UOzQ/zh-cn_image_0000002800525938.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=886F3D7CA625F202BA6AEC7374F31B29F842CA04BF9B2B4565487952107B05AD "单击放大")|

**界面开发**

推荐页借助"一多"自适应布局的延伸能力、缩放能力和响应式布局的栅格系统，实现不同断点下的布局效果。具体介绍及实现方案如下表所示。

|区域编号|简介|实现方案|
|:---|:------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|1|Banner图|使用响应式组件[Swiper](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper)实现。通过[displayCount](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper#displaycount8)属性，控制视窗内显示元素数量。在横向断点为sm或md时，视窗内显示1个元素；在横向断点为lg或xl时，视窗内显示2个元素。结合[aspectRatio](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-layout-constraints#aspectratio)属性，实现Banner图在不同断点下的自适应缩放。|
|2|图标列表|使用响应式组件[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)实现。通过监听断点变化，动态调整图标间距。|
|3|热播视频|使用网格容器[Grid](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid)实现。通过[columnsTemplate](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid#columnstemplate)属性，动态调整不同断点下的显示列数。结合[aspectRatio](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-layout-constraints#aspectratio)属性，实现视频预览图在不同断点下的自适应缩放。|
|4|新片发布|使用网格容器[Grid](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid)实现。通过[columnsTemplate](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid#columnstemplate)属性，动态调整不同断点下的显示列数。结合[aspectRatio](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-layout-constraints#aspectratio)属性，实现视频预览图在不同断点下的自适应缩放。|
|5|每日佳片|使用响应式布局的栅格系统实现。通过挪移布局，实现不同断点下"上下布局"与"左右布局"之间的自适应切换。结合[aspectRatio](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-layout-constraints#aspectratio)属性，实现视频预览图在不同断点下的自适应缩放。|
|6|往期回顾|使用响应式布局的栅格系统实现。通过挪移布局，实现不同断点下"上下布局"与"左右布局"之间的自适应切换。结合[aspectRatio](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-layout-constraints#aspectratio)属性，实现视频预览图在不同断点下的自适应缩放。|

在实际开发中，区域1-6为并列的推荐页内容，开发顺序为区域1-6。为进一步提升用户体验，推荐页实现了[社区页签沉浸式设计](#li12646116102317)和[Banner图创新排版](#li1330641852313)，效果图如下所示。

* 社区页签沉浸式设计

  |横向（/纵向）断点|sm/md|sm/lg|md|lg、xl|
  |:---------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |推荐页-社区页Tab|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/06eqPPq6Rn-RXv3UzIM_kw/zh-cn_image_0000002800685866.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=88A66E75CA92C13B4D86337FCF49E4790D798E56F0D8C582DAE90F4AA745B7A9 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/X_-K9CxaQJWKCDGH21LZZA/zh-cn_image_0000002800685844.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=81F48416DB446CD214830845937D27C249102877EF41EB3D6DEDBFD51C1E89E4 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/dVauwuLiSQyZeIRAFVfacw/zh-cn_image_0000002829205705.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=FECC7D3D225A1C9E3437DC1178FDA37B0E4666212CB1D0973B04A64AB72D2D73 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/qlCUbEMgSgi8OonIyURtiA/zh-cn_image_0000002800685816.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BBFE52B824340816F05DB6CFBAF1E861C1E339428B75805AE0607C9A24F5E2B "单击放大")|

* Banner图创新排版

  |横向（/纵向）断点|sm/md|sm/lg|md|lg、xl|
  |:---------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |推荐页-视频页Tab|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/yA1zVIv5T5m-3RGyxICgNg/zh-cn_image_0000002800685850.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=33C5B0447B6FAF40E4622E3672B78A603BFE3F2A04C1543C2C58DF720C66FC90 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/qZYKDaRlSeqfq9D88YIsrQ/zh-cn_image_0000002800525914.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF914806AEBFD03BECFD118AA659EAC36B45313B3AF188C52C52023970973E6A "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/UWZilB04T7KReg79NdQVFA/zh-cn_image_0000002829205723.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C599D9D0DA3A8203101829731A20149DB09A4742BB1E57E1E8A5C531E9D3C74 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/KxFowGPkRo-p3MxT2VkV9g/zh-cn_image_0000002829085789.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=88EAE9A035261A3D22FC3F0C39DE28ABEFC420E3B73B2DA54E14A270FF1198E8 "单击放大")|

**交互开发**

为提升长视频应用推荐页的用户浏览体验，需结合用户潜在使用场景进行交互开发。用户在浏览过程中，通常会有快速预览视频内容、动态调整热播视频数量的需求。因此，在满足[多设备交互](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-interaction)开发基础操作适配的基础上，额外实现了两项交互功能：[热播视频区域长按预览](#li202846476502)和[热播视频区域缩放控制](#li16567125118)。

* 热播视频区域长按预览

  长视频应用移动端实现了手机和平板设备的适配，支持的输入设备包括触控屏、手写笔、鼠标和键盘。

  上述输入设备的长按预览操作，统一在热播视频区域首张图片的[LongPressGesture()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-gestures-longpressgesture)回调中实现，通过弹出[自定义弹窗 (CustomDialog)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-methods-custom-dialog-box)播放视频完成交互。效果图如下所示。

  |横向（/纵向）断点|sm/lg|md|lg、xl|
  |:-----------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |推荐页-热播视频长按预览|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/WjM4vxMeTDSXatGSVWaR5w/zh-cn_image_0000002829205695.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=416153C8CD962E28398399D5A5EA4AF49B693A69433B04A3E87477686C2874CF "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/7-IOrMikSfasWjOUQzBm6Q/zh-cn_image_0000002829085771.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0BFD652AA65C28C67077D157BEFCA53A1D6CDAB63E13FABC3A8771AE598A3B4 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/7altZuYhQgagHEhMw5gz-g/zh-cn_image_0000002800525934.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E9577E78DF64E5E15EBA4E56B165F95400DDF299F0BCCB97AE263D8B1BA4D72 "单击放大")|

* 热播视频区域缩放控制

  长视频应用移动端实现了手机和平板设备的适配，支持的输入设备包括触控屏、手写笔、鼠标和键盘。缩放控制可以通过触摸屏上的双指操作触发，也可以通过键盘Ctrl键+鼠标滚轮的组合方式触发。

  上述输入设备的缩放操作，统一在热播视频区域的[PinchGesture()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-gestures-pinchgesture)回调中实现，通过修改网格布局的[columnsTemplate](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid#columnstemplate)属性动态调整布局效果。效果图如下所示。

  |横向断点|md|lg、xl|
  |:-----------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |推荐页-热播视频区域缩放|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/yqohSemET6a--S_9SGgBpA/zh-cn_image_0000002800685876.gif?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E2344FB428DAB7279C49DCC008BA62CD40CC39F03A54A33B54079B4B3E949B4 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/CAnxq9vqSNS6PslLnBdTjw/zh-cn_image_0000002800685868.gif?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5DEB434E13922F332CD4377093667AEACAAAFD8D0223B0129983F0B5A505DBE "单击放大")|

### 搜索页

搜索页主要用于响应用户输入、展示搜索建议及搜索结果。按照功能设计，将应用搜索页相关内容划分为5个区域，效果图如下所示。

|横向（/纵向）断点|sm/md|sm/lg|md|lg、xl|
|:--------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|搜索页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/SRCPL3DFRWO1bfSDIOxeGQ/zh-cn_image_0000002829085737.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A9C36A5C92E92E7E4E4676C0AB11B661E7FD4107DE117D66BA16BF73EE18C91 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/mOjHnPqERpio4obD8GWixw/zh-cn_image_0000002800685840.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7278D3D526AB801D8B836069A24F93F3B31D53FBE675C4A35E461DE6D31B5C1 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/XIyU9RcLSw-S7md4tsXB_A/zh-cn_image_0000002829205715.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=96A33B3D05C2674A172D454BF1F27D48C1DF9B01D22CB2172DE83434CF08E56B "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/CU0kGuHlSxG7Zgs4gj_dmg/zh-cn_image_0000002829205711.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DF949C0343A5D3660AAF67D9708AB381AA653A9EECB6C1DB561C1E0E94DDE3D "单击放大")|
|搜索页-智能提示|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/jT-7J5f7ThW4g4WRFF8I6w/zh-cn_image_0000002829085767.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=526EB5B2D43D7A4D311D2DAA89B33E1481288C55B932CD186D5C7B007430D18A "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/a4q8ubZJToeK8QDeXHN6jA/zh-cn_image_0000002800685834.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=F56FF6C393AF763E481A120F8B7AFA7DB49D8981E5D132C0D03699645EC5D577 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/0e-pVbhKQd6ViW1QzVFMYQ/zh-cn_image_0000002829085785.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=36C1F074A6A41D0637D8BB4020D608C01DECBFFA610A918E43903EE2AC6AD5F1 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/utPtTWMTS5OCRZd4A2zYzw/zh-cn_image_0000002829085739.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=104A240A44AF1199BCF5D9A7C9DF89F90D347CE362712C2D19C9037B0E255BE4 "单击放大")|
|搜索页-搜索结果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/UvjWNyXbTU6iViQ6lzRidg/zh-cn_image_0000002829085781.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=397C5D690444FCC8415C37EB63D3C95DAE1A13E3593BA3B102796FDC2E0788F8 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/TsvRYP8NS7mqw3F-nntnWw/zh-cn_image_0000002800525898.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5C2B018ADA2A1C33868B76E6AABD444F65120B52F14947208133A96BA4231BC "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/GdDwJTsqSXCp9ZBVUfHfyA/zh-cn_image_0000002829205747.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CCF5C4F80F519BAF8961C98CE876B9F5979814602CD1BA6BA7B435E34948F0E "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/XUCOcH9pTlKIbQyCA2SW-A/zh-cn_image_0000002829205745.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=528DF5CB0A1A060CE23BBDF1F93D69ACB2D10C0ED8592117FCC91C2FE89E7D5E "单击放大")|

**界面开发**

搜索页借助"一多"自适应布局的延伸能力和响应式布局的栅格系统，实现不同断点下的布局效果。具体介绍及实现方案如下表所示。

|区域编号|简介|实现方案|
|:---|:--------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|1|搜索框|使用[TextInput](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-textinput)组件实现。通过[layoutWeight](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-size#layoutweight)属性实现自适应拉伸，确保在不同断点下均横向铺满屏幕。|
|2|搜索发现|使用响应式组件[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)实现。通过[lanes](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list#lanes9)属性控制列数：在sm和md横向断点下2列显示；在lg和xl横向断点下3列显示。标题栏的空白区域使用[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)组件实现拉伸效果。|
|3|热搜|使用响应式组件[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)实现。通过[lanes](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list#lanes9)属性控制列数：在sm横向断点下1列显示；在md横向断点下2列显示；在lg和xl横向断点下3列显示。随断点变化自适应调整顶部页签的间距。|
|4|"华"搜索智能提示|使用响应式组件[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)实现。通过[lanes](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list#lanes9)属性控制列数：在sm和md横向断点下1列显示；在lg和xl横向断点下2列显示。|
|5|搜索结果|使用响应式栅格系统实现。通过挪移布局实现"上下布局"与"左右布局"切换。同时，结合[aspectRatio](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-layout-constraints#aspectratio)属性，实现视频预览图的自适应缩放。|

在实际开发中，区域1为导航栏，区域2、3、4和5为并列的搜索页内容，开发顺序为区域1，区域2-5。为提升搜索页使用体验，页面会根据用户在搜索框的输入动态切换展示内容。本示例中，默认状态下显示搜索发现和热搜内容。当用户输入"华"时，显示智能提示列表。当用户输入"华为发布会"或在智能提示中选择"华为发布会"时，显示搜索结果。开发者可根据需求自定义搜索发现、热搜、智能提示及搜索结果的触发条件与展示样式。

### 视频详情页

视频详情页主要用于视频播放、评论互动及相关信息展示。根据页面的功能差异，将其划分为[边看边评页](#li790319142255)和[全屏播放页](#li3446284253)两部分。

* 边看边评页

边看边评页主要用于展示视频详细信息，并为用户提供评论互动功能。按照功能设计，将边看边评页相关内容划分为5个区域，效果图如下所示。

|横向（/纵向）断点|sm/md|sm/lg|md|lg、xl|
|:---------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|视频详情页-边看边评|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/u6d2fCaJRfGmvnPelKsEfA/zh-cn_image_0000002829085783.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C560E2AE7C8E3AA7936EBE5D3C17E2816BCB9A9A4C7332C080E5653CF0C2679 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/P02F3_j3T96sVKjCZ299qg/zh-cn_image_0000002800685856.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FF322E5BF3F367B708312154CCF85C2FF9796EF6F57B3082400832CB7A61F8D "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/tw5pNT-oROGIXNY0_HaDPg/zh-cn_image_0000002829085745.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=1AC5286257F94897D5FD47011AD5BDE9A2F6CADBDEBDF56BC86A419FC3588271 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/t_zABixrQLadRLbpZkmDZg/zh-cn_image_0000002829085787.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=4ADCF5C575C8E59D10617A42579F92370F5D5E41E7A0C5F4BA1A9CDC245D1B24 "单击放大")|

**界面开发**

边看边评页借助"一多"自适应布局的延伸和缩放能力，结合不同断点下部分组件的显隐控制，实现多断点的布局适配。具体介绍及实现方案如下表所示。

|区域编号|简介|实现方案|
|:---|:---|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|1|视频播放|使用[AVPlayer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-media-avplayer)和[XComponent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-xcomponent)等视频播放相关组件实现。具体实现逻辑可查看[示例代码](#section18854194463114)。|
|2|相关列表|标题栏的空白区域通过[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)组件实现拉伸能力。视频列表区域通过[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件实现延伸能力，横向显示视频相关列表。|
|3|全部评论|在sm和md横向断点下，该区域底部显示；在lg和xl横向断点下，该区域侧边显示。同时结合[aspectRatio](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-layout-constraints#aspectratio)属性，实现评论区图片在不同断点下的自适应缩放。|
|4|写评论|使用[TextInput](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-textinput)组件实现。通过[layoutWeight](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-size#layoutweight)属性实现自适应拉伸，实现输入框在不同断点下均横向占满容器的剩余空间。|
|5|视频简介|视频简介区域的图标使用[Row](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-row)组件实现。通过将[justifyContent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-row#justifycontent8)属性设置为FlexAlign.SpaceBetween实现图标均分排列。选集列表和周边视频区域通过[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件实现延伸能力，横向显示相关内容。在sm和md横向断点下，隐藏该区域；在lg和xl断点下，显示该区域。|

实际开发中，在sm和md断点下，区域5不显示，区域1-4均显示在视频下方。区域1-3和区域4为并列的边看边评页内容，开发顺序为区域4，区域1-3；在lg和xl断点下，页面分为侧边栏和主内容区两部分，主内容区包含区域1、2、5，侧边栏包括区域3、4，两部分为并列的边看边评页内容，开发顺序为区域3、4，区域1、2、5。

* 全屏播放页

全屏播放页主要为用户提供沉浸式观看体验，并支持选集功能。按照功能设计，将全屏播放页相关内容划分为3个区域，效果图如下所示。

|横向（/纵向）断点|sm/md|sm/lg|md|lg、xl|
|:---------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|视频详情页-全屏播放|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/j_jA_OpNRTOdNuid8ZVm6g/zh-cn_image_0000002800685820.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=E78E5E30AA9C174CA02D644D3F542085D7F9B56382CC9A12D3497ADD2867A27F "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/2EQOmvXKRVSVXlSS3eCfjA/zh-cn_image_0000002829205737.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BFF823500D726FDAECE9CFD48623F8FBCD386E985E5F70FEC94398B79786521 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/uDRXeazMSoqZD6qGktePWQ/zh-cn_image_0000002829205689.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=620BFA106C577935D47BB023BECC29F7D24550A71C22F453BBBAE59DD5D3342C "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/Y3UyKI34QpK7MrcxaE9mRQ/zh-cn_image_0000002800685848.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=08B18C52C9C4D08A45F66E30E6FBA0BC99358B3764A298BFD23968DFBC3EAFCB "单击放大")|
|视频详情页-选集|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/AagTlNgjQKaervmZ6mllJg/zh-cn_image_0000002800525894.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E61E3D026A9F4BB65526290F0399BDE8AEC17EFD4FB3332FB23A1439B94E3AF "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/hkDFx8OPTNKB26M3eEKrEg/zh-cn_image_0000002800525926.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=A76AB7E6248EB162B790090FD023489EF63C76AA33B7E5E1ED65609D3D33370D "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/mFtdc7iPSiyc0vhqWz2V8w/zh-cn_image_0000002829085727.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=D741BEEA8C9D498BFD5EA9EFB71E78D63F8C86B2DA2A8E5DD4105818338DB9FE "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/fh-TyTovQMCbM2SLq55psg/zh-cn_image_0000002829085769.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=26DE60724341C6AD702BD6BFD74EFBD7873878E2723BD921B66968B51F26458A "单击放大")|

**界面开发**

全屏播放页借助"一多"自适应布局的占比能力，实现不同断点下布局效果的自适应调整。具体介绍及实现方案如下表所示。

|区域编号|简介|实现方案|
|:---|:------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|1|全屏视频播放|使用[AVPlayer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-media-avplayer)和[XComponent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-xcomponent)等视频播放相关组件实现，具体实现逻辑可查看[示例代码](#section18854194463114)。|
|2|进度条及工具栏|进度条使用[Slider](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-slider)组件实现。通过[layoutWeight](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-size#layoutweight)属性，控制进度条在不同断点下均横向占满父组件剩余空间。|
|3|选集列表|使用响应式组件[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)实现。通过[lanes](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list#lanes9)属性控制选集列表的列数在不同断点下自适应变化。在不同断点下，该区域切换为侧边显示或底部显示。断点变化时，该区域尺寸支持两种配置方式：设置为固定大小，或通过[layoutWeight](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-size#layoutweight)属性实现与区域1、区域2按固定占比分配空间。|

实际开发中，区域1、2和区域3是并列的全屏播放页内容，开发顺序为区域1、2，区域3。全屏播放页的窗口适配可参考[窗口方向](#li672514218397)。为进一步提升用户体验，全屏播放页针对折叠屏半折叠状态，实现了[视频悬停播放功能](#li4648122318619)。

* 视频悬停播放功能

  1. 悬停态触发条件：在双折叠/三折叠设备上浏览边看边评页或全屏播放页时，将设备旋转至横屏并切换为半折叠状态，即可自动进入悬停播放模式，获得沉浸式视频观看体验。

  2. 悬停态页面布局：视频画面移至屏幕上半部分显示；屏幕中间设置为折叠屏折痕避让区；进度条及其他可操作组件统一排布在屏幕下半部分。效果图如下所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/y3g808pnS7GOj4FT3qwo0w/zh-cn_image_0000002829205699.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=32B1F012036EF182BA31C62B5592A58D2A36FE75049139690189097D3408C212 "单击放大")
> 说明
>
> 更多悬停态页面的开发方式，请参考[折叠屏悬停态](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-folded-hover)。

**交互开发**

长视频应用的全屏播放页面，主要为用户提供沉浸式视频观看体验。因此，在满足[多设备交互](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-interaction)开发基础操作适配的基础上，实现了[视频播放控制](#li12864112272313)的交互开发。

* 视频播放控制

  长视频应用移动端实现了手机和平板设备的适配，支持的输入设备包括触控屏、手写笔、鼠标和键盘。需根据上述输入设备的不同交互方式，适配相应事件处理机制。

  以实现播放/暂停控制为例，对于触控屏、手写笔和鼠标，统一在视频播放区域的播放/暂停控件上监听[onClick()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-events-click#onclick12)点击事件，实现播放和暂停控制。对于键盘，则通过监听空格键的[onKeyEvent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-events-key#onkeyevent)事件，实现播放和暂停控制。视频播放控制的具体交互逻辑，可查看[示例代码](#section18854194463114)。

## 电脑端页面

本章介绍如何基于现有移动端界面开发方案，实现代码逻辑与布局复用，高效完成长视频应用在电脑设备上的界面开发。同时，详细阐述各页面的交互开发实现方案。

### 窗口适配

* 窗口模式 长视频应用在电脑端上支持全屏和自由窗口两种模式，具体实现可参考[窗口模式](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-mode)。应用内监听窗口尺寸变化，[通过断点刷新UI](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout#section175001836203617)，即可自动适配全屏和自由窗口模式下的布局。

* 窗口沉浸式 根据UX设计规范，需要实现全屏和自由窗口下的沉浸式效果，具体实现可参考[窗口沉浸式](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-immersive)。全屏模式下，通过[window.setWindowLayoutFullscreen()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setwindowlayoutfullscreen9)实现沉浸式。自由窗口模式下，通过[window.setWindowDecorVisible(false)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setwindowdecorvisible11)隐藏标题栏，仅保留右上角三键，使页面内容延伸至标题栏区域，实现沉浸式显示效果。

### 推荐页

电脑端推荐页与移动端功能定位一致，按照功能设计划分为6个区域，效果图如下所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/WPzXaMkYRqiS-CQwbn2new/zh-cn_image_0000002800525870.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D0CFA7E3FC923EAD7300E0DDE77EA5EAB8250762F98B9EF4F0BC967C27BF0BA "单击放大")

**界面开发**

推荐页借助"一多"自适应布局的延伸能力、缩放能力和响应式布局的栅格系统，实现不同断点下的布局效果。

|区域编号|简介|实现方案|
|:---|:------|:-----------------------------------------------|
|1|Banner图|与移动端[推荐页](#section109591922155720)区域1-6复用布局实现方案。|
|2|图标列表|与移动端[推荐页](#section109591922155720)区域1-6复用布局实现方案。|
|3|热播视频|与移动端[推荐页](#section109591922155720)区域1-6复用布局实现方案。|
|4|新片发布|与移动端[推荐页](#section109591922155720)区域1-6复用布局实现方案。|
|5|每日佳片|与移动端[推荐页](#section109591922155720)区域1-6复用布局实现方案。|
|6|往期回顾|与移动端[推荐页](#section109591922155720)区域1-6复用布局实现方案。|

实际开发中，电脑端各区域的开发顺序与移动端[推荐页](#section109591922155720)保持一致。同时，为确保与移动端一致的用户体验，电脑端推荐页也适配了[社区页签沉浸式设计](#li143831112164610)和[Banner图创新排版](#li638321294617)。效果图如下所示。

* 社区页签沉浸式设计

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/nA6R_AMsT8egFCApP4gXhA/zh-cn_image_0000002800685854.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=20A973B8A55D7C9D6DD079396177369EE9611BAF2B3630DA2CDABE79B5ABEBFC "单击放大")
* Banner图创新排版

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/C--NA4kdToWRWpOTV0KpIQ/zh-cn_image_0000002800525878.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A55F1B21E5F1CB89AD9696D7BB2E330D8B1ECEA11F90AFBAA6F3E8B8738384C "单击放大")

**交互开发**

为确保长视频应用电脑端推荐页与移动端保持一致的交互体验，电脑端推荐页同步实现了热播视频区域长按预览和热播视频区域缩放控制两项交互功能。

长视频应用电脑端需支持的输入设备包括触控屏、鼠标、键盘和触控板。长按和缩放操作控制复用移动端实现方案，效果图如下。

|交互功能|效果图|
|:---------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|热播视频区域长按预览|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/tRNaUdqsTqiw0tdYn58UNQ/zh-cn_image_0000002829205681.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=2537957F8E3CEB3DC214E069A1D142FF0E6A97D6690D188591736DA3729B346B "单击放大")|
|热播视频区域缩放控制|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/YlJTZGg-RS-dWOBdnQiJCg/zh-cn_image_0000002829205677.gif?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=22BDA82DF3C56814E20F5E48B648F1ABC939DB75E8A408FCE6A9FD4B7C8E105D "单击放大")|
[**表1**]

### 搜索页

电脑端搜索页与移动端功能定位一致，按照功能设计划分为5个区域，效果图如下所示。

|--------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|搜索页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/_RIGy4c4R3qN_PfNdVzT3g/zh-cn_image_0000002829085747.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=10A70FB1471559F287CA3ACD9C16C4034AD52C5056DAC8925F83173E98810AFC "单击放大")|
|搜索页-智能提示|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/Xrr31izRSUaxb_nx3K9FCA/zh-cn_image_0000002800685824.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=64115D9DB58C88363B43B03A0065CC481DA336B6DB4F2EE2891BA79B716E5E8D "单击放大")|
|搜索页-搜索结果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/5EK-iwOETKWOdB1Hwiijfg/zh-cn_image_0000002829205721.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3205673EF81C1E03AFB6A9C2F20737B56C38D76FA01E29394ADC152623123B3 "单击放大")|

**界面开发**

搜索页借助"一多"自适应布局的延伸能力和响应式布局的栅格系统，实现不同断点下的布局效果。

|区域编号|简介|实现方案|
|:---|:--------|:---------------------------------------------|
|1|搜索框|与移动端[搜索页](#section1733591819510)区域1-5复用布局实现方案。|
|2|搜索发现|与移动端[搜索页](#section1733591819510)区域1-5复用布局实现方案。|
|3|热搜|与移动端[搜索页](#section1733591819510)区域1-5复用布局实现方案。|
|4|"华"搜索智能提示|与移动端[搜索页](#section1733591819510)区域1-5复用布局实现方案。|
|5|搜索结果|与移动端[搜索页](#section1733591819510)区域1-5复用布局实现方案。|

实际开发中，电脑端各区域的开发顺序与移动端[搜索页](#section1733591819510)保持一致。

### 视频详情页

电脑端视频详情页与移动端功能定位一致，可分为[边看边评页](#li9736151011198)和[全屏播放页](#li19738151011916)两部分。

* 边看边评页

边看边评页按照功能设计划分为5个区域，效果图如下所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/fwMzU4u0Q5SYT_LKSnSJcw/zh-cn_image_0000002800525866.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6197737FC39F8D094EAAB96A1B7B73F6EBA557C39AF21A4A02777865CEC25AC "单击放大")

**界面开发**

边看边评页借助"一多"自适应布局的延伸和缩放能力，结合不同断点下部分组件的显隐控制，实现多断点的布局适配。

|区域编号|简介|实现方案|
|:---|:---|:-----------------------------------------|
|1|视频播放|与移动端[边看边评页](#li790319142255)区域1-5复用布局实现方案。|
|2|相关列表|与移动端[边看边评页](#li790319142255)区域1-5复用布局实现方案。|
|3|全部评论|与移动端[边看边评页](#li790319142255)区域1-5复用布局实现方案。|
|4|写评论|与移动端[边看边评页](#li790319142255)区域1-5复用布局实现方案。|
|5|视频简介|与移动端[边看边评页](#li790319142255)区域1-5复用布局实现方案。|

实际开发中，电脑端各区域的开发顺序与移动端[边看边评页](#li790319142255)保持一致。

* 全屏播放页

全屏播放页按照功能设计划分为3个区域，效果图如下所示。

|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|视频详情页-全屏播放|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/y9AE2SrTRTGJLo5Qx5SiEA/zh-cn_image_0000002800685872.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE6DCB8A6DCB95DF8D6BEF4203215FCEF9F30524AB605CEA9EE839C237D9F16C "单击放大")|
|视频详情页-选集|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/141I9-CpT4Sq6I1xAP0-1Q/zh-cn_image_0000002800685832.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=683825241A41797C354D81017FC16CB726E8DA6677CEEC14114F4B78EBD3F2D6 "单击放大")|

**界面开发**

全屏播放页借助"一多"自适应布局的占比能力，实现不同断点下布局效果的自适应调整。

|区域编号|简介|实现方案|
|:---|:------|:---------------------------------------|
|1|全屏视频播放|与移动端[全屏播放页](#li3446284253)区域1-3复用布局实现方案。|
|2|进度条及工具栏|与移动端[全屏播放页](#li3446284253)区域1-3复用布局实现方案。|
|3|选集列表|与移动端[全屏播放页](#li3446284253)区域1-3复用布局实现方案。|

实际开发中，电脑端各区域的开发顺序与移动端[全屏播放页](#li3446284253)保持一致。

**交互开发**

为确保长视频应用电脑端全屏播放页与移动端保持一致的交互体验，电脑端全屏播放页同步实现了[视频播放控制](#li8739110151918)交互功能。

* 视频播放控制

  长视频应用适配了电脑设备，需支持的输入设备包括触控屏、鼠标、触控板和键盘。需根据不同输入设备的交互方式，适配相应事件处理机制。

  以实现播放/暂停控制为例，对于触控屏、鼠标和触摸板，统一在视频播放区域的播放/暂停控件上监听[onClick()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-events-click#onclick12)点击事件来进行播放和暂停控制。对于键盘，则监听空格键的[onKeyEvent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-events-key#onkeyevent)事件来进行播放和暂停控制。视频播放控制的具体交互逻辑，可查看[示例代码](#section18854194463114)。

## 智慧屏端页面

本章介绍如何基于现有移动端界面开发方案，实现代码逻辑与布局复用，高效完成长视频应用在智慧屏设备上的界面开发。同时，详细阐述各页面的交互开发实现方案。

### 推荐页

智慧屏端推荐页与移动端功能定位一致，按照功能设计划分为6个区域，效果图如下所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/hPp1JcDsSr6dypciuyEHgA/zh-cn_image_0000002800525910.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=026B1989AED715729A7256E5A3F02A7D1D5BCBED4C3D051883D3AAC355E25DEE "单击放大")

**界面开发**

推荐页各区域具体介绍及实现方案如下表所示。

|区域编号|简介|实现方案|
|:---|:------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|1|Banner图|使用响应式组件[Swiper](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper)实现。通过[displayCount](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper#displaycount8)属性控制视窗内同时显示5个元素，当视窗内元素发生位置变换时，呈现不同的布局效果，提升视觉交互体验。|
|2|顶部页签|使用响应式组件[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)实现。通过index变化实现下方区域显示内容的切换。|
|3|热播视频|与移动端设备复用布局方案，同移动端[推荐页](#section109591922155720)区域3、4的布局实现方案。|
|4|新片发布|与移动端设备复用布局方案，同移动端[推荐页](#section109591922155720)区域3、4的布局实现方案。|
|5|每日佳片|与移动端设备复用布局方案，同移动端[推荐页](#section109591922155720)区域5、6的布局实现方案。|
|6|往期回顾|与移动端设备复用布局方案，同移动端[推荐页](#section109591922155720)区域5、6的布局实现方案。|

在实际开发中，区域1-6为并列的推荐页内容，开发顺序为区域1-6。

### 搜索页

智慧屏端搜索页与移动端功能定位一致，按照功能设计划分为5个区域，效果图如下所示。

|--------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|搜索页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/nZQFTnQFRTWg-qRtxxJHeg/zh-cn_image_0000002800525874.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=334662A7A0309484ECC799D949664B081DEF7C1B56766D18DA17C3512AAFA457 "单击放大")|
|搜索页-搜索结果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/PwGnqRTlQM6ErDhxcOuFZA/zh-cn_image_0000002800685870.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=2192BBCEEB5DF6CBA80B4D2B6B94C3CA11674EB9D10C8A9863546D2FE3B61382 "单击放大")|

**界面开发**

搜索页具体介绍及实现方案如下表所示。

|区域编号|简介|实现方案|
|:---|:-----|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|1|搜索框|使用[TextInput](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-textinput)组件实现。设置为固定宽度，并在窗口水平方向居中显示。|
|2|自定义键盘|使用栅格组件[Grid](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid)分别实现字母输入和数字输入两个自定义键盘。|
|3|搜索智能提示|使用响应式组件[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)实现。|
|4|搜索推荐|上方标题栏使用[Text](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text)或响应式组件[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)实现，下方视频区域使用响应式组件[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)实现，在相同布局区域进行复用。|
|5|搜索结果|上方标题栏使用[Text](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text)或响应式组件[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)实现，下方视频区域使用响应式组件[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)实现，在相同布局区域进行复用。|

实际开发中，区域1、2为键盘输入操作区域，区域3-5为并列的搜索页内容，开发顺序为区域1、2，区域3-5。为提升搜索页使用体验，页面会根据用户在搜索框的输入动态切换展示内容。本示例中，默认状态下显示大家都在搜和热搜内容。当用户输入"H"时，显示搜索结果。开发者可根据需求自定义大家都在搜、热搜及搜索结果的触发条件与展示样式。

### 视频详情页

智慧屏端视频详情页主要用于视频播放和相关信息的展示。按照功能设计，将视频详情页相关内容划分为6个区域，效果图如下所示。

|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|视频详情页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/HwprCvZ0QwOfvLOehC3sdg/zh-cn_image_0000002800525936.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=A616BE4AE5B9CB4F4E696AFC6D053CA257BE2EB57606327323473868CCE0BEDA "单击放大")|
|视频详情页-全屏播放|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/OnuikCzfQ2GuNZ9uoBDDDw/zh-cn_image_0000002829205739.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=20ADE111DF9F80FAAE519FB000E9DADFE4F7A31B6F805053D02B0BD934044214 "单击放大")|
|视频详情页-选集|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/D4DkzbRRRdG5-_n1cfUtag/zh-cn_image_0000002829085751.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=15ECE2DEE57F6AF439B93A5294DB15100AB7D5484210320C458A53739241CC90 "单击放大")|

**界面开发**

视频详情页具体介绍及实现方案如下表所示。

|区域编号|简介|实现方案|
|:---|:---|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|1|视频播放|使用[AVPlayer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-media-avplayer)和[XComponent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-xcomponent)等视频播放相关组件实现。具体实现逻辑可查看[示例代码](#section18854194463114)。|
|2|标题栏|在父组件[Row](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-row)中分别实现标题和选集两个功能区。通过[Stack](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-stack)组件控制视频详情页组件层级，确保标题栏始终显示在视频详情页最上层。|
|3|视频简介|使用[Text](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text)组件实现。进入视频详情页时默认显示该区域，视频播放时隐藏该区域。|
|4|选集列表|使用响应式组件[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)实现。进入视频详情页时默认显示该区域，视频播放时自动隐藏该区域；用户执行选集操作时，重新显示该区域。|
|5|进度条|使用[Slider](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-slider)组件实现。进入视频详情页时默认隐藏该区域，视频播放时自动显示该区域；用户执行选集操作时，重新隐藏该区域。|
|6|视频推荐|上方标题栏使用[Text](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text)组件实现，下方视频区域使用响应式组件[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)实现。进入视频详情页时默认显示该区域，视频播放时自动隐藏该区域；用户退出视频播放时，重新显示该区域。|

实际开发中，区域1为视频播放主体内容、区域2-5为视频相关信息、区域6为视频推荐内容。三个区域均为视频详情页的并列展示模块，开发顺序为区域1，区域2-5，区域6。

**交互开发**

为确保长视频应用智慧屏端全屏播放页与移动端保持一致的交互体验，智慧屏端全屏播放页同步实现了[视频播放控制](#li98341811145013)交互功能。

* 视频播放控制 长视频应用适配了智慧屏设备，需支持的输入设备包括灵犀指向遥控、灵犀悬浮触控、键盘和鼠标。需根据不同输入设备的交互方式，适配相应事件处理机制。

  以实现播放/暂停控制为例，对于灵犀悬浮触控和鼠标，统一在视频播放区域监听[onClick()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-events-click#onclick12)点击事件来进行播放和暂停控制。对于灵犀指向遥控，监听确定键的[onKeyEvent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-events-key#onkeyevent)事件来进行播放和暂停控制。对于键盘，则监听空格键的[onKeyEvent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-events-key#onkeyevent)事件来进行播放和暂停控制。视频播放控制的具体交互逻辑，可查看[示例代码](#section18854194463114)。

## 示例代码

* [多设备长视频界面](https://gitcode.com/harmonyos_samples/MultiVideoApplication)

