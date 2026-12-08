# 页面布局场景

HarmonyOS基于"一次开发，多端部署"的理念设计了响应式布局，旨在帮助开发者高效构建适应不同设备的应用界面。系统通过统一的UI框架、响应式布局能力------[断点](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout#section1532120147301)和[栅格](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout#section1061332817545)，让应用页面能够根据代码的差异化实现自动适应从手机、折叠屏、平板到电脑等各种终端形态。

响应式布局方式包含四种：[重复布局](#section381193213517)、[分栏布局](#section11897247142110)、[挪移布局](#section454920411796)和[缩进布局](#section74801750591)。

本文将从页面布局场景的角度，通过典型布局场景的示例，展示不同横向断点下界面的展示效果，并详细说明在多设备上的实现方案。本文主要覆盖手机、折叠屏、平板和电脑设备，旨在帮助开发者高效实现跨端布局开发。

|响应式布局方式|布局示例|典型布局场景|实现方案|
|:----------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------|:---------------------------------|
|[重复布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section198611812185)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/X0i1eCMjRtufE5GTTrNhOQ/zh-cn_image_0000002829085517.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=33CF9BD755E1692F988A0E0ACF769D31BDFD078CE815FEEC80D416E63977D5FF "单击放大")|列表布局|List组件+断点|
|[重复布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section198611812185)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/X0i1eCMjRtufE5GTTrNhOQ/zh-cn_image_0000002829085517.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=33CF9BD755E1692F988A0E0ACF769D31BDFD078CE815FEEC80D416E63977D5FF "单击放大")|瀑布流布局|WaterFlow组件+断点|
|[重复布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section198611812185)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/X0i1eCMjRtufE5GTTrNhOQ/zh-cn_image_0000002829085517.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=33CF9BD755E1692F988A0E0ACF769D31BDFD078CE815FEEC80D416E63977D5FF "单击放大")|轮播布局|Swiper组件+断点|
|[重复布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section198611812185)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/X0i1eCMjRtufE5GTTrNhOQ/zh-cn_image_0000002829085517.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=33CF9BD755E1692F988A0E0ACF769D31BDFD078CE815FEEC80D416E63977D5FF "单击放大")|网格布局|Grid组件+断点|
|[分栏布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section20649152191817)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/Ua6zw-GkSJO7Iv8iTfVG9Q/zh-cn_image_0000002800525674.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=21F22C5303087897EED6CB5B4E7DF71FEF21D6E94ADAE0457D26DAC6F14F792B "单击放大")|侧边栏|SideBarContainer组件+断点|
|[分栏布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section20649152191817)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/Ua6zw-GkSJO7Iv8iTfVG9Q/zh-cn_image_0000002800525674.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=21F22C5303087897EED6CB5B4E7DF71FEF21D6E94ADAE0457D26DAC6F14F792B "单击放大")|单/双栏|Navigation组件+断点|
|[分栏布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section20649152191817)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/Ua6zw-GkSJO7Iv8iTfVG9Q/zh-cn_image_0000002800525674.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=21F22C5303087897EED6CB5B4E7DF71FEF21D6E94ADAE0457D26DAC6F14F792B "单击放大")|三分栏|SideBarContainer组件+Navigation组件+断点|
|[挪移布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section114691379188)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/6Afio5LhSC6IxcgsRo8CUw/zh-cn_image_0000002829085497.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD8027CE6C96D0421D569D9D3CCFB11588072DAE17F4D9BCB5D7020AF69D13C1 "单击放大")|插图和文字组合布局|GridRow/GridCol组件+断点+栅格|
|[挪移布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section114691379188)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/6Afio5LhSC6IxcgsRo8CUw/zh-cn_image_0000002829085497.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD8027CE6C96D0421D569D9D3CCFB11588072DAE17F4D9BCB5D7020AF69D13C1 "单击放大")|底部/侧边导航|Tabs组件+断点|
|[缩进布局](https://developer.huawei.com/consumer/cn/doc/design-guides/design-responsive-layout-method-0000001795698449#section19655124713115)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/WxAu6OCnTei8sJNeIPsdUQ/zh-cn_image_0000002800685616.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED32A46D8E192A5BA0CAD0F9A27125E7BD646DB415EDE0A15E85290C8F514421 "单击放大")|单列列表布局|GridRow/GridCol组件+断点+栅格|

## 重复布局

重复布局是指在空间充足时，重复使用相同或相似的结构、组件或排列方式，用以展示更多内容、保持视觉一致性并提高用户体验。常用的重复布局包括列表布局、瀑布流布局、轮播布局和网格布局。

### 列表布局

列表布局基于横向断点，动态调整列数以实现重复布局。

**布局效果**

|横向断点|sm|md|lg|
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|属性|单列列表 行间距8vp|双列列表 列间距12vp 行间距12vp|三列列表 列间距12vp 行间距16vp|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/sGu43YjhT12tL8bfxskqcg/zh-cn_image_0000002829085541.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=2497C548F166623E0D5A1E034E06FC692A14437FE46A04A119101064F7112C02 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/aLIWNhAlTzSMwsNu_-RpAQ/zh-cn_image_0000002800685564.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2AF0E08277A2BE65314CF8B4408CE122EE875C168B7A129DD5AE66D12582E76 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/41c64AsYTCGHMuqktIjMMA/zh-cn_image_0000002800525684.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=609450BCDEA78A0AEAF7BCF6163160122F0735CEB036DC58196128CE28777504 "单击放大")|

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
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/dGh6J00MTzOjr7cig-b1fQ/zh-cn_image_0000002829205429.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F3B3666A137B56D2642CC8AD417C4F3158120BD3D580F8967A1E56B5FCA25B5 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/FS63X4vsTQmue1f0ilTeBw/zh-cn_image_0000002829085529.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=A03EFD05185CBDD660FE6C6ED918C46FD3D0D113F8F31A354459EF7D09739A58 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/c7u_t19WSPeQG9M4s47VJg/zh-cn_image_0000002800525680.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4F2F85343C4338867CF8B1D8F5EF27490B76C0B5508211BCD194927E103B14B "单击放大")|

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
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/P0Z-uf0IS9mEUOl7YAxgxQ/zh-cn_image_0000002829085507.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=39E90C8B12F62025849D00726A82D53D5E7F443F33446E154059EE9CF9445B79 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/QrUcGYBzRhOvKFSgaOpEow/zh-cn_image_0000002829085503.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=510DCC831706E1ED52D5448A3460267E11A8953C16E6B4013D3523D98661A6BF "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/u0Zw7K2SQMeNGazw7x3ysQ/zh-cn_image_0000002829205425.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BC91F180781FEB7560B3888F01693BAA935803B4F5FE635B0BCF1E162EA6778 "单击放大")|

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
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/l7XyxanJQP2fjpDIm-lydQ/zh-cn_image_0000002800525672.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=84699B2ED699C6087362834D852AB221C237795BC5A7E7593B997434E3E0DF6C "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/MT2LAyuIR_mRgTidTeG6iw/zh-cn_image_0000002800685620.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FC79FA196B70B4650674BB982D65983A774763FE6A0DCED2FF0AE8006489B44 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/G5IG5tU0R6G5SZmv0EHMHQ/zh-cn_image_0000002800685624.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5D4FC990D8E07B878A3320D448AACCFC79B294097497FE812C4EF24F17EE78D "单击放大")|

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
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/4ZRFQkXwToKzhKN6dyFqnA/zh-cn_image_0000002829205481.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=E31DD6EE2760796114FB36F150535480DC7B2913DA8D2E95EE268F709D82E1E8 "单击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/OkpnXWl0QzmkaYjWEo27uQ/zh-cn_image_0000002800525690.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=655C71ADFCD8806F40A8BF0BFBA130CB62C1E327160BFA8CFA38E077621880D1 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/W9feUzixSUaKwgx3KHbqvA/zh-cn_image_0000002829205433.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CAD7E8C4AFB9A4C60114E2D0983921A94A14998094F9647F3B8C51805488D54 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/CWMXSxTYRL6HsGOUfn_2ZQ/zh-cn_image_0000002800525618.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=58061073E73B62C61BE3EBE2E6A24EDF59D25B5D2118DB73FFBA1EB316A09D4D "单击放大")|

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
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/Kr2r1ATgTFulqWNdA15mfw/zh-cn_image_0000002829085537.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B09DC46B18C0D66D9238DA99CCE925E647690D3D7FFA5197207EFC663349B50 "单击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/mrgVoTwqSkGaQquNuKHIyA/zh-cn_image_0000002829085533.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAC031F3B4EE36C899EE041EDF8EEC8D904EC8B02AB3166B3A64107AD4FE700F "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/PpPyI1u-QLyLxD6Y_q6EEw/zh-cn_image_0000002800685630.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9280963FD6216C99F65D7300AA89FC96B4352D7EDC1CB88244CE170419F5991 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/69c0ipxRQsyC6mxAJEqwkA/zh-cn_image_0000002829205455.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0A0DE66452198E43D0E2B432066E1B7A619557DED0356509361A193573DD8C6 "单击放大")|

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
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/8syvRFMwQTu042ZvtUh1zw/zh-cn_image_0000002800685604.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=15C42EAE4A5C42E739C2113E1C9156EEB9F6FEB7729EDC2EA64921805F2C17E3 "单击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/r0gfYH7MRUWFGZKySi05JA/zh-cn_image_0000002800685618.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=D762E68F78F19B21001336711A6C0965F984E3195ACB6504ADF6378A7BD1AB39 "单击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/VvU6wAtvTRGUgqfJ326CoA/zh-cn_image_0000002829085491.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=74DBE93D3C02440231FC7F41F7150FE15400536C7909933B8A7E4E35E15059E9 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/AK8ykB9xQ62yCdxXE-gUaw/zh-cn_image_0000002800685614.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AC80F1F7E57D0B983F8486EB41C374E39606C69D136C2FD70C55319FA297E4E "单击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/r5eshiXMRJS0YhJp67o1NQ/zh-cn_image_0000002800685610.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D1259C1F855998BBDF2C5F09E5E9D87098BEF2BC12BFE91B5C5451D7B3C2E3E "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/Ag-TsFrcRJ6PGGZ3rPSRgQ/zh-cn_image_0000002800685590.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D6F06C9EA484BD8822A7A073E075BC74C4F62984ABAF7D2D2F320A5B21E2D89 "单击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/zzOIRKhsQXOXGNjKpdBuVA/zh-cn_image_0000002800525678.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA1B2110623944DB3F8B360ECC70EBCE68B49BD2D062E2C1A3BA5CAB52BAF14C "单击放大")|

**实现方案**

使用[Navigation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation)组件，动态控制其[NavigationMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation#mode9)，在路由时切换单双栏显示。聊天列表作为Navigation导航栏，通过单击不同列表条目实现右侧Navigation内容区的路由控制，这种分栏路由模式为NavigationMode.Split。单击商品链接时，设置全屏变量isNavFullScreen为true，切换Navigation为单栏展示，此时路由模式为NavigationMode.Stack。路由返回时，isNavFullScreen变量改为false，路由重新切换为NavigationMode.Split。

对于聊天页面的双栏路由模式切换，开发者可以抽象为：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/ix3qufU4TumhHFH34GBiwA/zh-cn_image_0000002829085525.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EE6DBA7477417C137D48E50477557A5838A60456B24E255F6C4A6A29AB17341 "单击放大")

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
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/ib-BGV5vTq-NN9Zba7ElLw/zh-cn_image_0000002829085553.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=968EF305A0658237568121EC67A31C00ECE3AADABB8B3303F4756AACB36E8E52 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/-xAOZtdtRIatWgcf7XkACA/zh-cn_image_0000002800525654.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAF496CAA67EF684C03FEE3C26701EC3D4BBB76005976426AB2D27477DCC249D "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/IrVBeUI7S9WK0Pw-_GdLDg/zh-cn_image_0000002829085483.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA37BAD491821548257321C886775408B0C6475D5737B8CC0475826463E0722B "单击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/4QyJuzB7QnCJiHw8NJsmUA/zh-cn_image_0000002829085547.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=B32EE269C8B5277A4F7501ED93B3DC0721807B6A9C0CD0005A1D85BCBE26D10D "单击放大")|

**实现方案**

使用[Navigation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation)组件动态控制[NavigationMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation#mode9)，根据设备宽度变化切换单栏或双栏展示。当设备宽度≥840vp、高宽比≥0.5且<1.2、isShowComment为true时，采用双栏展示，左侧为视频界面，右侧为评论区内容，路由模式为NavigationMode.Split。单击关闭评论区按钮时，设置isShowComment为false并返回上一路由，路由模式切换为NavigationMode.Stack，全屏显示视频。再次单击评论区按钮，设置isShowComment为true并加载评论区路由，路由模式变为NavigationMode.Split。当设备宽度或高宽比不满足边看边评显示条件时，路由模式切换为NavigationMode.Stack，导航栏上方为视频区，下方为评论区，此时评论区无法打开或关闭。

对于边看边评的多分栏模式变化，开发者可参考下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/C_99WBI6T2yEd2d_rPEqJg/zh-cn_image_0000002829205499.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=39F7C433D553BACD8A1D7ADA305CDEED4314B092A19475039CE041928EE5BFBA "单击放大")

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
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|属性|默认不显示侧边栏 侧边栏覆盖导航栏 侧边栏宽度80% 导航栏和内容区单栏显示|默认不显示侧边栏 侧边栏覆盖导航栏 侧边栏宽度50% 当设备宽度≥600vp，高宽比<1.2时，导航栏和内容区分栏显示 导航栏与内容区比例按需设置|默认显示侧边栏 侧边栏嵌入导航栏 侧边栏宽度20% 当设备宽度≥600vp，高宽比<1.2时，导航栏和内容区分栏显示 导航栏与内容区比例按需设置|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/DZLMolIHTIGFHWBw3ZD30A/zh-cn_image_0000002829205445.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=61BF5450A12C92598B4B32A05EA4A4288AAA4FE055DF8ACB5C60D1B60737E105 "单击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/s1FLPfReSPuLBy3V_ep-ng/zh-cn_image_0000002829205451.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=F624ED2FFA5472520D06CA5E89E186B929B2A2BCE55C0D5A93B8843AB81128B5 "单击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/K7zpEjJPTYacINAUhNM6Ng/zh-cn_image_0000002800525650.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BA85B4C8BE55BC900201D62F49F17BEB54BA054A5F1C93852BDA39CB5754B82 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/2tX3VwJ0QZKVzbKFqcrhrw/zh-cn_image_0000002800685576.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=B62974016BC29C2B41E731048B0E2BCAD36874A0CE46E4D0DA4F8E40EB5DB0A2 "单击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/9BffeIqORSCBOKxt9FiBiA/zh-cn_image_0000002800525620.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F2534977984C04E2110196A1AC02BCA6A986F2A032B65A909BE31227BF95166 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/64ORZCe7Q4iiuMeM0kId6Q/zh-cn_image_0000002829205493.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C9FE28A11D04F4B2989CF07B1C03F4A59A9DD45BB86FF109C708407D854528C "单击放大")|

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
|效果图（默认）|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/jGDR3rdYTJqt7R94FFX8pQ/zh-cn_image_0000002829085495.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=91651CE8C3EC0FD4FA4E12BD280D1936EFC0336A9B3FAA4D24E1CD27D787085F "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/C51keHZjQe2BkCda87NTCw/zh-cn_image_0000002829085509.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D01D0EDE98EAF9052E384D6701183769F829BB7863A0258F8737FE38457D531 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/R73Jb9C6QxSlUttxcTSkZg/zh-cn_image_0000002800685578.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=08A52647775A4F647195176DE27A254D8E58631188D3AFA3A07F7F05D55D5331 "单击放大")|
|效果图（内容）|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/iCI0U71MTYWWj2kYyE-q8Q/zh-cn_image_0000002800685608.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=71188529F52A2FD164BD60E37E49B010A983FDDC50FB4BECF97DE1E8C947908A "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/uq3reSjaTru2g5rx0Ob86g/zh-cn_image_0000002800685582.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=43E3106D60494E7B739583E309944FF1628677DC6A097F85E0A5572233C63B8B "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/AuWn3nzySeiWcICg_6BIfQ/zh-cn_image_0000002800525648.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E4261DB518F5D916C0AF0594980DE344093BAB36C9AB82EB3FE4EBC391D2C02 "单击放大")|

邮箱分为三个层级目录：第一层为账户信息，第二层为收件箱（一个账户信息对应多条邮件信息），第三层为邮件详情。根据内容的重要性，开发者在单栏模式下显示收件箱，单击具体邮件后，显示邮件详情，在双栏模式下显示收件箱和邮件详情，在三栏模式下显示账户信息、收件箱和邮件详情。

对于邮箱页面的一多分栏变化，开发者可以抽象为：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/W4Hf9MIKS22xNQR7UOA2WQ/zh-cn_image_0000002800685580.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AD737E538BDB1BFADEA265D6D745C0C6959FA0E06B21BA7C032C4C5729291DA "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/UcUlZHwuRIWgbjI4Fj5Vqg/zh-cn_image_0000002829085527.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4DE198B17B9BE9CF2F15152644E07353A155AA35087D20F276B5F4F02182E02 "单击放大")

日历日程分为三个层级，账户信息->日历->日程，开发者通常在单栏显示日历，双栏显示日历、日程，三栏显示账户信息、日历、日程。日历日程页面与邮箱页面的主要区别在于，日历日程页面的单栏页面重点显示Navigation导航栏，邮箱页面的单栏重点显示Navigation内容区。

**布局效果**

|横向断点|sm|md|lg/xl|
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/Jelu4scoTTyF0rOev-raBQ/zh-cn_image_0000002829205443.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CC1E500DE80AADA6629D20DDFF723B681449AC4B7340221FB1B52F9A35F4243 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/dkei6A7gTxqupsFh-vhFRg/zh-cn_image_0000002829205459.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=1733F19062AE6211E0AAE673D135951C822C2055B183BDBCFD482C00E97B7CB9 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/63RYBeM9TJKXt1ZJOaKJBw/zh-cn_image_0000002800525686.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE5784F28ADD70CAA6325439EE0D1DF9E33D7385DC1A184F7B5E72DBD6AADDAE "单击放大")|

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
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/jZ32we82TkWgUGoyZ2cgHQ/zh-cn_image_0000002829085535.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B2FED22FCD5F60816A154A95A967889EC8D5008686695AE87A9FEDAE84CDA0E "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/crPQ2WwTTY2K5_LmhVxAsA/zh-cn_image_0000002829205487.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=82D75FFA29C2BA1DC4D8FC55C52BDD0DE562169A256F3EEA0C974809C97313DE "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/hoSga_yURxi4BUFCroRYCQ/zh-cn_image_0000002829085531.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFDE9F1D81010277BBBF0663C47E7F9C99C210AED79A66C785C5650C468D6B5C "单击放大")|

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
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/LCAwGRxYRLSTRUIhr1CVeA/zh-cn_image_0000002800685612.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=29AAA2045998ACB786D9765E2E3568C2120FB4436487E3CBD0C9E59E3BEBD773 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/CVPZRO2jSquN4OBVHudQkA/zh-cn_image_0000002829085493.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D3B08B598B225BB64C2F6AD4355ECA14E332C6E164AA56000078D30EE6515F6 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/F6wGjiwwTXSJVb1xc9C9OQ/zh-cn_image_0000002800685588.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B104EB1AC91197BAB3464FC4E1CFA9E50652CE3942A1A3DBE418194F7C52CFC "单击放大")|

### 底部与侧边导航

底部/侧边导航基于横向断点，设置导航栏的位置与方向，实现上下布局与左右布局的切换。

电脑设备上的商务办公、实用工具垂类应用开发中，常使用侧边分级导航展示多级目录。而在一多开发时，侧边分级导航并不一定适用于手机、平板等设备，若需要实现导航栏内的分级效果，比较复杂。

当前系统支持手机、折叠屏、平板和电脑四种产品形态，分别对应sm、md、lg和xl四个断点，下文将实现不同断点下的分级导航栏。

**布局效果**

|横向断点|sm|md|lg|xl|
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|属性|分级导航由底部一级导航栏和顶部二级页签组成|分级导航由底部一级导航栏和顶部二级页签组成|分级导航由侧边一级导航栏和顶部二级页签组成|通过侧边栏显示一级和二级导航|
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/eq4Udvk7TMKvyUJWralymQ/zh-cn_image_0000002800525646.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3EC71C65CFFDE08813C4321E0D7CE2205F4C60FD25A64946946AAD7F2E1F2B1 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/2O26LLfIST-k1s3rDNl54w/zh-cn_image_0000002829205465.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4D1BA8FDECB600A34B9ACA35EC8959206D020DC0BC38A87189D59907DD1E5AB "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/EuXFRR31QtavTm3nvEadxA/zh-cn_image_0000002800685572.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B419AA024967E1EE2D5BD9350F0A4BE05849957A998B91C2DBDF12DA1F622F4 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/luqt_9P_R6O_cTOtGm70Ug/zh-cn_image_0000002800685636.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED69FB7B7E7A833ADF7E576C8C0438832F6C280283E9E281B14B80561CACCCCE "单击放大")|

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
|展示布局|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/uFMDn8nUQZeK9p731899JA/zh-cn_image_0000002829205457.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=2683B7876528BEED2273E09BA9F1AFB0FB91A20F467861A18C29F6A05D72D212 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/tys-AZg-StyMmWoYGLnS3A/zh-cn_image_0000002800685592.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC5A28D9A62A3E932FB64058502972D92394A966A0FA357364AA49B7B7B18368 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/sPNxM3ZcTbCKJxrAh-SvHw/zh-cn_image_0000002829085523.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=925B7917AAD1A573EA16CF6FB626847C770B335888538C8FC42501601E6CA568 "单击放大")|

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

