# 页面亮度设置

## 概述

在"视频播放"和"付款码展示"这两种典型场景下，应用需要在不同的页面分别设置不同的屏幕亮度，用户也可以自定义调节屏幕亮度，并且随着页面跳转而自动恢复系统亮度设置。

本文将这两种典型场景拆分为三个功能，帮助开发者掌握页面亮度设置的开发流程与细节。

* [视频播放页面亮度调节](#视频播放页面亮度调节)

* [视频播放时页面常亮设置](#视频播放时页面常亮设置)

* [付款码页面高亮设置](#付款码页面高亮设置)

## 实现原理

当前亮度设置的能力由窗口提供，设置亮度后，如果没有再次修改，亮度将不会发生变化（仅在应用内生效，退出应用恢复系统默认亮度）。

窗口作为亮度设置的媒介，窗口的改变会使得该窗口下所有页面的亮度都跟随改变，所以需要一套记录页面和监听页面变化的机制，动态设置不同页面下的亮度。

* 监听机制：[uiObserver.on('navDestinationUpdate')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-observer#uiobserveronnavdestinationupdate)

* 亮度设置：[setWindowBrightness](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setwindowbrightness9)

* 屏幕常亮：[setWindowKeepScreenOn](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setwindowkeepscreenon9)

> 说明
>
> [uiObserver.on('navDestinationUpdate')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-observer#uiobserveronnavdestinationupdate)所属的[@ohos.arkui.observer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-observer)（无感监听）模块接口当前未废弃，可正常使用，但官方文档已推荐使用[UIObserver](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-uicontext-uiobserver)进行组件监听，即先通过UIContext的getUIObserver()方法获取UIObserver实例，再调用其同名接口（例如this.getUIContext().getUIObserver().on('navDestinationUpdate', callback)）。本文示例基于uiObserver模块级接口实现，新开发场景推荐使用UIObserver。

## 视频播放页面亮度调节

### 场景描述

视频播放场景，支持用户在视频页调节屏幕亮度，调整完亮度退出页面后其他页面仍为系统亮度，再次进入视频页，屏幕亮度会自动恢复成页面之前保存的亮度。

### 开发步骤

调节屏幕亮度：

1. 维护页面与亮度的映射关系。

   ```TypeScript
   private static brightnessMap: Map<string, number> =
     new Map([[Constants.NAV_DESTINATION_DEFAULT, this.DEFAULT_BRIGHTNESS],
       [Constants.NAV_DESTINATION_ITEM_PAY_CODE, this.MAX_BRIGHTNESS]]);
   ```

2. 在视频播放器组件上添加滑动组件Slider。

   ```TypeScript
   build() {
     Stack({ alignContent: Alignment.BottomStart }) {
       this.videoContent()
       this.videoControlsBar()
     }
     .width(Constants.FULL_PERCENT)
     .aspectRatio(this.isSideBySide ? Constants.VIDEO_ASPECT_RATIO : undefined)
     .height(this.isSideBySide ? undefined : this.videoHeight)
   }
   ```

3. 通过滑动组件调节屏幕亮度，并将调节的亮度值缓存。

   ```TypeScript
   /**
    * Video playback page brightness adjustment execution function
    *
    * @param brightness Brightness value
    */
   public static updateVideoBrightness(brightness: number): void {
     BrightnessUtil.setBrightness(brightness, Constants.SET_BRIGHTNESS_SLIDE);
     BrightnessUtil.brightnessMap.set(Constants.NAV_DESTINATION_ITEM_VIDEO, brightness);
   }
   ```

4. 返回首页，恢复屏幕默认亮度，重新进入视频播放页，恢复最后一次在视频播放页设置的亮度。

   ```TypeScript
   // Switch and listen to the routing page, and set the brightness of the cached page.
   private navDestinationUpdateCallBack: Callback<NavDestinationInfo> = (info: NavDestinationInfo): void => {
     switch (info.state) {
       case uiObserver.NavDestinationState.ON_SHOWN:
         BrightnessUtil.setBrightness(info.name as string, Constants.SET_BRIGHTNESS_CLICK);
         BrightnessUtil.setStateBarContentColor(info.name as string, '#FFFFFF');
         break;
       case uiObserver.NavDestinationState.ON_HIDDEN:
       case uiObserver.NavDestinationState.ON_BACKPRESS:
         BrightnessUtil.setBrightness(Constants.NAV_DESTINATION_DEFAULT, Constants.SET_BRIGHTNESS_CLICK);
         BrightnessUtil.setStateBarContentColor(info.name as string, '#000000');
         break;
       default:
         break;
     }
   };

   public registerNavigationListener(): void {
     uiObserver.on('navDestinationUpdate', this.navDestinationUpdateCallBack);
   }

   public unregisterNavigationListener(): void {
     uiObserver.off('navDestinationUpdate', this.navDestinationUpdateCallBack);
   }
   ```

注：上述uiObserver.on/off为@ohos.arkui.observer模块级接口，未废弃，但官方推荐使用[UIObserver](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-uicontext-uiobserver)进行组件监听，详见[实现原理](#实现原理)中的说明。

### 实现效果

**图1**视频播放页面

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/tA4tXB0AQ0iiT_a6j5ioag/zh-cn_image_0000002838585769.gif?HW-CC-KV=V1&HW-CC-Date=20261218T073833Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CFF1B48FA545030AD4A2174B474CA02074B96A5E888DE50DA2AD0550B0704EF)

注：录屏无法录制亮度变化，以真机为准。

## 视频播放时页面常亮设置

### 场景描述

视频播放场景，在视频播放期间，即使用户没有屏幕交互操作，也希望保持屏幕常亮，直至视频播放完成或退出视频播放页。

### 开发步骤

1. 视频播放时保持屏幕常亮，暂停或退出页面，取消屏幕常亮。

   ```TypeScript
   Video({
     src: $rawfile('video1.mp4'),
     previewUri: $r('app.media.img_preview'),
   })
     .loop(true)
     .width(Constants.FULL_PERCENT)
     .height(Constants.FULL_PERCENT)
     .onStart(() => {
       this.brightnessViewModel.setWindowKeepScreenState(true);
     })
     .onPause(() => {
       this.brightnessViewModel.setWindowKeepScreenState(false);
     })
   ```

2. 设置屏幕常亮接口。

   ```TypeScript
   /**
   * Keep screen brightness
   *
   * @param isKeepOn true: keep; false: cancel keep
   */
   public static setWindowKeepScreenState(isKeepOn: boolean): void {
     try {
       BrightnessUtil.windowClass?.setWindowKeepScreenOn(isKeepOn, (err: BusinessError) => {
         const errCode: number = err.code;
         if (errCode) {
           hilog.error(0x0000, TAG, `Failed set window keep screen state, errorCode: ${err.code}`);
           return;
         }
         hilog.info(0x0000, TAG, `Success set window keep screen state`);
       });
     } catch (err) {
       hilog.error(0x0000, TAG, `Failed set window keep screen state, errorCode: ${err.code}`);
     }
   }
   ```

### 实现效果

**见图1**视频播放页面

注：录屏无法录制亮度变化，以真机为准。

## 付款码页面高亮设置

### 场景描述

一些包含支付功能的应用，用户进入付款码页面，应用自动设置屏幕最高亮度，退出付款码页面，恢复屏幕默认亮度。

### 开发步骤

1. 内存中维护一个页面与亮度的映射关系。

   ```TypeScript
   private static brightnessMap: Map<string, number> =
     new Map([[Constants.NAV_DESTINATION_DEFAULT, this.DEFAULT_BRIGHTNESS],
       [Constants.NAV_DESTINATION_ITEM_PAY_CODE, this.MAX_BRIGHTNESS]]);
   ```

2. 监听页面切换事件，进入付款码页面，设置高亮，返回首页，恢复屏幕默认亮度。

   ```TypeScript
   // Switch and listen to the routing page, and set the brightness of the cached page.
   private navDestinationUpdateCallBack: Callback<NavDestinationInfo> = (info: NavDestinationInfo): void => {
     switch (info.state) {
       case uiObserver.NavDestinationState.ON_SHOWN:
         BrightnessUtil.setBrightness(info.name as string, Constants.SET_BRIGHTNESS_CLICK);
         BrightnessUtil.setStateBarContentColor(info.name as string, '#FFFFFF');
         break;
       case uiObserver.NavDestinationState.ON_HIDDEN:
       case uiObserver.NavDestinationState.ON_BACKPRESS:
         BrightnessUtil.setBrightness(Constants.NAV_DESTINATION_DEFAULT, Constants.SET_BRIGHTNESS_CLICK);
         BrightnessUtil.setStateBarContentColor(info.name as string, '#000000');
         break;
       default:
         break;
     }
   };

   public registerNavigationListener(): void {
     uiObserver.on('navDestinationUpdate', this.navDestinationUpdateCallBack);
   }

   public unregisterNavigationListener(): void {
     uiObserver.off('navDestinationUpdate', this.navDestinationUpdateCallBack);
   }
   ```

注：上述uiObserver.on/off为@ohos.arkui.observer模块级接口，未废弃，但官方推荐使用[UIObserver](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-uicontext-uiobserver)进行组件监听，详见[实现原理](#实现原理)中的说明。

### 实现效果

**图2**付款码页面

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/2mqgDYtjT6ui8qzNQHA7hg/zh-cn_image_0000002838705785.gif?HW-CC-KV=V1&HW-CC-Date=20261218T073833Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8F02BFDC63F273568585417507DF9271B0D54F14816BC9A11863FDAB9623054)

注：录屏无法录制亮度变化，以真机为准。

## 示例代码

* [实现页面亮度调节的功能](https://gitcode.com/harmonyos_samples/AdjustBrightness)

