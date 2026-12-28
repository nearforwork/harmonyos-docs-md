# 新闻小说应用沉浸阅读开发实践

## 概述

本文面向新闻与小说阅读类应用，介绍如何组合使用悬浮布局、沉浸光感、智感握姿和Share Kit，减少固定控件对内容区域的占用，并提升宽屏设备上的阅读和操作体验。全文围绕新闻首页、新闻详情页和小说阅读页三个典型场景，提供16项功能的关键实现与示例代码，覆盖直板机、折叠屏和平板等设备形态。

每个场景包括场景描述、实现原理、开发步骤和常见问题。正文代码仅展示关键逻辑，完整实现及运行环境以示例工程为准。

UX设计与参数说明： 组件选型与交互设计参考华为UX设计指南的组件[概览](https://developer.huawei.com/consumer/cn/doc/doccenter-ux-design/general_overview-0000001929599380)，具体设计要求以相应组件的设计子页面为准。除特别注明外，本文中的尺寸、圆角、间距、字号、透明度、动画时长和布局比例等数值均为本示例的实现取值，源自官方依据的推荐值；实际项目应结合业务内容、设备形态和可用窗口尺寸调整。

表1：新闻首页功能与关键能力映射表

|功能|关键组件/Kit/API|
|:------------------|:------------------------------------|
|功能1：顶部导航栏、底部页签栏沉浸光感|Navigation/HdsNavigation、Tabs/HdsTabs|
|功能2：底部页签栏滑动隐藏|List、Tabs/HdsTabs|
|功能3：底部页签栏智感握姿|Tabs/HdsTabs|

表2：新闻详情页功能与关键能力映射表

|功能|关键组件/Kit/API|
|:---------------|:------------------------------------|
|功能1：新闻详情页沉浸光感|Navigation/HdsNavigation、Tabs/HdsTabs|
|功能2：新闻详情页滑动隐藏|List|
|功能3：新闻详情页工具栏智感握姿|Tabs/HdsTabs|
|功能4：新闻详情系统分享|Share Kit|
|功能5：新闻详情划线分享|Share Kit|
|功能6：新闻详情页边看边评|List、Divider|

表3：小说阅读页功能与关键能力映射表

|功能|关键组件/Kit/API|
|:-------------|:-----------|
|功能1：小说阅读页沉浸光感]|Toggle|
|功能2：小说阅读页智感握姿]|TouchObject|
|功能3：双页模式|/|
|功能4：翻页设计|Stack、List|
|功能5：小说阅读系统分享|Share Kit|
|功能6：小说阅读划线分享|Share Kit|
|功能7：听书页面多设备适配|Slider、Text|

## 开发场景1：新闻首页

### 场景描述

新闻首页通过悬浮布局与沉浸光感扩大内容显示区域，并结合滑动隐藏和智感握姿提升浏览与宽屏操作体验。本场景的目标效果如下：

**功能1：顶部导航栏、底部页签栏沉浸光感。** 内容列表延伸到状态栏下方，搜索栏与频道页签悬浮在列表之上。标题栏内的容器开启沉浸光感材质（systemMaterial），底层内容自然透出，系统材质有助于保持文字与背景的视觉层次，仍需验证不同内容下的对比度。底部页签栏以悬浮样式放置在内容之上，背景为沉浸光感材质。

**功能2：底部页签栏滑动隐藏。** 向上滑动新闻列表并超过累积阈值后，隐藏底部页签栏。反向滚动并超过累积阈值后，页签栏恢复。切换到"我的"页签时恢复显示。

**功能3：底部页签栏智感握姿。** 在折叠屏展开态、平板横屏态上，推荐开启智感握姿，感知用户握持/操作设备的手势，页签栏可随交互手自动切换左右位置。

表4：新闻首页 功能×机型 适配矩阵

|功能 \ 机型|直板机|双折叠（展开态）|阔折叠（折叠态）|阔折叠（展开态）/三折叠（全展开态）/平板横屏|
|:--------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|顶部导航栏、底部页签栏沉浸光感|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/2kfq6EcsQpyhqDac04GztA/en-us_image_0000003600201344.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5660FAAA505910B69C1DEC8A283BD0C903D9C4D7C1A4BB8A72D802772A74185)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/2wv4LOLgRz6DOI5HFAoXRQ/en-us_image_0000003600081856.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA6F71160AC8C8CB9DEE796CE0D7C8CE31A7D0CB11047779F6BE7D06947D373F)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/zs9gnaE4R0-BzkuppA1xdw/en-us_image_0000003600141803.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D804CAEC2C573CE2BA8B2C28C4EF42D4F1DDB461C5B03E97D1DC5B39B4CE2F0)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/l-jn2OpdS0KmYckSjp4itg/en-us_image_0000003600201345.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=A606E6B7E1A9C448957E4E8CC771EA8D7D448EB527E009A73E435599B809F36D)|
|底部页签栏滑动隐藏|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/7B8VibKuRSWAiF6_FbzoEg/en-us_image_0000003600081857.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DCEAC960E4414D23E9786BB92741D1757BA9B1811FE20F404CB19033C303814)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/slQBOjLKSWOOTcYI4eaktA/en-us_image_0000003600141804.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=1AD2E970CF09B925870723502342AF957E956241426CB1D5B9B2BA2C51D95902)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/mdPvFL6RS2-b0JhA2zhwbA/en-us_image_0000003600201346.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=51393A2CC47E984EB09ECC43CC23B2647D2F81FB5FC9B5D532B039119BEC9A03)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/x-tsE0U4T46pp_bjvyfabA/en-us_image_0000003600081858.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E9B78E50A63405276F277DB428BD80F50999C080D66C4977056303E908DAA51)|
|底部页签栏智感握姿|/|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/TR41ERbeQ2mhB27fCOPQqA/en-us_image_0000003600141805.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4C667BCCF1E75A865D46DEBF8FCEB2F12FEC6FDC026D6E608E2DFD148B483F0)|/|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/1e9-OKR2QfCcafu5njMThQ/en-us_image_0000003600201347.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=07C915F02DF763941CD4825364BBBEE5650F8DED66A5316D6AC8A414C3014BC9)|

> 说明
>
> 阔折叠展开态、三折叠全展开态、平板横屏态三种形态表现一致，合并为一列；表中"/"说明不推荐在该机型上做此功能。新闻详情页、小说阅读页场景适配矩阵规则一致。

### 实现原理

**功能1：顶部导航栏、底部页签栏沉浸光感**

页面骨架用[Navigation](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-basic-components-navigation)组件搭建，标题栏取STACK样式，内容区延伸到标题栏与状态栏下方。搜索栏与频道页签作为浮层放进标题栏。底部页签栏用Tabs的[barFloatingStyle](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-container-tabs#barfloatingstyle)悬浮样式置于内容之上。

标题栏内部容器经[属性修改器 (AttributeModifier)](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-user-defined-extension-attributemodifier)挂systemMaterial，取超厚（ULTRA_THICK）档并关闭阴影，提升标题文字在复杂背景上的可读性；页签栏悬浮样式内传入systemMaterial，取超薄（ULTRA_THIN）档并开启交互与点光源反馈。标题栏同时开启滚动渐变模糊特效，滚动56vp内标题栏背景由透明渐变到全模糊。底层列表从浮层下方透出，系统材质有助于保持文字可读。
> 说明
>
> 悬浮需三个条件同时满足：[barOverlap](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-container-tabs#baroverlap10)为true、[vertical](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-container-tabs#vertical)取默认false、[barPosition](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-container-tabs#barposition9)取BarPosition.End。不传材质时只保留悬浮布局。API 23至API 25改用UIDesignKit的[HdsNavigation (导航根视图容器)](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ui-design-hdsnavigation)与HdsTabs，材质经systemMaterialEffect取自适应类型与自适应等级，并支持渐变模糊滚动特效。
> 注意
>
> 沉浸光感材质（参见[沉浸光感简介](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-immersive-light-sense-overview)）自API 26起提供，材质实例集中保存到主题常量，按sdkApiVersion判断后创建，构造失败时置空、调用方判空再挂载，避免低版本设备启动崩溃。开启沉浸光感需确保应用的targetSdkVersion不低于26.0.0。entry模块的module.json5中，ohos.arkui.UIMaterial.state为default或enable时开启，为disable时全局禁用；全局disable时，应用级与组件级开启均不生效。

**功能2：底部页签栏滑动隐藏**

使用List与[LazyForEach](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-rendering-control-lazyforeach)承载新闻列表。List的[onDidScroll](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-container-scrollable-common#ondidscroll12)回调携带每帧滚动增量，累积滚动增量判断方向：正向累积超过阈值（默认10vp）切换为隐藏，反向累积超过阈值恢复显示。

状态切换经UIContext的[显式动画 (animateTo)](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-explicit-animation)完成。页签栏里的Tabs随hidden状态切换translate位移、opacity透明度与hitTestBehavior触摸测试，收起时下移淡出并退出触摸测试。切换到"我的"页签时经@Monitor重置隐藏状态。
> 说明
>
> 动画时长250ms，曲线取摩擦曲线（Curve.Friction）。
> 注意
>
> 滚动回调里只更新目标状态，动画负责过渡，不要逐帧修改位置。

**功能3：底部页签栏智感握姿**

使用Tabs悬浮样式内置的智感握姿能力。把barFloatingStyle的adaptToHandedness设为true，页签栏随交互手自动切换左右位置，单手握持时镜像到握持一侧。无需监听姿态，也无需申请权限。
> 说明
>
> API 23至API 25的HdsTabs分支同样在悬浮样式里开启该开关。

### 开发步骤

**功能1：顶部导航栏、底部页签栏沉浸光感**

步骤1：搭建页面骨架，并开启标题栏滚动渐变模糊。标题栏取STACK样式，内容区延伸到标题栏与状态栏下方，标题高度叠加状态栏安全区。

```TypeScript
build() {
  if (Theme.USES_HDS_MATERIAL) {
    HdsNavigation() {
      this.HomeBody();
    }
    .titleBar(this.hdsTitleBarOptions())
    // ...
  } else {
    Navigation() {
      this.HomeBody();
    }
    .title({ builder: this.NavTitle, height: this.strategy.navTitleHeightVp + this.topInsetVp },
      this.plainTitleOptions())
    // ...
  }
}
```

开启标题栏滚动渐变模糊：API 26及以上经Navigation标题选项的scrollEffectOptions配置ScrollEffectType.GRADUAL_BLUR特效；API 23至API 25的HdsNavigation分支在标题栏样式里配置对应的HdsScrollEffectType.GRADIENT_BLUR特效。

```TypeScript
private plainTitleOptions(): NavigationTitleOptions {
  const options: NavigationTitleOptions = {
    barStyle: BarStyle.STACK
  };
  if (deviceInfo.sdkApiVersion >= Theme.IMMERSIVE_MATERIAL_MIN_API_VERSION) {
    try {
      options.scrollEffectOptions = {
        scrollEffectType: ScrollEffectType.GRADUAL_BLUR,
        // ...
      };
    } catch (_err) {
      // ...
    }

  }
  return options;
}

private hdsTitleBarOptions(): HdsNavigationTitleBarOptions {
  // ...
  const options: HdsNavigationTitleBarOptions = {
    // ...
    style: {
      scrollEffectOpts: {
        scrollEffectType: HdsScrollEffectType.GRADIENT_BLUR
      },
      // ...
    }
  };
  // ...
}
```

> 说明
>
> GRADUAL_BLUR与GRADIENT_BLUR是同一类滚动渐变模糊特效在两套API中的不同枚举名，类型不同、不能互换。前者属于ArkUI的ScrollEffectType，配API 26及以上的Navigation；后者属于UIDesignKit的HdsScrollEffectType，配API 23至API 25的HdsNavigation，Hds前缀即UIDesignKit标识。

步骤2：把搜索栏与频道页签放进标题栏。标题栏容器保持透明，材质下沉到内部元素。搜索栏建议采用胶囊按钮样式：高40vp、圆角24vp，内边距左右12vp、上下9vp；内部搜索图标16vp见方，提示文字字号为16fp、行高为22vp，使用次级文字色，以弱化其视觉存在感。胶囊经共享AttributeModifier实例挂systemMaterial。

```TypeScript
@Builder
SearchBar() {
  Row({ space: 8 }) {
    Image($r('app.media.icon_search'))
      .width(16)
      .height(16)
    Text($r('app.string.search_placeholder'))
      .fontSize(16)
      .fontColor(Theme.TEXT_SECONDARY)
      .lineHeight(22)
  }
  .padding({ left: 12, top: 9, right: 12, bottom: 9 })
  .borderRadius(24)
  .width('100%')
  .height(40)
  .attributeModifier(SEARCH_BAR_PANEL_MODIFIER)
}
```

实现面板材质修饰器：API 26及以上挂systemMaterial，低版本降级为背景模糊。降级策略与开发场景3的小说阅读页悬浮层不同：面板降级后保留磨砂表面；悬浮层覆盖密集正文，实机验证半透明背板下正文内容透出影响观感，改用不透明实底加轻阴影。

```TypeScript
export class PanelMaterialRowModifier implements AttributeModifier<RowAttribute> {
  applyNormalAttribute(instance: RowAttribute): void {
    if (deviceInfo.sdkApiVersion >= Theme.IMMERSIVE_MATERIAL_MIN_API_VERSION) {
      if (deviceInfo.apiAvailable('26.0.0')) {
        if (Theme.NAV_BAR_MATERIAL !== null) {
          instance.systemMaterial(Theme.NAV_BAR_MATERIAL);
          return;
        }
      }
    }
    instance.backgroundBlurStyle(BlurStyle.COMPONENT_THICK);
  }
}
```

步骤3：集中预创建材质实例。创建页签栏、按钮与标题栏三档材质：页签栏取超薄（ULTRA_THIN）档并开启交互与点光源，按钮取薄（THIN）档，标题栏取超厚（ULTRA_THICK）档并关闭阴影。按钮档经按钮类修饰器挂载到标题栏按钮（BUTTON_MODIFIER等），搜索框使用共享面板材质修饰器。

```TypeScript
export class Theme {
  // ...
  public static readonly BAR_MATERIAL: uiMaterial.ImmersiveMaterial | null = Theme.createBarMaterial();
  public static readonly BUTTON_MATERIAL: uiMaterial.ImmersiveMaterial | null = Theme.createButtonMaterial();
  public static readonly NAV_BAR_MATERIAL: uiMaterial.ImmersiveMaterial | null = Theme.createNavBarMaterial();

  private static createBarMaterial(): uiMaterial.ImmersiveMaterial | null {
    // ...
    try {
      return new uiMaterial.ImmersiveMaterial({
        style: uiMaterial.ImmersiveStyle.ULTRA_THIN,
        interactive: true,
        lightEffect: {}
      });
    } catch {
      return null;
    }
  }

  private static createButtonMaterial(): uiMaterial.ImmersiveMaterial | null {
    // ...
    try {
      return new uiMaterial.ImmersiveMaterial({
        style: uiMaterial.ImmersiveStyle.THIN,
        interactive: true,
        lightEffect: {}
      });
    } catch {
      return null;
    }
  }

  private static createNavBarMaterial(): uiMaterial.ImmersiveMaterial | null {
    // ...
    try {
      return new uiMaterial.ImmersiveMaterial({
        style: uiMaterial.ImmersiveStyle.ULTRA_THICK,
        applyShadow: false
      });
    } catch {
      return null;
    }
  }
}
```

步骤4：让页签栏进入悬浮样式。Tabs经AttributeModifier挂barFloatingStyle。barOverlap为true。宽度窄屏占满全屏、宽屏收缩为内容区宽度，两种宽度下页签都保持可达。

```TypeScript
Tabs({ barPosition: BarPosition.End, index: this.vm.currentTabIndex, controller: this.tabsController }) {
  this.TabContents();
}
.attributeModifier(new BarFloatingStyleModifier(this.barFloatingOptions()))
.barOverlap(true)
.scrollable(false)
.width(this.ws.isSmLayout() ? '100%' : this.ws.contentWidthVp())
.height(100)
.onChange((index: number) => this.vm.switchTab(index))
.translate({ y: this.hidden ? 120 : 0 })
.opacity(this.hidden ? 0 : 1)
.hitTestBehavior(this.hidden ? HitTestMode.None : HitTestMode.Default)
```

**功能2：底部页签栏滑动隐藏**

步骤1：声明隐藏状态，并在列表滚动回调中驱动显隐。增量通过追踪器累积。状态变化时用显式动画更新。

```TypeScript
@Local tabBarHidden: boolean = false;
// ...
private tabBarTracker: ScrollHideTracker = new ScrollHideTracker();
// ...
@Builder
NewsList() {
  List({ space: this.strategy.listSpacingVp }) {
    // ...
  }
  // ...
  .onDidScroll((scrollOffset: number) => {
    const hidden = this.tabBarTracker.nextHidden(this.tabBarHidden, scrollOffset);
    if (hidden !== this.tabBarHidden) {
      this.tabBarTracker.animateHidden(this.getUIContext(), () => {
        this.tabBarHidden = hidden;
      });
    }
  })
}
```

步骤2：页签栏随状态收起。收起时向下平移120vp并淡出，同时退出触摸测试，滚动期间不误触。

```TypeScript
.translate({ y: this.hidden ? 120 : 0 })
.opacity(this.hidden ? 0 : 1)
.hitTestBehavior(this.hidden ? HitTestMode.None : HitTestMode.Default)
```

步骤3：切换页签时恢复显示。"我的"页签不参与滑动隐藏。切换到该页签时重置隐藏状态。

```TypeScript
@Monitor('vm.currentTabIndex')
onCurrentTabChange(): void {
  if (this.vm.currentTabIndex === MINE_TAB_INDEX) {
    this.tabBarHidden = false;
  }
}
```

**功能3：底部页签栏智感握姿**

步骤1：配置悬浮样式并开启智感握姿。barBottomMargin（设置悬浮页签距离屏幕底部的边距）取底部安全区，悬浮栏与系统导航栏分离。API 26及以上的Tabs分支经barFloatingOptions把功能1步骤3预创建的材质实例注入systemMaterial，材质不可用时退化为仅保留边距与智感握姿的悬浮样式；API 23至API 25的HdsTabs分支经hdsBarFloatingStyle传自适应材质（systemMaterialEffect）。

```TypeScript
private barFloatingOptions(): FloatingTabBarStyle {
  if (Theme.BAR_MATERIAL !== null) {
    const style: FloatingTabBarStyle = {
      barBottomMargin: this.bottomInsetVp,
      maskHeight: 0,
      systemMaterial: Theme.BAR_MATERIAL,
      adaptToHandedness: true
    };
    return style;
  }
  const fallbackStyle: FloatingTabBarStyle = {
    barBottomMargin: this.bottomInsetVp,
    maskHeight: 0,
    adaptToHandedness: true
  };
  return fallbackStyle;
}
```

### 常见问题

* 问题1：设置了材质却看不到效果。组件不在生效范围内。沉浸光感只在标题栏、底部页签栏、弹窗，以及Toggle、Slider、Select上生效。请把需要材质的组件放进这些区域，或改用backgroundColor兜底。处理思路参见[沉浸光感常见问题](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-immersive-light-sense-faq)。
* 问题2：底部页签的材质不生效。检查三个悬浮条件是否同时满足。缺少任一条件时悬浮样式不成立，systemMaterial也不生效。另外不要同时设置barBackgroundColor或barBackgroundBlurStyle，否则会遮住材质。API 23至API 25的HdsTabs分支通过systemMaterialEffect使用自适应材质。API 26及以上的普通Tabs分支通过systemMaterial挂载材质，该分支在API 26以下不调用barFloatingStyle。
* 问题3：低版本设备启动崩溃。uiMaterial模块自API 26起提供，低版本设备上在构造期触碰该模块会崩溃。材质实例要按sdkApiVersion判断后创建，并用try-catch兜底置空。调用方判空再挂载。
* 问题4：页面出现卡顿或发热。每个材质浮层会增加一次高斯模糊采样，单个页面材质层数建议不超过3层。同一子树只设置一次材质，不与backgroundBlurStyle等模糊属性叠加。优化要点参见[沉浸光感功耗优化](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-immersive-light-sense-constraints)。

## 开发场景2：新闻详情页

### 场景描述

新闻详情页结合沉浸光感、滑动隐藏、智感握姿与宽屏分栏，减少阅读干扰并支持边读边评。本场景的目标效果如下：

**功能1：新闻详情页沉浸光感。** 底部工具栏（收藏、点赞、分享）以Tabs悬浮栏形态覆盖在正文之上，背景为沉浸光感材质。正文滚动后状态栏安全区渐变模糊。

**功能2：新闻详情页滑动隐藏。** 向上滚动正文并超过累积阈值后，工具栏收起；反向滚动并超过累积阈值后，工具栏重新出现。顶部导航栏随同一显隐状态收起与恢复。

**功能3：新闻详情页工具栏智感握姿。** 在折叠屏展开态、平板横屏态上，推荐开启智感握姿，底部悬浮工具栏随交互手自动切换左右位置。

**功能4：新闻详情系统分享。** 点击工具栏分享按钮，通过系统分享面板分享文章标题、链接与摘要，接收方可通过链接回访文章。

**功能5：新闻详情划线分享。** 选中语段后构造文本分享记录并附加阅读分享拓展数据记录，系统据此生成海报卡片。分享面板以详情预览拉起，海报大卡与文本卡片同时展示；阅读分享拓展数据记录构建失败时不生成海报卡片，仅保留文本卡片。接收方通过卡片回到原文语段。

**功能6：新闻详情页边看边评。** 在宽屏设备上按需切换正文与评论双栏，左侧阅读、右侧查看评论，两栏独立滚动。评论输入框与收藏、点赞、分享共用底部工具栏。顶部右上角分栏按钮为左右分栏开关，点击后评论栏在屏幕右侧展开，无需离开正文页面。

表5：新闻详情页 功能×机型 适配矩阵

|功能 \ 机型|直板机|双折叠（展开态）|阔折叠（折叠态）|阔折叠（展开态）/三折叠（全展开态）/平板横屏|
|:-----------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|新闻详情页沉浸光感|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/DDURXeo-TFak_b5DuqLdbA/en-us_image_0000003600081859.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=51DE2FD80BDC23DA6A9F563CB9F09DB09C80131B88E689B8B3340F688F2D8A4F)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/CJ2IvgAJQtWAtoByBVvuAA/en-us_image_0000003600141806.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C9C88E7AAC229FD97E5D63C685175165AAE442D2FD2BC46D0D9C239D2CA4967)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/2jS288qrRK6EbI53gzdLgA/en-us_image_0000003600201348.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1D9EC4417DB59ADC529B95046BEB34430C08D00FD0A7DBDC320258C43460DB6)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/nbRuq2swSoquWJSVfhUqSg/en-us_image_0000003600081860.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5845EB8A378153F66194EC310700CFDAB1EFBF3A8BE4D699179CA8155668DD2)|
|新闻详情页滑动隐藏|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/KexmCw3SSv2WQ7Oc96sf8g/en-us_image_0000003600141807.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E08BC37B781673B155F2A90A09263A0A5B26F34EF90E7396F89521E7CF23CAA)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/Ven-J-eqTyW5IBjqYVGy9Q/en-us_image_0000003600201349.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C2A28E17AAD1E5B03F3253E20F8D491AFB43C55ED452909ACFFF09B9574BBC4)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/hrxDgi_YRiqLkIJ0dfGQ1w/en-us_image_0000003600081861.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD7DCBDFD9B369DEDCE53CCA93C9A1C12DCB4BC10F0420CBC542DED3C89A61E9)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/eSwkOop8SC6EfvuVu_WmDQ/en-us_image_0000003600141808.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FFE0A27010FE4D1DC706FD33A59B1575FA80FBB7A1A5A562476779FD9EF5946)|
|新闻详情页工具栏智感握姿|/|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/UBs26_zNQM2o7sfNK_H7Gw/en-us_image_0000003600201350.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=583999F6F0C44D309C999618ABC153D737DA6B11CCBE343DF3A51F435101EB91)|/|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/M7pqezhzTVmVMXvHSSfdcA/en-us_image_0000003600081862.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC361399229BF7953C3CA73C3AE280F8374C83EE11089C057A94003049B8D3B1)|
|新闻详情系统分享|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/5onJP5fbRwG6DsVxppfCDg/en-us_image_0000003600141809.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CD10ECC8D72575F2F0D14D34CABCC63EABE5A5488B9E59DBCF8C8A804F3DB36)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/Re1Cj8YQSaqNGVikWmylxw/en-us_image_0000003600201351.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD0EE4FEE6EF188ABEC18F29121F7B239C7072F15A69C610AB3B1BC79D861CE0)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/sexsN3nKSwqb7TN3wkiZhA/en-us_image_0000003600081863.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DEED842C6B224934A11F58E90E403299A35A0AE74FFDEA496E1ECAAB94F777A)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/eOMSOp_QRYmXd3iJ-754Wg/en-us_image_0000003600141810.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAA3F59B7D798393B1885A092F208D5C0E26622770A260F08D8291BD53908434)|
|新闻详情划线分享|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/K0Qhs0_HSTGnk_eILqAfKA/en-us_image_0000003600201352.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B072B75D42EA2015E77E92CA484A1ECA1439ED16C60CA892F4D5025CCCF942F)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/5blNdGmMRtakLRdCiUJOmw/en-us_image_0000003600081864.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5417CADB6D187FB0A1E92009026B3582626139AB59EF649BFEACB33F1248422)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/9S2G08feRMOsG4DHRM-EzA/en-us_image_0000003600141811.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA4F0C0DFC53E2FA8102B67A9E110DC1ACDEF288E5A5CFB80448C8A34A11DE69)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/pAnZF7tFRl6xLrbszgtehQ/en-us_image_0000003600201353.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=36B9A325725C0ACD3933E10B63F99A19C07C56AC43F3937658FA4CD03009E2C5)|
|新闻详情页边看边评|/|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/j-UFZ5TfS-CujX9HqWNWlA/en-us_image_0000003600081865.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EAA9D7D553E4E3CB635D02F3FB596B65D8A83C8236A91564D24AACDE71AFE05)|/|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/FeBr8E4FRcaW5nkkOmSGIw/en-us_image_0000003600141812.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8F51B5F59A68D035726EC2B5DAE7FE4625E2E8BC982A059955A2ADDD765EF28)|

### 实现原理

**功能1：新闻详情页沉浸光感**

页面骨架用Navigation组件搭建，标题栏取STACK样式。正文用List承载段落与评论，外层Stack贴底对齐放置底部工具栏。工具栏用Tabs悬浮栏承载：barPosition取End、barOverlap为true，悬浮样式barFloatingStyle经AttributeModifier挂载并传入systemMaterial，材质从主题常量取实例。工具栏不参与正文滚动。正文向上滚动后，状态栏区域渐显一条模糊条：模糊条用backgroundEffect实现，下边缘经DST_IN线性渐变遮罩淡出，整体离屏合成，触摸穿透。
> 说明
>
> 悬浮三条件与材质预创建见开发场景1。

**功能2：新闻详情页滑动隐藏**

正文列表的onDidScroll滚动回调携带每帧增量，累积判断方向。累积超过阈值切换工具栏显隐。收起与恢复经UIContext的animateTo显式动画完成。顶部导航栏随同一显隐状态联动收起与恢复。正文列表底部需预留占位，高度随显隐状态切换并叠加底部安全区。同一滚动回调同步推进状态栏模糊条的模糊半径。
> 说明
>
> 阈值与动画参数同开发场景1。
> 注意
>
> 工具栏显隐只更新目标状态，不逐帧修改工具栏位置。

**功能3：新闻详情页工具栏智感握姿**

使用Tabs悬浮样式内置的智感握姿能力。工具栏声明智感握姿开关参数，透传到悬浮样式的adaptToHandedness。全宽单栏与分栏模式均传true，悬浮栏随交互手自动切换左右位置。
> 说明
>
> 组件内置该能力，无需监听姿态，也无需申请权限。

**功能4：新闻详情系统分享**

引入Share Kit系统能力。[Share Kit（分享服务）](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/share-kit-guide)负责构建分享面板并把内容分发到目标应用，应用只需构造分享数据并拉起面板。整篇文章用Hyperlink（UTD数据类型HYPERLINK）承载标题、链接与摘要（构建系统分享时data.selectedText填入文章首段文字，即摘要）。统一SharePanel组件负责注册面板关闭监听。
> 说明
>
> context经AppContext.getUIAbilityContext()获取并判空。

**功能5：新闻详情划线分享**

使用Share Kit的阅读分享拓展数据记录能力。在正文选中菜单里追加分享项，取选中文字与前后文、来源与链接构成阅读分享拓展数据记录（[ReadingExtendedShareRecordData](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/share-system-share#readingextendedsharerecorddata)），附加在文本分享记录上，系统据此生成海报卡片。分享面板以详情预览模式（[SharePreviewMode](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/share-system-share#sharepreviewmode).DETAIL）拉起，展示系统生成的海报卡片大卡，文本记录的文本卡片同时保留在面板中。阅读分享拓展数据记录构建失败时不生成海报卡片，仅保留文本卡片，内容为选中文字加链接行。分享链接以hl参数携带段落索引与高亮起止字符偏移，接收方可通过卡片解析定位参数，实现原文划线片段的精准跳转。
> 说明
>
> 按SDK约定先在缓存目录创建空PNG文件并转成文件URI填入generatedImageUri，系统把生成的卡片图写入该文件。module.json5的skills声明immnews与immreader自定义URL协议，系统海报卡片的appLink使用https webLink；webLink为空时构造失败，不生成海报卡片，仅保留文本卡片。

**功能6：新闻详情页边看边评**

窗口宽度达到md断点（≥600vp）且分栏开关开启时，正文与评论按3:2分为双列，中间以0.5vp细分界线分隔，两栏各自持有Scroller独立滚动、共用同一显隐状态，顶部右上角分栏按钮负责切换页面单栏与分栏状态。评论输入框与收藏、点赞、分享共用底部工具栏：点击评论输入框后，工具栏区域从Tabs悬浮栏切换为评论输入框。
> 说明
>
> 分栏时工具栏保持智感握姿开启，随交互手悬浮于双列之上。评论输入框显隐状态由宿主页面统一持有，工具栏只负责触发状态变更。点击正文或返回时统一收起评论输入框。

### 开发步骤

**功能1：新闻详情页沉浸光感**

步骤1：搭建页面骨架。Navigation作为根容器，标题栏取STACK样式并叠加状态栏安全区；根据窗口宽度与分栏开关选择双栏或单栏布局。

根容器与布局分流代码如下：

```TypeScript
Navigation() {
  Column() {
    if (this.ws.isWideLayout() && this.splitCommentMode) {
      this.SplitLayout();
    } else {
      this.FullTextLayout();
    }
  }
  // ...
}
.title({ builder: this.TopBar, height: DetailConstants.TOP_BAR_HEIGHT + this.topInsetVp },
  { barStyle: BarStyle.STACK })
```

全宽单栏中的正文列表、模糊条与底部工具栏组合如下：

```TypeScript
@Builder
FullTextLayout() {
  Stack({ alignContent: Alignment.Bottom }) {
    Stack({ alignContent: Alignment.Top }) {
      this.DetailScrollList();
      this.TopBlurStrip();
    }
    // ...

    DetailToolBar({
      // ...
      adaptHandedness: true,
      // ...
    })
  }
  // ...
}
```

步骤2：实现状态栏滚动渐变模糊。模糊条以状态栏安全区为主体、下缘渐隐延伸；内层线性渐变遮罩经DST_IN混合淡化下边缘，外层离屏合成避免遮罩影响底层内容；触摸穿透。

```TypeScript
@Builder
TopBlurStrip() {
  if (this.topInsetVp > 0) {
    Stack() {
      Column()
        // ...
        .linearGradient({
          angle: 180,
          colors: [
            [Color.White, 0],
            [Color.White, this.getBlurTailSolidFraction()],
            [Color.Transparent, 1]
          ]
        })
        .blendMode(BlendMode.DST_IN)
    }
    // ...
    .height(this.topInsetVp + DetailConstants.STATUS_BAR_BLUR_EXTRA_VP + DetailConstants.STATUS_BAR_BLUR_FADE_TAIL_VP)
    .backgroundEffect({
      radius: this.statusBarBlurProgress * DetailConstants.STATUS_BAR_BLUR_MAX_RADIUS_VP,
      // ...
    })
    .blendMode(BlendMode.SRC_OVER, BlendApplyType.OFFSCREEN)
    .position({ x: 0, y: 0 })
    .hitTestBehavior(HitTestMode.None)
  }
}
```

同帧推进模糊半径：滚动偏移在12vp内映射到0至1的进度，变化小于0.001时跳过状态更新。分栏模式下两栏独立滚动，取两栏滚动偏移的最大值推进。

```TypeScript
private updateStatusBarBlur(): void {
  let yOffset = this.scroller.currentOffset().yOffset;
  if (this.ws.isWideLayout() && this.splitCommentMode) {
    yOffset = Math.max(yOffset, this.commentScroller.currentOffset().yOffset);
  }
  const progress = Math.min(Math.max(yOffset / DetailConstants.STATUS_BAR_BLUR_END_OFFSET_VP, 0), 1);
  if (Math.abs(progress - this.statusBarBlurProgress) > DetailConstants.STATUS_BAR_BLUR_PROGRESS_EPSILON) {
    this.statusBarBlurProgress = progress;
  }
}
```

步骤3：用Tabs悬浮栏承载工具栏。工具栏封装为独立组件DetailToolBar。悬浮样式经AttributeModifier挂载。悬浮样式构造同开发场景1 功能3，另含barWidth按断点取328vp/428vp。工具栏高度96vp；宽度窄屏占满全屏，宽屏收缩为窗口宽度减32vp（两侧各留16vp边距）；收起时下移130vp并淡出。

工具栏只挂一个TabContent，通过tabBar(this.ToolbarContent())注册。

```TypeScript
Tabs({ barPosition: BarPosition.End, controller: this.tabsController }) {
  this.TabContents();
}
.attributeModifier(new BarFloatingStyleModifier(this.barFloatingOptions()))
.barOverlap(true)
.scrollable(false)
.width(this.ws.isSmLayout() ? '100%' : Math.max(0, this.ws.screenWidthVp - 32))
.height(96)
.translate({ y: this.hidden ? 130 : 0 })
.opacity(this.hidden ? 0 : 1)
.hitTestBehavior(this.hidden ? HitTestMode.None : HitTestMode.Default)
```

**功能2：新闻详情页滑动隐藏**

步骤1：滚动增量经追踪器累积后，通过显式动画联动工具栏与顶部导航栏显隐，并调用功能1 步骤2的updateStatusBarBlur推进状态栏模糊半径。

正文滚动监听及统一处理入口如下：

```TypeScript
private handleArticleScroll(scrollOffset: number): void {
  const hidden = this.toolBarTracker.nextHidden(this.toolBarHidden, scrollOffset);
  if (hidden !== this.toolBarHidden) {
    this.toolBarTracker.animateHidden(this.getUIContext(), () => {
      this.toolBarHidden = hidden;
    });
  }
  this.updateStatusBarBlur();
}
// ...
@Builder
SplitLayout() {
  Stack({ alignContent: Alignment.Bottom }) {
    Stack({ alignContent: Alignment.Top }) {
      Row() {
        Column() {
          List({ scroller: this.scroller }) {
            // ...
            // ...
          }
          // ...
          .onDidScroll((scrollOffset: number) => {
            this.handleArticleScroll(scrollOffset);
          })
          // ...
        }
        // ...
        // ...
        // ...

      }
      // ...
    }
    // ...
  }
  // ...
}
```

顶部导航栏与工具栏按同一显隐状态收起与恢复（含状态栏安全区补偿）。

```TypeScript
@Builder
TopBar() {
  DetailTopBar({
    // ...
  })
  .translate({ y: this.toolBarHidden ? -(DetailConstants.TOP_BAR_HEIGHT + this.topInsetVp) : 0 })
  .opacity(this.toolBarHidden ? 0 : 1)
  .hitTestBehavior(this.toolBarHidden ? HitTestMode.None : HitTestMode.Default)
}
```

步骤2：处理底部占位与多设备适配。占位高度随显隐状态切换并叠加底部安全区，保证正文末段能滚出工具栏遮挡区。宽屏全宽单栏下，正文图片按65%宽度居中；宽屏可切换正文与评论分栏。

```TypeScript
@Builder
ListBottomSpacer() {
  ListItem() {
    Column().width('100%')
      .height(this.toolBarHidden ? DetailConstants.BOTTOM_SPACER_COLLAPSED + this.bottomInsetVp :
        DetailConstants.BOTTOM_SPACER_EXPANDED + this.bottomInsetVp)
  }
}
```

**功能3：新闻详情页工具栏智感握姿**

步骤1：透传智感握姿开关。全宽单栏与分栏调用DetailToolBar时均传true。DetailToolBar声明adaptHandedness参数（默认false仅作兜底），写入悬浮样式的adaptToHandedness（见开发场景1 功能3）。

```TypeScript
@Param adaptHandedness: boolean = false;
```

```TypeScript
private barFloatingOptions(): FloatingTabBarStyle {
  // ...
  if (Theme.BAR_MATERIAL !== null) {
    const style: FloatingTabBarStyle = {
      // ...
      systemMaterial: Theme.BAR_MATERIAL,
      adaptToHandedness: this.adaptHandedness
    };
    return style;
  }
  const fallbackStyle: FloatingTabBarStyle = {
    // ...
    adaptToHandedness: this.adaptHandedness
  };
  return fallbackStyle;
}
```

**功能4：新闻详情系统分享**

步骤1：构造整篇文章分享数据并拉起面板。分享记录包含标题、链接与摘要，面板采用单选模式并监听关闭事件。

文章分享记录的构造如下：

```TypeScript
const data = this.vm.buildArticleShareData();
const record: systemShare.SharedRecord = {
  utd: utd.UniformDataType.HYPERLINK,
  content: data.schemeLink,
  title: data.sourceTitle,
  description: data.selectedText
};
this.showSharePanel(record);
```

拉起系统分享面板：详情页仅负责获取并校验context，再委托SharePanel.show拉起面板。

```TypeScript
private showSharePanel(record: systemShare.SharedRecord, options?: SharePanelOptions): void {
  const context = AppContext.getUIAbilityContext();
  if (context === undefined) {
    Logger.error(TAG, 'showSharePanel: ui ability context unavailable');
    return;
  }
  SharePanel.show(context, record, options);
}
```

> 说明
>
> 统一面板组件SharePanel（独立分享模块）承载SharedData构造、ShareController与关闭监听。锚点与预览模式由调用方经options指定，新闻与阅读共用。

**功能5：新闻详情划线分享**

步骤1：在正文段落上启用选择菜单并追加分享项。Text开启copyOption后长按弹出选择菜单，onCreateMenu判重后追加分享菜单项，onMenuItemClick把段落号与选区起止传给分享流程；段落id同时作为后续滚动定位的锚点。划线高亮与正文排版的富文本渲染见锚点源文件。

```TypeScript
@Builder
ParagraphText(index: number) {
  Text() {
    // ...
  }
  // ...
  .id(`paragraph_${index}`)
  .copyOption(CopyOptions.LocalDevice)
  .editMenuOptions({
    onCreateMenu: (menuItems: TextMenuItem[]): TextMenuItem[] => {
      const items: TextMenuItem[] = menuItems.slice();
      let hasShare = false;
      for (let i = 0; i < items.length; i++) {
        if (items[i].id.equals(TextMenuItemId.SHARE)) {
          hasShare = true;
          break;
        }
      }
      if (!hasShare) {
        const shareItem: TextMenuItem = {
          id: TextMenuItemId.SHARE,
          content: $r('app.string.text_menu_share')
        };
        items.push(shareItem);
      }
      return items;
    },
    onMenuItemClick: (menuItem: TextMenuItem, range: TextRange): boolean => {
      if (menuItem.id.equals(TextMenuItemId.SHARE)) {
        this.shareHighlight(index, range.start, range.end);
        return true;
      }
      return false;
    }
  })
}
```

步骤2：构造划线分享数据。选中文字前后各取最多30字符。链接携带段落号与选区起止。

```TypeScript
/** Build share data; undefined for invalid ranges */
buildHighlightShareData(paragraphIndex: number, start: number, end: number): HighlightShareData | undefined {
  try {
    // ...
    const data = new HighlightShareData();
    data.selectedText = paragraph.substring(clampedStart, clampedEnd);
    data.prefixText =
      paragraph.substring(Math.max(0, clampedStart - SHARE_CONTEXT_MAX_CHARS), clampedStart).trim();
    data.suffixText =
      paragraph.substring(clampedEnd, Math.min(paragraph.length, clampedEnd + SHARE_CONTEXT_MAX_CHARS)).trim();
    // ...
    const extraInfo = `?hl=${paragraphIndex},${clampedStart},${clampedEnd}`;
    const linkConfig = SchemeLinkConfig.get('news', 'link_config.json');
    data.schemeLink = `${linkConfig.getSchemeLinkBase()}${this.articleId}${extraInfo}`;
    // ...
    return data;
  } catch (e) {
    // ...
    return undefined;
  }
}
```

步骤3：构造阅读分享拓展数据记录。webLink为空时抛错，再创建空PNG文件并转成文件URI。阅读分享拓展数据记录填入卡片类型、图片URI、来源标题、链接、前后文等字段。

```TypeScript
private buildRevisitShareData(data: HighlightShareData,
  context: common.UIAbilityContext): systemShare.ReadingExtendedShareRecordData {
  if (data.webLink === '') {
    throw new Error('revisit share requires an https webLink');
  }
  const posterPath = `${context.cacheDir}/share_system_poster_${Date.now()}.png`;
  try {
    const posterFile = fileIo.openSync(posterPath, fileIo.OpenMode.READ_WRITE | fileIo.OpenMode.CREATE);
    fileIo.closeSync(posterFile);
  } catch (e) {
    // ...
    throw new Error('create empty system poster file failed');
  }
  const revisit: systemShare.ReadingExtendedShareRecordData = {
    revisitShareRecordType: systemShare.RevisitShareRecordType.READING_SHARE,
    generatedImageUri: fileUri.getUriFromPath(posterPath),
    sourceTitle: data.sourceTitle,
    appLink: data.webLink !== '' ? data.webLink : data.schemeLink,
    readingShareStyle: systemShare.ReadingShareRecordStyle.STYLE_HIGHLIGHT_CONTENT,
    // ...
  };
  return revisit;
}
```

步骤4：构造系统海报卡片记录。记录本体为文本记录，携带阅读分享拓展数据记录字段，面板中文本卡片与海报大卡并存。构建失败时不生成海报卡片，仅保留文本卡片。

```TypeScript
private buildSystemPosterRecord(data: HighlightShareData): systemShare.SharedRecord {
  const context = AppContext.getUIAbilityContext();
  let revisit: systemShare.ReadingExtendedShareRecordData | undefined = undefined;
  if (context !== undefined) {
    try {
      revisit = this.buildRevisitShareData(data, context);
    } catch (e) {
      // ...
    }
  }
  const record: systemShare.SharedRecord = {
    utd: utd.UniformDataType.TEXT,
    content: revisit === undefined ? this.buildShareTextContent(data) : data.selectedText,
    title: data.sourceTitle,
    revisitShareRecordData: revisit
  };
  return record;
}
```

步骤5：以详情预览大卡拉起面板。补建划线高亮后构造展示选项，previewMode取DETAIL。

```TypeScript
private invokeHighlightShare(paragraphIndex: number, start: number, end: number, data: HighlightShareData): void {
  try {
    this.vm.addHighlight(paragraphIndex, start, end);
    const options = new SharePanelOptions();
    options.previewMode = systemShare.SharePreviewMode.DETAIL;
    this.showSharePanel(this.buildSystemPosterRecord(data), options);
    // ...
  } catch (e) {
    // ...
  }
}
```

步骤6：支持链接拉起应用。module.json5声明可响应的技能。入口Ability在冷/热启动路径下捕获并解析链接参数。
> 说明
>
> 链接格式为immnews://article/{articleId}?hl={paragraph},{start},{end}：articleId标识文章，hl携带划线定位参数（段落索引与高亮起止字符偏移）。回访按栈顶状态分流：栈顶为同一篇文章详情页时，经emitter事件通知携带定位参数，直接滚动到划线段落，不重复压栈；栈顶为其他文章详情页时replaceUrl替换；不在详情页时push新页面；UIContext未就绪时暂存uri延后处理。详情页监听目标段落，段落锚点（paragraph_{index}）测量就绪后滚动定位；锚点未挂载时按次数上限轮询等待，超时兜底直接滚动。

在module.json5中声明可响应的技能：注册https、immnews与immreader三协议（immreader为阅读器深链），使链接可拉起应用。

```JSON5
"skills": [
  // ...
  {
    "entities": [
      "entity.system.browsable"
    ],
    "actions": [
      "ohos.want.action.viewData"
    ],
    "uris": [
      {
        "scheme": "https",
        "host": "news.example.com"
      },
      {
        "scheme": "immnews"
      },
      {
        "scheme": "immreader"
      }
    ]
  }
]
```

> 注意
>
> 上述skills仅声明应用可响应的链接类型，不代表已完成App Linking配置。若启用https App Linking，应将https单独放在一个skill对象中，并在该对象与uris同级设置"domainVerify": true，而不是写入uris数组项；同时还需开通App Linking服务，在HarmonyOS开发者中心关联实际域名，在域名服务器配置/.well-known/applinking.json并完成调试。news.example.com为示例域名，实际项目需替换；immnews和immreader为自定义协议深链，不依赖App Linking域名校验。

在入口Ability冷/热启动路径捕获深链：冷启动暂存uri，窗口创建后按协议分流派发；热启动直接路由。

```TypeScript
private pendingUri: string = '';
// ...

// launchParam unused but kept to match the standard UIAbility onCreate signature (review fix)
onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
  // ...
  const uri = want?.uri;
  if (uri !== undefined && uri !== '') {
    this.pendingUri = uri;
  }
}

// ...

onNewWant(want: Want, launchParam: AbilityConstant.LaunchParam): void {
  // Hot-start deep link: dispatch by scheme shape (news detail / reader book)
  const uri = want?.uri;
  if (uri !== undefined && uri !== '') {
    this.dispatchDeepLink(uri);
  }
  // ...
}

// ...

/** Hot-start deep link dispatch: news article link → detail route, reader book link → reader route */
private dispatchDeepLink(uri: string): void {
  if (DeepLinkParser.parseDetailUri(uri) !== undefined) {
    this.routeToDetail(uri);
    return;
  }
  if (ReaderLinkParser.parseBookUri(uri) !== undefined) {
    this.routeToReader(uri);
  }
}
```

> 说明
>
> launchParam为框架传入参数，onCreate保留完整方法签名；与深链无关的初始化代码通过// ...省略。

**功能6：新闻详情页边看边评**

步骤1：在宽屏下开启正文与评论双栏。顶部右上角分栏按钮切换splitCommentMode。SplitLayout按3:2布置正文与评论，中间以0.5vp细分界线分隔（颜色取不透明度为5%的黑色，仅提示分界，降低视觉干扰），两栏独立滚动且共用同一显隐状态。

```TypeScript
@Builder
SplitLayout() {
  Stack({ alignContent: Alignment.Bottom }) {
    Stack({ alignContent: Alignment.Top }) {
      Row() {
        Column() {
          List({ scroller: this.scroller }) {
            this.ArticleContent();
            // ...
          }
          // ...
          .onDidScroll((scrollOffset: number) => {
            this.handleArticleScroll(scrollOffset);
          })
          // ...
        }
        .layoutWeight(3)
        // ...

        Divider()
          .vertical(true)
          // ...
          .strokeWidth(0.5)
          .color(Theme.SPLIT_DIVIDER)

        Column() {
          List({ scroller: this.commentScroller }) {
            this.CommentsContent(true);
            // ...
          }
          // ...
          .onDidScroll((scrollOffset: number) => {
            this.handleArticleScroll(scrollOffset);
          })
          // ...
        }
        .layoutWeight(2)
        // ...
      }
      // ...
    }
    // ...
    DetailToolBar({
      // ...
      adaptHandedness: true,
      // ...
    })
  }
  // ...
}
```

步骤2：复用底部工具栏的评论输入框。点击评论输入框后切换commentBarVisible，工具栏区域从Tabs悬浮栏切换为内联CommentBox。发送或收起后恢复悬浮栏。

```TypeScript
Column() {
  if (this.commentBarVisible) {
    this.CommentBox();
  }
  if (!this.commentBarVisible) {
    if (Theme.USES_HDS_MATERIAL) {
      HdsTabs({ barPosition: BarPosition.End, controller: this.hdsTabsController }) {
        this.TabContents();
      }
      .barFloatingStyle(this.hdsBarFloatingStyle())
      .barOverlap(true)
      .scrollable(false)
      .width(this.ws.isSmLayout() ? '100%' : Math.max(0, this.ws.screenWidthVp - 32))
      .height(96)
      .translate({ y: this.hidden ? 130 : 0 })
      .opacity(this.hidden ? 0 : 1)
      .hitTestBehavior(this.hidden ? HitTestMode.None : HitTestMode.Default)
    } else {
      Tabs({ barPosition: BarPosition.End, controller: this.tabsController }) {
        this.TabContents();
      }
      .attributeModifier(new BarFloatingStyleModifier(this.barFloatingOptions()))
      .barOverlap(true)
      .scrollable(false)
      .width(this.ws.isSmLayout() ? '100%' : Math.max(0, this.ws.screenWidthVp - 32))
      .height(96)
      .translate({ y: this.hidden ? 130 : 0 })
      .opacity(this.hidden ? 0 : 1)
      .hitTestBehavior(this.hidden ? HitTestMode.None : HitTestMode.Default)
    }
  }
}
.width('100%')
.accessibilityLevel('no')
```

### 常见问题

* 问题1：工具栏隐藏与恢复时抖动。滚动回调触发频率高，不要逐帧修改工具栏位置。回调中只更新工具栏显隐目标状态，由显式动画完成过渡。用累积增量加阈值判断方向，避免小幅度滚动反复触发相反方向的动画。
* 问题2：正文最后一段滑不出工具栏遮挡区域。未隐藏工具栏时，正文列表底部需要预留与工具栏遮挡区对应的占位（高度随工具栏显隐切换，并叠加底部安全区）。工具栏隐藏后该占位随之收缩，避免出现空白跳变。
* 问题3：分享失败并提示参数错误。检查记录是否同时缺少content与uri，以及内容是否超过200KB或500条的限制。错误码说明参见[ArkTS API错误码](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/share-error-code)。
* 问题4：其他分享问题。参见[Share Kit常见问题](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/share-faq)。

## 开发场景3：小说阅读页

### 场景描述

小说阅读页结合沉浸光感、智感握姿、双页与多种翻页方式，并提供适配不同宽度的听书全屏页。本场景的目标效果如下：

**功能1：小说阅读页沉浸光感。** 底部工具栏、听书悬浮按钮及其迷你播控和进度胶囊使用沉浸光感材质，正文从浮层下方穿过；顶部区域为透明悬浮条，正文直接透出。浮层默认隐藏，点击正文中央呼出，再次点击正文区关闭浮层。

**功能2：小说阅读页智感握姿。** 支持镜像的菜单态控件（如听书悬浮按钮、底部工具栏和进度胶囊）可根据交互手调整位置：默认居中或贴右，识别到左手时按相同边距贴左。

**功能3：双页模式。** 直板机、双折叠、阔折叠折叠态推荐单页展示，阔折叠展开态、三折叠全展开态、平板横屏可采用左右两页并排，模拟纸质书翻阅。

**功能4：翻页设计。** 直板机、双折叠、阔折叠折叠态支持覆盖、仿真、上下三种翻页方式。阔折叠展开态、三折叠全展开态、平板横屏额外支持双页覆盖翻页。

**功能5：小说阅读系统分享。** 点击顶栏分享按钮分享整本书。分享数据用Hyperlink携带书名与当前章节。分享面板在按钮一侧按锚点拉起。

**功能6：小说阅读划线分享。** 划线分享由系统生成引用语段的海报卡片。分享面板以大卡形式直接预览。生成失败时降级为文本卡片。

**功能7：听书页面多设备适配。** 通过全屏模态页展示封面、听书文本与播放控件，按断点分为单栏与双栏两种样式。在sm断点（窗口宽度[320,600)）下，封面与书籍信息横排置顶，中部为听书文本视图，底部为进度与播控。

在md及以上断点（md [600,840)、lg [840,+∞)）下，播控与听书文本建议采用双栏布局。左列为播放器，右列放听书文本，也可放章节列表或推荐听书。播放/暂停、进度拖动和听书文本高亮共享同一播放状态，退出听书页后保留播放进度，并可在阅读页迷你播控中继续操作。

表6：小说阅读页 功能×机型 适配矩阵

|功能 \ 机型|直板机|双折叠（展开态）|阔折叠（折叠态）|阔折叠（展开态）/三折叠（全展开态）/平板横屏|
|:--------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|小说阅读页沉浸光感|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/aYK7SN2XQ8ifv10gzLZFiw/en-us_image_0000003600201354.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED0BF18C7547AA90174328EF8B15FAC41377E843E370B65AC1819C7488B08F06)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/gxWriL2GS6ydDiOEGVX4Ng/en-us_image_0000003600081866.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=515C3513454AF88DD7426798FD9FA5A0F9C5509B0C1FF0D03CA4F131096D0384)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/oAWVMZ27To6r47XUufEgew/en-us_image_0000003600141813.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCEAB79D92388B86B6C0501C3621A6DB7FC5AB29F2C303143381F8750F67610C)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/iv_yucD4TpCa3y73XXBfNA/en-us_image_0000003600201355.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=A69A2C1F7665505674041C77F7CDBFC53EBFDEF902A5A25086E6C5CFDADBFED3)|
|小说阅读页智感握姿|/|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/mfnmiIGbQKy2gDTisitatg/en-us_image_0000003600081867.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=4160F3BCB6C1B4457D149ADB6154796473664B64094260297D4406AAFC0D1D33)|/|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/A0hVWaQxQUqNFtLw59F4SQ/en-us_image_0000003600141814.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=3685C09F18A63931F8107FB01F903DD3443B46C1888152AFF422F0466806039A)|
|双页模式|/|/|/|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/b_Y13tTxQx6rCoa6RM5XOg/en-us_image_0000003600201356.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1A8E51CF21E76F82EC3D45D0956F1A0194DED8CCF72BEBFDB471B1B39CF8F6B)|
|翻页设计-覆盖翻页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/PsMl_eN2Tiew_mfyg-jM5g/en-us_image_0000003600081868.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=85951802B2321EAA131CEBFACA94FCA2A1AA04CBF6BC87772D0080F5403D711D)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/KBRuSqt9QKy1IkYC-VTxVg/en-us_image_0000003600141815.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B6899FB7E2FB189559892AFE5C18EE920B870BC1EF8745B447E1A8D353F4169)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/dkiknV2kRtisw3jhEy0hVA/en-us_image_0000003600201357.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=E811600CF5BFE4CACB28F4F178B0EDE671D80FDB678B873C205FECC8984438D2)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/bJs8HVwQQS-7PSGkNVQplA/en-us_image_0000003600081869.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=25A75228D5BF314472A50669548C46CEA0FEDEF439AA11B841D9A3450344380E)|
|翻页设计-仿真翻页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/y6onq73lRP-TUssLgghoqg/en-us_image_0000003600141816.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DB8C9695F85D4B4294BCEA9468053CBB72E063D4F30711C8D2B6E1DFBDD138A)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/tSVdsnJvQsm7v0MrhHOdBg/en-us_image_0000003600201358.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=C649229E945E8F7740B6D509B649405F164ABE96DCA879956D74C49D3EE6631F)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/7G04lHu7TBSwp7GRuRUqHw/en-us_image_0000003600081870.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=95455C88928878B11F6F042F1505D5A28BB2D91F4329205C60DD5689E814AFD7)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/vY3-IUV-S4iFCR6YzMZH1Q/en-us_image_0000003600141817.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBCCD67E1795E6B5711EF5681D0ABF04579EA61D19A997494EC73450F7E79E5D)|
|翻页设计-上下翻页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/4C8WZ3W4TwGAp2nTxcR6CQ/en-us_image_0000003600201359.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2D5B6CAA5BC62A01536F312C01AAD862BC1A70524080A475B6923A0AAFB3008)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/UPbpQghDRjKvEY8cYiD3nw/en-us_image_0000003600081871.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=74FFF9A7EE001192C1CA58FCDFBF13572C6794AC327A1F52747EF375E873702A)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/6TcMtKvuTYSBa0OovIbUfg/en-us_image_0000003600141818.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE20E7BEE62C51E0D34A8371CA251939CB3318D7CFCD82651C94D41B0AB450C3)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/fcM2JJ_ORCmJ2meufRUeoQ/en-us_image_0000003600201360.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=35DDFE00AB4B1D45B81F3AE89A14E3A902FA42AC0E01DA56D702A1F74D2D1B10)|
|小说阅读系统分享|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/-1sopBf9RmGWXO_pPZCXOA/en-us_image_0000003600081872.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=09E3363CF9091994F23EEBD5135369185C918A2FAA51F256A2005EF7805F8626)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/v1pD88OuTSSIMYS8NPQ7Sw/en-us_image_0000003600141819.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=256059E2F80A73C5DCB6BBCC058C2CFB5BFC99025418EA908C140C810C3ECCE9)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/-a0HsdLDTPq8GwXGGqhO2w/en-us_image_0000003600201361.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=68BDC04C127AD83EF1E65488BD6C7A6F39AF49067B4462A1A19709775C872EBF)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/V4uqe5GcTsWD4HWdaZjz0g/en-us_image_0000003600081873.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=38EBB2BE8543917805D04C93E374C27BE3B7E49C9DC05A31179C63DD58F71900)|
|小说阅读划线分享|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/XBdql682RfKNysFS-UYRHA/en-us_image_0000003600141820.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=683CC324234700981DC196CEFAEE007D7ADE47D1DE3691E4E4865075E098ACE5)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/gtvcplc1QWGPao3YQBDCIg/en-us_image_0000003600201362.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=85EED6FFE49CAC8F11A48AF91EE7F3C01AF7B758B3F461EDFE9CD71631DF7358)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/EjpMZkuZSKyxHuWKbLCNgA/en-us_image_0000003600081874.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A5212542DFA20DA966A6F392AA6858EB060938ED0E9D099749B69F4F3615C14)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/b9nyTAPHSK-Ncn6Y2DeItQ/en-us_image_0000003600141821.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=9ACF227E6C8E6F91F41B0505B85D8FDB075693D68D7A1957B2B4D27115369A1F)|
|听书页面多设备适配|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/dIU7GVoQTRmau8PWO9c5iw/en-us_image_0000003600201363.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFD8D00E7B47A018C49DE1E32C21983F92397E4A5B2D5ABF8C9126C19491BDE6)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/_7aUjtbbS2mgmwpaRb0buw/en-us_image_0000003600081875.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D5B586DE013118B40E24EA7EEAFAE4D35FE33321E97970A003EA50BFE02F632)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/x405UGk5Twe4-FyO4PNTVA/en-us_image_0000003600141822.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=561197B9B8A49A03081862A88E6784F108E30CCD2192B703D0A0780A5408578C)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/_1Ie7-ViQ9yKNTd4aR0RUg/en-us_image_0000003600201364.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CF7CD85EC2DFF9E4495F0D471D039A145DC483BB36671F3D001F74AAE006696)|

### 实现原理

**功能1：小说阅读页沉浸光感**

沉浸光感材质承载按场景选择：弹窗类组件及Toggle、Slider、Select可在全页面承载，其他组件可在标题栏、底部工具栏等系统区域承载材质。本示例以Toggle（Button）承载底部工具栏、听书悬浮按钮及其迷你播控与进度胶囊，白色主题工具栏取常规（REGULAR）样式、其他浅色取薄（THIN）样式。

浅色主题下顶部标题区域全透明，白色背景上透明按钮与正文对比不足。本示例在标题栏区域叠加顶部渐变暗遮罩（28%不透明度黑色渐隐），仅菜单唤醒时淡入，使材质按钮从正文背景中凸显。

**功能2：小说阅读页智感握姿**

触摸事件[TouchObject](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-universal-events-touch#touchobject)携带交互手枚举[InteractionHand](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-appendix-enums#interactionhand15)（NONE、LEFT、RIGHT），该能力从API 15起支持。交互手类型判定需要接触时长，本示例只在抬起事件采样。全工程触摸冒泡至根容器，根容器统一采样，无需在各子组件重复监听。菜单唤醒时取最近一次采样的交互手做一次确认：左手把菜单态控件镜像到另一侧同边距，中心对称；右手或未识别保持默认。镜像用定位容器的justifyContent与padding直接计算水平位置，只改边距方向，不做位移动画。
> 注意
>
> 仅折叠屏展开态、平板横屏态推荐使用智感握姿，直板机与折叠屏折叠态恒用默认布局。交互手为NONE或形态切换时保持默认布局，新形态菜单唤醒时重新确认。

**功能3：双页模式**

双页栏宽随阅读区可用宽度自适应，按阅读区可用宽度减去两侧外边距与栏距后均分；用户选择双页但形态不支持时回落为切换前的单页方式，持久化值不回写。版心变化后按字符偏移重定位，不用页码定位。两页交界处叠加静态书缝阴影，模拟纸质书摊开后的中缝装订效果。

**功能4：翻页设计**

上下翻页：使用[List](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-container-list)与[ListItem](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-container-listitem)组件承载平铺页，通过LazyForEach按需加载，滚动索引同步阅读进度。

覆盖翻页：使用[Stack](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-container-stack)堆叠容器构建由上一页、当前页和下一页组成的三页栈，借助[translate](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-universal-attributes-transformation#translate)控制页面位置，通过[PanGesture](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-basic-gestures-pangesture)记录滑动方向与距离；手势结束后通过[显式动画 (animateTo)](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-explicit-animation)完成翻页或回弹，并重建三页窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/1pLU8ljoR3-o98SXHIo_eg/en-us_image_0000003600081876.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=388D31557638B038A16ABC987F6ABC035DF08B158F02A2BA07E96EC07DBDAAFB)

仿真翻页：仿真翻页基于覆盖翻页的页面布局，使用系统接口将当前页或上一页截图保存为PixelMap，传递至ArkGraphics 2D的[@ohos.graphics.drawing (绘制模块)](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/js-apis-graphics-drawing)的相关绘制接口实现当前页、背页、阴影等区域的绘制。页面绘制通过滑动手势事件PanGesture触发，获取手指在屏幕上的位置，通过该位置信息计算仿真翻页曲线所依赖的相关点位。手势结束时使用定时器模拟滑动触摸的点位并触发页面绘制，判断结束条件终止绘制。

仿真翻页绘制的关键点如下：

1. 仿真翻页控制点。仿真翻页可以看作下图三个区域的组合。要绘制出其中曲线及直线，需要计算出一组特定的坐标点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/qM0bica9SG-5QRBR2EQJeQ/en-us_image_0000003600141823.png?HW-CC-KV=V1&HW-CC-Date=20261225T101436Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E3B3E7446329EAF64143C5E99420F671D1C4CBEAC2B45E165CB58B6C2A8CBD8)

1. 曲线绘制。为使用上述坐标点绘制出曲线，需要使用@ohos.graphics.drawing (绘制模块)的相关接口实现，如Path.[lineTo()](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/arkts-apis-graphics-drawing-path#lineto)连接线段；Path.[quadTo()](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/arkts-apis-graphics-drawing-path#quadto)实现二阶贝塞尔曲线；Canvas.[clipPath()](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/arkts-apis-graphics-drawing-canvas#clippath12)实现对画布裁剪等。

2. 内容绘制。仿真翻页绘制的内容来源于使用[Class (ComponentSnapshot)](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/arkts-apis-uicontext-componentsnapshot)的[get()](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/arkts-apis-uicontext-componentsnapshot#get12-1)接口获取的组件截图PixelMap，然后使用@ohos.graphics.drawing (绘制模块)的Canvas.[drawPixelMapMesh()](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/arkts-apis-graphics-drawing-canvas#drawpixelmapmesh12)实现绘制。

3. 阴影效果渲染。主要使用了@ohos.graphics.drawing (绘制模块)的[Class (ShaderEffect)](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/arkts-apis-graphics-drawing-shadereffect)着色器实现。通过为画刷设置着色器效果，并设置相关参数，完成了渐变阴影的绘制。

**功能5：小说阅读系统分享**

引入Share Kit系统能力。整书分享用Hyperlink（UTD数据类型HYPERLINK）携带端内深链与书名章节，接收方点击回到对应章节。分享面板按窗口坐标锚点拉起，锚点取顶栏分享按钮一侧。

**功能6：小说阅读划线分享**

分享流程与开发场景2 功能5同源，都用Share Kit构造分享数据并拉起系统面板。划线分享走系统海报卡片：选中文字与章节来源构成阅读分享拓展数据记录，系统据此生成海报卡片，面板以详情预览大卡展示，失败降级为文本卡片（引文、书名章节与链接行）。

**功能7：听书页面多设备适配**

听书页用[bindContentCover](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-universal-attributes-modal-transition#bindcontentcover)全屏模态承载，由听书可见状态驱动显隐。窄屏顶部横排放置封面与书籍信息，中部为听书文本视图，底部为进度与播控；宽屏左侧放封面、信息和播控，右侧放等高的听书文本视图。播放状态由独立状态对象统一维护：播放时使用单一定时器按秒推进，拖动时暂停写入进度，拖动结束后统一提交。章节正文切分为听书文本行，按播放进度计算活跃行、字号颜色与纵向位移。
> 说明
>
> 退出模态页只关闭模态，不重置播放状态。封面背景经[@ohos.effectKit (图像效果)](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/js-apis-effectkit)一次性预模糊。

### 开发步骤

**功能1：小说阅读页沉浸光感**

步骤1：搭建悬浮菜单层。悬浮层空白区域保持触摸穿透，点击正文中央切换菜单显隐，显隐过程由透明度、位移、动画与可见性共同控制。

搭建阅读页根Stack：阅读内容层、悬浮菜单层、菜单拦截层与听书悬浮按钮按层级叠放，根容器始终扩展到顶部和底部系统安全区。

```TypeScript
Stack() {
  // Reading content (full height is constant; HDS bar visibility changes don't reflow the body text)
  this.ReaderContent();

  // Floating menu layer (touches on blank areas pass through)
  ReaderHdsOverlay({
    // ...
  })

  // Close-menu interception; above the hit-testable HDS overlay; yields to panel masks
  if (this.menuVm.menuVisible && this.menuVm.activePanel === '') {
    // ...
  }

  // Topmost: the HDS overlay is hit-testable; Transparent wrapper avoids blocking below
  ListenControl({
    // ...
    // ...
  })
    // ...
}
.width('100%')
.height('100%')
// ...
.expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.TOP, SafeAreaEdge.BOTTOM])
```

实现悬浮菜单层：根Stack内直接调用ReaderHdsOverlay组件，传参含形态布局参数（栏宽、缩放、锚定、镜像）与回调。

```TypeScript
ReaderHdsOverlay({
  menuVm: this.menuVm,
  theme: ReaderConstants.THEMES[this.settingsVm.themeIndex],
  barWidthVp: this.controlClusterWidthVp(),
  barScale: this.formLayout.controlBarScale,
  barSideMarginVp: this.anchorMarginH(),
  titleBarMarginVp: this.formLayout.titleBarMarginH,
  anchorRight: this.anchorRight(),
  gripMirrored: this.formLayout.gripMirrorDx !== 0,
  topInsetVp: this.uiContext.px2vp(this.topRectHeight),
  bottomInsetVp: this.uiContext.px2vp(this.bottomRectHeight),
  onBack: () => {
    this.uiContext.getRouter().back();
  },
  onShare: () => {
    this.shareBook();
  }
})
```

实现顶部渐变暗遮罩：浅色主题菜单展开时，在顶栏背后增加一层向下渐隐的暗色渐变，将悬浮按钮与正文内容视觉分层。

```TypeScript
Column()
  .width('100%')
  .height(this.topInsetVp + TITLE_BAR_HEIGHT + TITLE_GRADIENT_TAIL_VP)
  .position({ x: 0, y: 0 })
  .linearGradient({
    direction: GradientDirection.Bottom,
    colors: TITLE_GRADIENT_COLORS
  })
  .opacity(!this.theme.isDark && this.menuVm.menuVisible && this.menuVm.activePanel === '' ? 1 : 0)
  .animation({ duration: 250, curve: Curve.EaseInOut })
  .visibility(!this.theme.isDark && this.menuVm.menuVisible && this.menuVm.activePanel === '' ?
    Visibility.Visible : Visibility.Hidden)
  .hitTestBehavior(HitTestMode.None)
  .accessibilityLevel('no')
```

实现菜单拦截层：菜单可见且无面板展开时，在根Stack内联一层全屏拦截层，点击正文中央切换菜单显隐。由于该层位于顶栏、底部工具栏与听书悬浮按钮之上，若整层可命中会遮挡这些控件，因此外层容器与顶部（安全区+76vp）、右侧（72vp）、底部（146vp）三条避让带均配置hitTestBehavior(HitTestMode.None)穿透触摸，仅中央正文列可命中；该列用priorityGesture接管点击，并以parallelGesture空回调消费滑动手势，避免菜单态下中心滑动误触翻页。

```TypeScript
if (this.menuVm.menuVisible && this.menuVm.activePanel === '') {
  Column() {
    Blank()
      .height(this.uiContext.px2vp(this.topRectHeight) + 76)
      .hitTestBehavior(HitTestMode.None)
    Row() {
      Column()
        .layoutWeight(1)
        .height('100%')
        .accessibilityText($r('app.string.reader_accessibility_reader_menu'))
        .accessibilityRole(AccessibilityRoleType.BUTTON)
        .priorityGesture(
          TapGesture()
            .onAction(() => {
              this.onContentCenterTap();
            })
        )
        .parallelGesture(
          PanGesture({ direction: PanDirection.All })
            .onActionStart(() => {
            })
            .onActionUpdate(() => {
            })
            .onActionEnd(() => {
            })
        )
      Blank()
        .width(72)
        .hitTestBehavior(HitTestMode.None)
    }
    .width('100%')
    .layoutWeight(1)
    .accessibilityLevel('no')
    Blank()
      .height(146)
      .hitTestBehavior(HitTestMode.None)
  }
  .width('100%')
  .height('100%')
  .accessibilityLevel('no')
  .hitTestBehavior(HitTestMode.None)
}
```

实现听书悬浮按钮：根Stack顶层内联调用ListenControl组件，菜单可见且无面板展开时淡入，触摸对下层透明。

```TypeScript
ListenControl({
  theme: ReaderConstants.THEMES[this.settingsVm.themeIndex],
  rightMarginVp: this.formLayout.listenButtonMarginH,
  popupLeftVp: this.listenPopupLeftVp(),
  gripMirrored: this.formLayout.gripMirrorDx !== 0,
  bottomInsetVp: this.uiContext.px2vp(this.bottomRectHeight),
  visible: this.menuVm.menuVisible && this.menuVm.activePanel === '',
  audioVm: this.audioVm,
  onOpenAudioBook: () => {
    this.openAudioBookFlow();
  }
})
  .opacity(this.menuVm.menuVisible && this.menuVm.activePanel === '' ? 1 : 0)
  .animation({ duration: MENU_ANIMATION_DURATION_MS })
  .visibility(this.menuVm.menuVisible && this.menuVm.activePanel === '' ?
    Visibility.Visible : Visibility.Hidden)
  .hitTestBehavior(HitTestMode.Transparent)
```

步骤2：选用Toggle承载浮层材质。工具栏、听书悬浮按钮、进度胶囊与迷你播控使用Toggle（Button）做载体。工具栏宽高乘barScale（宽形态1.15倍缩放），白色主题取常规（REGULAR）档、其他浅色主题取薄（THIN）档。听书悬浮按钮取薄档加白色点光源，进度胶囊取厚档。显隐由透明度、位移（translate y:24）、动画（工具栏与进度胶囊250ms、迷你播控200ms，EaseInOut）与可见性共同控制。子功能项点击穿透载体。

底部工具栏的Toggle载体与显隐配置如下：

```TypeScript
Toggle({ type: ToggleType.Button, isOn: $$this.barCarrierOn }) {
  Row() {
    this.ToolTab(0);
    this.ToolTab(1);
    this.ToolTab(2);
    this.ToolTab(3);
  }
  .width('100%')
  .height('100%')
}
.width(this.barWidthVp * this.barScale)
.height(TAB_BAR_HEIGHT * this.barScale)
.borderRadius(TAB_BAR_HEIGHT * this.barScale / 2)
.selectedColor(Color.Transparent)
.attributeModifier(this.isWhiteTheme() ? IMMERSIVE_REGULAR_TOGGLE : IMMERSIVE_THIN_TOGGLE)
.onChange((isOn: boolean) => {
  if (isOn) {
    this.barCarrierOn = false;
  }
})
.opacity(this.menuVm.menuVisible ? 1 : 0)
.translate({ x: 0, y: this.menuVm.menuVisible ? 0 : 24 })
.animation({ duration: 250, curve: Curve.EaseInOut })
.visibility(this.menuVm.menuVisible ? Visibility.Visible : Visibility.Hidden)
.accessibilityLevel('no')
```

步骤3：用修饰器做版本兼容。版本判断内联在applyNormalAttribute()内：先按sdkApiVersion与最小版本常量比较并短路，再以apiAvailable('26.0.0')二次校验。API 26及以上挂系统材质，API 23至API 25降级为不透明实底加轻阴影。档位、点光源与交互形变经构造参数注入。
> 注意
>
> 此修饰器为通用基础接口，建议全工程仅实现一份并放入公共模块统一维护，各页面通过构造参数复用，勿在业务代码中重复实现版本判断。

```TypeScript
export class ImmersiveToggleModifier implements AttributeModifier<ToggleAttribute> {
  private readonly level: ImmersiveMaterialLevel;
  private readonly lightEffectColor: ResourceColor | undefined;
  private readonly interactive: boolean;

  constructor(level: ImmersiveMaterialLevel, lightEffectColor: ResourceColor | undefined, interactive: boolean) {
    this.level = level;
    this.lightEffectColor = lightEffectColor;
    this.interactive = interactive;
  }

  applyNormalAttribute(instance: ToggleAttribute): void {
    // Minimum SDK version constant guard first: apiAvailable is itself @since 26.0.0,
    // so short-circuit it by sdkApiVersion >= 26 first
    if (deviceInfo.sdkApiVersion >= IMMERSIVE_MATERIAL_MIN_API_VERSION) {
      // Official dotted-version double check on API 26+ devices
      if (deviceInfo.apiAvailable('26.0.0')) {
        // API 26+: material takes over background and shadow; resolve the local level only inside this guard
        let style: uiMaterial.ImmersiveStyle;
        if (this.level === ImmersiveMaterialLevel.ULTRA_THIN) {
          style = uiMaterial.ImmersiveStyle.ULTRA_THIN;
        } else if (this.level === ImmersiveMaterialLevel.THIN) {
          style = uiMaterial.ImmersiveStyle.THIN;
        } else if (this.level === ImmersiveMaterialLevel.THICK) {
          style = uiMaterial.ImmersiveStyle.THICK;
        } else if (this.level === ImmersiveMaterialLevel.ULTRA_THICK) {
          style = uiMaterial.ImmersiveStyle.ULTRA_THICK;
        } else {
          style = uiMaterial.ImmersiveStyle.REGULAR;
        }
        instance.systemMaterial(new uiMaterial.ImmersiveMaterial({
          style: style,
          interactive: this.interactive,
          lightEffect: this.lightEffectColor !== undefined ? { color: this.lightEffectColor } : undefined
        }));
        return;
      }
    }
    // API 23~25: opaque solid backdrop + light shadow fallback (no blur)
    instance.backgroundColor(IMMERSIVE_FALLBACK_BG);
    instance.shadow(IMMERSIVE_FALLBACK_SHADOW);
  }
}
```

**功能2：小说阅读页智感握姿**

步骤1：在根容器上采样交互手。本示例只在抬起阶段采样，onTouch事件默认向上冒泡；在事件未被拦截或停止传播时，由根容器统一采样。

在根容器上采样交互手：仅在抬起事件取InteractionHand，空值回退NONE。

```TypeScript
private onRootTouch(event: TouchEvent): void {
  if (event.type !== TouchType.Up) {
    return;
  }
  let touches: TouchObject[] = event.changedTouches;
  if (!touches || touches.length === 0) {
    return;
  }
  this.lastTouchHand = touches[0].hand ?? InteractionHand.NONE;
}
```

步骤2：在折叠屏展开态、平板横屏态唤醒菜单时确认交互手。识别到左手时置GripMode.LEFT并重算形态布局参数。右手或未识别时保持默认布局。

```TypeScript
private applyInteractionHand(): void {
  let grip: GripMode = GripMode.BOTH;
  if (this.isFoldInnerForm() && this.lastTouchHand === InteractionHand.LEFT) {
    grip = GripMode.LEFT;
  }
  if (grip !== this.gripMode) {
    this.gripMode = grip;
    this.formLayout = FormFactorLayout.layoutParamsOf(this.formFactor, grip, this.areaWidthVp);
  }
}
// ...
private onContentCenterTap(): void {
  if (!this.menuVm.menuVisible) {
    // Confirm the menu side from the waking touch before waking the menu
    this.applyInteractionHand();
  }
  this.menuVm.toggleMenu();
}
```

步骤3：菜单态控件按交互手镜像锚定。定位容器的justifyContent与padding直接计算水平位置。默认居中或贴右，左手时贴左侧边缘同边距。

定位容器的镜像锚定配置如下：

```TypeScript
Row() {
  // ...
}
.width('100%')
// ...
.justifyContent(!this.anchorRight ? FlexAlign.Center :
  (this.gripMirrored ? FlexAlign.Start : FlexAlign.End))
// ...
.padding({
  left: this.anchorRight && this.gripMirrored ? this.barSideMarginVp : 0,
  right: this.anchorRight && !this.gripMirrored ? this.barSideMarginVp : 0,
  bottom: this.bottomInsetVp
})
// ...
```

**功能3：双页模式**

步骤1：按形态读取布局参数并下发。布局参数表转出正文边距、双页栏宽、控件宽度与锚定策略。双页栏宽随屏宽自适应。

```TypeScript
let dualColumnWidthVp: number = base.dualColumnWidthVp;
if (base.dualColumnWidthVp > 0 && areaWidthVp > base.dualMarginH * 2 + base.dualColumnGapVp) {
  dualColumnWidthVp = (areaWidthVp - base.dualMarginH * 2 - base.dualColumnGapVp) / 2;
}
```

步骤2：双页能力按形态回落。形态不支持双栏时回落为切换前的单页方式。持久化值不回写，形态恢复后自动回到双页。

```TypeScript
/** Dual-column form factors show the "dual-page" menu option */
private dualPageAvailable(): boolean {
  return this.formLayout.contentColumns === 2 && this.formLayout.dualColumnWidthVp > 0;
}

/** Fall back to the last single-page mode when dual-page is unsupported; persisted value untouched */
private effectivePageMode(): number {
  if (this.settingsVm.pageMode === PageMode.DUAL && !this.dualPageAvailable()) {
    return this.lastSinglePageMode;
  }
  return this.settingsVm.pageMode;
}
```

步骤3：版式变化后按字符偏移重定位。重排分页后按当前页首字符偏移找新页码。折叠过程中参数未变不重排。

```TypeScript
private applyLayout(reanchor: boolean): void {
  let next: PageLayout = {
    // ...
    columnWidthVp: this.isDualActive() ? this.dualColumnWidthVp : 0,
    // ...
  };
  let hash: string = this.paginator.layoutHashOf(next);
  if (hash === this.layoutHash) {
    return;
  }
  this.layoutHash = hash;
  this.layout = next;
  this.layoutVersion++;
  if (reanchor) {
    let page: number = this.paginator.findPageByChar(this.curChapter, this.curStartChar, this.layout);
    this.curPage = page;
    // Recompute the book-wide page number immediately after re-pagination
    this.reportPageNumber(this.curChapter, page);
  }
  if (this.childHooks !== null) {
    this.childHooks.syncPosition();
  }
}
```

步骤4：绘制中间书缝。双页并排时在两页交界处叠加书缝阴影，模拟纸质书摊开后的中缝装订效果。书缝总宽随形态由布局参数表下发（dualSpineWidthVp，示例按形态取值，实际结合栏宽与设备宽度设计）；两条全高渐变矩形各占一半、分别从中缝两侧向内渐隐，以低透明度黑色贴合纸书装订阴影的观感（渐变色值与内缩余量均为本示例取值，仅供参考，实际按视觉目标设计）。书缝为静态装饰，上一页、当前页、下一页三个跨页各自叠加同一绘制；本示例未实现双页仿真翻页，书缝不随翻页手势变化，如需跟随翻页曲线变形可在该基线上扩展。

```TypeScript
/** Spine half width (vp, each of the two gradient rectangles takes one) */
private spineHalfW(): number {
  return Math.max(this.dualSpineWidthVp / 2 - 3, 0);
}

/** Static spine gutter decoration (two gradient rectangles), shared by the three spreads */
@Builder
private SpineDecor() {
  if (this.dualSpineWidthVp > 0 && this.areaWidthVp > 0) {
    Column()
      .width(this.spineHalfW())
      .height('100%')
      .position({
        x: this.areaWidthVp / 2 - this.dualSpineWidthVp / 2 + 4,
        y: 0
      })
      .linearGradient({
        direction: GradientDirection.Right,
        colors: SPINE_GRADIENT_IN
      })
    Column()
      .width(this.spineHalfW())
      .height('100%')
      .position({
        x: this.areaWidthVp / 2 + 1,
        y: 0
      })
      .linearGradient({
        direction: GradientDirection.Right,
        colors: SPINE_GRADIENT_OUT
      })
  }
}
```

**功能4：翻页设计**

步骤1：定义翻页方式与设置项。四种方式：覆盖、仿真、上下、双页（仅阔折叠展开态、平板横屏态）。双页仅双栏形态在菜单显示，选择结果持久化到偏好。

```TypeScript
export enum PageMode {
  COVER = 0,
  SIMULATE = 1,
  SCROLL = 2,
  DUAL = 3
}
```

步骤2：实现覆盖翻页。三页栈加PanGesture。回调记录位移并限制首末页边界。手势结束后调用pageAnimateTo()按位移与死区（±10vp常量）判定翻页或回弹，onFinish回调中复位偏移、重建三页并解锁动画。

覆盖翻页的三页栈与手势处理代码如下：

```TypeScript
Stack() {
  // Next page (bottom layer)
  if (this.rightPage !== null) {
    FlipPageContent({
      page: this.rightPage,
      // ...
    })
  }

  // Current page (shifts left to yield when flipping backward)
  if (this.midPage !== null) {
    FlipPageContent({
      page: this.midPage,
      // ...
    })
      .translate({ x: this.offsetX >= 0 ? 0 : this.offsetX })
      // ...
  }

  // Previous page (slides in from the left when flipping forward)
  if (this.leftPage !== null) {
    FlipPageContent({
      page: this.leftPage,
      // ...
    })
      .translate({ x: -this.screenWVp() + this.offsetX })
      // ...
  }
}
// ...
.gesture(
  PanGesture(this.panOption)
    .onActionUpdate((event?: GestureEvent) => {
      // ...
      if ((this.leftPage === null && event.offsetX >= 0) ||
        (this.rightPage === null && event.offsetX <= 0)) {
        this.offsetX = 0;
      } else {
        this.offsetX = event.offsetX;
      }
    })
    .onActionEnd(() => {
      // ...
      if (!this.isAnimating) {
        this.pageAnimateTo(false);
      }
      // ...
    })
    // ...
)
// ...
```

pageAnimateTo动画及完成回调如下：

```TypeScript
private pageAnimateTo(isClick: boolean, isLeft?: boolean): void {
  // Mark animating at entry: rejects re-entrant triggers until onFinish resets
  this.isAnimating = true;
  this.getUIContext().animateTo({
    duration: FLIP_DURATION,
    curve: Curve.EaseOut,
    onFinish: () => {
      if (this.offsetX > RIGHT_FLIP_OFFSET_X && this.leftPage !== null) {
        // ...
      } else if (this.offsetX < LEFT_FLIP_OFFSET_X && this.rightPage !== null) {
        // ...
      } else {
        // Offset within the dead zone: flip cancelled, keep the current page
      }
      this.offsetX = 0;
      this.updatePages();
      this.isAnimating = false;
    }
  }, () => {
    // ...
  });
}
```

步骤3：实现仿真翻页。手势确认方向后同步截图，自绘节点随手指绘制。手势结束后定时器步进完成剩余动画，结束清理定时器与PixelMap。

```TypeScript
private firstDrawingInit(tmpFingerInfo: FingerInfo): void {
  if (this.panPositionX < tmpFingerInfo.localX) {
    // Forward flip: snapshot the previous page
    this.pageMoveForward = MoveForward.MF_FORWARD;
    this.snapPageId = 'flipLeftPage';
    this.drawPosition = DrawPosition.DP_MIDDLE;
  } else {
    // Backward flip: snapshot the current page
    this.pageMoveForward = MoveForward.MF_BACKWARD;
    this.snapPageId = 'flipMidPage';
  }

  this.isDrawing = true;
  void this.preparePanDrawing();
}

private async preparePanDrawing(): Promise<void> {
  const ready: boolean = await this.takeSnapshot();
  if (!ready || !this.isAlive || !this.isDrawing) {
    return;
  }
  // ...
}
// ...
/** Snapshot the drawn page; page bg color is also written for drawing nodes */
private async takeSnapshot(): Promise<boolean> {
  // ...
  try {
    const newPixelMap: image.PixelMap =
      await this.getUIContext().getComponentSnapshot().get(this.snapPageId);
    // ...
    this.pagePixelMap = newPixelMap;
    // ...
    return true;
  } catch {
    if (!this.isAlive || version !== this.snapshotVersion) {
      return false;
    }
    this.snapshotPending = false;
    if (this.pagePixelMap !== undefined) {
      return true;
    }
    this.cancelFlip();
    return false;
  }
}
```

手势方向确认后，先确定要截取的页面对象，再对该组件截图；截图返回后按方向隐藏当前页、创建自绘节点并挂出。

```TypeScript
private firstDrawingInit(tmpFingerInfo: FingerInfo): void {
  if (this.panPositionX < tmpFingerInfo.localX) {
    // Forward flip: snapshot the previous page
    this.pageMoveForward = MoveForward.MF_FORWARD;
    this.snapPageId = 'flipLeftPage';
    this.drawPosition = DrawPosition.DP_MIDDLE;
  } else {
    // Backward flip: snapshot the current page
    this.pageMoveForward = MoveForward.MF_BACKWARD;
    this.snapPageId = 'flipMidPage';
  }

  this.isDrawing = true;
  void this.preparePanDrawing();
}

private async preparePanDrawing(): Promise<void> {
  const ready: boolean = await this.takeSnapshot();
  if (!ready || !this.isAlive || !this.isDrawing) {
    return;
  }
  // ...
}
// ...
/** Snapshot the drawn page; page bg color is also written for drawing nodes */
private async takeSnapshot(): Promise<boolean> {
  // ...
  try {
    const newPixelMap: image.PixelMap =
      await this.getUIContext().getComponentSnapshot().get(this.snapPageId);
    // ...
    this.pagePixelMap = newPixelMap;
    // ...
    return true;
  } catch {
    if (!this.isAlive || version !== this.snapshotVersion) {
      return false;
    }
    this.snapshotPending = false;
    if (this.pagePixelMap !== undefined) {
      return true;
    }
    this.cancelFlip();
    return false;
  }
}
```

```TypeScript
  Stack() {
    // ...
  .gesture(
    PanGesture({ fingers: 1 })
      .onActionUpdate((event: GestureEvent) => {
        // ...
        // Record the first point, then confirm direction on move before drawing
        let tmpFingerInfo: FingerInfo = event.fingerList[0];
        if (!tmpFingerInfo) {
          return;
        }
        if (this.panPositionX === 0) {
          this.initPanPositionX(tmpFingerInfo);
          return;
        }

        if (!this.isDrawing) {
          // Out-of-bounds first/last page: reject the slide and toast
          if (!this.isPageValid(tmpFingerInfo)) {
            return;
          }
          this.firstDrawingInit(tmpFingerInfo);
        }
        this.drawing(tmpFingerInfo);
      })
      // ...
  )
  // ...
}
```

```TypeScript
  Stack() {
    // ...
  .gesture(
    PanGesture({ fingers: 1 })
      .onActionUpdate((event: GestureEvent) => {
        // ...
        // Record the first point, then confirm direction on move before drawing
        let tmpFingerInfo: FingerInfo = event.fingerList[0];
        if (!tmpFingerInfo) {
          return;
        }
        if (this.panPositionX === 0) {
          this.initPanPositionX(tmpFingerInfo);
          return;
        }

        if (!this.isDrawing) {
          // Out-of-bounds first/last page: reject the slide and toast
          if (!this.isPageValid(tmpFingerInfo)) {
            return;
          }
          this.firstDrawingInit(tmpFingerInfo);
        }
        this.drawing(tmpFingerInfo);
      })
      // ...
  )
  // ...
}
```

手指滑动期间，首个触点仅记录位置；确认方向并完成首次绘制准备后，每次移动都会用最新坐标重建自绘节点。此段代码在Stack组件中实现。

```TypeScript
Stack() {
  // ...
  .gesture(
    PanGesture({ fingers: 1 })
      .onActionUpdate((event: GestureEvent) => {
        // ...
        // Record the first point, then confirm direction on move before drawing
        let tmpFingerInfo: FingerInfo = event.fingerList[0];
        if (!tmpFingerInfo) {
          return;
        }
        if (this.panPositionX === 0) {
          this.initPanPositionX(tmpFingerInfo);
          return;
        }

        if (!this.isDrawing) {
          // Out-of-bounds first/last page: reject the slide and toast
          if (!this.isPageValid(tmpFingerInfo)) {
            return;
          }
          this.firstDrawingInit(tmpFingerInfo);
        }
        this.drawing(tmpFingerInfo);
      })
      // ...
  )
  // ...
}
```

```TypeScript
private drawing(tmpFingerInfo: FingerInfo): void {
  // ...
  this.positionX = this.getUIContext().vp2px(tmpFingerInfo.localX);
  this.positionY = this.getUIContext().vp2px(tmpFingerInfo.localY);
  // ...
  this.newRectNode();
}
```

```TypeScript
  Stack() {
    // ...
  .gesture(
    PanGesture({ fingers: 1 })
      // ...
      .onActionEnd(() => {
        // ...
        if (!this.isNodeShow) {
          this.cancelFlip();
          return;
        }

        this.autoFlipPage();
        this.isDrawing = false;
      })
  )
  // ...
}
// ...
private cancelFlip(): void {
  this.pageMoveForward = MoveForward.MF_NONE;
  this.gestureMoveForward = MoveForward.MF_NONE;
  this.finishLastGesture();
}

// ...
/** End automatic drawing, calculate page flipping, reset data */
private finishLastGesture() {
  clearInterval(this.timeID);
  this.timeID = -1;

  // ...
  this.releasePageSnapshot();
}
```

手指抬起即结束手势：若自绘节点未挂出，说明翻页未生效，取消并复位状态；否则自动完成剩余翻页。动画结束时统一收尾，停止定时器并释放截图 PixelMap。此段代码在Stack组件中实现。

```TypeScript
Stack() {
  // ...
  .gesture(
    PanGesture({ fingers: 1 })
      // ...
      .onActionEnd(() => {
        // ...
        if (!this.isNodeShow) {
          this.cancelFlip();
          return;
        }

        this.autoFlipPage();
        this.isDrawing = false;
      })
  )
  // ...
}
// ...
private cancelFlip(): void {
  this.pageMoveForward = MoveForward.MF_NONE;
  this.gestureMoveForward = MoveForward.MF_NONE;
  this.finishLastGesture();
}

// ...
/** End automatic drawing, calculate page flipping, reset data */
private finishLastGesture() {
  clearInterval(this.timeID);
  this.timeID = -1;

  // ...
  this.releasePageSnapshot();
}
```

```TypeScript
private setTimer(xDiff: number, yDiff: number, drawNode: () => void) {
  // Automatically flip forward.
  if (this.gestureMoveForward === MoveForward.MF_FORWARD) {
    this.timeID = setInterval((xDiff: number, yDiff: number, drawNode: () => void) => {
      let x = AppStorage.get('immersivereading_positionX') as number + xDiff;
      let y = AppStorage.get('immersivereading_positionY') as number + yDiff;
      // Page forward termination condition.
      const limitX: number = (AppStorage.get('immersivereading_windowWidth') as number) - 1;
      const limitY: number = AppStorage.get('immersivereading_windowHeight') as number;
      if (x >= limitX || y >= limitY || y <= 0) {
        this.finishLastGesture();
      } else {
        AppStorage.setOrCreate('immersivereading_positionX', x);
        AppStorage.setOrCreate('immersivereading_positionY', y);
        drawNode();
      }
    }, Constants.TIMER_DURATION, xDiff, yDiff, drawNode);
  } else {
    // ...
  }
}
```

定时器每个周期读取当前坐标并叠加步长，越过页面边界时结束动画；否则回写坐标并触发重绘。向后翻页同理，以绘制区域越出屏幕作为结束条件。

```TypeScript
private setTimer(xDiff: number, yDiff: number, drawNode: () => void) {
  // Automatically flip forward.
  if (this.gestureMoveForward === MoveForward.MF_FORWARD) {
    this.timeID = setInterval((xDiff: number, yDiff: number, drawNode: () => void) => {
      let x = AppStorage.get('immersivereading_positionX') as number + xDiff;
      let y = AppStorage.get('immersivereading_positionY') as number + yDiff;
      // Page forward termination condition.
      const limitX: number = (AppStorage.get('immersivereading_windowWidth') as number) - 1;
      const limitY: number = AppStorage.get('immersivereading_windowHeight') as number;
      if (x >= limitX || y >= limitY || y <= 0) {
        this.finishLastGesture();
      } else {
        AppStorage.setOrCreate('immersivereading_positionX', x);
        AppStorage.setOrCreate('immersivereading_positionY', y);
        drawNode();
      }
    }, Constants.TIMER_DURATION, xDiff, yDiff, drawNode);
  } else {
    // ...
  }
}
```

步骤4：实现上下翻页。List加LazyForEach承载全书平铺页，滚动索引经全局索引定位转二维坐标（章节、页）后同步进度。

```TypeScript
List({ initialIndex: this.curGlobal, scroller: this.scroller }) {
  // FlipPageContent cannot be @Reusable (reuse reclaiming mid-flip caused blank-page crashes)
  // eslint-disable-next-line @performance/hp-arkui-use-reusable-component
  LazyForEach(this.data, (item: PageData, index: number) => {
    ListItem() {
      FlipPageContent({
        page: item,
        // ...
      })
    }
    // ...
  }, (item: PageData) => item.chapterIndex + '_' + item.pageIndex + '_' +
    this.layoutVersion)
}
// ...
.cachedCount(Constants.PAGE_FLIP_CACHE_COUNT)
// onScrollIndex converts to 2D coordinates and reports progress/persistence
.onScrollIndex((firstIndex: number) => {
  let page: PageData | null = this.locateGlobal(firstIndex);
  if (page !== null) {
    this.curGlobal = firstIndex;
    // ...
    this.onPageChanged(page.chapterIndex, page.pageIndex, page.startChar);
  }
})

// ...
```

**功能5：小说阅读系统分享**

步骤1：统一分享面板封装。面板封装为独立分享模块的SharePanel组件，核心入口实现如下。show包装单记录入口并委托showRecords。showRecords将选择模式（未传回退SINGLE）、预览模式（未传回退DEFAULT）与锚点坐标组合为同一份拉起参数后一次性拉起，锚点可与选择、预览模式叠加。阅读场景传入anchorX与anchorY，面板在分享按钮附近按窗口坐标锚点拉起。

```TypeScript
static show(context: common.Context, record: systemShare.SharedRecord, options?: SharePanelOptions): void {
  const records: systemShare.SharedRecord[] = [record];
  SharePanel.showRecords(context, records, options);
}

/** Open the panel with multiple records (single-select by default; 500 records/200 KB limit) */
static showRecords(context: common.Context, records: systemShare.SharedRecord[],
  options?: SharePanelOptions): void {
  try {
    if (records.length === 0) {
      // ...
      return;
    }
    const abilityContext = context as common.UIAbilityContext;
    const shareData = new systemShare.SharedData(records[0]);
    for (let i = 1; i < records.length; i++) {
      shareData.addRecord(records[i]);
    }
    const controller = new systemShare.ShareController(shareData);
    // ...
    const selectionMode = options !== undefined && options.selectionMode !== undefined ?
      options.selectionMode : systemShare.SelectionMode.SINGLE;
    const previewMode = options !== undefined && options.previewMode !== undefined ?
      options.previewMode : systemShare.SharePreviewMode.DEFAULT;
    const showOptions: systemShare.ShareControllerOptions = {
      selectionMode: selectionMode,
      previewMode: previewMode
    };
    if (options !== undefined && options.anchorX !== undefined && options.anchorY !== undefined) {
      // Anchor positioning stacks with selection/preview modes instead of being mutually exclusive
      showOptions.anchor = { windowOffset: { x: options.anchorX, y: options.anchorY } };
    }
    // show() may throw synchronously (outer try-catch) and returns a promise (caught at call site)
    controller.show(abilityContext, showOptions).then(onShown).catch(onShowFailed);
  } catch (e) {
    // ...
  }
}
```

步骤2：实现整书分享。Hyperlink携带端内深链与书名章节。锚点取顶栏分享按钮一侧：x先经vp2px转像素再减常量，y直接传像素常量。

```TypeScript
/** Share the in-app book scheme link (peer-device deep link) via Share Kit, anchored top-right */
private shareBook(): void {
  const context: Context | undefined = this.hostContext();
  if (!context) {
    Logger.error(TAG, 'share failed: host context unavailable');
    return;
  }
  const chapterTitle: string = this.progressVm.currentTitle();
  const record: systemShare.SharedRecord = {
    utd: utd.UniformDataType.HYPERLINK,
    content: ReaderLinkParser.buildBookLink(this.progressVm.chapterIndex),
    title: `《${ReaderConstants.bookName()}》 ${chapterTitle}`,
    description: chapterTitle
  };
  const anchorX: number = this.uiContext.vp2px(this.areaWidthVp) - SHARE_PANEL_WIDTH_INSET_PX;
  SharePanel.show(context, record, this.buildPanelOptions(anchorX));
  Logger.info(TAG, 'book link share invoked');
}
```

**功能6：小说阅读划线分享**

步骤1：划线分享入口。选中文字与章节标题构成来源标题。预览模式取DETAIL。面板直接展示系统生成的海报卡片大卡。

```TypeScript
private shareSelectionText(text: string, chapterIndex: number): void {
  const context: Context | undefined = this.hostContext();
  if (!context) {
    Logger.error(TAG, 'share failed: host context unavailable');
    return;
  }
  const titles: string[] = this.progressVm.tocTitles;
  const chapterTitle: string = chapterIndex >= 0 && chapterIndex < titles.length ? titles[chapterIndex] : '';
  const sourceTitle: string = `《${ReaderConstants.bookName()}》 ${chapterTitle}`;
  const options: SharePanelOptions = new SharePanelOptions();
  options.previewMode = systemShare.SharePreviewMode.DETAIL;
  SharePanel.show(context, this.buildSystemPosterRecord(text, chapterIndex, sourceTitle), options);
  Logger.info(TAG, 'chapter system-poster share invoked');
}
```

步骤2：构造系统海报卡片记录。流程同开发场景2 功能5 步骤3、步骤4：先建空PNG文件并转成文件URI，阅读分享拓展数据记录设置卡片字段，构建失败降级为文本卡片（引文、书名章节与链接行）。差异有两点：其一，webLink取ReaderLinkParser构造的https链接；其二，阅读分享拓展数据记录不带前后文与作者字段。

**功能7：听书页面多设备适配**

本示例仅演示听书页面布局、模拟播放进度和听书文本高亮联动，播放进度由定时器推进，不包含真实音频解码与播放。实际项目应以播放器上报的播放位置为准，并处理音频焦点、后台播放、中断恢复和生命周期管理。

步骤1：通过听书悬浮按钮打开全屏模态页。先关闭阅读菜单，再修改audioVm.audioBookVisible。退出模态页不中断计时或清空进度。

```TypeScript
private async openAudioBookFlow(): Promise<void> {
  this.menuVm.setMenuVisible(false);
  await this.updateStatusBarVisibility(true);
  await this.applyAudioSystemBarContentColor();
  this.audioVm.openAudioBook();
}

/** Below HarmonyOS 7.0.0 bindContentCover needs a CONTAINER root node, hence the Column wrapper */
@Builder
private AudioBookCoverBuilder() {
  Column() {
    AudioBookPage({
      vm: this.audioVm,
      chapterIndex: this.progressVm.chapterIndex,
      topInsetVp: this.uiContext.px2vp(this.topRectHeight),
      bottomInsetVp: this.uiContext.px2vp(this.bottomRectHeight)
    })
  }
  .width('100%')
  .height('100%')
  .accessibilityLevel('no')
}
// ...
build() {
  Stack() {
    // ...

    // Topmost: the HDS overlay is hit-testable; Transparent wrapper avoids blocking below
    ListenControl({
      // ...
      onOpenAudioBook: () => {
        this.openAudioBookFlow();
      }
    })
      // ...
  }
  // ...
  // ...
  // ...
// Listen cover: side-swipe back only collapses it; timing keeps running while hidden
  .bindContentCover(this.audioVm.audioBookVisible, this.AudioBookCoverBuilder(), {
    // ...
    backgroundColor: Color.Transparent,
    onWillDismiss: () => {
      this.audioVm.closeAudioBook();
    },
    // ...
  })
  // ...
}
```

步骤2：按断点分档组织封面、听书文本与播控。视图宽度参考官方断点自定义分档，sm为窄屏集中布局，md及以上为宽屏双栏；封面与栏宽用连续尺寸公式插值，不随断点跳变。

窄屏顶部横排摆放封面与书籍信息，中部为听书文本视图，底部为进度与播控，各区域固定展示，不随页面滚动切换。

窄屏单栏的布局代码如下：

```TypeScript
@Builder
private NarrowContent() {
  Column() {
    Row({ space: AudioBookConstants.NARROW_INFO_GAP }) {
      Column() {
        this.SquareCover();
      }
      .width(this.coverSize())
      .height(this.coverSize())
      .margin({ top: AudioBookConstants.NARROW_COVER_TOP_GAP })
      .accessibilityLevel('no')

      Column() {
        this.DreamInfoBlock();
      }
      .layoutWeight(1)
      .alignItems(HorizontalAlign.Start)
      .accessibilityLevel('no')
    }
    .width('100%')
    .height(this.coverSize() + AudioBookConstants.NARROW_COVER_TOP_GAP)
    .alignItems(VerticalAlign.Top)
    .margin({ top: this.narrowHeaderTopMargin() })
    .accessibilityLevel('no')

    Column() {
      this.LyricContent();
    }
    .width('100%')
    .layoutWeight(1)
    .margin({ top: AudioBookConstants.NARROW_TEXT_TOP_GAP })
    .accessibilityLevel('no')

    this.ProgressBlock();
    this.ControlRow();
  }
  .width('100%')
  .layoutWeight(1)
  .padding({
    left: AudioBookConstants.CONTENT_PADDING_H,
    right: AudioBookConstants.CONTENT_PADDING_H,
    bottom: this.bottomInsetVp + AudioBookConstants.CONTROL_BOTTOM_GAP
  })
  .accessibilityLevel('no')
}
```

宽屏使用Row双栏。左侧依次放封面、进度与播控，右侧放等高的听书文本视图；书籍信息竖屏时随封面置于左列顶部，横屏时移至右列顶部。

```TypeScript
@Builder
private WideContent() {
  Row({ space: this.dualColumnGap() }) {
    Column() {
      this.SquareCover();
      // ...
      Blank()
        .layoutWeight(1)
        // ...
      this.ProgressBlock();
      this.ControlRow();
    }
    .width(this.leftColumnWidth())
    .height('100%')
    // ...

    Column() {
      // ...
      Column() {
        this.LyricContent();
      }
      .width('100%')
      .layoutWeight(1)
      // ...
    }
    .width(this.rightColumnWidth())
    .height('100%')
    // ...
  }
  .width('100%')
  .layoutWeight(1)
  // ...
}
```

宽屏的布局代码如下：

```TypeScript
@Builder
private WideContent() {
  Row({ space: this.dualColumnGap() }) {
    Column() {
      this.SquareCover();
      // ...
      Blank()
        .layoutWeight(1)
        // ...
      this.ProgressBlock();
      this.ControlRow();
    }
    .width(this.leftColumnWidth())
    .height('100%')
    // ...

    Column() {
      // ...
      Column() {
        this.LyricContent();
      }
      .width('100%')
      .layoutWeight(1)
      // ...
    }
    .width(this.rightColumnWidth())
    .height('100%')
    // ...
  }
  .width('100%')
  .layoutWeight(1)
  // ...
}
```

步骤3：生成并定位听书文本。切分章节文本，按播放进度计算活跃行。活跃行字号为24fp，颜色为纯白；其余行字号为20fp，使用不透明度为40%的白色；整列经translate让活跃行定位到视图约35%处。文本非空且视图测量完成后才创建列表。

```TypeScript
@Builder
private LyricContent() {
  Stack() {
    // Render only after measure, so the initial 0 -> anchor offset correction is not animated
    if (this.lyricLines.length > 0 && this.lyricViewportHeight > 0) {
      Column() {
        ForEach(this.lyricLines, (line: string, index: number) => {
          Text(line)
            .fontSize(this.lyricLineFontSize(index))
            .fontColor(this.lyricLineColor(index))
            .lineHeight(AudioBookConstants.LYRIC_LINE_STEP)
            .maxLines(1)
            // ...
            .animation({ duration: AudioBookConstants.LYRIC_FADE_ANIM_MS, curve: Curve.EaseInOut })
        }, (line: string, index: number) => index.toString() + line)
      }
      .width('100%')
      .translate({ y: this.lyricScrollOffset() })
      .animation({ duration: AudioBookConstants.LYRIC_SCROLL_ANIM_MS, curve: Curve.EaseInOut })
    }
  }
  .width('100%')
  .height('100%')
  .clip(true)
  // ...
  .onAreaChange((_oldArea: Area, newArea: Area) => {
    const measured: number = Number(newArea.height);
    if (!Number.isNaN(measured) && measured > 0) {
      this.lyricViewportHeight = measured;
    }
    // ...
  })
  // ...
}
```

### 常见问题

* 问题1：材质设置在正文区域不生效。见开发场景1 常见问题 问题1。
* 问题2：翻页动画结束后页面残留或无法继续翻页。手势状态与页面数据未复位。动画完成回调中必须重置平移偏移与手势状态，并刷新三页窗口。
* 问题3：仿真翻页时内存持续增长。PixelMap使用完毕必须调用释放接口，每次重新截图前先释放上一张。翻页视图统一持有定时器句柄，模式切换与页面销毁时停止。

## 示例工程

[ImmersiveReading](https://gitcode.com/HarmonyOS_Samples/ImmersiveReading/tree/master)

