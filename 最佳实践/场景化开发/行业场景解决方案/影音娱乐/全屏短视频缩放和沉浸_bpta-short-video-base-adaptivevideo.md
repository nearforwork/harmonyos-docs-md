# 全屏短视频缩放和沉浸

## 概述

短视频是一种时长较短、内容直观的视频内容形式，单条视频通常为数秒至数分钟。为提升用户的观感体验，短视频页面常采用沉浸式模式展示视频内容。由于设备类型和屏幕尺寸的差异，不同设备短视频页面的沉浸效果、旋转策略可能会有所不同，开发者需额外适配。

对此，[多设备场景库](https://gitcode.com/HarmonyOS_Samples/MultiDeviceLibrary)提供了完整的适配方案，能够使短视频页面在遵循当前主流沉浸和旋转规则的同时，达到多端一致的观感体验，简化短视频页面开发。下文将介绍多设备场景库支持的短视频页面开发适配场景，主要内容如下：

1. [短视频沉浸](#短视频沉浸)：介绍短视频布局场景层、视频填充层的规则逻辑。

2. [短视频旋转](#短视频旋转)：介绍用户改变设备的持握方向时，短视频常规播放及横屏视频全屏播放两种场景的旋转策略。

3. [开发步骤](#开发步骤)：介绍开发者如何使用多设备场景库，实现短视频的多端缩放和沉浸模式展示。

4. [示例代码](#示例代码)：提供多设备场景库供开发者下载使用，可结合本文内容配合使用。

## 短视频沉浸

### 场景描述

短视频沉浸是一种通过全屏展示、弱化界面干扰，让用户专注于视频内容的呈现模式。在开发过程中，通常结合屏幕适配、视频裁剪等技术，以增强视觉沉浸感。在当前主流的沉浸式策略中，短视频的呈现方式会根据设备屏幕尺寸进行调整：大屏设备通常会完整呈现视频内容，而小屏设备则根据窗口比例对视频进行适当裁剪，以提升用户的沉浸体验。基于上述策略，短视频在各类设备上的实现效果如下表所示：

|设备|直板机|双折叠展开态|
|:----|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|实现效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/31OVxhfERWWLlsgBFsbiYA/zh-cn_image_0000002811006874.png?HW-CC-KV=V1&HW-CC-Date=20261218T073835Z&HW-CC-Expire=31536000000&HW-CC-Sign=8124DD4329A22CB92453A3CE99D211986D06D528CD082D66ACD0DC160F1F47DB)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/Xb15FOxnQGyR7MGp0phFfg/zh-cn_image_0000002839126769.png?HW-CC-KV=V1&HW-CC-Date=20261218T073835Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA778E6A59C03BE4A87DB105372ACAD8B6771FC8CF4B7A46F0306A5820702597)|
|设备|阔直板|大阔折折叠态|
|实现效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/OK5gpgLGTY2NOTzQ9ObPXg/zh-cn_image_0000002811166860.png?HW-CC-KV=V1&HW-CC-Date=20261218T073835Z&HW-CC-Expire=31536000000&HW-CC-Sign=B60603A330226F9B868193E5EB4346AF5187EC0D3AE39F4DDCC89545CAA9B632)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/hNe1oKAJRpKjdbT1Q-j35Q/zh-cn_image_0000002839206781.png?HW-CC-KV=V1&HW-CC-Date=20261218T073835Z&HW-CC-Expire=31536000000&HW-CC-Sign=07CBB1C7FA93C70F75B38A5B2C5728A88B7C0FAA3F48449DE64E04AD6451C714)|
|设备|平板|电脑|
|实现效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/aNb3PrMvTN-5vPqFR_cjEQ/zh-cn_image_0000002811006876.png?HW-CC-KV=V1&HW-CC-Date=20261218T073835Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBB8585CD7A5FD6C0A5953CCB4857FFAD9694E99B0B618461430B43EE4E500A1)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/YCVvaZsoQtSbzrBa3Jb5pw/zh-cn_image_0000002839126771.png?HW-CC-KV=V1&HW-CC-Date=20261218T073835Z&HW-CC-Expire=31536000000&HW-CC-Sign=F486862980517CE54C2FDEBD51509C243AFE044E8EB30276A53C4CB7BF7C1186)|

### 设计原则

典型的短视频应用界面由视频区域、顶部状态栏、底部Tab栏、右侧操作栏等元素组成，视频内容通常为9:16竖屏格式。当前沉浸规则适用于所有宽高比的视频，特别对9:16区间（9:16.1 ~ 9:15.9）的视频进行了特殊的裁剪处理。

短视频沉浸式布局遵循以下两个原则：

1. **9:16竖向视频优先上下沉浸**：对于标准9:16竖屏视频，尽可能让其上下方向延伸到屏幕边缘沉浸显示，最大化利用屏幕空间，避免上下留黑浪费显示区域。

2. **视频裁剪率控制在13%以下**：在填充过程中，保证画面裁切率不高于13%，保留视频主体内容，防止因过度裁切影响观看体验。

> 说明
>
> 规则中判断视频是否为9:16竖屏视频时，采用的并非严格的9:16单一比值，而是一个宽容区间[9:16.1, 9:15.9]。
>
> 视频在编码、转码、裁剪过程中，宽高比往往存在微小的误差。使用区间匹配可以兼容这些实际生产中的比例波动，同时区间范围控制在±0.1的比例偏差内，确保不会将非9:16视频误判为标准竖屏视频，从而保证沉浸规则的准确性。

多设备场景库（multidevicelibrary）中综合考虑视频尺寸及页面容器尺寸等信息，根据沉浸规则计算沉浸式布局方案，并依此生成视频的尺寸与位置建议。在实现上拆分为两层计算：

* 短视频布局场景层（AdaptiveShortVideoScene）：处理顶部状态栏、底部Tab栏的沉浸决策和视频区域计算。短视频场景下，页面通常包含顶部状态栏、底部Tab栏等UI元素，需要根据设备屏幕尺寸动态决定视频区域是否延伸到这些区域。

* 视频填充层（AdaptiveVideoSurface）：在视频渲染中，如何将一个任意宽高比的视频，适配到一个指定尺寸的显示区域内，是一个通用基础问题。无论是短视频、长视频还是视频通话，都需根据视频宽高比与区域宽高比的差异，决策缩放与裁剪策略。该问题不依赖于具体业务场景，因此可提炼为独立复用模块，供各视频场景统一调用。

下文将分别介绍两层计算的具体规则。

### 短视频布局场景层

根据窗口尺寸决定视频在窗口中的沉浸模式，当前短视频布局场景层支持以下三种沉浸模式：

|沉浸模式|含义|结果|
|:-----------------|:-------|:-------------------|
|FULL_IMMERSION|全屏幕沉浸|视频区域覆盖整个窗口|
|TOP_IMMERSION_ONLY|仅顶部沉浸|视频区域沉浸到顶部，但底部保留Tab区域|
|SAFE_AREA|顶部底部均不沉浸|视频区域避开顶部状态栏和底部Tab栏|

具体沉浸规则如下：

|窗口宽高比x|沉浸模式|
|:---------------|:------------------------|
|x >= 9:18|FULL_IMMERSION（全屏幕沉浸）|
|9:20 <= x < 9:18|TOP_IMMERSION_ONLY（仅顶部沉浸）|
|x < 9:20|SAFE_AREA（顶部底部均不沉浸）|

按照上述沉浸规则进行适配后，视频的沉浸效果图如下（红色部分为视频可用区域）：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/HbX_0gUGSYWvfsPbs1YRtA/zh-cn_image_0000002811166862.png?HW-CC-KV=V1&HW-CC-Date=20261218T073835Z&HW-CC-Expire=31536000000&HW-CC-Sign=44753AC61DEB49BE914D4F2A47431DEE03C08CE65679B7F0B8A4A659C9882DAD)

### 视频填充层

布局场景层解决的是"视频区域应该多大"的问题，视频填充层解决的是"在该区域内视频应该如何显示"的问题。当前视频填充层支持以下几种填充模式：

|填充模式|含义|说明|
|:-------|:---|:-----------------------------------------------|
|CONTAIN|等比留黑|保持宽高比进行缩小或者放大，使得视频完全显示在显示边界内。该模式下，视频完整显示，不发生裁剪。|
|COVER|铺满裁切|保持宽高比进行缩小或者放大，使得视频两边都大于或等于显示边界，对超出部分进行裁剪。|
|OVERSCAN|微溢裁切|等比例缩放视频至视频可视区域宽高比为9:17.8，并居中显示在剩余区域，对左右超出部分进行裁剪。|

> 说明
>
> OVERSCAN模式中采用了固定的宽度放大系数，使得视频在水平方向做有限放大，整体裁剪率控制在可接受范围（13%）以内。

当前短视频默认缩放规则如下：

|视频宽高比r|可用区域宽w（vp）|可用区域宽高比x|填充模式|
|:---------------------------------|:-------------|:-----------------|:-------------|
|9:16.1 <= r <= 9:15.9|320 <= w < 600|x >= 9:14.4|CONTAIN（等比留黑）|
|9:16.1 <= r <= 9:15.9|320 <= w < 600|9:18 <= x < 9:14.4|COVER（铺满裁切）|
|9:16.1 <= r <= 9:15.9|320 <= w < 600|x < 9:18|OVERSCAN（微溢裁切）|
|9:16.1 <= r <= 9:15.9|w >= 600|-|CONTAIN（等比留黑）|
|r > 9:15.9或r < 9:16.1 (非9:16区间的视频)|-|-|CONTAIN（等比留黑）|

> 说明
>
> 非9:16区间的视频，在填充层不考虑可用区域宽高比，统一使用CONTAIN，优先保证视频内容完整。

视频宽高比处于9:16区间的短视频在不同可用宽高比区域的显示效果图如下（红色部分为视频显示区域，但超出可用区域即灰色区域时，会发生裁剪）：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/P-EyrYrEQsSvEP0HRGKNqg/zh-cn_image_0000002839206783.png?HW-CC-KV=V1&HW-CC-Date=20261218T073835Z&HW-CC-Expire=31536000000&HW-CC-Sign=132C21185548990EA2CEA67FED3BECDC2A0BC6B5F859D22BC26BF25EA357A170)

## 短视频旋转

### 场景描述

短视频旋转是指当用户改变设备的持握方向时，视频内容和页面布局能自动适应方向变化，实现画面无缝连续旋转播放。短视频在各类设备上的旋转效果如下表所示：

|设备|竖屏|横屏|
|:-----|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|直板机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/L4NRSDXaTTWBOZGo-s5_rg/zh-cn_image_0000002811006874.png?HW-CC-KV=V1&HW-CC-Date=20261218T073835Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2AA8CA44B43162C99556B63996D2175EA5EE1365F0AFB398BB793847AEE78A9)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/oT42YHCyTHqji64hqDxV1A/zh-cn_image_0000002811006878.png?HW-CC-KV=V1&HW-CC-Date=20261218T073835Z&HW-CC-Expire=31536000000&HW-CC-Sign=37DDBF3FC7A2A884610CCD3055BB112716D49C33870272545F45BA27D5754483) 非全屏播放 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/MRKR_lZrTIiS7KHb5rfMjg/zh-cn_image_0000002839126773.png?HW-CC-KV=V1&HW-CC-Date=20261218T073835Z&HW-CC-Expire=31536000000&HW-CC-Sign=98D48043D30425E3FD25BB5434B79D840A2D9E20B7E0010C1503CEECDC3ED0B7) 全屏播放|
|阔直板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/nCUbUqQFQyenkdfEwFSMwA/zh-cn_image_0000002811166864.png?HW-CC-KV=V1&HW-CC-Date=20261218T073835Z&HW-CC-Expire=31536000000&HW-CC-Sign=03FE2E81EEB9754B4859C0C021B7E63A88C4E856CFCCDC482145694584E4BA50)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/H2LrRjXYQ-aiXgej84zwCg/zh-cn_image_0000002839206785.png?HW-CC-KV=V1&HW-CC-Date=20261218T073835Z&HW-CC-Expire=31536000000&HW-CC-Sign=21CFE36E1065DAA5B734C705FC96A06E8CF872E913398537B9989C17D97060B4) 非全屏播放 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/71kF3f8CRj6RUNEp6oYYxQ/zh-cn_image_0000002811006880.png?HW-CC-KV=V1&HW-CC-Date=20261218T073835Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B0955E14B2A7016763A616031B5996278650F11E13393E1D6CD7CB852DB31BA) 全屏播放|
|大阔折折叠态|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/teAMOLuBQpmJlj0KMQgllg/zh-cn_image_0000002839126775.png?HW-CC-KV=V1&HW-CC-Date=20261218T073835Z&HW-CC-Expire=31536000000&HW-CC-Sign=992CC3F070367F83A0D919E384C490B60EFC94608CCF570CAF40C4F0AEA6BEFC)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/fdL74ovMTB2zW8qUOSXKvw/zh-cn_image_0000002811166866.png?HW-CC-KV=V1&HW-CC-Date=20261218T073835Z&HW-CC-Expire=31536000000&HW-CC-Sign=31BF8661B62880FD422FE63A4EDB7613696BC96B71BF531E802F38BA1C863298) 非全屏播放 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/x6podD_cRrCmPyohz1gLNg/zh-cn_image_0000002839206787.png?HW-CC-KV=V1&HW-CC-Date=20261218T073835Z&HW-CC-Expire=31536000000&HW-CC-Sign=2319D023FDB22BCD78E6DFDBE681593DB7D45A7FF768B9180CFE110711421345) 全屏播放|
|双折叠展开态|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/iIq9uxuLTFuJKbqFbcsoWA/zh-cn_image_0000002839126769.png?HW-CC-KV=V1&HW-CC-Date=20261218T073835Z&HW-CC-Expire=31536000000&HW-CC-Sign=F21AA165C25FDE85A61E7D88E044C730EF9EE0E55E1BFA08F56537E74BD4903C)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/Z9hv6h_0Sky3TavurKvJiw/zh-cn_image_0000002811006882.png?HW-CC-KV=V1&HW-CC-Date=20261218T073835Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DABF1AD5BDAF53CDACC286239C27E2FACAB8B9CC09A65057384AC2E916AE7F9)|
|平板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/BK9qm1o7S2mj9RCA5rs_mg/zh-cn_image_0000002839126777.png?HW-CC-KV=V1&HW-CC-Date=20261218T073835Z&HW-CC-Expire=31536000000&HW-CC-Sign=044F693521C8C3EEC12FB71707ACE0E0CE869B79BF96C09F14D0BF6202964E7A)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/CkjbhNflQR2rCBrGEBCslQ/zh-cn_image_0000002839126777.png?HW-CC-KV=V1&HW-CC-Date=20261218T073835Z&HW-CC-Expire=31536000000&HW-CC-Sign=00912870C4BB6678F507C1548121FEE47243EEA3B66828663D7354243B8FEE89)|
|电脑|无竖屏效果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/MosB2FdORQmTfDmy_Q7SFg/zh-cn_image_0000002811166868.png?HW-CC-KV=V1&HW-CC-Date=20261218T073835Z&HW-CC-Expire=31536000000&HW-CC-Sign=F187BD75D8518EC169F84DB76F038A335CE1241E4C940D3768C5BE5A4F91DB6B)|

### 规则描述

一般情况下，短视频页应保持与桌面方向一致，进入横屏播放场景时切换到新的旋转策略。[多设备场景库](https://gitcode.com/HarmonyOS_Samples/MultiDeviceLibrary)为上述两种场景预设了相应的旋转策略。

* 短视频常规播放（SHORT_VIDEO）：使用follow_desktop，即[跟随桌面的旋转策略](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-direction#跟随桌面的旋转策略)。

* 横屏视频全屏播放（LANDSCAPE_VIDEO_FULLSCREEN）：根据屏幕长边尺寸（displayLongEdgeVp）、长短边比例（displayLongShortRatio）区分旋转策略。

  |displayLongEdgeVp|displayLongShortRatio|旋转策略|说明|
  |:------------------------------|:-----------------------------|:---------------------------------|:---------------------------------------------------|
  |600 <= displayLongEdgeVp < 840|displayLongShortRatio >= 9:7.2|AUTO_ROTATION_LANDSCAPE_RESTRICTED|跟随传感器自动横向旋转，可以旋转到横屏、反向横屏，无法旋转到竖屏、反向竖屏，且受控制中心的旋转开关控制。|
  |840 <= displayLongEdgeVp < 1440|displayLongShortRatio >= 9:4.5|AUTO_ROTATION_LANDSCAPE_RESTRICTED|跟随传感器自动横向旋转，可以旋转到横屏、反向横屏，无法旋转到竖屏、反向竖屏，且受控制中心的旋转开关控制。|
  |其他|其他|AUTO_ROTATION_UNSPECIFIED|跟随传感器自动旋转，受控制中心的旋转开关控制，且可旋转方向受系统判定。|

> 说明
>
> displayLongEdgeVp：设备屏幕长边（固定为尺寸更大的边）尺寸，单位vp，数值不随设备旋转变化。
>
> displayLongShortRatio：屏幕长边/屏幕短边。

## 开发步骤

### 场景描述

[多设备场景库](https://gitcode.com/HarmonyOS_Samples/MultiDeviceLibrary)封装上述两层的实现细节，提供高阶组件AdaptiveShortVideoScene及AdaptiveVideoSurface，帮助开发者高效构建视频播放场景。

### 开发步骤

1. 引入多设备场景库模块，并初始化场景控制器。

   ```TypeScript
   // Wire SceneController + OrientationController.
   if (this.responsiveContext) {
     const orientation: OrientationController = new OrientationController(data, this.responsiveContext);
     this.scene = new SceneController(orientation);
     AppStorage.setOrCreate('multidevicelibrary.scene', this.scene);
   }
   ```

2. 沉浸模式要求将视频页面的内容扩展至状态栏和导航栏，推荐开发者使用[实现沉浸式效果](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-immersive#实现沉浸式效果)中的组件级沉浸方案（组件设置页面沉浸），可参考[窗口沉浸式](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-immersive)。此时组件的布局范围将从安全区域延伸至整个窗口。

   ```TypeScript
   NavDestination() {
     // ...
   }
   // Expands the layout safe area of a component.
   .ignoreLayoutSafeArea()
   .height(LayoutPolicy.matchParent)
   ```

3. 引入布局场景层组件：使用AdaptiveShortVideoScene包裹短视频内容区域，传入顶部状态栏和底部Tab的占位高度。

   AdaptiveShortVideoScene是短视频场景层组件，负责场景生命周期管理和沉浸规则配置。组件内部会自动推送SHORT_VIDEO（短视频预设场景）并安装沉浸解析器，开发者只需提供两个占位高度即可。

   ```TypeScript
   AdaptiveShortVideoScene({
     overlayTop: this.statusBarHeightVp, // Top safe-area inset (status bar).
     overlayBottom: this.bottomTabHeight // Bottom tab-bar height.
   }) {
     VideoSwiper(); // Video area laid out within the region resolved by the scene.
   }
   ```

4. 接入视频容器：AdaptiveVideoSurface。

   将视频播放器作为AdaptiveVideoSurface的子内容进行渲染，并传入视频原始宽高。

   ```TypeScript
   AdaptiveVideoSurface({
     videoWidth: this.oriSurfaceWidth,
     videoHeight: this.oriSurfaceHeight,
     // ...
   }) {
     this.videoContent(); // Video player.
   }
   ```

   组件根据视频原始宽高比与可用显示区域，自动计算并应用视频最终宽高与偏移，开发者无需自行处理布局，只需将子内容的宽高设为100%。

   ```TypeScript
   XComponent({
     // ...
   })
     .width('100%')
     .height('100%')
   ```

5. 按需接入横屏视频全屏播放：

   1. 当业务需要支持横屏视频全屏播放时，可在播放器中按需将场景切换到ScenePresets。

      ```TypeScript
      this.capLayerFullScreenId = this.scene.push(ScenePresets.LANDSCAPE_VIDEO_FULLSCREEN);
      ```

   2. 退出全屏时，释放该场景。

      ```TypeScript
      this.scene?.release(this.capLayerFullScreenId);
      ```

## 示例代码

* [多设备场景库](https://gitcode.com/HarmonyOS_Samples/MultiDeviceLibrary)

