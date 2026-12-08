# 多设备便捷生活界面

## 概述

本文从目前流行的垂类市场中，选择便捷生活类应用作为典型案例详细介绍"一多"在实际开发中的应用。一多便捷生活应用包含首页展示、商品展示、图文详情、视频浏览等功能。本文选择美食列表页、店铺页、商品详情页、图文详情页、视频页等作为典型页面进行开发，遵循多设备的差异性、一致性、灵活性和兼容性，帮助开发者掌握"一多"能力。

便捷生活类应用对垂类内的核心功能进行了独特设计，以展示更多商品选择：

* 店铺页，多端适配不同形态的弹窗用以进行商品规格的选择，贴合用户交互习惯。


* 商品详情页，使用滑动伸缩方式展示商品图，突出商品样式，解决多端大图展示问题。
* 图文详情页，以多种形式实现"一多"布局并加入图片放大和沉浸式浏览的交互设计，让用户有更好的浏览体验。
* 视频详情页，模糊显示直播背景，统一页面主题，实现沉浸式观看。

当前系统的产品形态包括手机、折叠屏、平板。下文将围绕这些产品形态，从UX设计、架构设计、页面开发三个角度，给出符合"一多"应用的参考样例，介绍"一多"便捷生活应用的最佳实践。

* [UX设计](#section389361912304)章节介绍便捷生活应用的交互逻辑和设计要点，开发者可直接应用。
* [架构设计](#section161011524314)章节建议"一多"应用采用结构清晰的三层目录。
* [页面开发](#section380651612378)章节将页面划分为不同区域，按开发顺序介绍如何使用自适应布局和响应式布局实现不同的UI效果。

> 说明
>
> 阅读本文前，开发者需熟悉[ArkUI（方舟UI框架）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkui)和页面开发的"一多"能力（参考[一次开发，多端部署概览](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-overview)）。下文将详细介绍它们在"一多"开发实践中如何使用。

## UX设计

便捷生活类的多设备响应式设计指南，参见文章[便捷生活类](https://developer.huawei.com/consumer/cn/doc/design-guides/convenient-life-0000001957252465)。

## 架构设计

HarmonyOS的分层架构包括产品定制层、基础特性层和公共能力层，构建清晰、高效、可扩展的设计架构。更多详情信息请参考[分层架构设计](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-layered-architecture-design)的逻辑设计。

## 页面开发

本章介绍便捷生活应用中如何使用"一多"的布局能力，完成页面层级的一套代码、多端适配。下文将从不同页面展开，介绍每个页面区域使用到具体的布局能力，帮助开发者从0到1进行便捷生活应用的开发。

### 布局能力

本节介绍不同页面的具体布局能力，帮助开发者进行便捷生活应用的开发。

**首页**

首页包含入口图标和商品卡片等页面跳转入口及商品推荐信息，帮助用户浏览和挑选商品。观察首页在不同设备上的UX设计图，可以进行以下设计：

* 将首页划分为5个区域，效果图如下：

  |示意图|sm|md|lg|
  |:--|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-|
  |首页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/vOkSIkQDRSWrM4wwQz1vcg/zh-cn_image_0000002829085007.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D17DE46EE352611F873D0A7A927A6CCD12BC312F62DA963E254109659C9BAED "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/GVfYkkbDS_-VNMJ1r8IaKA/zh-cn_image_0000002800685078.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E2105E47B5C54EBFC3594285AB0480F889C09F6AE1F113BD09DFB7A5CD520DE "单击放大")|  |

  首页的5个基础区域介绍及实现方案如下表所示：

  |编号|简介|实现方案|
  |:-|:----|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|顶部功能区|使用[拉伸能力](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-adaptive-layout#拉伸能力)结合断点控制元素尺寸，在lg断点采用[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)组件填充中间空白区域。|
  |2|菜单列表|使用[Grid](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid)组件，借助栅格组件能力监听断点变化改变列数，设置aspectRatio属性实现缩放能力。|
  |3|秒杀列表|[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件实现延伸能力。|
  |4|商品列表|使用[WaterFlow](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-waterflow)容器，实现一列到多列的切换。在sm断点下依赖断点控制设置WaterFlow的columnsTemplate属性为2，在md断点下设置columnsTemplate为3，在lg断点下设置columnsTemplate为4。|
  |5|菜单导航栏|借助[栅格](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout#section1061332817545)监听断点变化改变位置。|

**美食列表**

美食列表页显示推荐美食。在大屏设备上，通过增加列数来优化布局，从而提升用户获取信息的效率。观察美食列表页在不同设备上的UX设计图，可以采取以下设计策略：

* 将美食列表页划分为3个区域，效果图如下：

  |示意图|sm|md|lg|
  |:----|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |美食列表页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/JaTGYzmDTGWhBBZO0XqnjA/zh-cn_image_0000002829084989.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF2203CF9C5E631FFD39FCA089C33CD2A84F2A46DD715EAEC387731138426175 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/WKyLL1pBRuWNIgi_sRLiSw/zh-cn_image_0000002800685036.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=6300E2407EC65F2A1BB30D3AB57C2CEA670D74A577C9A9AF3795CC4636C94E92 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/0P7iS50nR7qUR7GnG1G6Cg/zh-cn_image_0000002829084973.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=562AE5585004C6C875F794153A3655877C30704963951AB641096EC6E2C065A5 "单击放大")|

  美食列表页的3个基础区域介绍及实现方案如下表所示：

  |编号|简介|实现方案|
  |:-|:----|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|顶部功能区|使用[拉伸能力](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-adaptive-layout#拉伸能力)结合断点控制元素尺寸，在lg断点采用[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)填充中间空白区域。|
  |2|菜单列表|[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件实现延伸能力。|
  |3|美食列表|响应式布局的[栅格](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout#section1061332817545)布局，设置aspectRatio属性实现缩放能力。|

**店铺页**

店铺页展示店铺信息和所有商品，侧边栏支持快速切换。用户可以选择商品规格，弹窗以不同形态显示，贴合操作习惯。观察店铺页在不同设备上的UX设计图，可以进行如下设计：

* 将店铺页划分为4个区域，效果图如下：

  |示意图|sm|md|lg|
  |:------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |店铺页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/aYlKyEvrRTGtQsf9lA_xPQ/zh-cn_image_0000002800685084.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=82047DFB932DB1CCE00476B9B80C74C2CB5CBD7039A56B6787DF0C5DFC26BA75 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/vQfj3Q7jSqOHIjH9LLR9oA/zh-cn_image_0000002829204911.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=26A669A30E840A50918EC129EB83D50FF848189E311D575A20DF4C701B365C20 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/5VId5pdWSb-zMbdC2X8x5w/zh-cn_image_0000002800525094.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=D39E172068753F4DE2DAADEE8936E5DCC2DD74B08E20A58DC8AD444FF9CDF9A2 "单击放大")|
  |店铺页-侧边栏|  |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/NkntA6qsTgisZ2MsVvBdMg/zh-cn_image_0000002800525088.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=8003B49D40828259280F15927419259362DAE0EFAE0E3369B23C5B896DD334BD "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/VQsRb9QmR3egDvLEOmAuew/zh-cn_image_0000002800685068.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=976B3A478A543775F12813F54F072C5F54130D442ADC13C219584532C751FF6C "单击放大")|
  |店铺页-选规格|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/4GTrDQJDSm2V3mhDtg_5WA/zh-cn_image_0000002800685044.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=D78AE1896B35AA5A9375FE6526BEC6FAAB54502CFAADC7ABCD5B8CD3FC9D22B5 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/RGJ9SuxeRRS8MmPQdjqf0g/zh-cn_image_0000002829204889.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6929A705BCF2B6939A7F15EC276EFF5A4A3577EB63551AC9A5C0AFDF6302857 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/71difLQ2Slq_ZUzBeIJJCQ/zh-cn_image_0000002829204909.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1F66C5C3E91D7D608484CB52E1BB1397C0BCAC5B26BDC51876FCA86EB8FF17D "单击放大")|

  店铺页的4个基础区域介绍及实现方案如下表所示：

  |编号|简介|实现方案|
  |:-|:------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|店铺信息展示区|在父元素上使用[Flex](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-flex)组件实现挪移布局和visibility属性实现样式切换。|
  |2|菜单列表|使用[Tabs](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-tabs)组件嵌套[Scroll](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-scroll)组件实现顶部页签嵌套列表。|
  |3|购物车|使用[拉伸能力](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-adaptive-layout#拉伸能力)结合断点控制元素尺寸，在lg断点采用[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)组件填充中间空白区域。|
  |4|选规格弹窗|使用[bindSheet](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-sheet-transition#bindsheet)属性和[PopUp](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-popup)属性实现不同设备上的弹窗显示。|

* 店铺信息展示区 使用Flex属性的direction属性根据断点切换上下或左右布局。使用visibility属性根据断点切换显隐。

  ```typescript
  Flex({
    direction: this.currentBreakpoint === BreakpointConstants.BREAKPOINT_LG && !this.ifShowSides ?
    FlexDirection.Row : FlexDirection.Column,
    justifyContent: FlexAlign.Start
  }) {
    ShopHeader()
      .visibility(this.currentBreakpoint !== BreakpointConstants.BREAKPOINT_LG || this.ifShowSides ?
      Visibility.Visible : Visibility.None)
    ShopSideBar()
      .width(CommonConstants.THIRTY_SEVEN_PERCENT)
      .flexShrink(0)
      .visibility(this.currentBreakpoint === BreakpointConstants.BREAKPOINT_LG && !this.ifShowSides ?
      Visibility.Visible : Visibility.None)
    ShopOrderList()
      .height(CommonConstants.FULL_PERCENT)
    // ...
  }
  ```

* 菜单列表 使用Tabs嵌套Scroll组件实现菜单页签切换。

  ```typescript
  Tabs({ controller: this.topTabsController }) {
    ForEach(this.tabsList, () => {
      TabContent() {
        ShopMenu().width(CommonConstants.FULL_PERCENT)
      }
    })
  }
  ```

  ```screen
  Row() {
    Column() {
      // ...
    }
    // ...
    Scroll(this.scroller) {
      Column() {
        // ...
      }
    }
    // ...
    .nestedScroll({ scrollForward: NestedScrollMode.PARENT_FIRST, scrollBackward: NestedScrollMode.SELF_FIRST })
  }
  ```

* 选规格弹窗

  在sm和md时使用bindSheet（半模态转场）组件实现。在lg规格屏幕使用PopUp实现跟手弹窗。

  ```screen
  Text($r('app.string.select_specification'))
  // ...
    .onClick(() => {
      if (this.currentBreakpoint !== BreakpointConstants.BREAKPOINT_LG) {
        this.showPop = true;
      } else {
        this.showPopUp = true;
        this.showPopUpChange = true;
      }
    })
    .bindSheet($$this.showPop, this.popBuilder(), {
      height: SheetSize.FIT_CONTENT,
      backgroundColor: Color.White,
      title: {
        title: $r('app.string.select_specification')
      },
      maskColor: $r('app.color.forty_black')
    })
    .bindPopup(this.showPopUp, {
      builder: this.popBuilder,
      placement: Placement.Left,
      width: $r('app.float.popup_width'),
      mask: { color: $r('app.color.forty_black') },
      onStateChange: (e) => {
        if (!e.isVisible) {
          this.showPopUp = false;
        }
      }
    })
  ```

**商品详情**

商品详情页展示商品信息，加入上下滑动查看完整商品缩略图的交互设计，使商品全貌展现更直观。侧边栏可查看商品，交互更便捷。观察商品详情页在不同设备上的UX设计图，可以进行以下设计：

* 将商品详情页划分为3个区域，效果图如下：

  |示意图|sm|md|lg|
  |:--------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |商品详情页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/C7rCxB7JQa26cxjyXKo02w/zh-cn_image_0000002829204931.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=B15BBF5DEC43882F5E6967C38059F9E93C2B1DD29AF775B47F9D7C201AB33083 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/t9CCtEgvRl-Am160fJmWzQ/zh-cn_image_0000002800685074.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7F2DBE201A20CDBBB60838B7AD8EB85B2D8BA7A0498D0D80DB330C8E71A2FA5 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/N5RdXz50RDCmM0Gd-i_NWA/zh-cn_image_0000002829204937.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E1A1CF62EE24F8CF705097704D92D0CAC363547A5D50BC237768152CF9B0795 "单击放大")|
  |商品详情页-侧边栏|  |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/jb8TeV8STtKghzWzw-DhRQ/zh-cn_image_0000002829085005.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C2568738D879D48B1748E30FAE66AED00D66D45630D1087F9F4077150461B64 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/CbuJl5WiQF-qDmi_PHNO9g/zh-cn_image_0000002829084977.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8751AB04B87E682C1374880387A71A4459779FDFD5FC1903CF136051E5E3C47 "单击放大")|

  商品详情页包含3个基础区域，具体介绍及实现方案如下表所示：

  |编号|简介|实现方案|
  |:-|:------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|商品信息展示区|绑定onScrollFrameBegin()监听滑动，改变图片高度，实现上下滑动查看缩略图的交互效果。|
  |2|商品信息区|[Column](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-column)组件实现，内部使用[拉伸能力](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-adaptive-layout#拉伸能力)结合断点控制元素尺寸，同时采用[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)组件填充中间空白区域。|
  |3|购物车|使用[拉伸能力](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-adaptive-layout#拉伸能力)结合断点控制元素尺寸，同时采用[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)组件填充中间空白区域。|

* 效果图-交互动画（上下滑动查看完整缩略图）

  绑定onScrollFrameBegin()监听滑动，以改变图片高度：

  ```typescript
  @State ifPictureExpansion: Boolean = false;
  @State imageHeightExtension: number = 0;
  @State imageHeightFold: number = 0;
  @State imageHeight: number = 0;
  // ...
  build() {
    NavDestination() {
      Scroll(this.informationScroller) {
        GridRow({
          columns: this.currentBreakpoint === BreakpointConstants.BREAKPOINT_LG && !this.ifShowSides ?
          BreakpointConstants.GRID_ROW_COLUMNS[2] : 1
        }) {
          GridCol({
            span: this.currentBreakpoint === BreakpointConstants.BREAKPOINT_LG && !this.ifShowSides ?
            BreakpointConstants.GRID_COLUMN_SPANS[7] : 1
          }) {
            if (this.currentBreakpoint !== BreakpointConstants.BREAKPOINT_LG || this.ifShowSides) {
              DishHead({
                ifPictureExpansion: this.ifPictureExpansion,
                imageHeightExtension: this.imageHeightExtension,
                imageHeightFold: this.imageHeightFold,
                imageHeight: this.imageHeight
              })
            } else {
              DishSideBar()
            }
          }

          // ...
        }
      }
      // ...
      .onScrollFrameBegin((offset: number, state: ScrollState) => {
        if (!this.ifPictureExpansion && offset < 0) {
          this.imageHeight = this.imageHeightExtension;
          this.ifPictureExpansion = true;
          return { offsetRemain: 0 };
        } else if (this.ifPictureExpansion && offset > 0) {
          this.imageHeight = this.imageHeightFold;
          this.ifPictureExpansion = false;
          return { offsetRemain: 0 };
        } else {
          return { offsetRemain: offset };
        }
      })
    }
    // ...
  }
  ```

**微详情页**

微详情页显示推荐商品信息，不同设备上列数不同，以增加信息量。观察折叠屏上的UX设计图，可进行以下设计：

* 效果图如下：

|示意图|sm|md|lg|
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|微详情页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/yY18nfIuR4OgDW9PUUk8lQ/zh-cn_image_0000002800685102.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E0555C2722C2375A3104FC9592FA4DCDC5B31BE22558C84B193816E4925EEC0 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/x57_Q2ICTPiZxnmdur7DmA/zh-cn_image_0000002829085001.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFB0A8F0B7E91AD03016B076D08264E436DC128E0FF5C0E598A48D3047ACA0C7 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/yH17KEAHQVSBeHf58HBb3Q/zh-cn_image_0000002800685030.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3BE1FDCFE4B60E1E1EE32286AD925C8AA66E846A0BE2862C3CDB9FC0618324F "单击放大")|

|简介|实现方案|
|:---|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|微详情页|使用[WaterFlow](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-waterflow)容器，实现一列到多列的切换。在sm断点下依赖断点控制设置WaterFlow的columnsTemplate属性为1，在md断点下设置columnsTemplate为2，在lg断点下设置columnsTemplate为3。|

**电影列表页**

电影列表页展示推荐的电影信息，为LG规格的屏幕提供了三种设计范式，开发者可自行选择参考。观察电影列表页在不同设备上的UX设计图，可以进行如下设计：

* 将电影列表页划分为3个区域，效果图如下：

  |示意图|sm|md|lg|
  |:--------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |电影列表页-范式1|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/nVxxekp6TEukd414Q2Q9sQ/zh-cn_image_0000002829084997.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CD5255CF742B61A20B38F9F446BB23C0DE488DB9B4C02988394D790602770EE "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/i_Q32xjfQ4el1V60qmlvmg/zh-cn_image_0000002800685066.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E1F38613A651B4CD113B75BE87CA73E722A35849D476BB8E16A143D758C428E "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/wQxWgYuVS_OWJhmSRDs-VQ/zh-cn_image_0000002829204951.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=68ECFC38B7D93E19A1B91524D59C84E7050711E289CC51B11AA735E2D04FCFC2 "单击放大")|
  |电影列表页-范式2|  |  |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/Z3CwjHgiQ1KAmVvJ99r3Jg/zh-cn_image_0000002829204903.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=302B0D548A58ABD1B35032628E5271B91648F043E48EC26896BEA9D243DD0AEF "单击放大")|
  |电影列表页-范式3|  |  |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/uh95Kkn3QiScHK9cmgtZlQ/zh-cn_image_0000002800685028.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4ADECADA518A19519C268EC196773A4DAD2D4822E93B8F6685C68CF05F4AC8B "单击放大")|

  电影列表页的3个基础区域介绍及实现方案如下表所示

  |编号|简介|实现方案|
  |:-|:----|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|顶部功能区|使用[拉伸能力](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-adaptive-layout#拉伸能力)结合断点控制元素尺寸，同时采用[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)组件填充中间空白区域。|
  |2|即将上映|[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件实现延伸能力，通过listDirection调整方向。|
  |3|正在热映|使用[WaterFlow](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-waterflow)容器，实现一列到多列的切换。在sm断点下依赖断点控制设置WaterFlow的columnsTemplate属性为1，在md断点下设置columnsTemplate为2，在lg断点下设置columnsTemplate为3。|

**电影简介页**

电影简介页展示电影的具体信息，在LG规格的屏幕上采用左右布局，充分利用空间。观察电影简介页在不同设备上的UX设计图，可进行如下设计：

* 将电影简介页划分为3个区域，效果图如下：

  |示意图|sm|md|lg|
  |:----|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |电影简介页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/KB1G9frERj2xFUDFt1zo8A/zh-cn_image_0000002800525138.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED29363723841EC19C9E8E42C7E41559432B7D183E5ABC0C028382AA90AF8977 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/YNc3RslaRduKZy9-2oAPgg/zh-cn_image_0000002800525148.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=D01E5805CDA04982C16E56B3B1D00E2B630200E3673E1FA37EE92CEE0F56F288 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/imrr7JsJQVGR-IjVe-UO6w/zh-cn_image_0000002800685096.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FE3AE89CEC2A1009102741A09A3BB59BF7A5ED76EE028740BFD9CA8A138F6FC "单击放大")|

  电影简介页的3个基础区域介绍及实现方案如表所示：

  |编号|简介|实现方案|
  |:-|:----|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|顶部功能区|使用[拉伸能力](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-adaptive-layout#拉伸能力)结合断点控制元素尺寸。|
  |2|电影信息|利用响应式布局的栅格布局，使用[Grid](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid)组件实现挪移布局，设置aspectRatio属性实现缩放能力。|
  |3|电影详情区|使用tabs嵌套column，不同模块标题使用[拉伸能力](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-adaptive-layout#拉伸能力)结合断点控制元素尺寸，同时采用[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)组件填充中间空白区域。同多设备长视频界面搜索发现，内容使用[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件实现延伸能力。|

**选影院页**

选影院页展示影院列表供用户选择，并提供电影海报预览。观察选影院页在不同设备上的UX设计图，可以进行以下设计：

* 将选影院页划分为3个区域。效果图如下：

  |示意图|sm|md|lg|
  |:-------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |选影院页-范式1|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/4Xd-wS_fThmF2VoknBy7dg/zh-cn_image_0000002800525140.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=33FF3C195539A25F0691EE1F7D2CCE6245A9A469331BB6FA906F0A51CE20787A "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/eTvrM31xQBK7W3dN_o7PVQ/zh-cn_image_0000002829084961.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FDC3D761364E0EAD23F8691A535E9BB8E697EE963A92E34CEC3D6917BA0818D "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/1pk-0q4aQHi_FOAxzC2y-w/zh-cn_image_0000002829085013.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8127512BD8285D868E7DCBD1613E0B461277EEAA1745554BF283290E4C4E7FF "单击放大")|

  选影院页面的3个基础区域介绍及实现方案见下表：

  |编号|简介|实现方案|
  |:-|:----|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|顶部功能区|使用[拉伸能力](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-adaptive-layout#拉伸能力)结合断点控制元素尺寸。|
  |2|电影海报|[Swiper](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper)组件，指定displayCount属性实现占比能力，设置aspectRatio属性实现缩放能力。|
  |3|电影列表|使用[Tabs](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-tabs)组件+[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件，实现重复布局。|

**首页-推荐页**

首页-推荐页展示推荐的图文简略信息，不同设备上以不同列数呈现，增加信息量。观察首页-推荐页在不同设备上的UX设计图，可以进行如下设计：

* 将首页-推荐页划分为3个区域，效果图如下：

  |示意图|sm|md|lg|
  |:-----|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |首页-推荐页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/2HL-Pvu4SDaQAi9PEAVaLw/zh-cn_image_0000002829204893.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=F008B0FD7C0D01BD61622CE84CB9C405C0C73337E44262B9B8CB4104CE59F5B3 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/-Wsbq5oeSn6R2_qxQjM-tA/zh-cn_image_0000002800525124.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FD450D482E052219A3A8C2F4729531CE1CC33ED05911FB47979184D0373DA40 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/sSocSpY8SXGAL0r4BRb33w/zh-cn_image_0000002829204953.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DBB0D773466FDDB6B75EAA34D1BED998B7FDFD544FA9F5943299C7713321904 "单击放大")|

  推荐页的3个基础区域及其实现方案见下表：

  |编号|简介|实现方案|
  |:-|:----|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|顶部功能区|使用[拉伸能力](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-adaptive-layout#拉伸能力)结合断点控制元素尺寸，同时采用[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)组件填充中间空白区域。|
  |2|推荐展示区|使用[WaterFlow](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-waterflow)容器，实现一列到多列的切换。在sm断点下依赖断点控制设置WaterFlow的columnsTemplate属性为2，在md断点下设置columnsTemplate为3，在lg断点下设置columnsTemplate为4。|
  |3|菜单导航栏|通过监听断点的变化来调整菜单导航栏的位置。|

  **首页-关注页**

  首页-关注页展示用户的关注列表及其最新发布的图文信息。提供了三种范式，开发者可自行选择参考。观察首页-关注页在不同设备上的UX设计图，可以进行如下设计：
  * 将首页-关注页划分为4个区域，效果图如下：

    |示意图|sm|md|lg|
    |:---------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    |首页-关注页-范式1|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/gQQq2y1MSOab7zotO4hFdg/zh-cn_image_0000002800525110.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B88DA78714C5D20B56E79480FF14F52FEACBDA94AD92B0E2BDA86CD7838170D "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/LrBzgsCTS12IXztOf5dV_A/zh-cn_image_0000002829085019.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0234380E0D11A1C8715FEDEAC5D41176541E57A6F2BE007985D87A0D3FF1435 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/NdogtH8bRbiIoN9BLRhwRg/zh-cn_image_0000002800525104.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=14963CBB95C619277CC23764E4FF8049D751733763D83614BFA2EEC6F650BF2C "单击放大")|
    |首页-关注页-范式2|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/054FdpmgS3WGeiYWoVOMQg/zh-cn_image_0000002800525076.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=05E5B81EEB6B46F07D5FB4414F5F18DD9BFDA44DA620A1A1A7CCF4363603637B "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/UtqLhITcSwSiAfj3GmmVnA/zh-cn_image_0000002800685104.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D2CE05E51D15008A1030A0E6010D2FE685531F108EBD4DD1CCFCFD1B051F34F "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/6r4xymwKQSWTkyMOhpEpWQ/zh-cn_image_0000002800525080.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=B02757E0B843CF4E167D190588B925B7460D6884107D87AF17235077E899A756 "单击放大")|
    |首页-关注页-范式3|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/yvs41iNYQs6ZzSyzLcjTIA/zh-cn_image_0000002800525112.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6CF3785D973A59BC9B0D11017D074B9A0048E4D64A6440C3AF432BE9017CAFD "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/C2Ofk6pXSUWobDAKObOHqw/zh-cn_image_0000002829204961.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=0831B64E78D99DC6D04B55061BCA421069EEE008BF33AB79EECF76D82FEB02DE "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/iUproQWLTaqkiBgAkuSSUA/zh-cn_image_0000002800525134.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=04904DBD7A7582771148EDEF10FDCB6BC5DA099DC753FA19A5536089C602A05A "单击放大")|

    首页的4个基础区域介绍及实现方案见下表：

    |编号|简介|实现方案|
    |:-|:----|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    |1|顶部功能区|使用[拉伸能力](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-adaptive-layout#拉伸能力)结合断点控制元素尺寸，同时采用[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)组件填充中间空白区域。|
    |2|关注列表|[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件实现延伸能力。|
    |3|关注详情|使用[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件实现重复布局。|
    |4|菜单导航栏|通过监听断点的变化来调整菜单导航栏的位置。|

**短视频详情页**

短视频详情页提供视频播放及相关功能按钮，支持边看视频边看评论的页面设计。观察短视频页在不同设备上的UX设计图，设计如下：

* 将短视频页划分为4个区域，具体效果如下：

  |示意图|sm|md|lg|
  |:------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |短视频详情页-范例1|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/ik93BG8fQcmIDnY5-hP1BA/zh-cn_image_0000002829204955.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9388560168E6A739B5F2D5B03C9734A80034B0CDB9FE7208A9F9ED53537547F "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/ijguSv54QuaKOO7pAVlp8w/zh-cn_image_0000002829084983.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DF6F3BE6F953E9226B93F37E70F199BAFB762B5016BF61313B957CDE700C438 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/5JN8DoW1SsWi1hnrrlcQpw/zh-cn_image_0000002800525118.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=04EFC0E4815F90A77AF97106938EE61B93DEF15574E7180B41F770D85673835E "单击放大")|
  |短视频详情页-范例2|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/WIsImD3fQTe7s_E7dMMHaw/zh-cn_image_0000002829204925.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B81DB77526C5D903CCDB196B7A2C31E012EC8A5BA16A58660A5B44CDAA9F7DB "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/NpGZiWzPQi2pn0uR34j02w/zh-cn_image_0000002829084967.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=86EBB565AE35D4CF0A3C3BFE1940A6150598E58E13C24B38819E8BD8A5066966 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/QDQq8y2oQq-sD-RDYmRwHA/zh-cn_image_0000002829204899.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C38740E7B9A5A1B0DC06218F77E09369791EDB3BE115673A03A27805D36BCE0 "单击放大")|
  |侧边栏-评论|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/JKcK29pLTEK67v0kWKL7MQ/zh-cn_image_0000002800525152.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A96C009A0B57A1AEB80AC73ED69B6EBA9E3DFC6A7E1D09EB555D262A09AF03E "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/05SdCIR5RAWU0rX9vqcM3Q/zh-cn_image_0000002800685050.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=A895F7EAD46571A6A0B3C4CC4EE2C6F8ED9D7EBCF3E2BC01B9349C6F44C94D29 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/ZTDitTozQQ23Mw0vMt2YiA/zh-cn_image_0000002800525142.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD0606FD45B8038169A64BFFCDCB47D114E05FAE6CF8D04059F9B40A29DF500B "单击放大")|
  |短视频详情页-标签页信息栏|  |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/OjrM04wsSs6k4LMgh2yQrQ/zh-cn_image_0000002800685060.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6181E3B2B00F00C5E849EFAD9B1620002EC1BD605B31EC48B88146140BC09FD "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/NZM7VZ0EQYOSGGwMJqhNRA/zh-cn_image_0000002800685052.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE1B13B3C047B8BCC269C8272BACA963E05C66A6362BC00F89A1E7E24B491376 "单击放大")|

  短视频详情页包含4个基础区域，具体介绍及实现方案如下表所示：

  |编号|简介|实现方案|
  |:-|:-----|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|短视频展示区|使用[Stack](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-stack)组件实现Video组件和Text组件、Image组件的堆叠效果，其中Video组件使用.align(Alignment.Center)实现居中。|
  |2|菜单导航栏|通过监听断点的变化来调整菜单导航栏的位置。|
  |3|视频评论区|使用[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件实现重复布局，在sm规格使用bindSheet实现半模态，在md和lg规格下使用[Row](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-row)组件呈左右布局。|
  |4|标签页信息栏|使用[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件实现重复布局。|

**直播页**

直播页播放直播并展示用户评论，背景使用模糊图片以增强观看体验。观察直播页在不同设备上的UX设计图，可以进行以下设计：

* 直播页划分为3个区域，具体效果如下：

  |示意图|sm|md|lg|
  |:--|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |直播页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/0KX7F64xQTCOXtsnzRFUjA/zh-cn_image_0000002829084959.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=230D23659F55F84785C93D9337769D2D5304BDD9B3ECB2C7CD7709E9054E23B2 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/pPV-Mb2gTNG9QAp4wZ82Uw/zh-cn_image_0000002829084995.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=B703A5E1AED9F078822D09DB35BBCF7962D073202CE2EE4F8847A8AD48DE3D4A "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/U4KN2DiORsiDn5nEoRcCng/zh-cn_image_0000002829204963.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA34481D3A274A8E47DD0906EB82BCB8DFC5ED44B65CF9872DA151A8EF4563AF "单击放大")|

  直播页的基础区域介绍及实现方案如下表所示：

  |编号|简介|实现方案|
  |:-|:-----|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|直播区|使用[Stack](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-stack)容器组件实现Video组件和Text组件、Image组件的堆叠效果，其中Video组件使用.align(Alignment.Center)实现居中，背景模糊效果参考下方代码。|
  |2|评论区|使用[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件实现重复布局。|
  |3|评论输入区域|使用[TextInput](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-textinput)组件实现。|


* 直播区-背景模糊效果

  ```typescript
  SideBarContainer(SideBarContainerType.Embed) {
    LivingComments()
      .width(this.currentBreakpoint === BreakpointConstants.BREAKPOINT_LG ?
      CommonConstants.FORTY_PERCENT_STRING : CommonConstants.THIRTY_SEVEN_PERCENT)
    LivingHome()
  }
  .width(CommonConstants.FULL_PERCENT)
  .backgroundImage($r('app.media.fm2_img'))
  .backgroundBlurStyle(BlurStyle.BACKGROUND_THICK, {
    colorMode: ThemeColorMode.DARK,
    adaptiveColor: AdaptiveColor.DEFAULT
  })
  .backgroundImageSize({
    width: CommonConstants.FULL_PERCENT,
    height: CommonConstants.FULL_PERCENT
  })
  ```

**图文详情页**

图文详情页展示商品具体信息。观察不同设备上的UX设计图，可以进行如下设计：

* 将图文详情页划分为7个区域，效果图如下：

  |示意图|sm|md|lg|
  |:---------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |图文详情页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/VvqlKfLQT02fOdL5QMy75w/zh-cn_image_0000002800685082.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9C714FA7D29AA368C66DED5CD632FCC720AEA79BF3646D715DCA724EC1D801D "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/Era8uDL7S5uX-SOTXo_7Mg/zh-cn_image_0000002800525086.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4C47F495ED2B40B12110C53D4B62343C12A54FCB5FF80B42D28BFBDCF4F371D "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/u3vDKuDFSB65h4_JaOpM-g/zh-cn_image_0000002800525096.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=13B0F47755F30714BD5CCC85EF4DD35B23CD5EF312D623066FCE0D0BBD860D50 "单击放大")|
  |图文详情页-上图下文|  |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/K4aozIEAQ_2CCYMaHFaiXA/zh-cn_image_0000002800685072.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BF9035F48F56639E8CA182A1CA2482106632AAF3CC81E4B4D1FA48295C1B628 "单击放大")|  |
  |侧边栏-商品详情|  |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/HCBfB61JTFG5PIoHeUYXFA/zh-cn_image_0000002800685034.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=F37818E13C0AA3A8A1041F8F45F8599D5CFD6D7641434C3210692AE153A6880A "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/erTtr2mVRFeRnhzl8xUeqg/zh-cn_image_0000002800685088.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=7267CA76CB745F00DFE7DAF07FFA659766AFF27F83D347F54C9449A5357054F8 "单击放大")|
  |侧边栏-个人主页|  |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/-BBst8jES_2nkVpu2Yx2tQ/zh-cn_image_0000002800525102.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=47CECABA5A93534B41DC567705C355ECA96EF11470C436FFC2EB2DB6859E58BF "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/LIG7OoxkTkGcRL1QRyz7sw/zh-cn_image_0000002829204915.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=D82E71516AACD96C35AC35E91D3D5900DFFB770168943F0EB48425267F66D622 "单击放大")|

  图文详情页的7个基础区域及其实现方案如下表所示：

  |编号|简介|实现方案|
  |:-|:----|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|顶部功能区|使用[拉伸能力](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-adaptive-layout#拉伸能力)结合断点控制元素尺寸，同时采用[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)组件填充中间空白区域。|
  |2|图片展示区|[Swiper](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper)组件，设置aspectRatio属性实现缩放能力。|
  |3|文章详情|使用column组件展示文章详情。|
  |4|底部功能区|使用[拉伸能力](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-adaptive-layout#拉伸能力)结合断点控制元素尺寸。|
  |5|评论区|使用TextInput组件实现。|
  |6|商品详情|使用column组件，设置aspectRatio属性实现缩放能力。|
  |7|个人主页|使用[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件实现重复布局。|

* 上图下文有三种范式，可以通过调节swiper展示

  |范式一|范式二|范式三|
  |:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/537oTEmIS2iYUUL5Oj4qFA/zh-cn_image_0000002829084999.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=332F6ED77B38FE22E8E5F4D72D616F7ECC2673E9AA0FB0E6CB1DE659BBBE6B29 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/65Ttj73XSaWKCJDG6NniTQ/zh-cn_image_0000002800685080.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9074FB3E17ED68A5AE6D03C141E12ED8D43F2820018ADC2093C13524D8D278B "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/_3e6IdulRFKT6N3kFkflzg/zh-cn_image_0000002800685058.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=A44947EC0E57FEB318AED83EB1A9E06A7BE81441D0C57202E9BA828C687B4A89 "单击放大")|

* 交互效果

  |点击缩放|双指滑动缩放|上滑沉浸式浏览|
  |:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/O3i4YNldTCSjM8id__qS6A/zh-cn_image_0000002800525106.gif?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=329C3936A2205AD3652090C753B8D101681645556ADB1C01B285F6B84655C802)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/wl0IwUtKQsm3ljGxDUcmQg/zh-cn_image_0000002800525146.gif?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A841AB5DEF3A44EB6B526F0DCB1127E4CE67EDACB69A87207A52C94C96FD6E2)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/mbk5npHBShm87RUdDXHohQ/zh-cn_image_0000002829204917.gif?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=31940DABA057A8A0006E94B5842702B4A365446461B94B89E6391A428D98B495)|

  ```typescript
  Image(item)
  // ...
    .onClick(() => {
      this.getUIContext().animateTo({
        duration: CommonConstants.ANIMATE_DURATION,
        curve: Curve.Friction
      }, () => {
        this.isFullScreen = true;
        this.fullImageIndex = index;
      });
    })
    .gesture(
      PinchGesture({ fingers: 2 })
        .onActionUpdate((event: GestureEvent) => {
          this.getUIContext().animateTo({
            duration: CommonConstants.ANIMATE_DURATION,
            curve: Curve.Friction
          }, () => {
            this.isFullScreen = true;
            this.fullImageIndex = index;
          });
        })
    )
  ```

## 示例代码

* [多设备便捷生活界面](https://gitcode.com/harmonyos_samples/multi-convenient-life)

