# 多设备长视频界面

## 概述

本文从当前常见的多设备应用场景中，选取长视频应用作为典型案例，详细介绍"一多"在实际开发中的应用。

长视频应用的核心是沉浸式播放与用户交互，主要功能涵盖视频推荐、视频搜索、视频详情、评论互动、全屏播放等。本文围绕上述核心功能，选取推荐页、搜索页及视频详情页作为典型页面进行开发实践。开发过程遵循多设备开发的"差异性"、"一致性"、"灵活性"和"兼容性"原则，助力开发者快速掌握"一多"开发能力，高效实现长视频应用相关功能。

目前该应用已适配设备包括：直板机、双折叠（Mate X系列）、三折叠、阔折叠、平板、电脑和智慧屏。
> 说明
>
> 阅读本文前，建议开发者先了解[ArkUI（方舟UI框架）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkui)和[一次开发，多端部署概览](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-overview)相关知识。

下文将从UX设计、工程管理、页面开发三个方面，系统介绍长视频应用在实际开发中的最佳实践，为开发者提供可借鉴的实现思路。

* [UX设计](#ux设计)：介绍长视频应用的交互逻辑和通用设计要点，可供同类长视频应用开发者直接参考复用。

* [工程管理](#工程管理)：基于分层架构搭建"一多"应用代码工程，以清晰的目录结构明确各层逻辑，同时针对长视频业务场景提供适配的工程配置方案。

* [移动端页面](#移动端页面)、[电脑端页面](#电脑端页面)和[智慧屏端页面](#智慧屏端页面)：按照实际应用开发流程，以页面为基本单元，分别讲解移动端、电脑端、智慧屏端页面在窗口适配、页面开发、交互开发及功能开发等环节的设计思路与具体实现方法。

## UX设计

长视频应用的UX设计可参考影音娱乐类多设备响应式设计指南的[长视频](https://developer.huawei.com/consumer/cn/doc/design-guides/responsive-design-examples1-0000001957369849#section10309114311327)章节，设计参考图如下所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/1XAxaMt3SwacIWEdGt9GWg/zh-cn_image_0000002838771803.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2B196FD7870769C92FFF68FCB60C218FB0EE4317F0804DABD11804415BE0EE0)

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

* 窗口模式

  长视频应用在移动端设备上支持全屏、分屏、悬浮窗和自由窗口四种模式，具体实现可参考[窗口模式](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-mode)。其中，分屏与悬浮窗模式无需特殊设计，可直接通过系统能力进入。应用内监听窗口尺寸变化，[通过断点刷新UI](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout#section175001836203617)，即可自动适配各类窗口模式下的布局。
* 窗口方向

  应用内可通过[setPreferredOrientation()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setpreferredorientation9)设置窗口显示方向，具体说明可参考[窗口方向](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-direction)。在长视频应用中，仅在视频详情页进行全屏播放切换时，执行特定的窗口方向设置，相关实现逻辑可参考[视频详情页 & 全屏播放页案例](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-direction#视频详情页--全屏播放页案例)。除该场景外，应用统一采用跟随桌面的旋转模式（参考[其他方向类型](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/window-rotation#其他方向类型)中的FOLLOW_DESKTOP），建议在HAP包的module.json5文件中[abilities标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#abilities标签)下配置orientation属性为follow_desktop。
* 窗口沉浸式

  根据UX设计规范，需要在多种窗口模式（全屏、分屏、悬浮窗）下实现沉浸式效果，具体实现可参考[窗口沉浸式](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-immersive)。在全屏、分屏和悬浮窗模式下，均可通过[setWindowLayoutFullscreen()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setwindowlayoutfullscreen9)实现沉浸式，并配合动态安全区避让，确保显示效果完整。

### 推荐页

推荐页主要用于推荐精选内容，满足用户观看需求。按照功能设计，将应用推荐页相关内容划分为6个区域，效果图如下所示。

|横向（/纵向）断点|sm/md|sm/lg|md|lg、xl|
|:---------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|推荐页-精选页Tab|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/TM9fbUCjR-i62MC9DUqpQg/zh-cn_image_0000002810491870.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=E813D85A675A3F517E78D681A74EA5F9B2D5A41793562F538934477462B86139)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/KMQikxgPS8OFJ0lJcUheCg/zh-cn_image_0000002810651864.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2CEF60CE7D2DAF63CC8A68BB7A2D376CEB643F7B778B5E1E1A495D40DF903A3)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/RQN4G3t1RIyzHriJx4OHTg/zh-cn_image_0000002838651783.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=AED6BF326B268ABB23C9698B9742C1FF9EC9889E187950F8631FA064C7B14FE8)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/7iUID3rhSZmznRRujQrQWQ/zh-cn_image_0000002838771805.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A08FE106E048BD1BABD802B1D54B0C625E64F36B85C7A69A713AD73CD1606D6)|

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

在实际开发中，区域1-6为并列的推荐页内容，开发顺序为区域1-6。为进一步提升用户体验，推荐页实现了社区页签沉浸式设计和Banner图创新排版，效果图如下所示。

* 社区页签沉浸式设计

  |横向（/纵向）断点|sm/md|sm/lg|md|lg、xl|
  |:---------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |推荐页-社区页Tab|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/u_0sx6DuT7m1mxPYqDJ_1Q/zh-cn_image_0000002810491872.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE9220CB00482470B78CEA3217A0D697AB083509B97A93225B77BB88BABFE78A)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/xrgLuBn4SgKf9z0sUAmgzA/zh-cn_image_0000002810651866.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=9830DEDAD4129D61512E5C0DDB8E62525BE90185BD49B6301FD2A0E75B1D1B7C)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/N3tUoMVXSoG470FYX-Vm4g/zh-cn_image_0000002838651785.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=C24CEBE712F20E5FDF9BAA0BFBCD133AE65C8E442736FF117D0F31FA2355135E)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/BZEQRJ0PSzmPvVnR-_hnJQ/zh-cn_image_0000002838771807.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=8296DF2BE7A2702BC647F875853EA2D7A5D319FE7464E5804F35BE456CB5C014)|

* Banner图创新排版

  |横向（/纵向）断点|sm/md|sm/lg|md|lg、xl|
  |:---------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |推荐页-视频页Tab|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/AnsLi-g7RGeXv_siMc5d9Q/zh-cn_image_0000002810491874.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8A77AC642CAA18292FC63FE1835C096BE3E07895E73EDF2F45E1C5DE4BAE8C9)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/P-7MNiXwSHCXy1I8d54X2w/zh-cn_image_0000002810651868.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D5A90B1788F1673D362C3308EADB2BA195AD226773DE0441C6CDEAAAC7B4D6D)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/TTRkYCUzT6mJK672HUQX9w/zh-cn_image_0000002838651787.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A1A2141702284B9662010AE8AD98A6872345E7EA673D62C436941C662E1E3F4)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/kFpm9TPPRoWkEYwSJLtcIw/zh-cn_image_0000002838771809.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=D49A309CA402A48721CE2D4208FFD8374C04EBBC7855C873CF797D9C66EEDF9B)|

**交互开发**

为提升长视频应用推荐页的用户浏览体验，需结合用户潜在使用场景进行交互开发。用户在浏览过程中，通常会有快速预览视频内容、动态调整热播视频数量的需求。因此，在满足[多设备交互](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-interaction)开发基础操作适配的基础上，额外实现了两项交互功能：热播视频区域长按预览和热播视频区域缩放控制。

* 热播视频区域长按预览

  视频应用移动端实现了手机和平板设备的适配，支持的输入设备包括触控屏、手写笔、鼠标和键盘。

  上述输入设备的长按预览操作，统一在热播视频区域首张图片的[LongPressGesture()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-gestures-longpressgesture)回调中实现，通过弹出[自定义弹窗 (CustomDialog)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-methods-custom-dialog-box)播放视频完成交互。效果图如下所示。

  |横向（/纵向）断点|sm/lg|md|lg、xl|
  |:-----------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |推荐页-热播视频长按预览|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/e_Twv_jFTqWc4uiexnV5hw/zh-cn_image_0000002810491876.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3A86F5265E231CA86EE933FA375DE6FFC526B5031F24FB257C085B83E99F928)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/3Kx2it_gTDSKWVPX2fAMiA/zh-cn_image_0000002810651870.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7ADFFECC4250B9D41DED6F88202A5EF8744A3EE04730B71FB20E59966889366)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/vga-oPrHRvOdBOdHxsbd6A/zh-cn_image_0000002838651789.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=798D59783BEE2F8931E323AD7B733DCADA4C2C9D70A629EAFEA5F688454A9F35)|

* 热播视频区域缩放控制

  长视频应用移动端实现了手机和平板设备的适配，支持的输入设备包括触控屏、手写笔、鼠标和键盘。缩放控制可以通过触摸屏上的双指操作触发，也可以通过键盘Ctrl键+鼠标滚轮的组合方式触发。

  上述输入设备的缩放操作，统一在热播视频区域的[PinchGesture()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-gestures-pinchgesture)回调中实现，通过修改网格布局的[columnsTemplate](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid#columnstemplate)属性动态调整布局效果。效果图如下所示。

  |横向断点|md|lg、xl|
  |:-----------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |推荐页-热播视频区域缩放|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/dO5NubotTkidCIZS_ELWuQ/zh-cn_image_0000002838771811.gif?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=F429B3344EDEBC4A7C989CF7C6670EC6FC5C80D112760440FBD80F8CF4DAEF21)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/A1egENZ_QjeJn4SEHHcRpA/zh-cn_image_0000002810491878.gif?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F04C12FB8BD371C7B0D2D8DE9CF0F39045498E6E1C4B58ED91073213D7ECE19)|

### 搜索页

搜索页主要用于响应用户输入、展示搜索建议及搜索结果。按照功能设计，将应用搜索页相关内容划分为5个区域，效果图如下所示。

|横向（/纵向）断点|sm/md|sm/lg|md|lg、xl|
|:--------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|搜索页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/bXtg3n88Qw-o5AieYAAEDQ/zh-cn_image_0000002810651872.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C8B5C0C610AE7E86DAB139727E21F5F99AF73CA697105F8294F6886E59193BF)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/GACGyI2LQyeThzvToxI4qg/zh-cn_image_0000002838651791.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=D268A1EB53920395659978663ACF2118D973BB4C92A4CDA778D54B6D83043F19)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/7zcHqSKjRL2iXEgMnBbHwg/zh-cn_image_0000002838771813.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D4A9C5764C31B2D61E8BC96FE8C8CE4E3843CCD14C4BADACCEA528167AD63E0)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/XaVvxP9AQyy9kn7nAwB9xQ/zh-cn_image_0000002810491880.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=790D92F0744439AE9A415CB028A33FE82BB615984419DB5D0D5195F8468B07FC)|
|搜索页-智能提示|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/wVYnIV7KQraboaWQbUwmLw/zh-cn_image_0000002810651874.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7FAAD02DB9A91A92D5406C18651A508521E7E4A9F97BAC87E03FEB2C72EB672)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/13V9eM47RY6ZgEMlcsdVMg/zh-cn_image_0000002838651793.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D02C3BA4F6396D0AFA0FD5C1C59EFF94EB0CBCE4DB2C81A579355C7A8ACA259)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/RKa22Ma7QsStEvwTglbTpw/zh-cn_image_0000002838771815.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=2154714C17839B5FEB5047BFACC3B3935D945842CDDA092B95A78B078EA3D7D5)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/ABEbXO8qTv2TslWEcfSW9w/zh-cn_image_0000002810491882.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=E979D816C791744B503E093005873AD9C110A9A2EF84360B964C8DA5A492D6E3)|
|搜索页-搜索结果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/ApF5Z52TQ02Pvuk37DSCnw/zh-cn_image_0000002810651876.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=A55BCF41089A372A2ACCB87655203118CCF1DB80A8F74DE435BE87B079AB150F)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/H9_hqosVSkmhu5NMgFzlUw/zh-cn_image_0000002838651795.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=8987B214CCF84C98DEA679DC360A8AFC725A63548658424D5508793CDF14FB82)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/O5NIGmiEQr-x-WsKzMTqXw/zh-cn_image_0000002838771817.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=751313C18312CC203C36880145D321DD18D6B7EBA6D5C602EA4742D94F927817)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/jw0cDELXRt-SO3Q44Bb8BQ/zh-cn_image_0000002810491884.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=81032A3A6B1AC8D7F3B4DAE10351FD2A85B5F5E9512201D1171BDF1C94DC6D31)|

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

视频详情页主要用于视频播放、评论互动及相关信息展示。根据页面的功能差异，将其划分为边看边评页和全屏播放页两部分。

* 边看边评页

边看边评页主要用于展示视频详细信息，并为用户提供评论互动功能。按照功能设计，将边看边评页相关内容划分为5个区域，效果图如下所示。

|横向（/纵向）断点|sm/md|sm/lg|md|lg、xl|
|:---------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|视频详情页-边看边评|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/uyu1LgbsTGKNgqLrcVSoiA/zh-cn_image_0000002810651878.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CC249695BFBCCA9EC6B14EE80853075208CA9976E0D6E0ED057500FD6E5B302)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/Vj0Q8iUORkCDQxpXH7XKxg/zh-cn_image_0000002838651797.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2491801E93F73524E0A31758B43D8C2DFD54766850A90CC4DD69BEEE6CC40BA)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/YeKUorXgTdCG3Wf8sQe_Hg/zh-cn_image_0000002838771819.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C81F9A1F71D49E7FD22E4C70476E10AE83425E26CAD6400EB3760852721C903)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/HlsnwjLiSXuVVtPLGCtwSw/zh-cn_image_0000002810491886.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=12A3B36C0AB205002AAD0BF4D35F95616216E03C2F108AB65A35B51C1E614DB0)|

**界面开发**

边看边评页借助"一多"自适应布局的延伸和缩放能力，结合不同断点下部分组件的显隐控制，实现多断点的布局适配。具体介绍及实现方案如下表所示。

|区域编号|简介|实现方案|
|:---|:---|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|1|视频播放|使用AVPlayer（参考[Interface (AVPlayer)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-media-avplayer)）和[XComponent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-xcomponent)等视频播放相关组件实现。具体实现逻辑可查看[示例代码](#示例代码)。|
|2|相关列表|标题栏的空白区域通过[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)组件实现拉伸能力。视频列表区域通过[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件实现延伸能力，横向显示视频相关列表。|
|3|全部评论|在sm和md横向断点下，该区域底部显示；在lg和xl横向断点下，该区域侧边显示。同时结合[aspectRatio](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-layout-constraints#aspectratio)属性，实现评论区图片在不同断点下的自适应缩放。|
|4|写评论|使用[TextInput](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-textinput)组件实现。通过[layoutWeight](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-size#layoutweight)属性实现自适应拉伸，实现输入框在不同断点下均横向占满容器的剩余空间。|
|5|视频简介|视频简介区域的图标使用[Row](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-row)组件实现。通过将[justifyContent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-row#justifycontent8)属性设置为FlexAlign.SpaceBetween实现图标均分排列。选集列表和周边视频区域通过[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件实现延伸能力，横向显示相关内容。在sm和md横向断点下，隐藏该区域；在lg和xl断点下，显示该区域。|

实际开发中，在sm和md断点下，区域5不显示，区域1-4均显示在视频下方。区域1-3和区域4为并列的边看边评页内容，开发顺序为区域4，区域1-3；在lg和xl断点下，页面分为侧边栏和主内容区两部分，主内容区包含区域1、2、5，侧边栏包括区域3、4，两部分为并列的边看边评页内容，开发顺序为区域3、4，区域1、2、5。

* 全屏播放页

全屏播放页主要为用户提供沉浸式观看体验，并支持选集功能。按照功能设计，将全屏播放页相关内容划分为3个区域，效果图如下所示。

|横向（/纵向）断点|sm/md|sm/lg|md|lg、xl|
|:---------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|视频详情页-全屏播放|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/nU7EB1DMTSe3rCcmZCo7hA/zh-cn_image_0000002810651880.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=3953E32DB4E9D9414C6EB5E6B5F7EE8494EDB228FAF288DFFDCF8C3B6C040028)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/rADTCJ4sSiSXLIBE7sBcVQ/zh-cn_image_0000002838651799.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=49D6622389A4908DA4D8D422C4391FE5493B8049BDCCD065968F06F93C1ADFF0)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/_NCiJCHdTBmNF7zW5QzipA/zh-cn_image_0000002838771821.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=1485F40EF16D86E2497F683C6973CB36B76D509F852967C36B365A1FC69784BA)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/GcOxPf-aRlKb07t-ZIvE6w/zh-cn_image_0000002810491888.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A4CBF9706845A0CB2951DAB977D5D71FA1CEFD636E1F8452F515D0CA17F70AF)|
|视频详情页-选集|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/QjQb1SoxSg-khrzq0uFJbA/zh-cn_image_0000002810651882.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=C296D67ACF2E57D00BCFD43EAF7193F2F5D9FAAD16670583E57579668D6C3955)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/GMHfsjQkQ-aRHILGhfGZgw/zh-cn_image_0000002838651801.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E7CF0BCF58F89155A3364C287CD1AD4C88D6DF3E2B6E4141C695A3AA603D8BD)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/Xd6IRZQbS5WsRkjU5uNhcQ/zh-cn_image_0000002838771823.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA4DC11C93240F232F4A96FF59BAC4DEC325851D4283AF88F3F01B3976CD653D)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/ojHmlqWeRwWToCx_MHHxbw/zh-cn_image_0000002810491890.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DC1BE92CCA23802A417CD129ABBF31127D3438CD2719C2204CBF4A06A8E087E)|

**界面开发**

全屏播放页借助"一多"自适应布局的占比能力，实现不同断点下布局效果的自适应调整。具体介绍及实现方案如下表所示。

|区域编号|简介|实现方案|
|:---|:------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|1|全屏视频播放|使用AVPlayer（参考[Interface (AVPlayer)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-media-avplayer)）和[XComponent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-xcomponent)等视频播放相关组件实现，具体实现逻辑可查看[示例代码](#示例代码)。|
|2|进度条及工具栏|进度条使用[Slider](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-slider)组件实现。通过[layoutWeight](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-size#layoutweight)属性，控制进度条在不同断点下均横向占满父组件剩余空间。|
|3|选集列表|使用响应式组件[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)实现。通过[lanes](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list#lanes9)属性控制选集列表的列数在不同断点下自适应变化。在不同断点下，该区域切换为侧边显示或底部显示。断点变化时，该区域尺寸支持两种配置方式：设置为固定大小，或通过[layoutWeight](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-size#layoutweight)属性实现与区域1、区域2按固定占比分配空间。|

实际开发中，区域1、2和区域3是并列的全屏播放页内容，开发顺序为区域1、2，区域3。全屏播放页的窗口适配可参考窗口方向。为进一步提升用户体验，全屏播放页针对折叠屏半折叠状态，实现了视频悬停播放功能。

* 视频悬停播放功能
  1. 悬停态触发条件：在双折叠/三折叠设备上浏览边看边评页或全屏播放页时，将设备旋转至横屏并切换为半折叠状态，即可自动进入悬停播放模式，获得沉浸式视频观看体验。

  2. 悬停态页面布局：视频画面移至屏幕上半部分显示；屏幕中间设置为折叠屏折痕避让区；进度条及其他可操作组件统一排布在屏幕下半部分。效果图如下所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/uCQw_4TPSrC_BKrbwb9gdw/zh-cn_image_0000002810651884.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B21DD75AFC0F54ECCDE7F6B6178A205BD07732F9B286D9A0EA601A758BF491C)
> 说明
>
> 更多悬停态页面的开发方式，请参考[折叠屏悬停态](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-folded-hover)。

**交互开发**

长视频应用的全屏播放页面，主要为用户提供沉浸式视频观看体验。因此，在满足[多设备交互](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-interaction)开发基础操作适配的基础上，实现了视频播放控制的交互开发。

* 视频播放控制

  长视频应用移动端实现了手机和平板设备的适配，支持的输入设备包括触控屏、手写笔、鼠标和键盘。需根据上述输入设备的不同交互方式，适配相应事件处理机制。

  以实现播放/暂停控制为例，对于触控屏、手写笔和鼠标，统一在视频播放区域的播放/暂停控件上监听[onClick()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-events-click#onclick12)点击事件，实现播放和暂停控制。对于键盘，则通过监听空格键的[onKeyEvent()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-events-key#onkeyevent)事件，实现播放和暂停控制。视频播放控制的具体交互逻辑，可查看[示例代码](#示例代码)。

## 电脑端页面

本章介绍如何基于现有移动端界面开发方案，实现代码逻辑与布局复用，高效完成长视频应用在电脑设备上的界面开发。同时，详细阐述各页面的交互开发实现方案。

### 窗口适配

* 窗口模式

  长视频应用在电脑端上支持全屏和自由窗口两种模式，具体实现可参考[窗口模式](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-mode)。应用内监听窗口尺寸变化，[通过断点刷新UI](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout#通过断点刷新ui)，即可自动适配全屏和自由窗口模式下的布局。
* 窗口沉浸式

  根据UX设计规范，需要实现全屏和自由窗口下的沉浸式效果，具体实现可参考[窗口沉浸式](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-immersive)。全屏模式下，通过[setWindowLayoutFullscreen()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setwindowlayoutfullscreen9)实现沉浸式。自由窗口模式下，通过[setWindowDecorVisible()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setwindowdecorvisible11)隐藏标题栏，仅保留右上角三键，使页面内容延伸至标题栏区域，实现沉浸式显示效果。

### 推荐页

电脑端推荐页与移动端功能定位一致，按照功能设计划分为6个区域，效果图如下所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/xnPzFldeTk2YkleyRYL-jw/zh-cn_image_0000002838651803.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5A018BB844A4BAEF828EA810E88225FF3149A298E28024E1298C837E8E82688)

**界面开发**

推荐页借助"一多"自适应布局的延伸能力、缩放能力和响应式布局的栅格系统，实现不同断点下的布局效果。

|区域编号|简介|实现方案|
|:---|:------|:----------------------------|
|1|Banner图|与移动端[推荐页](#推荐页)区域1-6复用布局实现方案。|
|2|图标列表|与移动端[推荐页](#推荐页)区域1-6复用布局实现方案。|
|3|热播视频|与移动端[推荐页](#推荐页)区域1-6复用布局实现方案。|
|4|新片发布|与移动端[推荐页](#推荐页)区域1-6复用布局实现方案。|
|5|每日佳片|与移动端[推荐页](#推荐页)区域1-6复用布局实现方案。|
|6|往期回顾|与移动端[推荐页](#推荐页)区域1-6复用布局实现方案。|

实际开发中，电脑端各区域的开发顺序与移动端[推荐页](#推荐页)保持一致。同时，为确保与移动端一致的用户体验，电脑端推荐页也适配了社区页签沉浸式设计和Banner图创新排版。效果图如下所示。

* 社区页签沉浸式设计

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/ZQcJ-W6HTqC8iaBF_P6gCQ/zh-cn_image_0000002838771825.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A52BAF6A5FAA90186D318A891EA7069173F60AD751135BF9D7B434233F33A0C)
* Banner图创新排版

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/imvv1srTTuu4X52xe7HGog/zh-cn_image_0000002810491892.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5709DEDFD1CC58A541343C76DF4D9F7D63F448B4D1A99D924BD2ED34695E86A)

**交互开发**

为确保长视频应用电脑端推荐页与移动端保持一致的交互体验，电脑端推荐页同步实现了热播视频区域长按预览和热播视频区域缩放控制两项交互功能。

长视频应用电脑端需支持的输入设备包括触控屏、鼠标、键盘和触控板。长按和缩放操作控制复用移动端实现方案，效果图如下。

**表1**

|交互功能|效果图|
|:---------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|热播视频区域长按预览|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/CKPVICkdRBiKFr0_rEJvFQ/zh-cn_image_0000002810651886.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=63AA6DA1B6DADEB4758AFB369C226CACA72702AE4256547FAD2B63A22D7E80B5)|
|热播视频区域缩放控制|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/HLIkUyKtTUy1ZXv-otMO3g/zh-cn_image_0000002838651805.gif?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBFF3075A9B6832129526023FE3E8A015EB6F48C0507AD405745C172074FC00A)|

### 搜索页

电脑端搜索页与移动端功能定位一致，按照功能设计划分为5个区域，效果图如下所示。

| | |
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|搜索页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/HYq81LBHQx-TlFYfrMwf3A/zh-cn_image_0000002838771827.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DB4758880B171C6DB477E11B9FC745B145FDF7BF50202E9EADB506A2C0002BD)|
|搜索页-智能提示|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/7RZWWTDvSYe9JDvwoQ_fTA/zh-cn_image_0000002810491894.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E43D114CD123CF95C9CF159CEF4B4D3700E761D2EA4B5362B9B78240FB88668)|
|搜索页-搜索结果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/YfyN0MetReqmFQGaGDbk9Q/zh-cn_image_0000002810651888.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=51EFE07DDC7C97EA2F0B7FE3F9C0D80487908141F16C19818D66FE5C4B200761)|

**界面开发**

搜索页借助"一多"自适应布局的延伸能力和响应式布局的栅格系统，实现不同断点下的布局效果。

|区域编号|简介|实现方案|
|:---|:--------|:----------------------------|
|1|搜索框|与移动端[搜索页](#搜索页)区域1-5复用布局实现方案。|
|2|搜索发现|与移动端[搜索页](#搜索页)区域1-5复用布局实现方案。|
|3|热搜|与移动端[搜索页](#搜索页)区域1-5复用布局实现方案。|
|4|"华"搜索智能提示|与移动端[搜索页](#搜索页)区域1-5复用布局实现方案。|
|5|搜索结果|与移动端[搜索页](#搜索页)区域1-5复用布局实现方案。|

实际开发中，电脑端各区域的开发顺序与移动端[搜索页](#搜索页)保持一致。

### 视频详情页

电脑端视频详情页与移动端功能定位一致，可分为边看边评页和全屏播放页两部分。

* 边看边评页

边看边评页按照功能设计划分为5个区域，效果图如下所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/xa9gSpNZSZGOvIHafr-WyQ/zh-cn_image_0000002838651807.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D77C92808C8121B2BA76DE26F1F50F854F36C86832213E0A09C870D0414016F)

**界面开发**

边看边评页借助"一多"自适应布局的延伸和缩放能力，结合不同断点下部分组件的显隐控制，实现多断点的布局适配。

|区域编号|简介|实现方案|
|:---|:---|:----------------------|
|1|视频播放|与移动端边看边评页区域1-5复用布局实现方案。|
|2|相关列表|与移动端边看边评页区域1-5复用布局实现方案。|
|3|全部评论|与移动端边看边评页区域1-5复用布局实现方案。|
|4|写评论|与移动端边看边评页区域1-5复用布局实现方案。|
|5|视频简介|与移动端边看边评页区域1-5复用布局实现方案。|

实际开发中，电脑端各区域的开发顺序与移动端边看边评页保持一致。

* 全屏播放页

全屏播放页按照功能设计划分为3个区域，效果图如下所示。

| | |
|:---------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|视频详情页-全屏播放|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/JLASILW1S4CbTyvShQe8vw/zh-cn_image_0000002838771829.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=35BFA7178C807D376811B6F356279D39936D2CB49CD067235876E7E0E156FD05)|
|视频详情页-选集|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/hokYI30EQYGZYHMzDslEwg/zh-cn_image_0000002810491896.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=24D1B6F27BAC5A87EB69CAF8E916168A9DFDC31DE237C3B91BA7DB54B9295BE0)|

**界面开发**

全屏播放页借助"一多"自适应布局的占比能力，实现不同断点下布局效果的自适应调整。

|区域编号|简介|实现方案|
|:---|:------|:----------------------|
|1|全屏视频播放|与移动端全屏播放页区域1-3复用布局实现方案。|
|2|进度条及工具栏|与移动端全屏播放页区域1-3复用布局实现方案。|
|3|选集列表|与移动端全屏播放页区域1-3复用布局实现方案。|

实际开发中，电脑端各区域的开发顺序与移动端全屏播放页保持一致。

**交互开发**

为确保长视频应用电脑端全屏播放页与移动端保持一致的交互体验，电脑端全屏播放页同步实现了视频播放控制交互功能。

* 视频播放控制

  长视频应用适配了电脑设备，需支持的输入设备包括触控屏、鼠标、触控板和键盘。需根据不同输入设备的交互方式，适配相应事件处理机制。

  以实现播放/暂停控制为例，对于触控屏、鼠标和触摸板，统一在视频播放区域的播放/暂停控件上监听[onClick()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-events-click#onclick12)点击事件来进行播放和暂停控制。对于键盘，则监听空格键的[onKeyEvent()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-events-key#onkeyevent)事件来进行播放和暂停控制。视频播放控制的具体交互逻辑，可查看[示例代码](#示例代码)。

## 智慧屏端页面

本章介绍如何基于现有移动端界面开发方案，实现代码逻辑与布局复用，高效完成长视频应用在智慧屏设备上的界面开发。同时，详细阐述各页面的交互开发实现方案。

### 推荐页

智慧屏端推荐页与移动端功能定位一致，按照功能设计划分为6个区域，效果图如下所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/PY8kgYr0RBeehsUK4D0S0g/zh-cn_image_0000002810651890.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=F389B0D35722110CCD1222D1D3DE07330FFEF789B90638298B98767F3232FB2D)

**界面开发**

推荐页各区域具体介绍及实现方案如下表所示。

|区域编号|简介|实现方案|
|:---|:------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|1|Banner图|使用响应式组件[Swiper](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper)实现。通过[displayCount](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper#displaycount8)属性控制视窗内同时显示5个元素，当视窗内元素发生位置变换时，呈现不同的布局效果，提升视觉交互体验。|
|2|顶部页签|使用响应式组件[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)实现。通过index变化实现下方区域显示内容的切换。|
|3|热播视频|与移动端设备复用布局方案，同移动端[推荐页](#推荐页)区域3、4的布局实现方案。|
|4|新片发布|与移动端设备复用布局方案，同移动端[推荐页](#推荐页)区域3、4的布局实现方案。|
|5|每日佳片|与移动端设备复用布局方案，同移动端[推荐页](#推荐页)区域5、6的布局实现方案。|
|6|往期回顾|与移动端设备复用布局方案，同移动端[推荐页](#推荐页)区域5、6的布局实现方案。|

在实际开发中，区域1-6为并列的推荐页内容，开发顺序为区域1-6。

### 搜索页

智慧屏端搜索页与移动端功能定位一致，按照功能设计划分为5个区域，效果图如下所示。

| | |
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|搜索页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/xZXwsCOhTSmBaIv8PA8Crg/zh-cn_image_0000002838651809.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F751DE4CE81821285FD83E4E29601911623F3712427747612B975FCA8B2BA0B)|
|搜索页-搜索结果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/-msXdK21QSew6a8IrHWIdQ/zh-cn_image_0000002838771831.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=B543F9D16899FDDBABAD8636930F5F53FFCAC600383E3FF0F3227C291A4E63F0)|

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

| | |
|:---------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|视频详情页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/MVHvtJ3NS0COh5JDpFZD8g/zh-cn_image_0000002810491898.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CA6A728A75D9EBDF84094FEC20B45C92B5EC4352A3360B2BE2BE46978448415)|
|视频详情页-全屏播放|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/nP5A6TiIQ1C199kj-Itf1Q/zh-cn_image_0000002810651892.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E263C288DA71F6EA0C714B6B5C818B6342A8E208690231ED5D66FBB14EAD8A1)|
|视频详情页-选集|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/AJWIA6y2SDOAaHk5jCe_4g/zh-cn_image_0000002838651811.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F6DEE9A78255E0E8E2C32417BDB3867C7706B23F700F3E95921EC132121E87C)|

**界面开发**

视频详情页具体介绍及实现方案如下表所示。

|区域编号|简介|实现方案|
|:---|:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|1|视频播放|使用AVPlayer（参考[Interface (AVPlayer)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-media-avplayer)）和[XComponent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-xcomponent)等视频播放相关组件实现。具体实现逻辑可查看[示例代码](#示例代码)。|
|2|标题栏|在父组件[Row](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-row)中分别实现标题和选集两个功能区。通过[Stack](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-stack)组件控制视频详情页组件层级，确保标题栏始终显示在视频详情页最上层。|
|3|视频简介|使用[Text](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text)组件实现。进入视频详情页时默认显示该区域，视频播放时隐藏该区域。|
|4|选集列表|使用响应式组件[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)实现。进入视频详情页时默认显示该区域，视频播放时自动隐藏该区域；用户执行选集操作时，重新显示该区域。|
|5|进度条|使用[Slider](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-slider)组件实现。进入视频详情页时默认隐藏该区域，视频播放时自动显示该区域；用户执行选集操作时，重新隐藏该区域。|
|6|视频推荐|上方标题栏使用[Text](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text)组件实现，下方视频区域使用响应式组件[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)实现。进入视频详情页时默认显示该区域，视频播放时自动隐藏该区域；用户退出视频播放时，重新显示该区域。|

实际开发中，区域1为视频播放主体内容、区域2-5为视频相关信息、区域6为视频推荐内容。三个区域均为视频详情页的并列展示模块，开发顺序为区域1，区域2-5，区域6。

**交互开发**

为确保长视频应用智慧屏端全屏播放页与移动端保持一致的交互体验，智慧屏端全屏播放页同步实现了视频播放控制交互功能。

* 视频播放控制

  长视频应用适配了智慧屏设备，需支持的输入设备包括灵犀指向遥控、灵犀悬浮触控、键盘和鼠标。需根据不同输入设备的交互方式，适配相应事件处理机制。

  以实现播放/暂停控制为例，对于灵犀悬浮触控和鼠标，统一在视频播放区域监听[onClick()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-events-click#onclick12)点击事件来进行播放和暂停控制。对于灵犀指向遥控，监听确定键的[onKeyEvent()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-events-key#onkeyevent)事件来进行播放和暂停控制。对于键盘，则监听空格键的[onKeyEvent()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-events-key#onkeyevent)事件来进行播放和暂停控制。视频播放控制的具体交互逻辑，可查看[示例代码](#示例代码)。

## 示例代码

* [多设备长视频界面](https://gitcode.com/harmonyos_samples/MultiVideoApplication)

