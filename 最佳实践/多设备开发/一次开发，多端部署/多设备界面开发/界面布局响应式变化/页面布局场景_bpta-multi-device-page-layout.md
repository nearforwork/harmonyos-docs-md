# 页面布局场景

HarmonyOS基于"一次开发，多端部署"的理念设计了响应式布局，旨在帮助开发者高效构建适应不同设备的应用界面。系统通过统一的UI框架、响应式布局能力------[断点](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout#断点)和[栅格](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout#栅格)，让应用页面能够根据代码的差异化实现自动适应从手机、折叠屏、平板到电脑等各种终端形态。

响应式布局方式包含四种：[重复布局](#重复布局)、[分栏布局](#分栏布局)、[挪移布局](#挪移布局)和[缩进布局](#缩进布局)。

本文将从页面布局场景的角度，通过典型布局场景的示例，展示不同横向断点下界面的展示效果，并详细说明在多设备上的实现方案。本文主要覆盖手机、折叠屏、平板和电脑设备，旨在帮助开发者高效实现跨端布局开发。

|响应式布局方式|布局示例|典型布局场景|实现方案|
|:----------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------|:---------------------------------|
|[重复布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section198611812185)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/WNBJxjQUQWKuJ-5_ZDNlHA/en-us_image_0000003600081574.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A8E0D8E5F115197510B1B9C39C368E106332FDE742554D9484B870082DB87D3)|列表布局|List组件+断点|
|[重复布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section198611812185)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/i_PUATaVTquP0yehYhHJzA/en-us_image_0000003600081574.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=C29C366A54B1AAEEB9C50CE980AF72FDC194E8A609475A72A254692162FE4F52)|瀑布流布局|WaterFlow组件+断点|
|[重复布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section198611812185)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/9gRTKwn1SCG9fuoH4WYIXA/en-us_image_0000003600081574.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=585E7C3FD6E9864ACEA1588835E337813C691418A6760D97E56B903B23782668)|轮播布局|Swiper组件+断点|
|[重复布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section198611812185)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/ney8KPJSQ-eJbG900nyuHA/en-us_image_0000003600081574.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=036EDD99F7F8292C05D9ED1B809646CD5B43D560CAC4B8E3CC370FC1152B0803)|网格布局|Grid组件+断点|
|[分栏布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section20649152191817)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/LnWj-VUvSFSLNQFKrk13JA/en-us_image_0000003600141521.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3B77072B86B63D3725F6E615D4C7E0AEF7599D14B123AC13B5657AD406136C7)|侧边栏|SideBarContainer组件+断点|
|[分栏布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section20649152191817)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/3-7oTfVCTOuHSxtXaHyg0Q/en-us_image_0000003600141521.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=62ABEA895513DD8E5BCA6CFB1C42EE33E34518443741F83C758574F0D110B482)|单/双栏|Navigation组件+断点|
|[分栏布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section20649152191817)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/fH25WJUjQm-zaA4324dFAw/en-us_image_0000003600141521.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=5061C615AA9C26C498EDE86156F606B1F7EA46A43ED8C077699420624816ACC9)|三分栏|SideBarContainer组件+Navigation组件+断点|
|[挪移布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section114691379188)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/7DO7xmSQTAu52Hg-HSq8Lw/en-us_image_0000003600200063.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEE9A93A171494E2A03523D50595EBC2FAA27985E9643EC89CB593633AF1F327)|插图和文字组合布局|GridRow/GridCol组件+断点+栅格|
|[挪移布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section114691379188)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/YuhDQcj2R4Gytn2LZJEVuA/en-us_image_0000003600200063.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=B897DE25C2E2FCF86959DC7EBDD5130E25F40859F72FC7D352F19140A87B2865)|底部/侧边导航|Tabs组件+断点|
|[缩进布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section19655124713115)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/HA7TSSahR3-fFLcbIQ7edg/en-us_image_0000003600081575.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=D62B5E28C237868A014F8B8AEC1BD9630511C4DC2A8E9E13D13364041DDEFB1A)|单列列表布局|GridRow/GridCol组件+断点+栅格|

## 重复布局

重复布局是指在空间充足时，重复使用相同或相似的结构、组件或排列方式，用以展示更多内容、保持视觉一致性并提高用户体验。常用的重复布局包括列表布局、瀑布流布局、轮播布局和网格布局。

### 列表布局

列表布局基于横向断点，动态调整列数以实现重复布局。

**布局效果**

|横向断点|sm|md|lg|
|:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|属性|单列列表 行间距8vp|双列列表 列间距12vp 行间距12vp|三列列表 列间距12vp 行间距16vp|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/edmEsjaJRE-dPrNxokzb2Q/en-us_image_0000003600141522.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=425EEAF46B4FB3DEFE94EF3B34D5EF7CA3DD094D1459F726294DA26528EEA525)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/bd0VOqxlQUW2k2w3kSTDVg/en-us_image_0000003600200064.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=D75BA7E642FD6D4D83F89C2EDB2877A36D252D40EFD0E89B4C14E0CA889245CA)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/ST5cOrBXTV2LS6b-2DaijA/en-us_image_0000003600081576.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=A616F88920C37CEBC4899FCD5F055753804F33FEA648BCE5BDB22EAE930CA55A)|

**实现方案**

设置不同横向断点下，[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件的lanes、space属性实现目标效果。

**示例代码**

```TypeScript
List({
  space: new WidthBreakpointType(8, 12, 16, 16).getValue(this.mainWindowInfo.widthBp),
  scroller: this.listScroller
}) {
  // ...
}
.scrollBar(BarState.Off)
.lanes(new WidthBreakpointType(1, 2, 3, 3).getValue(this.mainWindowInfo.widthBp), 12)
```

### 瀑布流布局

瀑布流布局基于横向断点，动态控制列数以实现重复布局。

**布局效果**

|横向断点|sm|md|lg|
|:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|属性|双列布局|三列布局|四列布局|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/35v4aeEDSaaTiLMHgHeUeA/en-us_image_0000003600141523.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=098B4B078E5F6930EBE025740C6047E01FFD407C3133C26B9F803E42A8687999)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/YD6MP2PSR5elHpFDNbj3gw/en-us_image_0000003600200065.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=A08942D2A1C8E055A5BB608F496F6F8017E318469B58801B53E83B3148367832)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/USflxaBXTAGzaJkYKwS4Zg/en-us_image_0000003600081577.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=98B755FAC81E6F096C5AC6895BC042B8FC150AAE6C8C06E8F611BA97FEEC8575)|

**实现方案**

设置不同横向断点下，[WaterFlow](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-waterflow)组件的columnsTemplate属性实现目标效果。

**示例代码**

```TypeScript
WaterFlow() {
  LazyForEach(this.dataSource, (item: number, index: number) => {
    FlowItem() {
      Row() {}
      .width('100%')
      .height('100%')
      .borderRadius(16)
      .backgroundColor($r('app.color.common_background'))
    }
    .width('100%')
    .height(this.itemHeightArray[index])
  }, (item: number, index: number) => JSON.stringify(item) + index)
}
.columnsTemplate(`repeat(${new WidthBreakpointType(2, 3, 4, 4).getValue(this.mainWindowInfo.widthBp)}, 1fr)`)
.columnsGap(12)
.rowsGap(12)
.width('100%')
```

### 轮播布局

轮播布局基于横向断点，动态控制视窗内显示元素的个数以实现重复布局。

**布局效果**

|横向断点|sm|md|lg|
|:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|属性|展示一个元素 无前后边距 显示圆点指示器|展示两个元素 前后边距12vp 不显示圆点指示器|展示三个元素 前后边距64vp 不显示圆点指示器|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/88lViVlWQha9rQ3gAk4Udg/en-us_image_0000003600141524.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CC1FA9DC2463BF0CBD6B1E3C64459D44CCFBFD195CE7F268EA16E097CF0E2C5)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/hc0H6bpaSXuKnWHXBAMTlQ/en-us_image_0000003600200066.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=08D86525C79B0FA222CA7D7C45EBB99CA84B94ECD6EAB037315102A696FD7F9D)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/fmXk7QbZRV2a8mEXZcH2Mg/en-us_image_0000003600081578.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C896E080DA978F3E4748260006B949FFD1CCD2FBEF5E0874438419E2511EE84)|

**实现方案**

设置不同横向断点下，[Swiper](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper)组件的displayCount、prevMargin、nextMargin和indicator属性实现目标效果。

**示例代码**

```TypeScript
Swiper() {
  // ...
}
.displayCount(new WidthBreakpointType(1, 2, 3, 3).getValue(this.mainWindowInfo.widthBp))
// Setting the navigation point Style of the swiper.
.indicator(this.mainWindowInfo.widthBp === WidthBreakpoint.WIDTH_SM ? Indicator.dot()
  .itemWidth(6)
  .itemHeight(6)
  .selectedItemWidth(12)
  .selectedItemHeight(6)
  .color($r('app.color.indicator_color'))
  .selectedColor(Color.White) : false
)
// The sizes of the front and rear banners on the MD and LG devices are different.
.prevMargin(new WidthBreakpointType(0, 12, 64, 64).getValue(this.mainWindowInfo.widthBp))
.nextMargin(new WidthBreakpointType(0, 12, 64, 64).getValue(this.mainWindowInfo.widthBp))
```

### 网格布局

网格布局基于横向断点，动态控制列数/行数以实现重复布局。

**布局效果**

|横向断点|sm|md|lg|
|:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|属性|网格2行2列|网格2行3列|网格2行4列|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/tJRV5PjsR8iFgY0XoXTRcA/en-us_image_0000003600141525.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B1955F9375852287F33ABC1CB4F107CD2AFFD01D07EFB2EDEF2613AAC3A8F9C)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/orn3GcogT62SHXbYMRUocQ/en-us_image_0000003600200067.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BB54BE0499C8847ECB28C3719785926BAAE2AADAE21A9DC4FDB6ED4746AB9D0)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/uwqML-jZSx2qe-mJwjvyxQ/en-us_image_0000003600081579.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=80C1993BCDB17D87A0746951A3A23ABBCDFEAC1A2EC3C7398A17BE8740194CEE)|

> 说明
>
> 网格布局将容器按行和列划分为规则的网格，每个子组件严格对齐，实现均分和占比能力，详情请参考[创建网格 (Grid/GridItem)](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-layout-development-create-grid)；瀑布流布局子组件高度支持自定义，无需对齐，适合展示高度不一的内容，详情请参考[创建瀑布流（WaterFlow）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-layout-development-create-waterflow)。

**实现方案**

设置不同横向断点下，[Grid](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid)组件的columnsTemplate属性实现目标效果。在不设置Grid组件行数的情况下，行数 = 展示元素数量 / 列数。Grid组件其他布局模式，请参考[rowsTemplate](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid#rowstemplate)。

**示例代码**

```TypeScript
@Component
export struct GridView {
  @ObjectLink mainWindowInfo: WindowInfo;
  // ...

  build() {
    Scroll() {
      Column() {
        // ...
        Grid() {
          // ...
        }
        .width('100%')
        .columnsTemplate(`repeat(${new WidthBreakpointType(2, 3, 4, 4).getValue(this.mainWindowInfo.widthBp)}, 1fr)`)
        .columnsGap(12)
        .rowsGap(12)
      }
      // ...
    }
    // ...
  }
}
```

## 分栏布局

分栏布局是指在空间充足时，将窗口划分为两栏或三栏，用于展示多类内容。常见的分栏布局包括侧边栏、单/双栏和三分栏。

### 侧边栏

侧边栏基于横向断点，动态控制侧边栏是否显示，实现二分栏布局。

**布局效果**

|横向断点|sm|md|lg|
|:---|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|属性|默认不显示侧边栏 侧边栏浮在内容区上 侧边栏宽度80%|默认显示侧边栏 侧边栏和内容区并列展示 侧边栏宽度50%|默认显示侧边栏 侧边栏和内容区并列展示 侧边栏宽度40%|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/VOSMDSuoRKKQfjA-_rwH-Q/en-us_image_0000003600141526.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=5881D64DF25AAA0F72BB854D740389AC8B91B2D19DFDE41F4704137FBDB2E670)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/8hjfPnXYRjat5hHIqpimZQ/en-us_image_0000003600200068.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=704E532E2C5686201F015590D7D16D842D2D93C77A183F99FA10F8E38D4924F2)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/Otk6L_iiSO6hY4doYmxZyQ/en-us_image_0000003600081580.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=8ED0A84DA7E0770ECE46AC3C9312455936BA0C10729826FCE54C9FD9F123DE87)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/DS4UZuSlQdmey0m_Zh01lw/en-us_image_0000003600141527.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=89EEAA8CFCEC919A5230B2FA85FD08127052433A16A8D6FA9717090D8146E382)|

**实现方案**

在不同横向断点下，动态控制[SideBarContainer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer)组件的showSideBar和sideBarWidth属性实现目标效果。

**示例代码**

```TypeScript
SideBarContainer(this.mainWindowInfo.widthBp === WidthBreakpoint.WIDTH_SM ? SideBarContainerType.Overlay :
  SideBarContainerType.Embed) {
  Column() {
    // ...
  }
  .backgroundColor($r('app.color.common_background'))

  Column() {
    // ...
  }
  .backgroundColor('#FDBFFC')
  .padding({
    top: this.getUIContext().px2vp(this.mainWindowInfo.avoidSystem?.topRect.height) + 12,
    bottom: this.getUIContext().px2vp(this.mainWindowInfo.avoidNavigationIndicator?.bottomRect.height),
    left: 16,
    right: 16
  })
}
.showSideBar(this.isShowingSidebar)
.sideBarWidth(new WidthBreakpointType('80%', '50%', '40%', '40%').getValue(this.mainWindowInfo.widthBp))
.controlButton({ top: this.getUIContext().px2vp(this.mainWindowInfo.avoidSystem?.topRect.height) + 12 })
```

### 单栏与双栏

单/双栏基于横向断点，动态控制导航栏的显示模式，实现二分栏布局。

**布局效果**

|横向断点|sm|md|lg|
|:---|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|属性|导航栏和内容区单栏显示|当设备宽度≥600vp，高宽比<1.2时，导航栏和内容区分栏显示 导航栏与内容区推荐比例1:1|当设备宽度≥600vp，高宽比<1.2时，导航栏和内容区分栏显示 导航栏与内容区推荐比例1:2|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/v-DjTiVNSz-evVCUz7sSbQ/en-us_image_0000003600200069.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B735931169CE4A3326FB8077FBAB388C591A5D97FBB925430C281044EAD3BE7)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/4GiuUeT8SEaUIPwq7gaVlA/en-us_image_0000003600081581.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=30FF96768D092B85FA00F286A233907394FC5256E9976797E724DE5D42F1A51C)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/mUom3OluSZWwJdiWNcJ1HQ/en-us_image_0000003600141528.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=2259A7600FC19BEAF2586F5A00CD9FD621169436517CCED4EBD363D4FB1FCEA9)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/lZsjeq9UQWGDYjkmt4tQBQ/en-us_image_0000003600200070.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A15679A7C51487BF3E09395E50F36430B85206C3957DE27E9D66EDA5C0C87BF)|

**实现方案**

设置不同横向断点下，[Navigation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation)组件的mode属性实现目标效果。

**示例代码**

1. 根据判断条件"设备宽度≥600vp，高宽比<1.2"，计算是否需要分栏展示，当需要分栏展示时，计算导航栏与内容区占位比例。

   ```TypeScript
   public onWindowSizeChange: (windowSize: window.Size) => void = (windowSize: window.Size) => {
     this.mainWindowInfo.windowSize = windowSize;
     this.mainWindowInfo.widthBp = this.uiContext?.getWindowWidthBreakpoint() ?? WidthBreakpoint.WIDTH_XS;
     this.mainWindowInfo.heightBp = this.uiContext?.getWindowHeightBreakpoint() ?? HeightBreakpoint.HEIGHT_SM;
     let screenRatio: number = 0;
     try {
       let windowProperties = this.mainWindow.getWindowProperties();
       this.mainWindowInfo.widthVp = this.uiContext?.px2vp(windowProperties.windowRect.width) ?? 0;
       screenRatio = windowProperties.windowRect.height / windowProperties.windowRect.width;
     } catch (error) {
       let err = error as BusinessError;
       hilog.error(0x0000, 'WindowUtil', `Failed to get windowProperties. Code: ${err.code}, message: ${err.message}`);
     }

     this.mainWindowInfo.isSplitMode = screenRatio < DoubleColumnConstants.HEIGHT_TO_WIDTH_RATIO_120_PERCENT &&
       this.mainWindowInfo.widthVp >= DoubleColumnConstants.WIDTH_VP_600VP;
     // ...

     if (this.mainWindowInfo.isSplitMode) {
       if (this.mainWindowInfo.widthBp === WidthBreakpoint.WIDTH_MD) {
         this.mainWindowInfo.navBarWidth = DoubleColumnConstants.NAVBAR_SPLIT_MD_WIDTH;
       } else {
         this.mainWindowInfo.navBarWidth = DoubleColumnConstants.NAVBAR_SPLIT_LG_XL_WIDTH;
       }
     }
   };
   ```

2. 动态设置Navigation模式与Navigation组件导航栏与内容区占位比例。

   ```TypeScript
   Navigation(this.pathStack) {
     // ...
   }
   .mode(this.mainWindowInfo.isSplitMode ? NavigationMode.Split : NavigationMode.Stack)
   .navBarWidth(this.mainWindowInfo.navBarWidth)
   ```

> 说明
>
> 单/双栏与侧边栏的主要区别是单/双栏的导航栏能够控制内容区的路由跳转，例如商品列表与商品详情；侧边栏通常不控制内容区展示的内容，例如图文详情与评论区。

### 二分栏典型场景------聊天

某些应用在双栏布局下支持通过右侧内容区链接跳转至其扩展页面并单栏展示。以社交应用为例，在横向断点为md、lg和xl时，左侧导航栏为聊天列表，右侧内容区显示聊天框，包括文字信息和商品链接；当用户在右侧单击商品链接时，可进入单栏模式，全屏展示对应的商品扩展区页面，同时隐藏原聊天页，实现沉浸式浏览体验。

**布局效果**

|横向断点|sm|md|lg/xl|
|:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|属性|导航栏和内容区单栏显示|当设备宽度≥600vp，高宽比<1.2时，导航栏和内容区分栏显示，内容扩展区单独展示 导航栏与内容区推荐比例1:1|当设备宽度≥600vp，高宽比<1.2时，导航栏和内容区分栏显示，内容扩展区单独展示 导航栏与内容区推荐比例1:2|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/JfABu7wkRBmlv0xiYJ9a6g/en-us_image_0000003600081582.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=56058A59CBCCF9D3F28963AE517A8F1352B08F95D05E189B65E6606297A9D9E7) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/aY9Geb3QTYCJQ4h7g8LM_w/en-us_image_0000003600141529.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=94EB1A88EAB32AADDA183D41CDCB80221792D6EC02AFB84B854D21087FE724C6) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/XXMv0_AvTGWMTOp8HmSGTQ/en-us_image_0000003600200071.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=0525812A4AB67B063D92D3DFA6064508B56B87AB187FD69D42504B4D26CFD815)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/_DunF6uyQ_OGtTse2mbV_A/en-us_image_0000003600081583.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=70F34C0481318D224B30D9B3E67DF9F6F2AB8E2DA1BBA984FF6DEEF22965057E) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/At1DLkrFQledD8NwKWCPrg/en-us_image_0000003600141530.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=A28F0049E8A15B280C71D86C46D84F6872BC8266A0698D4583ABF3BFDDB3B8DF)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/3QMU_xvzRWWp9Fud4aGD8Q/en-us_image_0000003600200072.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=E678CE48DDD809570F506EC57CF48DEB3A70B468287787B0D9EAAC5C2A46C76B) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/IiA_OvZgS8etAH_tKLDCMA/en-us_image_0000003600081584.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA9C2002CE38045D8781FCBE0318436A5080C9B78639E0918B1E589F062BEA02)|

**实现方案**

使用[Navigation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation)组件，动态控制其[mode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation#mode9)，在路由时切换单双栏显示。聊天列表作为Navigation导航栏，通过单击不同列表条目实现右侧Navigation内容区的路由控制，这种分栏路由模式为NavigationMode.Split。单击商品链接时，设置全屏变量isNavFullScreen为true，切换Navigation为单栏展示，此时路由模式为NavigationMode.Stack。路由返回时，isNavFullScreen变量改为false，路由重新切换为NavigationMode.Split。

对于聊天页面的双栏路由模式切换，开发者可以抽象为：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/_9mQuNsHTqqNJ_V6H_A8Cg/en-us_image_0000003600141531.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=319FDF1AB0F4448BAD03B1EF2A0CC6A376E795A5E9DB0416C11D96431EAE355E)

**示例代码**

```TypeScript
@Builder
PageMap(name: string) {
  if (name === 'conversationDetail') {
    ConversationDetail({
      // ...
    })
  } else if (name === 'conversationDetailNone') {
    ConversationDetailNone();
  } else if (name === 'productPage') {
    ProductPage({
      // ...
    })
  }
}

build() {
  Navigation(this.pathStack) {
    ConversationNavBarView({
      mainWindowInfo: this.mainWindowInfo,
      pageInfos: this.pageInfos,
      pathStack: this.pathStack,
    })
  }
  .mode((this.mainWindowInfo.isSplitMode && !this.isNavFullScreen) ? NavigationMode.Split : NavigationMode.Stack)
  // ...
  .navBarWidth(this.mainWindowInfo.navBarWidth)
  .navDestination(this.PageMap)
}
```

### 二分栏典型场景------边看边评

部分视频应用在双栏布局中，支持用户同时观看视频和阅读评论。当设备宽度≥840vp，高宽比≥0.5且＜1.2时，使用双栏显示，左侧区域为视频界面，右侧内容区显示评论区；用户单击评论区按钮时，进入单栏模式，全屏显示视频，实现沉浸式观影体验，再次单击可打开评论区。当设备宽度<840vp或高宽比<0.5或≥1.2时，使用单栏显示，界面上方为视频区域，界面下方为评论区。

**布局效果**

|横向断点|sm|md|lg/xl|
|:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|属性|导航栏和内容区单栏显示|导航栏和内容区单栏显示|当设备宽度≥840vp，高宽比≥0.5且＜1.2时，导航栏和内容区分栏显示 导航栏与内容区比例按需设置，此案例右侧评论区宽度固定320vp|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/-P7ARDE_Rqy0JjLABe-vNw/en-us_image_0000003600200073.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7B77AC23B3FE49ED6766D04F757F4011A23CAFE31C7561DFC8D81EE869206DD)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/7Glx0L7BR5qkpmLhGZXDrQ/en-us_image_0000003600081585.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DB45AEDE6FC603AB7F8AB5F0BF1C37707183A27E247FAB2587ACD59CC1C1EF0)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/neLbaA1PRX63pgRfNGaCOw/en-us_image_0000003600141532.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=4799930C20C2B5A2D0ED138A0F00262C3BF308A2B381AF8584800F916885DE81) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/Ce6ShkwqTveTIfW2yChDoQ/en-us_image_0000003600200074.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=703796E24DC43308598DAECACC9207979A94835DB8A49AE5F69B1D37E9DF2CB6)|

**实现方案**

使用[Navigation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation)组件动态控制[mode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation#mode9)，根据设备宽度变化切换单栏或双栏展示。当设备宽度≥840vp、高宽比≥0.5且<1.2、isShowComment为true时，采用双栏展示，左侧为视频界面，右侧为评论区内容，路由模式为NavigationMode.Split。单击关闭评论区按钮时，设置isShowComment为false并返回上一路由，路由模式切换为NavigationMode.Stack，全屏显示视频。再次单击评论区按钮，设置isShowComment为true并加载评论区路由，路由模式变为NavigationMode.Split。当设备宽度或高宽比不满足边看边评显示条件时，路由模式切换为NavigationMode.Stack，导航栏上方为视频区，下方为评论区，此时评论区无法打开或关闭。

对于边看边评的多分栏模式变化，开发者可参考下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/ihlnpFCJTI601dFIFKXpJQ/en-us_image_0000003600081586.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BE30C984FDF8540C9CEB13A1FBC84ECEACB3B3EAEAE970E364FEB6769F1B6E3)

**示例代码**

1. 根据判断条件"设备宽度≥840vp，高宽比≥0.5且<1.2"，计算是否需要分栏展示。

   ```TypeScript
   public onWindowSizeChange: (windowSize: window.Size) => void = (windowSize: window.Size) => {
     // ...
     this.mainWindowInfo.isVideoCommentScene =
       this.mainWindowInfo.widthVp >= DoubleColumnConstants.WIDTH_VP_840VP &&
       (screenRatio >= DoubleColumnConstants.HEIGHT_TO_WIDTH_RATIO_50_PERCENT &&
         screenRatio < DoubleColumnConstants.HEIGHT_TO_WIDTH_RATIO_120_PERCENT);
     // ...
   };
   ```

2. 动态设置Navigation模式，并设置Navigation组件内容区固定宽度为320vp。

   ```TypeScript
   Navigation(this.pathStack) {
     // ...
   }
   .mode((this.mainWindowInfo.isVideoCommentScene && this.isShowComment) ? NavigationMode.Split : NavigationMode.Stack)
   .navBarWidth(this.mainWindowInfo.widthVp - DoubleColumnConstants.NAV_CONTENT_320VP_WIDTH)
   ```

### 三分栏

三分栏基于横向断点，动态控制导航栏的显示模式和侧边栏是否显示，实现三分栏布局。

**布局效果**

|横向断点|sm|md|lg|
|:---|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|属性|默认不显示侧边栏 侧边栏覆盖导航栏 侧边栏宽度80% 导航栏和内容区单栏显示|默认不显示侧边栏 侧边栏覆盖导航栏 侧边栏宽度50% 当设备宽度≥600vp，高宽比<1.2时，导航栏和内容区分栏显示 导航栏与内容区比例按需设置|默认显示侧边栏 侧边栏嵌入导航栏 侧边栏宽度20% 当设备宽度≥600vp，高宽比<1.2时，导航栏和内容区分栏显示 导航栏与内容区比例按需设置|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/nuttuR0QTs-gndi3bSfTig/en-us_image_0000003600141533.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1C6C48BAB8629CE139EDAEF0DB46964B93F6E116EC16FC21108505B75A12556)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/5ffVERCyQ2CUr-d3tv-9Pw/en-us_image_0000003600200075.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0C2E1ACA6198D68304E0809FCC23606D7D19CECE176EC0D2C3E67F2890C3D07)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/yFKG7hlCQlO1dv6iXF-IGw/en-us_image_0000003600081587.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=3EF5DA84FBAF62D9EF23E8CD70E123EB947C40EC3795647652DBEEF61DB1ECA7)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/P-uoJznES06Yk2IDqm3ubA/en-us_image_0000003600141534.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=189D7D16D3F02C77FCA89551900D7524C5E0E30F2AF26F107F5F8857283C3C3A)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/T84jH2qsThCKAkTCA1kpGg/en-us_image_0000003600200076.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E4A182E6ACED2EE3EF962B8AC64EAFC472D8E1D86479BF7DDD6080C7F209DB8)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/BS9IOYBjQHKDjiLX6dz3XA/en-us_image_0000003600081588.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2BBA5C64E4B46B7EF825324A90B38DBC4DD6524769E452F87669956811EE784)|

**实现方案**

在不同横向断点下，动态控制[SideBarContainer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer)组件的showSideBar、sideBarWidth属性，和[Navigation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation)组件的mode、navBarWidth属性实现目标效果。

**示例代码**

```TypeScript
SideBarContainer(new WidthBreakpointType(SideBarContainerType.Overlay, SideBarContainerType.Overlay,
  SideBarContainerType.Embed, SideBarContainerType.Embed).getValue(this.mainWindowInfo.widthBp)) {
  Column() {
    // ...
  }
  // ...

  Column() {
    Navigation(this.pathStack) {
      NavigationBarView({
        mainWindowInfo: this.mainWindowInfo,
        pageInfos: this.pageInfos,
        pathStack: this.pathStack,
        isShowingSidebar: this.isShowingSidebar,
        isTriView: true
      })
    }
    .width('100%')
    .height('100%')
    .mode(!this.mainWindowInfo.isSplitMode ? NavigationMode.Stack : NavigationMode.Split)
    .navBarWidth(this.mainWindowInfo.widthBp === WidthBreakpoint.WIDTH_MD ? '50%' : '40%')
    .navDestination(this.PageMap)
    .backgroundColor('#B8EEB2')
  }
  // ...
}
.showSideBar(this.isShowingSidebar)
.sideBarWidth(new WidthBreakpointType('80%', '50%', '20%', '20%').getValue(this.mainWindowInfo.widthBp))
```

### 三分栏典型场景------邮箱

在邮箱场景中，单栏状态下，默认展示收件箱页，当选择邮件对象后，展示邮件详情页。双栏和三栏状态下，右侧默认不展示邮件详情页，当选择邮件对象后，右侧展示邮件详情页。

**布局效果**

|横向断点|sm|md|lg/xl|
|:------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|效果图（默认）|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/b_a2NKmhQWOEKJKWoRKWgA/en-us_image_0000003600141535.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=12D8E2E79148973C6A45E3A3F7911E33C6BFC0B5CEC6244E980BBA437D8A7C12)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/0ZWyPZ3qTaqUKAyxSHGNIQ/en-us_image_0000003600200077.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AA2409D0674206196892B0BEC1763A5C5AA2BA158684B7958C594584E23B0CD)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/89kqQSpMRXKblTXj1B5oZQ/en-us_image_0000003600081589.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE299B7C199EF77D95EF28ED2F66FC887523DD7039E5A775E73E075024C860F3)|
|效果图（内容）|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/WPJZcf9KQAKh8Jn_YuwviA/en-us_image_0000003600141536.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=35AA8AC16E439DC2CE178FF0703959F837C981CBE43B187AC8AF6DD7B615A645)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/UQvy06qfR224JD2-Sd-E-A/en-us_image_0000003600200078.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC1C01D6FB04A2094E659F25239C1DE39AC3D3B5DD963EC04B1A9661FCAE8390)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/JtNd4heiSgqLy4NI4LC01A/en-us_image_0000003600081590.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=778B0146A17F688B6A2EC417AED2F3AA0984A7327E22DBF861D447E17AA107CB)|

邮箱分为三个层级目录：第一层为账户信息，第二层为收件箱（一个账户信息对应多条邮件信息），第三层为邮件详情。根据内容的重要性，开发者在单栏模式下显示收件箱，单击具体邮件后，显示邮件详情，在双栏模式下显示收件箱和邮件详情，在三栏模式下显示账户信息、收件箱和邮件详情。

对于邮箱页面的一多分栏变化，开发者可以抽象为：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/EtxH9l73R_upGAyKX61fdA/en-us_image_0000003600141537.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC0583B81D5E35847D4F3731F49F205AE608801ED4672382EE8214D65DD44501)

**示例代码**

* 对SideBarContainer组件的showSideBar属性进行赋值，如果横向断点为lg或xl，则默认显示侧边栏，反之，则默认不显示。

  ```TypeScript
  build() {
    GridRow() {
      GridCol({ span: { sm: 12, md: 12, lg: 12, xl: 12 } }) {
        SideBarContainer(new WidthBreakpointType(SideBarContainerType.Overlay, SideBarContainerType.Overlay,
          SideBarContainerType.Embed, SideBarContainerType.Embed).getValue(this.mainWindowInfo.widthBp)) {
          // Area A
          Column() {
            MailSideBar()
          }
          .width('100%')
          .height('100%')
          .backgroundColor($r('sys.color.gray_01'))

          // Area B+C
          Column() {
            Stack() {
              MailNavigation({
                mainWindowInfo: this.mainWindowInfo,
                pageInfos: this.pageInfos,
                pathStack: this.pathStack,
              })
                .margin({ top: 18 })
                .padding({ left: this.getUIContext().px2vp(this.mainWindowInfo.avoidSystem?.topRect.left) })
              // ...
            }
          }
          .width('100%')
          .height('100%')
        }
        .showSideBar(this.isShowingSidebar)
        // ...
      }
    }
    .width('100%')
    .height('100%')
  }
  ```

* 在SideBarContainer组件内容区中使用Navigation组件，对Navigation组件的mode属性进行赋值，如果断点为sm或xs，则为单栏，反之则为双栏。

  ```TypeScript
  build() {
    Navigation(this.pathStack) {
      // ...
    }
    .mode(!this.mainWindowInfo.isSplitMode ? NavigationMode.Stack : this.notesNavMode)
    .navDestination(this.myRouter)
    // ...
  }
  ```

### 三分栏典型场景------日历

在三分栏的单栏布局中，通常展示的重点是Navigation的内容区。但在某些场景下，内容区的优先级低于导航区，例如日历日程功能。在这种情况下，单栏布局会优先展示日历（即Navigation的导航区）。效果如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/CgVpt_xcQ3SHDpTXWSvkgQ/en-us_image_0000003600201079.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=03BEE87EA5466084F4CFE08962E29E0680E24E917B90CC3D6BA685D94CF2D424)

日历日程分为三个层级，账户信息->日历->日程，开发者通常在单栏显示日历，双栏显示日历、日程，三栏显示账户信息、日历、日程。日历日程页面与邮箱页面的主要区别在于，日历日程页面的单栏页面重点显示Navigation导航栏，邮箱页面的单栏重点显示Navigation内容区。

**布局效果**

|横向断点|sm|md|lg/xl|
|:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/XdHlqZO_RhyB5tj8IfGKbg/en-us_image_0000003600081591.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=F27A69AAC049C837EB4B16A25E5E93CEC2DFF8EB8A738C5B8BA8B73BEA7935D3)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/JB6ShHQ4QweZ9l5VTBpjVA/en-us_image_0000003600141538.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=018C0A4A8B36977EB3D18C227EA2332BC94EEC477BA8735D26714A68E01F0CA7)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/tE8aFNmLSbGvU3p72dx8Ig/en-us_image_0000003600201080.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8EBA7AC25BE670A5A6B4ADFD4033D34F68C538C515F7B559C47C94E6E691575)|

**示例代码**

在Navigation的onNavigationModeChange属性中进行判断，当Navigation首次显示或单双栏状态发生变化时。

* 如果是单栏，则清空PathInfo路由，Navigation的内容区不显示，即可实现单栏显示Navigation导航栏的目的。

* 如果为双栏，则重新向PathInfo路由中push内容区参数，即可实现Navigation内容区显示具体日程的目的。

  ```TypeScript
  Row() {
    // ...

    if (this.mainWindowInfo.widthBp !== WidthBreakpoint.WIDTH_SM) {
      Column() {
        // ...
      }
      // ...
      .onClick(() => {
        if (this.navMode === NavigationMode.Split) {
          this.navMode = NavigationMode.Stack;
        } else if (this.navMode === NavigationMode.Stack && this.selectedItem.isTrip) {
          this.navMode = NavigationMode.Split;
        }
      })
    }
    // ...
  }
  // ...
  Navigation(this.pathStack) {
    CalendarView({
      mainWindowInfo: this.mainWindowInfo,
      pathStack: this.pathStack,
    })
  }
  .navDestination(this.pageMap)
  .mode(!this.mainWindowInfo.isSplitMode ? NavigationMode.Stack : this.navMode)
  // ...
  .onNavigationModeChange((mode: NavigationMode) => {
    if (this.mainWindowInfo.widthBp === WidthBreakpoint.WIDTH_SM || mode === NavigationMode.Stack) {
      this.pathStack.clear();
    } else if (mode === NavigationMode.Split) {
      this.pathStack.pushPath({ name: this.selectedItem.date, param: this.selectedItem }, false);
    }
  })
  ```

## 挪移布局

挪移布局是指在空间充足时，通过调整组件的位置与展示方式，在左右布局与上下布局之间切换，用以展示更多内容或提高用户体验。常用的挪移布局包括插图和文字组合布局、底部/侧边导航。

### 插图和文字组合布局

插图和文字组合布局基于横向断点，设置组件所占不同的栅格数，实现左右布局与上下布局的切换。

**布局效果**

|横向断点|sm|md|lg|
|:---|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|属性|整个窗口划分为4栅格，歌单封面区（蓝）占4栅格，歌曲列表区（粉）占4栅格|整个窗口划分为8栅格，歌单封面区（蓝）占4栅格，歌曲列表区（粉）占4栅格|整个窗口划分为12栅格，歌单封面区（蓝）占4栅格，歌曲列表区（粉）占8栅格|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/AqwDKI2-R4CvDDZC7ZRNtA/en-us_image_0000003600081592.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=64FFA4C923B2C008FD6B5EE59F3C6D163B94E3B08CE4977AE9F8FC995F562C31)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/55iDTyYvQ4WJe1o51I7CsQ/en-us_image_0000003600141539.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD4151989302A32C8E680C4139A1AD14F1200A5F028A3209D2DF367AEE6F073C)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/hI3eIMf1QWyB7flEtN8phw/en-us_image_0000003600201081.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FA80D017DDEA683A42C49ECB7CF862FCA7BA700851FFA81AA9A5FD103E0CA0F)|

**实现方案**

设置不同横向断点下，[GridRow](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-gridrow)组件的columns、breakpoints属性，和[GridCol](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-gridcol)组件的span属性实现目标效果。

**示例代码**

```TypeScript
GridRow({
  columns: { xs: 4, sm: 4, md: 8, lg: 12, xl: 12 },
  gutter: 0,
  breakpoints: { value: ['320vp', '600vp', '840vp', '1440vp']},
  direction: GridRowDirection.Row
}) {
  GridCol({
    span: { xs: 4, sm: 4, md: 4, lg: 4, xl: 4 },
    offset: 0
  }) {
    // ...
  }
  .height(this.mainWindowInfo.widthBp === WidthBreakpoint.WIDTH_SM ? this.getGridColHeight() : '100%')
  .padding({ top: this.getUIContext().px2vp(this.mainWindowInfo.avoidSystem?.topRect.height) + 12})
  .backgroundColor('#AAD3F1')

  GridCol({
    span: { xs: 4, sm: 4, md: 4, lg: 8, xl: 8 },
    offset: 0
  }) {
    // ...
  }
  .backgroundColor(Color.Pink)
  .layoutWeight(1)
  .padding({ top: this.mainWindowInfo.widthBp === WidthBreakpoint.WIDTH_SM ? 0 :
    this.getUIContext().px2vp(this.mainWindowInfo.avoidSystem?.topRect.height) })
}
```

**其他说明**

此布局场景也常用于页面顶部页签与搜索框，具体可参考如下布局效果。

|横向断点|sm|md|lg|
|:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/N_OPHF8JQI-mpEAUCnZIjw/en-us_image_0000003600081593.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=996F5E56A12E09C402CE2803775A8340DDBFFE8FB49F0F681557FB98A5026101)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/gXD5Gf2XQqOHVxxt3E7lGw/en-us_image_0000003600141540.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C240EAD0CDCAD7E3040EFED26B89D0105343FC5F9BA5A3F98E774EA8EE10AB1)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/GXOIGVXRT9esYbuDTtVETg/en-us_image_0000003600201082.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=651F6B65266844261B4E6D1EDBA7F5D34FF901D9103D2AAED76DED0F0DDAC2AD)|

### 底部与侧边导航

底部/侧边导航基于横向断点，设置导航栏的位置与方向，实现上下布局与左右布局的切换。

电脑设备上的商务办公、实用工具垂类应用开发中，常使用侧边分级导航展示多级目录。而在一多开发时，侧边分级导航并不一定适用于手机、平板等设备，若需要实现导航栏内的分级效果，比较复杂。

当前系统支持手机、折叠屏、平板和电脑四种产品形态，分别对应sm、md、lg和xl四个断点，下文将实现不同断点下的分级导航栏。

**布局效果**

|横向断点|sm|md|lg|xl|
|:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|属性|分级导航由底部一级导航栏和顶部二级页签组成|分级导航由底部一级导航栏和顶部二级页签组成|分级导航由侧边一级导航栏和顶部二级页签组成|通过侧边栏显示一级和二级导航|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/5YqslDiHTticf-KNHnk4KA/en-us_image_0000003600081594.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=D937023F754387D72241C0FC0DB54E80704FD8D1183936640A203E15E71E8484)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/7YLnn1WSQtWMaVQVHG_LxA/en-us_image_0000003600141541.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=41E7B2B0DAC176CC1B6392885BE0F788DF911C0939D09E0C5536CC39379A116D)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/fGobpbvDTMuO-zrCbBF3rg/en-us_image_0000003600201083.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=936EF5F68B529263CE047FF4DA31D6550290E1F05E638801C6A3BA8211978D19)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/F40KK-o3Sf-oZFPBukZzbg/en-us_image_0000003600081595.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=C720C1DA214E3454726A1DAC8F4642D6774334DA0CA4C1BC890042D051902D34)|

当断点为sm或md时，显示底部导航和顶部页签；当断点为lg时，显示左侧导航；当断点为xl或设备为电脑时，侧边显示一级和二级导航。

**实现方案**

开发一多分级导航栏时，需要实现4种断点下的一多效果：

* 订阅窗口尺寸变化，更新断点，触发页面布局更新。

* 在sm和md断点下，分级导航由底部一级导航栏和顶部二级页签组成。

* 在lg断点下，分级导航由侧边一级导航栏和顶部二级页签组成。

* 使用电脑设备或xl断点下，通过侧边栏显示一级和二级导航。

设置不同横向断点下，[Tabs](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-tabs)组件的barPosition、vertical、barHeight、barWidth和barMode属性实现目标效果。

**示例代码**

在sm、md和lg断点下，在首页调用Tabs组件，渲染一级导航目录信息到页签，并在内容区域调用已实现的页面视图，实现页面效果

```TypeScript
// entry/src/main/ets/view/TabsView/TabsView.ets
Tabs({
  barPosition: this.mainWindowInfo.widthBp === WidthBreakpoint.WIDTH_LG ? BarPosition.Start : BarPosition.End
}) {
  TabContent() {
    TopTabView({
      pageInfos: this.pageInfos,
      mainWindowInfo: this.mainWindowInfo,
      firstLevelIndex: this.firstLevelIndex,
      tabData: this.tabData
    })
  }
  .tabBar(this.tabBuilder(this.firstTabList[0], 0))

  TabContent()
    .tabBar(this.tabBuilder(this.firstTabList[1], 1))

  TabContent()
    .tabBar(this.tabBuilder(this.firstTabList[2], 2))

  TabContent()
    .tabBar(this.tabBuilder(this.firstTabList[3], 3))
}
.barBackgroundColor('#CCF1F3F5')
.barWidth(this.mainWindowInfo.widthBp === WidthBreakpoint.WIDTH_LG ? 96 : '100%')
.barHeight(this.mainWindowInfo.widthBp === WidthBreakpoint.WIDTH_LG ? '100%' : 56 + this.getUIContext().px2vp(this.mainWindowInfo.avoidNavigationIndicator?.bottomRect.height))
.barMode(this.mainWindowInfo.widthBp === WidthBreakpoint.WIDTH_LG ? BarMode.Scrollable : BarMode.Fixed,
  { nonScrollableLayoutStyle: LayoutStyle.ALWAYS_CENTER })
.barBackgroundBlurStyle(BlurStyle.COMPONENT_THICK)
.vertical(this.mainWindowInfo.widthBp === WidthBreakpoint.WIDTH_LG)
.onChange((index: number) => {
  this.firstLevelIndex = index;
})
```

在xl断点下或使用电脑设备，首页调用SideBarContainer组件，传入侧边栏区域组件和内容区域组件。此时可以结合[@State装饰器：组件内状态](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-state)和[@Link装饰器：父子双向同步](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-link)，同步所需要的参数信息，如当前选中的一级目录索引和二级目录索引，可以用于呈现与页签强相关的页面内容。

```TypeScript
// entry/src/main/ets/view/TabsView/TabsView.ets
if ((this.mainWindowInfo.widthBp === WidthBreakpoint.WIDTH_LG ||
  this.mainWindowInfo.widthBp === WidthBreakpoint.WIDTH_XL) && deviceInfo.deviceType === '2in1') {
  // Use SideBarContainer at XL breakpoint.
  SideBarContainer(SideBarContainerType.Embed) {
    TabSideBarView({
      firstLevelIndex: this.firstLevelIndex,
      secondLevelIndex: this.secondLevelIndex,
      tabData: this.tabData,
      firstTabList: this.firstTabList
    })
    Column() {
      Row() {
        // ...
        Text(this.tabViewModel.getTabNameOfSecondLevel(this.tabViewModel.getTabNameOfFirstLevel(this.firstLevelIndex),
          this.secondLevelIndex))
          .fontSize('20fp')
          .fontWeight(700)
          .margin({
            left: 16,
          })
      }
      .padding({
        top: 60,
        bottom: 14,
      })

      VideoInfoView({
        mainWindowInfo: this.mainWindowInfo,
        firstLevelIndex: this.firstLevelIndex,
        secondLevelIndex: this.secondLevelIndex
      })
    }
    .alignItems(HorizontalAlign.Start)
  }
  .autoHide(false)
  .divider({ strokeWidth: 0.3 })
  .showControlButton(false)
  .sideBarWidth(240)
  .minSideBarWidth(240)
  .maxSideBarWidth(240)
} else {
  // ...
}
```

## 缩进布局

缩进布局是指在空间充足时，组件居中展示并在两侧留白，通过调整内容的缩进来建立视觉层次结构，提高可读性和美观性。常用的缩进布局包括单列列表布局。

### 单列列表布局

单列列表布局基于横向断点，设置栅格子组件所占的栅格列数和偏移列数，实现缩进布局。

**布局效果**

|横向断点|sm|md|lg|
|:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|属性|整个窗口划分为4栅格，单列列表占4列，偏移0列|整个窗口划分为8栅格，单列列表占6列， 两侧各偏移1列|整个窗口划分为12栅格，单列列表占8列，两侧各偏移2列|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/rEaCno76RG-QOpvoVYqQZg/en-us_image_0000003600141542.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=87789D714AF8C4B03880B465A78921A0000D49B7EFBB7D6A17943AC3B59527FE)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/7Jhp4MW-TeexXGfyKRoVZQ/en-us_image_0000003600201084.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=03CE5277A11640C60F74A267774B7AA468A6542588A3A698C455636234B66A15)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/Jz7qpnNTQP6BxCI_ovFhiA/en-us_image_0000003600081596.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F1005CC0F928191D2083D28D5D6823DBBC51504B2693873FFD0A999117633ED)|

**实现方案**

设置不同横向断点下，[GridRow](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-gridrow)组件的columns、breakpoints属性和[GridCol](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-gridcol)组件的span、offset属性实现目标效果。

**示例代码**

```TypeScript
GridRow({
  columns: { xs: 4, sm: 4, md: 8, lg: 12, xl: 12 },
  gutter: 0,
  breakpoints: { value: ['320vp', '600vp', '840vp', '1440vp']},
  direction: GridRowDirection.Row
}) {
  GridCol({
    span: { xs: 4, sm: 4, md: 6, lg: 8, xl: 8 },
    offset: { xs: 0, sm: 0, md: 1, lg: 2, xl: 2 }
  }) {
    // ...
  }
  .width('100%')
  .height('100%')
}
```

## 示例代码

* [基于一多能力实现响应式布局](https://gitcode.com/harmonyos_samples/ResponsiveLayout)

