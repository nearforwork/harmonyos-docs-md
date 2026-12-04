# 页面布局场景

HarmonyOS基于"一次开发，多端部署"的理念设计了响应式布局，旨在帮助开发者高效构建适应不同设备的应用界面。系统通过统一的UI框架、响应式布局能力------[断点](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout#section1532120147301)和[栅格](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout#section1061332817545)，让应用页面能够根据代码的差异化实现自动适应从手机、折叠屏、平板到电脑等各种终端形态。

响应式布局方式包含四种：[重复布局](#section381193213517)、[分栏布局](#section11897247142110)、[挪移布局](#section454920411796)和[缩进布局](#section74801750591)。

本文将从页面布局场景的角度，通过典型布局场景的示例，展示不同横向断点下界面的展示效果，并详细说明在多设备上的实现方案。本文主要覆盖手机、折叠屏、平板和电脑设备，旨在帮助开发者高效实现跨端布局开发。

|响应式布局方式|布局示例|典型布局场景|实现方案|
|:----------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------|:---------------------------------|
|[重复布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section198611812185)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/CXt-6BtTSDmWiPUmUCUXSA/zh-cn_image_0000002477212786.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=05653080F348CB83FA67785CDE71A662D7D2EB771FB3457B959F0229DE3FA768 "点击放大")|列表布局|List组件+断点|
|[重复布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section198611812185)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/CXt-6BtTSDmWiPUmUCUXSA/zh-cn_image_0000002477212786.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=05653080F348CB83FA67785CDE71A662D7D2EB771FB3457B959F0229DE3FA768 "点击放大")|瀑布流布局|WaterFlow组件+断点|
|[重复布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section198611812185)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/CXt-6BtTSDmWiPUmUCUXSA/zh-cn_image_0000002477212786.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=05653080F348CB83FA67785CDE71A662D7D2EB771FB3457B959F0229DE3FA768 "点击放大")|轮播布局|Swiper组件+断点|
|[重复布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section198611812185)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/CXt-6BtTSDmWiPUmUCUXSA/zh-cn_image_0000002477212786.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=05653080F348CB83FA67785CDE71A662D7D2EB771FB3457B959F0229DE3FA768 "点击放大")|网格布局|Grid组件+断点|
|[分栏布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section20649152191817)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/-XOph9VcSgmjPT2FS5AKeg/zh-cn_image_0000002669706430.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=9237242A93EBD883A588C9F38ECE8BEF4D38D77F6BA731D3891EC2C6DAB52033 "点击放大")|侧边栏|SideBarContainer组件+断点|
|[分栏布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section20649152191817)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/-XOph9VcSgmjPT2FS5AKeg/zh-cn_image_0000002669706430.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=9237242A93EBD883A588C9F38ECE8BEF4D38D77F6BA731D3891EC2C6DAB52033 "点击放大")|单/双栏|Navigation组件+断点|
|[分栏布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section20649152191817)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/-XOph9VcSgmjPT2FS5AKeg/zh-cn_image_0000002669706430.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=9237242A93EBD883A588C9F38ECE8BEF4D38D77F6BA731D3891EC2C6DAB52033 "点击放大")|三分栏|SideBarContainer组件+Navigation组件+断点|
|[挪移布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section114691379188)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/QgholIRgTRu8_OyVUUp9eQ/zh-cn_image_0000002669546576.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5DF657E6993F7D48C3B9CF5D12AC027B338FD27760C00317180451E781DB75C "点击放大")|插图和文字组合布局|GridRow/GridCol组件+断点+栅格|
|[挪移布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section114691379188)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/QgholIRgTRu8_OyVUUp9eQ/zh-cn_image_0000002669546576.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5DF657E6993F7D48C3B9CF5D12AC027B338FD27760C00317180451E781DB75C "点击放大")|底部/侧边导航|Tabs组件+断点|
|[缩进布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section19655124713115)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/Joz65xtIR2-Kwt8uPwFHNg/zh-cn_image_0000002509292751.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA7363D4B4512FBC353F7722DBE65840ABBFB773F1EB609DA458F456CC48B3BD "点击放大")|单列列表布局|GridRow/GridCol组件+断点+栅格|

## 重复布局

重复布局是指在空间充足时，重复使用相同或相似的结构、组件或排列方式，用以展示更多内容、保持视觉一致性并提高用户体验。常用的重复布局包括列表布局、瀑布流布局、轮播布局和网格布局。

### 列表布局

列表布局基于横向断点，动态调整列数以实现重复布局。

**布局效果**

|横向断点|sm|md|lg|
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|属性|单列列表 行间距8vp|双列列表 列间距12vp 行间距12vp|三列列表 列间距12vp 行间距16vp|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/0uFnO2StRsuWmKLaCX_Xlw/zh-cn_image_0000002509087129.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=345160543736D3B87C6AFF54824529540579D5BBA603EE80DE6BA215315D7C3A "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/VERDiBvkR3i-693_vdZSCA/zh-cn_image_0000002509087131.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=88CAC07D982146440B0BCAD97B9DDDAE2A8CF7BE7B1618DF1DE490D90AF59B8E "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/4Wt0L0lBSsa6CeRDnGLbvA/zh-cn_image_0000002477007158.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=B70FC959D9552FDAD0CC8A06273EC22FB587378603950EEE8E1ADD76D6C9421D "点击放大")|

**实现方案**

设置不同横向断点下，[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件的lanes、space属性实现目标效果。

**示例代码**

```typescript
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
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|属性|双列布局|三列布局|四列布局|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/i-H5-t05TEmt_fclqU3w0A/zh-cn_image_0000002477167134.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D586FE45099CAF1D4AAC2A2BECE63A01368A2C0FB6D1313154971AD88956C23 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/uGmsh0muSTGbb2LiZ3mEMg/zh-cn_image_0000002509247103.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D8AA52A35B258A3338741456C2A624BEB203BAC936D3445F188ACA1595780A7 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/t4PzK098SFW9FjMzS3C8Fg/zh-cn_image_0000002477167142.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=16C682136FAB2398C77F1F6575C16E247FB497AE88A9AC6725F10A43CCD49541 "点击放大")|

**实现方案**

设置不同横向断点下，[WaterFlow](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-waterflow)组件的columnsTemplate属性实现目标效果。

**示例代码**

```typescript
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
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|属性|展示一个元素 无前后边距 显示圆点指示器|展示两个元素 前后边距12vp 不显示圆点指示器|展示三个元素 前后边距64vp 不显示圆点指示器|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/tpbOBXzzTn6s0vYXExnMdw/zh-cn_image_0000002509247113.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=14F00D44C7099CB7AE623312E47FEDFF4BD97C33D5C5545577E58E4B5F683298 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/OUkoD6BgSuyHtCL47xVp8g/zh-cn_image_0000002509087149.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=2566323685E190C3FED7D08813211A01A469789C6F59D39D282E9404FFEBDA46 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/3sEvPTYVTbqC6dEIBEn71w/zh-cn_image_0000002477007180.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C57A5A21697FEB313E5F0DF33E8882B66E620E1EACF80F4DC958AC6CCDE1B8E "点击放大")|

**实现方案**

设置不同横向断点下，[Swiper](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper)组件的displayCount、prevMargin、nextMargin和indicator属性实现目标效果。

**示例代码**

```typescript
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
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|属性|网格2行2列|网格2行3列|网格2行4列|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/G0E9VLDuSgOVfAm3AAx8Rg/zh-cn_image_0000002509087163.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1F026EAF5FC0B51560FFAB7EC69F7325373EBC43A525CF29E13760DA3490DC8 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/K6t7RVuKT2m5NlvxppVfkQ/zh-cn_image_0000002477007190.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8C57C4ED9AEAF71B2C5BF9F94086EA6A521B9681C48EA747F4DD91353AF8949 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/4XMC-82NQc64FWMP3MeOAw/zh-cn_image_0000002509247141.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=267AE0B01DF4393FFA4AA3EAAEBE59894560CA01DDFB9AB099E3D24098E2F57A "点击放大")|

> 说明
>
> 网格布局将容器按行和列划分为规则的网格，每个子组件严格对齐，实现均分和占比能力，详情请参考[创建网格 (Grid/GridItem)](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-layout-development-create-grid)；瀑布流布局子组件高度支持自定义，无需对齐，适合展示高度不一的内容，详情请参考[创建瀑布流（WaterFlow）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-layout-development-create-waterflow)。

**实现方案**

设置不同横向断点下，[Grid](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid)组件的columnsTemplate属性实现目标效果。在不设置Grid组件行数的情况下，行数 = 展示元素数量 / 列数。Grid组件其他布局模式，请参考[rowsTemplate](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid#rowstemplate)。

**示例代码**

```typescript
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
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|属性|默认不显示侧边栏 侧边栏浮在内容区上 侧边栏宽度80%|默认显示侧边栏 侧边栏和内容区并列展示 侧边栏宽度50%|默认显示侧边栏 侧边栏和内容区并列展示 侧边栏宽度40%|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/y_Fep8B9RPiNMsT99RYbmw/zh-cn_image_0000002509087121.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCD8AD68D213DE9E7EADF0521472928B5BE2D0443EEBF6FB1BB67E792C145CF8 "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/FRZ-AdOFTTmTpSrFwaW9DA/zh-cn_image_0000002477007150.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=517676F4ACF5BBD296F2487050823978B0CB1BFB2FF533ED5C3BF172E60D2764 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/CS_MRessQe-G6qVLjp4jkw/zh-cn_image_0000002477167128.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8B65B46321C63ADDE377AB1BF0C401D99238134A451ADBCED8ABBDC1807C031 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/4CO2OnrRS7OM-qtRh5Edug/zh-cn_image_0000002509247093.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=80E6D567238C5AA84FBFDCF51509948540601055A078996197324CD5CA90C1AA "点击放大")|

**实现方案**

在不同横向断点下，动态控制[SideBarContainer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer)组件的showSideBar和sideBarWidth属性实现目标效果。

**示例代码**

```typescript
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
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|属性|导航栏和内容区单栏显示|当设备宽度≥600vp，高宽比<1.2时，导航栏和内容区分栏显示 导航栏与内容区推荐比例1:1|当设备宽度≥600vp，高宽比<1.2时，导航栏和内容区分栏显示 导航栏与内容区推荐比例1:2|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/lNBSPbc8Rhqa9Hx0MFcKog/zh-cn_image_0000002477167182.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=61DF0134FB100A89A9E43944BCA090030ECE5FC36BA843EDCEE38D660813495C "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/DLa_mNfxQ3WfVNpxj53JrA/zh-cn_image_0000002477007204.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DFEBF17F7B5031E16C54B3C29FD83058E8BDCB490E6F32A793BC1AC3D317C5C "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/WTIpcGAzTayINBGjkEbapA/zh-cn_image_0000002477167186.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=CED65C4BD8B39D038E469185C895BCE71BFC0C772CB6B15FC1D499BD3A39B854 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/MxPEdg45QxCmh9-31P01OA/zh-cn_image_0000002699306215.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA5CB36ADEF6107A2C3C6B43B581D136ABDBDFFE84A8FD6BCA967A3D9B4FEC06 "点击放大")|

**实现方案**

设置不同横向断点下，[Navigation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation)组件的mode属性实现目标效果。

**示例代码**

1. 根据判断条件"设备宽度≥600vp，高宽比<1.2"，计算是否需要分栏展示，当需要分栏展示时，计算导航栏与内容区占位比例。

   ```screen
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

   ```typescript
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
|:---|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|属性|导航栏和内容区单栏显示|当设备宽度≥600vp，高宽比<1.2时，导航栏和内容区分栏显示，内容扩展区单独展示 导航栏与内容区推荐比例1:1|当设备宽度≥600vp，高宽比<1.2时，导航栏和内容区分栏显示，内容扩展区单独展示 导航栏与内容区推荐比例1:2|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/XoD7IqKTRpCpf2Gvr-PT-A/zh-cn_image_0000002477212788.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D8E7D2E5855D4ED9FAF63712A8520072AB1E5594384CCEA6ADA50F66A503C79 "点击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/8qXPJw0zSMmQ0GNcEmqt6Q/zh-cn_image_0000002477052808.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B6D617F53287309C376E89239AC4D2740CDB9EE84A50510CD44B61679CD5B34 "点击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/XFIcN6o3R-KzFnRWOJkYXg/zh-cn_image_0000002509132783.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C484FC945D796310804130105CAFCBE9D7A1114A7FED1479BFE7485FFEFB358 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/zEo4w1GNQk2q1KgCkljcJQ/zh-cn_image_0000002509292753.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=755E90FB4BE21B112ABC8476FF3F9082A56CFB40079A79DC9AEA054148CF55AA "点击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/vdZE79QBTxaQuCG9hJY7dg/zh-cn_image_0000002513807549.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5C277784B2B1C167E88D9B466573BEDFA8FE8A1BCCF7BA0A807A452CFE84A16 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/ipvZ6gjJS_CLrv2QSz0TOQ/zh-cn_image_0000002699426305.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=6171B774C950B3DDCA2CE27CDEEDB921D6A4C333E8453B1C407FB0B9A3D77098 "点击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/kzHXrc_TRwCdMEWjhZ3wbA/zh-cn_image_0000002669706436.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=A119113CD8F961B182ED4DF487495A0AAEDC6439E3B24C4B1927D9F9E4064B95 "点击放大")|

**实现方案**

使用[Navigation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation)组件，动态控制其[NavigationMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation#mode9)，在路由时切换单双栏显示。聊天列表作为Navigation导航栏，通过单击不同列表条目实现右侧Navigation内容区的路由控制，这种分栏路由模式为NavigationMode.Split。单击商品链接时，设置全屏变量isNavFullScreen为true，切换Navigation为单栏展示，此时路由模式为NavigationMode.Stack。路由返回时，isNavFullScreen变量改为false，路由重新切换为NavigationMode.Split。

对于聊天页面的双栏路由模式切换，开发者可以抽象为：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/rm5zC5mTTjmV8N7uTAbFUg/zh-cn_image_0000002509292755.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0B48B27FDFF023F8CFCE6497299BB8A5E50B31F77F26E1A437A0B98F293AB42 "点击放大")

**示例代码**

```typescript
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
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|属性|导航栏和内容区单栏显示|导航栏和内容区单栏显示|当设备宽度≥840vp，高宽比≥0.5且＜1.2时，导航栏和内容区分栏显示 导航栏与内容区比例按需设置，此案例右侧评论区宽度固定320vp|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/fceliA7mQUO6_wShPwej-w/zh-cn_image_0000002669546584.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFCABEB3125F52A8D550D3D3CB0E1F5DC5FE8BAC4A86B01A67B43FDA2CC3F206 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/8d84a0MkQRuQOci-ujFpew/zh-cn_image_0000002699306219.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=40A33B6D099634F86D942D64B70F49659BDB3343BD0D1086E199E983AACDE160 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/fyMuMoIGTr6m1H3LyVEJjw/zh-cn_image_0000002699426311.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E73B711E9680173FB3F56614369060056EDE2949A8FBCC3728A4237A28E4CAD "点击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/20UD-nLuRla1c66Wlw_bmQ/zh-cn_image_0000002669706438.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=897A8C9937D3F214AF50614D762CC3607A5F9C3241BD7BEE32DCB92501473B12 "点击放大")|

**实现方案**

使用[Navigation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation)组件动态控制[NavigationMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation#mode9)，根据设备宽度变化切换单栏或双栏展示。当设备宽度≥840vp、高宽比≥0.5且<1.2、isShowComment为true时，采用双栏展示，左侧为视频界面，右侧为评论区内容，路由模式为NavigationMode.Split。单击关闭评论区按钮时，设置isShowComment为false并返回上一路由，路由模式切换为NavigationMode.Stack，全屏显示视频。再次单击评论区按钮，设置isShowComment为true并加载评论区路由，路由模式变为NavigationMode.Split。当设备宽度或高宽比不满足边看边评显示条件时，路由模式切换为NavigationMode.Stack，导航栏上方为视频区，下方为评论区，此时评论区无法打开或关闭。

对于边看边评的多分栏模式变化，开发者可参考下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/BVZ2e3uRTIuxk42DgGhdVQ/zh-cn_image_0000002669546586.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEF40D04201837E3789DBE580FEB7D109E7AAC97CFFB1CA2ADECE4C709DA4A1E "点击放大")

**示例代码**

1. 根据判断条件"设备宽度≥840vp，高宽比≥0.5且<1.2"，计算是否需要分栏展示。

   ```typescript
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

   ```typescript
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
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|属性|默认不显示侧边栏 侧边栏覆盖导航栏 侧边栏宽度80% 导航栏和内容区单栏显示|默认不显示侧边栏 侧边栏覆盖导航栏 侧边栏宽度50% 当设备宽度≥600vp，高宽比<1.2时，导航栏和内容区分栏显示 导航栏与内容区比例按需设置|默认显示侧边栏 侧边栏嵌入导航栏 侧边栏宽度20% 当设备宽度≥600vp，高宽比<1.2时，导航栏和内容区分栏显示 导航栏与内容区比例按需设置|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/j7zb2fliRfu6BYsbj2AmTA/zh-cn_image_0000002509087183.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6FC7BC4E293C5EDDB9EBF37FC15516DE1F2EF209E907C6570EB84078FEC77AE "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/z83AdsPRRwqMMHzxuhnRJg/zh-cn_image_0000002477007214.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=52B077D9124CEBDA23CB16ADF5EFAFF8C0CECFED7147C8F584568199F10EAAC4 "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/BdQpbWtjSmix1_3s9M21Gg/zh-cn_image_0000002509087191.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=3276677E51CD9C9A250F9AE519E7F5691105E4C6CDF623BB33C60A6C184864E4 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/TCwfyLplRMiegWzMg1LQYA/zh-cn_image_0000002477167208.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=B314248F15123996EEB8A2CFE88E895446847C166866529FB4B336729E775BFC "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/xht8nikQSkqcqwnKJOIIIw/zh-cn_image_0000002509247169.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=CEDDBDF5E72CE2D74B8EE9932E0A499ED91AC0756FBF2A16A0660409A81B1324 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/9lM0PPe0TCKYBymHFS9G_A/zh-cn_image_0000002509087209.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=58463A5101B96FE46A5B9FD78F6EAA3BFE0DF3E8B8AFD0CB2A41E8E4413B9AF1 "点击放大")|

**实现方案**

在不同横向断点下，动态控制[SideBarContainer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer)组件的showSideBar、sideBarWidth属性，和[Navigation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation)组件的mode、navBarWidth属性实现目标效果。

**示例代码**

```typescript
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
|:------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|效果图（默认）|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/s61QJbDWRIWNwJQ1RaFw7Q/zh-cn_image_0000002477212794.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=788D012ED57FA28612A1A94A506F84207F0FA3E3C2CCEF571FDD97FE69EAD7B5 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/WqbrCPj_RAaVRKCKGMO2EQ/zh-cn_image_0000002477052812.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=547DC8C3FB03F8464EE2A1F7D894547DD52E17FAAB60C9FAC2A5A1D5D30AF252 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/9eQb9-8TSIKMwmv7_jHzng/zh-cn_image_0000002509132787.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8A4FFA4C58294666D2EF3115FE7A20F25612DA3F04F20F02B9828A72210656E "点击放大")|
|效果图（内容）|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/FygedPUTR9eRF6HOsZhB1w/zh-cn_image_0000002509292757.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=92FF8D95B5419FCB0E4FDB2D6ABA1A4911C97D6E4EF98F163B0A714085B28696 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/his_OjS2QpG7yXByrCptGQ/zh-cn_image_0000002477212796.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=739F6A5AC946796D8AFAADBDA9840EFA36E188CEC949BE90E397CA160605BD90 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/en4Zmb4RR-KKmWopJgwHHw/zh-cn_image_0000002477052814.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=23D7ADAC1BE8C74D7425844174D7F9D6CE0BFF3C86C41E0CEB18A64B179A832D "点击放大")|

邮箱分为三个层级目录：第一层为账户信息，第二层为收件箱（一个账户信息对应多条邮件信息），第三层为邮件详情。根据内容的重要性，开发者在单栏模式下显示收件箱，单击具体邮件后，显示邮件详情，在双栏模式下显示收件箱和邮件详情，在三栏模式下显示账户信息、收件箱和邮件详情。

对于邮箱页面的一多分栏变化，开发者可以抽象为：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/TMKCj_BMS3esAWLAuM1iRQ/zh-cn_image_0000002509132789.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=49DD87477C8A70068B4D0EBCA6E26E3C86ACB767F87241B265BF9158CDE9BC08 "点击放大")

**示例代码**

* 对SideBarContainer组件的showSideBar属性进行赋值，如果横向断点为lg或xl，则默认显示侧边栏，反之，则默认不显示。

  ```typescript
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

  ```typescript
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/QKWZae8hQPGHzgNcZtjTHg/zh-cn_image_0000002509292759.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=7008C544921BF1240C8D425D755AE85AF73228C8C19668ADA26A78D8290F294D "点击放大")

日历日程分为三个层级，账户信息->日历->日程，开发者通常在单栏显示日历，双栏显示日历、日程，三栏显示账户信息、日历、日程。日历日程页面与邮箱页面的主要区别在于，日历日程页面的单栏页面重点显示Navigation导航栏，邮箱页面的单栏重点显示Navigation内容区。

**布局效果**

|横向断点|sm|md|lg/xl|
|:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/jc0t02H2QwiMJvxT-jzu8g/zh-cn_image_0000002477212798.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=66E4EB5C59020C412284CDA2494757F11E243108C75F6AA4279F23F1BD0C0DC1 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/Naur3EEXR_CIW8j3f9Q6gQ/zh-cn_image_0000002477052816.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0439FE380E90A432CCD398CEA4E419BC28E2F359DDF70A308FE8832DDE51B03 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/GYdF2vRURBCWDmWWErPwOg/zh-cn_image_0000002509132791.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=B03EE97FF24E43CF3C471E5835ACFD81095F62BA98B456D07F2E9CA4238B5E01 "点击放大")|

**示例代码**

在Navigation的onNavigationModeChange属性中进行判断，当Navigation首次显示或单双栏状态发生变化时。

* 如果是单栏，则清空PathInfo路由，Navigation的内容区不显示，即可实现单栏显示Navigation导航栏的目的。
* 如果为双栏，则重新向PathInfo路由中push内容区参数，即可实现Navigation内容区显示具体日程的目的。

  ```typescript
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
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|属性|整个窗口划分为4栅格，歌单封面区（蓝）占4栅格，歌曲列表区（粉）占4栅格|整个窗口划分为8栅格，歌单封面区（蓝）占4栅格，歌曲列表区（粉）占4栅格|整个窗口划分为12栅格，歌单封面区（蓝）占4栅格，歌曲列表区（粉）占8栅格|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/JgMpVL9cSyCBVd1-Tc5ARQ/zh-cn_image_0000002477007240.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=94AA2BE5C3DFEBD4FB3CBB563175C23ECA97AC3A25DB319C4123D41B717175EB "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/IRlM_fMMQeSCLboF8AKZCA/zh-cn_image_0000002477167220.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B29EE80E58D881CFFD84AEA95E60B3104D60489B97160394EBF8116334F4B2D "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/OVDLu_RXTd-jJCRP88MF_A/zh-cn_image_0000002509247189.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=A829BBAF97BB88186A09609E8F472E3D10EDB8E5F1DC84072D24EF72C1E43C68 "点击放大")|

**实现方案**

设置不同横向断点下，[GridRow](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-gridrow)组件的columns、breakpoints属性，和[GridCol](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-gridcol)组件的span属性实现目标效果。

**示例代码**

```typescript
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
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/OcVwub_PTXaACE92yXsWUA/zh-cn_image_0000002489851162.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC05895ABB0CCCCD4DA05054E7D111C6AE5E22D736E42C9CD36F38AF3C1CC194 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/D7qNqdrISwCgqmuuugKwow/zh-cn_image_0000002522090947.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB87B120B2AA13D1E001E8C932CF430471C89B9BD490E5BE3884D668CE9D0B52 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/9WsZJPtcSwWpa_v0XizfoA/zh-cn_image_0000002522210939.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CA1339B6BB88603E9794269BE4FE91A0606D11F3CE3F9D900F1790EDEEA4E08 "点击放大")|

### 底部与侧边导航

底部/侧边导航基于横向断点，设置导航栏的位置与方向，实现上下布局与左右布局的切换。

电脑设备上的商务办公、实用工具垂类应用开发中，常使用侧边分级导航展示多级目录。而在一多开发时，侧边分级导航并不一定适用于手机、平板等设备，若需要实现导航栏内的分级效果，比较复杂。

当前系统支持手机、折叠屏、平板和电脑四种产品形态，分别对应sm、md、lg和xl四个断点，下文将实现不同断点下的分级导航栏。

**布局效果**

|横向断点|sm|md|lg|xl|
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|属性|分级导航由底部一级导航栏和顶部二级页签组成|分级导航由底部一级导航栏和顶部二级页签组成|分级导航由侧边一级导航栏和顶部二级页签组成|通过侧边栏显示一级和二级导航|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/XABi9C7sQReYKo_9IBtHLw/zh-cn_image_0000002509292761.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=15B05E4D9AF3616BFF286DC428A3702A20AA1B4D980142A9E0117BA644E5CD6E "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/KEJlyPloQp2M0_AOWy6q6g/zh-cn_image_0000002477212802.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB2631E80FA1150C38DE0CFB984BA265DA23E99EC1B9CCDC608CDCF0224559B0 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/x6iGh7q8RyaYNO6SPdEk2w/zh-cn_image_0000002477052820.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4363BB516F83A9903A7710F4CC9C78814FA626A97F0CE79A4C92C96923050B8 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/xbDwrXg4T2O8WYJVJ8ueiA/zh-cn_image_0000002509132793.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBE1A01117B6F39EFA2A83D831B92E82950AE54ACAE31886183AF8BA5DB16FFF "点击放大")|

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

```typescript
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

```typescript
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
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|属性|整个窗口划分为4栅格，单列列表占4列，偏移0列|整个窗口划分为8栅格，单列列表占6列， 两侧各偏移1列|整个窗口划分为12栅格，单列列表占8列，两侧各偏移2列|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/BVtJrl4eSvyWVJ_HXavmyA/zh-cn_image_0000002477007254.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D5B3801D8D40121A60D89F1D0DBA989239F6CF9173BA73CF450D2B739BCF226 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/S4Q9xI4DRm6jTa_TlRKn3Q/zh-cn_image_0000002477007258.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=2802D44444C008432A6D47B9FDD7B8927E9052BC4DB78FF1782068CAF9C8D252 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/1s4UZa64SZS6giPE0tgM4Q/zh-cn_image_0000002509087231.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=891CEE3A4FA9D2A83AA1032A0BFE031716FF98AEEB019452F182885498540270 "点击放大")|

**实现方案**

设置不同横向断点下，[GridRow](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-gridrow)组件的columns、breakpoints属性和[GridCol](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-gridcol)组件的span、offset属性实现目标效果。

**示例代码**

```typescript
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

