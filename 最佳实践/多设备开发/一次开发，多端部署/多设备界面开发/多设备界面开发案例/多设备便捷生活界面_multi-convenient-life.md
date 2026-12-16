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
  |首页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/uM4QcLkzQaCJdbv35Gx8Lg/zh-cn_image_0000002807106972.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1769590D6852943A79F6875506CD8B1C1E8E562D61C7928C2F77E762CC8521B "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/HG9TIV6VT7212jJR0J7rAQ/zh-cn_image_0000002835386717.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=21FEF909329D1A754E4FB0C8B831CC9471FE0F148307CBE6798E841FD8027436 "单击放大")|  |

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
  |美食列表页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/ATmJO_DvT3ayBIAuzOGIoQ/zh-cn_image_0000002835546735.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B6743A60C071E9EF428062EABEC431840BCF8C9E30716BECBA10D624111B35E "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/aS-ATH_ESOKevjoP8kHZKw/zh-cn_image_0000002807106990.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBB54873F2E5F2D21D5C69C9ADD0216DDF64A24C8244793D3D931AFB25E4E2C5 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/WuNIEf_9SpKtzJ-Wb_96MA/zh-cn_image_0000002835546711.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3944C8165BEE77CD899E9D8F7151048C3FD1CD69BE2D89ACC36476917D4A59F "单击放大")|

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
  |店铺页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/cOkIJFXcRkyvQX42yPrCVA/zh-cn_image_0000002835546731.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=115748FEAF5D3BF3DFDCFDFD9E5D1EE2CE313E0F698BE6EB7A07D021D4C5B400 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/AuwxnQAfR3Wg8E1AXUNSRg/zh-cn_image_0000002807106912.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=99118B9E110C44F28A633876B45D013060F166426FEA9BDBFBCBD160C87EA25B "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/i7LrGWLeS5-BDwKesnsQ6g/zh-cn_image_0000002835546637.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=24CDACB651969503579C7555F18DCAA2D700B6FF9E0FB3E9BF9FFDDE1CF29007 "单击放大")|
  |店铺页-侧边栏|  |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/J16NBhHfT4uT789KaLKY_w/zh-cn_image_0000002835546703.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FFD001DF35A4A24951EA37004009A0ECFA4213C12787CAD74C1219126A7AD5B "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/QKjqgQnJRAy0imHXCI1hMA/zh-cn_image_0000002835546697.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=E23FBC04920F48FBF8FEED79B5826CB84E8868F9CA5882368F35934F77542CF3 "单击放大")|
  |店铺页-选规格|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/Q3Cjw58CSuabGueMCyzfAA/zh-cn_image_0000002807107002.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=0099A781AA226CE55744A6F59A6756F81440BD7CAA0063E1E14D783D6360FCC5 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/AXbrRRo3RqWAT9sCbsU-hQ/zh-cn_image_0000002835546625.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A7A0FE683E2B94564BC3C2E0F8977D28BCAE8F58F43615D02B818D62613F18A "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/dcMMIaYDTJK2EuPhrq484g/zh-cn_image_0000002806947092.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=23FC7A1D387DFCF9183C4C65B453354589864297A5D3EB75DA635FEE9B70FCF3 "单击放大")|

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
  |商品详情页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/8rBs003yQjOZRsmevi3VCA/zh-cn_image_0000002806947004.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=85D54A8D4444A39D262597B6B42ED5350BECB1B8B505EC934466C000300D82FC "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/FbjDZyCRTcSQYjgv76cA3g/zh-cn_image_0000002806947080.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7B5A3DCBB6B1E5CDE20C76C90446E936EEC9493A1090D2D9BB71273907DB8E3 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/2XwJv-2mQ5O6Z6TwbUwr6A/zh-cn_image_0000002806947086.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=17DF5A74E54B88E5D23F8A29A54446684758E83B418E0DD21674B302D6504660 "单击放大")|
  |商品详情页-侧边栏|  |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/YUH9GN0bS6S_4qbAVVtX4g/zh-cn_image_0000002835546733.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=842229A68547CA8CFE2E90ACBD73D863905423B38F1FDA61F6DCFB0F252D14BB "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/s8T8eRZHTzSCDXZtmlUqcQ/zh-cn_image_0000002807106930.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CC98DCDBD9067EC99B4E38810575CE157BF662183D07BF064766B5552F19AC7 "单击放大")|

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
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|微详情页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/c0_p8FhgRMaYK0JXpQFOVw/zh-cn_image_0000002835386681.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=800BB392AED4992F2E7A7637F453FE07B1C31B5793EB29A9737248CF1573BA1D "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/4DFiWuOwQ9ia2s2-laApPw/zh-cn_image_0000002806947072.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F32C9CD9376D4EB11B85688CC3EE20E0BBF75B9862495B9D4B48CB0D89DB899 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/2WhQtnujS_aEqcltz4qqTA/zh-cn_image_0000002835386675.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=81E8BB7383030AB7D1F7AB13E93B49F0E8F279250C7F2F6DA02B92DF9853D001 "单击放大")|

|简介|实现方案|
|:---|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|微详情页|使用[WaterFlow](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-waterflow)容器，实现一列到多列的切换。在sm断点下依赖断点控制设置WaterFlow的columnsTemplate属性为1，在md断点下设置columnsTemplate为2，在lg断点下设置columnsTemplate为3。|

**电影列表页**

电影列表页展示推荐的电影信息，为LG规格的屏幕提供了三种设计范式，开发者可自行选择参考。观察电影列表页在不同设备上的UX设计图，可以进行如下设计：

* 将电影列表页划分为3个区域，效果图如下：

  |示意图|sm|md|lg|
  |:--------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |电影列表页-范式1|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/eqHntjZUQjiP-cHnarIHWw/zh-cn_image_0000002835386731.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0BFDB41F728ACB67AB575F4E64579CCE328BA2AB429BDDD6BAB7EC698C67386 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/BXNkgE8WRmyS8nD_hclMBQ/zh-cn_image_0000002835386761.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E7E12B56BFB2B8E7AC60741ADE0354BFF8C1D70052E3DC37E71B2C8880896E8 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/trrcnpNLRM-hG1-5QchtHw/zh-cn_image_0000002807106968.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=79C1A3F86348CE58DCA775C56003AFDB6BBE8073E9FC4BD21B38542DA902E97D "单击放大")|
  |电影列表页-范式2|  |  |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/NMi-m3ihTnOFzEnU7f22_A/zh-cn_image_0000002835386721.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DA5BA104356D23E78B473B81F84071EC5B00A18347D4DDD6C4CB3EFD732A1B4 "单击放大")|
  |电影列表页-范式3|  |  |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/jdTanGfRQ-aPlS_3_sQBZg/zh-cn_image_0000002807107014.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=7475F29B699DEAFF142CC1C03CA8B69330B4BBBC74A8EF108AD925ED5D91C68D "单击放大")|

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
  |电影简介页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/mL_5UyLqS2C9n5nn7-vwIg/zh-cn_image_0000002806947000.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFEA191E916C9731E6E63C32F0E5F888CADEE3CE54A5E318635D09D733FDE0D8 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/-b0XEbY4Sxa1B4yW_xQqgw/zh-cn_image_0000002835546705.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=17F3F87F0AE4E9B66CB90E53E483F885D497D8AF5350FB47C518289F65859A0B "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/oqmBym_lTg2o4chP6JVxuw/zh-cn_image_0000002835546665.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDBBA9DF3941D16E0D5E16E4ACB61E1716C11E9C7B500AE60A146BC1B0B66292 "单击放大")|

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
  |选影院页-范式1|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/INY6hy18R460J-zMVZIkkw/zh-cn_image_0000002807107006.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=21C9EDCB864A8788AEA83D3E5EE096C3DA27DD6C6EC9D5D9A9FDC36E08EE6092 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/MLYsmkG0R3OhLk-bK2CQWw/zh-cn_image_0000002835546673.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=61DE8DC95B5BF1C61EDBA896AA737CB01C803A7643D417517D9C90BC53A3FC4E "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/thu2Y8vnTsSmAbU5eAhkoQ/zh-cn_image_0000002835546671.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A0B03022F3B63EFA55C4709BC3DA915C3DD374897EC908E67BC33D7E37F187D "单击放大")|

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
  |首页-推荐页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/1fzKzXIXSD2ici_ZzNOkvQ/zh-cn_image_0000002807107012.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A8EB7F36885B2687FDC3B79A5CC85A8C1CC2EBF1C15D44BBCCC63999DD03D71 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/euS3Df4nRFOikOk9AnYO4w/zh-cn_image_0000002835546663.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=34398078E5617FBEF375FB181089E7B4CF316C9F4A28384D424CDC5F11A9DE2C "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/ML_p8cAmRp-bEFkYALKIGw/zh-cn_image_0000002835546653.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=78B066154218E8215D2F340D5289456BAF392B4214A6D7BE175F5D939F4FDA1D "单击放大")|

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
    |首页-关注页-范式1|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/dNzMmLEyT66YHq4Ix-ZSdg/zh-cn_image_0000002835386667.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=F000B98FCBAFDB6BB119B4F6664A2777D13BC24F5364CDDF4599BD4C59BCAAD0 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/SiCUuxW-QZyp1DGpzF7n9g/zh-cn_image_0000002807106994.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D984CA547DB58DF75CB2EB448C19B9226ADEF8EED46A67E4AA8DC18D9E825AF "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/7fj6YDQlQXS6vxPH_mmVJg/zh-cn_image_0000002806947046.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=8028687FBCDDFD34BAFE9EE2DC8408C2095B42A4832883E515B393058753770C "单击放大")|
    |首页-关注页-范式2|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/Mu1BWYSJTVCR__oXFuWTDw/zh-cn_image_0000002807106974.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE2DA0974F87A413CC96377A4B154EA796B0E7C3822CDE08B7002F4F0A3E75E6 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/ZanDrsXyQKKTpY3TZVERCA/zh-cn_image_0000002807106938.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEB758EA0600853228C6622DFF49A0F58A1ADFA76148E79FA1E7AC0EEB05DA9E "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/l1QbaVgdQo6h6DtxaUzaHQ/zh-cn_image_0000002806947012.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=A89BFD3D33FDBACD4187E07EF1FA85FCD52F333837E459349CA6CBA579D22C0A "单击放大")|
    |首页-关注页-范式3|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/zgyRGNgqTuS3Cb7V3GIwoQ/zh-cn_image_0000002835546645.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=245EBC0CA8EFE3E7F9A39B71861D156624A904D80AEE0ECF341BDB3AB00EB3B4 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/XMqbTtC5R3OwdMXoNt_lkw/zh-cn_image_0000002807106986.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8DC88A041E622112F0E51AB086987E673715C68AE66A7DD23CD2920D61CDFFA "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/k4Pg52ioTUCeXmgW39N1Bg/zh-cn_image_0000002807107018.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=367B6A684ED745C520C03355339E7B2470B60D5D8CE45C928F59492668BEABBA "单击放大")|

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
  |短视频详情页-范例1|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/IxpjjlMnToiij_O-8j9Xgg/zh-cn_image_0000002835546727.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2D3AFD9D81C0EE457D1FE7556616785DECE801EF9AF12A61D36A7D97FB68107 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/24PhDIMrQP6YiJVDFEf4tw/zh-cn_image_0000002835386683.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EE2E84DA9B5117ED562E3FD6703059B92D010795DA9606216E79B1AE2DC36CF "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/gc8FnpCeSvKxu8bN-peaJg/zh-cn_image_0000002835386715.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=171EEDBF16E13D8D429CA4209FC6C52D8F15B987A6946D136A4CC210CD07F30B "单击放大")|
  |短视频详情页-范例2|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/5WdH18rPT_eghYScBDvwoA/zh-cn_image_0000002806947038.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7F6BB54D5F13B745AB8B5A5E63FE96231AD433DB96D306B4ABDF1F00E6DF844 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/0Yi-OADIQuugwN-OsiaDHg/zh-cn_image_0000002835546677.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=0314C77FA1CAEB87A455B02DAF220AFD73E95E535E56862F51B787755D9BDA31 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/wG5IisNyQ46EZvWSoikMcA/zh-cn_image_0000002835386665.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CEBB52CB81A375F7863E78FD17F24267114A9DB2AACFF86C717D3AF49CE1C03 "单击放大")|
  |侧边栏-评论|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/9xpYJonySxm9srhHOWCV9A/zh-cn_image_0000002835546649.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=970703CCA59EC64602314E5C6DE8451F7C83B6F40081ED1BB8982D7B3AE08EF6 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/c5lYbkKxSLKAJFS0m_xpMg/zh-cn_image_0000002807106970.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=17B1F486B240A6F49F0D868911D0A4D64A7011414F62ECA720125B2A03C0472E "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/HW9CrERcR1iQ1kkcUBa1ng/zh-cn_image_0000002807107008.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=42DB335621DAB31ECE98C03EE9BB41D314B1E2571BDE3C33C56E0F0F4F32A6CC "单击放大")|
  |短视频详情页-标签页信息栏|  |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/huX_PZfJQLCAWPm8OCf3xw/zh-cn_image_0000002835546701.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6AF7A8ECBB689CF6AFEACEDB2A1BFBC8F58BEC1C7CE044C5F5ACC3FBB91ABCF "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/X6IT85mVShix8DX-uqLJ5w/zh-cn_image_0000002835546723.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=1654A726CFA7CE4CE4B2BF5ABCD854FEC61DA4F68C7A258F1AC7B380EC1750BC "单击放大")|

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
  |直播页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/GnkL2jH8QQe5Cd3P98WEPw/zh-cn_image_0000002835546741.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE3DD3FCC3897AC77AC228DD739520EA22F64B7E429F3C284BEBC7F3BDC32205 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/OZ3aC2C2SNqUR1dJeExJiw/zh-cn_image_0000002835546729.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=310F6C0CD5269E4070FB1C5306356B4E059FBAB552C61E3A8DE80508A7D1AF53 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/lSLDLgOFSMSIszF-oOJmnQ/zh-cn_image_0000002807106988.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=51E67F2EA5B274AE75BAE34A74211BA6A620B1F5AEC78AAE3AFAFF96014712B0 "单击放大")|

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
  |图文详情页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/VWqbYRrOSpq1bIQPBQU55Q/zh-cn_image_0000002807106996.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=402B824DD318D60990C6422E1591561E88CB477D10275B8C4A082F841E88F967 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/W-syHGWbRgy9cgF8TmkiWw/zh-cn_image_0000002807107016.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=C86964A9A6268513B6B7915530C82E4FDB369667130A678BDF89F7927EBEE69C "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/vRhd4sDHRXm7LUUXRHGzxg/zh-cn_image_0000002835386741.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D4F4E7FED689B37861BDD40129C2887F78A2091AD4BB05A73D52C537412957E "单击放大")|
  |图文详情页-上图下文|  |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/SVYUGW-DSfWpofozh1I1hg/zh-cn_image_0000002806947112.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A9AD8322C5CDEAD313778A57EC6FA743338655AE1A2C7F247E80D247C171352 "单击放大")|  |
  |侧边栏-商品详情|  |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/_A9-AljWT0iaTCt7CzQXcQ/zh-cn_image_0000002835386723.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3092CCDF51A40C326A47EB78C29D144AF3C67FFB1B8EDF1231C147BE99319C0 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/swoHnBu_R-ChocDYV1vytQ/zh-cn_image_0000002807106920.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=84CB284E206BD5877139F5E5562A3113504625A127FEB9574B6FABE93825EE07 "单击放大")|
  |侧边栏-个人主页|  |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/WeBFVn1YR3q8T1oZiKwLFg/zh-cn_image_0000002806947098.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B0B68FC06741CB2C78EBD8E0DCA5DD489B1688220928AC2E806852210F99FFA "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/OVXIftSDSNupt_eAVoOVTw/zh-cn_image_0000002835546721.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=16C3302F4C904DEC4C8EBF91DF57ABD35F7D4DAE298BEE0AAA29B30CA230482B "单击放大")|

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
  |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/oDR-HTFpTCmawvBaJb9asw/zh-cn_image_0000002835546709.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=04E36A6F6FA48F37A092A43D8E150016B282DD393F81A5C6E8910F159415FF26 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/vLnJybjuQHyDovFF4ldUsA/zh-cn_image_0000002807107022.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EADBA46CAE1589B3F63FDAF56427D007080D5189716675F6A6694AFE61E46AF "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/N5a_JM3CSYSvEz05R7vDpw/zh-cn_image_0000002807106950.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A5425B0653037AEABAD207BCDDD5AC38D38C97646E90F56C92C742595E630B1 "单击放大")|

* 交互效果

  |点击缩放|双指滑动缩放|上滑沉浸式浏览|
  |:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/uYta7aQZSquv_QDMwVX_Tg/zh-cn_image_0000002835546715.gif?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=014F91C310F092AF5F2D81A22151012F8A323CAA18F98F547EB9FB0482A84782)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/65egnfJ5RKqq27g7dmNCig/zh-cn_image_0000002806947016.gif?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=A00B65CC6BFA2B8B8E31000DB9072288044B2AEBD2EC4BB225666C75B72D52F5)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/4o0In7wGSfCRn11sbGIchA/zh-cn_image_0000002835546661.gif?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AE4E9BF14DEC0BBF5C6C63E6994C2CBEB0D1D9DF257C43F802D1E431F1CC7D0)|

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

