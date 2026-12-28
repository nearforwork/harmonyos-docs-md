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
|实现效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/KrNn8H04T8KOPHwqacu1Hg/en-us_image_0000003600081879.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA2D48F7FDF17282422A1210F357902AFCDF280B01D1228BD715FD7BB1E4B12E)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/RqeItUjXQWKiup6zPktyeg/en-us_image_0000003600141826.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=63D6A006FCDC55BAD04E5AFD20305813D5095DA4D545C579638E0C2EF65BE403)|
|设备|阔直板|大阔折折叠态|
|实现效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/yWJJ7EzrQIqWkj8dyr1cFw/en-us_image_0000003600201368.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=9127C6D8861596CD62A8A4C1780E0996EBC36ACDD1285898105AD25E4495A377)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/khXVqgPPTbqP4h7JeG5xAg/en-us_image_0000003600081880.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBBCE8F9B873AF4DE45E2F6B61B059193AC337BF118BD57EA4AC39E72ECCC6B3)|
|设备|平板|电脑|
|实现效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/ITk4cjTfRUiWbRHKgqxs3Q/en-us_image_0000003600141827.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=98A07C988EAC9E9F0F5C25BB69E8A02A8A17E2F5D4D09408BE35D3883E627583)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/EE_yPtEwRD6qXbb_Hppplw/en-us_image_0000003600201369.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=E50AA991AAF1F5FD804141C19D3AB2E9BEF08095836D1E4E0A2DA6277000AF6B)|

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/JrOlJHQeTq6VUJCJHoEO_w/en-us_image_0000003600081881.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=7773626360468E727532BCD5630DD2F477A82345E31DBB51872ACB55EF7122CF)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/OW2-1QDQRniFkJVm2uaZ9w/en-us_image_0000003600141828.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=37D661557445A3385AC8A6734FFFBE711F3C62739C39DD79F1345E118C49AA78)

## 短视频旋转

### 场景描述

短视频旋转是指当用户改变设备的持握方向时，视频内容和页面布局能自动适应方向变化，实现画面无缝连续旋转播放。短视频在各类设备上的旋转效果如下表所示：

|设备|竖屏|横屏|
|:-----|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|直板机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/QnoGyiu1R1eMbLzWyGgwHg/en-us_image_0000003600081879.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=2582747F8D10BC766B8A83BC6A0BA4F03F1AFCBF0D10E2D485B758CEE147C34D)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/JPmKTGOjQR6QvA1Oy4BeQQ/en-us_image_0000003600201370.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DDB3D53E731CA2D3811B2C952429E926142C884BF8F7E9F4B90180D5BAC4AA0) 非全屏播放 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/-0calNOrQUy0qL_lnwzzHg/en-us_image_0000003600081882.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D931102E9DF9A55EABECA554314FAE6D8D5E4B33F7ECE53AAF9437B07701FDF) 全屏播放|
|阔直板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/EcgqcudWRG-la_pNDbRowA/en-us_image_0000003600141829.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=C076399E8B3FEDEA4AAFAF4CA1361C666B7BEB1E4277323D18FF4C76C56922B4)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/sgmpUDmKR_ik5X0FdwrkGw/en-us_image_0000003600201371.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=08B041D92599BB68EECB6AF332C4A5E3FB3CBE57A028806C110525CAC2692BF6) 非全屏播放 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/iGiw4oUWSkuZhkH8l1xvAw/en-us_image_0000003600081883.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=27847499241B7ABD9BF1D629534CE650EFB7CE2D3E11935C23604CCE6B232F49) 全屏播放|
|大阔折折叠态|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/C2t_sUEWRcOEvtEIC6eKfQ/en-us_image_0000003600141830.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CCA971CBA6F9D1E1660FA7F844F2752E00ADEB989BB7FBDCBA18277A7E2940E)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/nc-JvP4FTgug2lCAalHs7Q/en-us_image_0000003600201372.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFA4CAD84DF083D4FFF5D915717B0EA83EA19E33344854ED1E718A7027BDE467) 非全屏播放 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/RIxCNgwaQW6CBbsB7e--6A/en-us_image_0000003600081884.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=47ECC8837B0FC10D9F524E90DFB3DC5F16783B6BB1256FCDD288C69A25B8FDDB) 全屏播放|
|双折叠展开态|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/-1kfoQdOTVaeDwhp08qwGg/en-us_image_0000003600141826.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1B5D03ABB8200B22A82EC6068A8BE29E9380F81B553FE1A82BF5126697F2834)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/1A-HQJlrRPqz-wtFvMx6wQ/en-us_image_0000003600141831.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=094B998C9A3F28997F8A1BF80A1BD9AAA8812646C1F1FD059E20E0FF44D94016)|
|平板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/bGwzfJNRRx2NLZbJn2EcZA/en-us_image_0000003600201373.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E51900B57E0F53AB89EEBB68638EA85D275E140202A56F90E1FD35BDB8E3184)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/0J2mljYqQIWqw7TI4eok4A/en-us_image_0000003600201373.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BB0A601370D4D5E3B155175E09465686840D0116DE348997D3F0B1EE6DE2C0A)|
|电脑|无竖屏效果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/uIvuX80WRTmC-ET_IQU7Mg/en-us_image_0000003600081885.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E3FCC5383185652973557E49A3A07B64AABF03CFB2ABFA79D1D7A4E3B3E4EA8)|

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

