# 多设备便捷生活界面

## 概述

本文从目前流行的垂类市场中，选择便捷生活类应用作为典型案例详细介绍"一多"在实际开发中的应用。一多便捷生活应用包含首页展示、商品展示、图文详情、视频浏览等功能。本文选择美食列表页、店铺页、商品详情页、图文详情页、视频页等作为典型页面进行开发，遵循多设备的差异性、一致性、灵活性和兼容性，帮助开发者掌握"一多"能力。

便捷生活类应用对垂类内的核心功能进行了独特设计，以展示更多商品选择：

* 店铺页，多端适配不同形态的弹窗用以进行商品规格的选择，贴合用户交互习惯。

* 商品详情页，使用滑动伸缩方式展示商品图，突出商品样式，解决多端大图展示问题。

* 图文详情页，以多种形式实现"一多"布局并加入图片放大和沉浸式浏览的交互设计，让用户有更好的浏览体验。

* 视频详情页，模糊显示直播背景，统一页面主题，实现沉浸式观看。

当前系统的产品形态包括手机、折叠屏、平板。下文将围绕这些产品形态，从UX设计、架构设计、页面开发三个角度，给出符合"一多"应用的参考样例，介绍"一多"便捷生活应用的最佳实践。

* [UX设计](#ux设计)章节介绍便捷生活应用的交互逻辑和设计要点，开发者可直接应用。

* [架构设计](#架构设计)章节建议"一多"应用采用结构清晰的三层目录。

* [页面开发](#页面开发)章节将页面划分为不同区域，按开发顺序介绍如何使用适应性布局和响应式布局实现不同的UI效果。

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
  |:--|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-|
  |首页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/u-2ods8cRK2rp125quu46A/en-us_image_0000003600081717.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=5ED7BB3289F60F181BBCB60754B06C835C443DAA71AA557D7CA4C0D0A8190705)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/16sZZq3DQmi2ApLX_srxLQ/en-us_image_0000003600141664.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD473E21D266705DE07A7956FCBC8D6859622E1D864F49448C6F720FB0DB1199)| |

  首页的5个基础区域介绍及实现方案如下表所示：

  |编号|简介|实现方案|
  |:-|:----|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|顶部功能区|使用[拉伸能力](https://developer.huawei.com/consumer/cn/doc/doccenter-multi-device/bpta-multi-device-adaptive-layout#拉伸能力)结合断点控制元素尺寸，在lg断点采用[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)组件填充中间空白区域。|
  |2|菜单列表|使用[Grid](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid)组件，借助栅格组件能力监听断点变化改变列数，设置aspectRatio属性实现缩放能力。|
  |3|秒杀列表|[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件实现延伸能力。|
  |4|商品列表|使用[WaterFlow](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-waterflow)容器，实现一列到多列的切换。在sm断点下依赖断点控制设置WaterFlow的columnsTemplate属性为2，在md断点下设置columnsTemplate为3，在lg断点下设置columnsTemplate为4。|
  |5|菜单导航栏|借助[栅格](https://developer.huawei.com/consumer/cn/doc/doccenter-multi-device/bpta-multi-device-responsive-layout#section1061332817545)监听断点变化改变位置。|

**美食列表**

美食列表页显示推荐美食。在大屏设备上，通过增加列数来优化布局，从而提升用户获取信息的效率。观察美食列表页在不同设备上的UX设计图，可以采取以下设计策略：

* 将美食列表页划分为3个区域，效果图如下：

  |示意图|sm|md|lg|
  |:----|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |美食列表页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/BoBPw4dcQWSlM26KbKeA_w/en-us_image_0000003600201206.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=3273291B032400ADB4C4622EC9D4663A3A77BD31BC2B4901DD8AD8366B0A49A2)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/WItOqiqhTbGPigjZPHxXSQ/en-us_image_0000003600081718.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=96D10AAD7B12143AB3BC668D1A02099AC71520ACAF11FAAD396D6E20F097798B)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/zjDnNjXqTFOFCnn9Uf3bvA/en-us_image_0000003600141665.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=41FAF61E3D27B960F58C1B12874BC3740E6DD04E5797BD81944D63D00298C4A8)|

  美食列表页的3个基础区域介绍及实现方案如下表所示：

  |编号|简介|实现方案|
  |:-|:----|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|顶部功能区|使用[拉伸能力](https://developer.huawei.com/consumer/cn/doc/doccenter-multi-device/bpta-multi-device-adaptive-layout#拉伸能力)结合断点控制元素尺寸，在lg断点采用[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)填充中间空白区域。|
  |2|菜单列表|[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件实现延伸能力。|
  |3|美食列表|响应式布局的[栅格](https://developer.huawei.com/consumer/cn/doc/doccenter-multi-device/bpta-multi-device-responsive-layout#section1061332817545)布局，设置aspectRatio属性实现缩放能力。|

**店铺页**

店铺页展示店铺信息和所有商品，侧边栏支持快速切换。用户可以选择商品规格，弹窗以不同形态显示，贴合操作习惯。观察店铺页在不同设备上的 UX 设计图，可以进行如下设计：

* 将店铺页划分为4个区域，效果图如下：

  |示意图|sm|md|lg|
  |:------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |店铺页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/IaeAOHZCSGu_qASYQdR09A/en-us_image_0000003600201207.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=557A69DC63263E41D530493536F7C4BCC5A95520590771D9F3808B9F212613B3)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/3bOlFXT-Rz2cSdmlJr0Smw/en-us_image_0000003600081719.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=25DF816FC585EC28A301C39A78B6F4191E6F4EA1242C4ABC142AC89A6F2A60D3)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/nAhZAr6RRyKG3s59FKoIsw/en-us_image_0000003600141666.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2BFD6D9952B1E6B084E4F9E364B0CA8BFEE89FF10FF5E37890120C71AEE1E58)|
  |店铺页-侧边栏| |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/5NnqFMEOSjy5zu2v-sEAhw/en-us_image_0000003600201208.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD002DC837F1097023D4385112E666200D3071AC55D04D96C057FF2A50D6D2D8)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/hMbFQkPNTXqNpZf55fGNKA/en-us_image_0000003600081720.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEBA9ED4F1AFACB2AEC23A5438144A74B02E6B61A069428CE26A22234E48CB16)|
  |店铺页-选规格|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/DvTqJ_E4QyyMGHquSD61Eg/en-us_image_0000003600141667.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=130C0BF35626351DAB28291AA3F2EA704634606F09311F34FB036849FADDAFBC)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/E0R7L76wREuBfoWo6bHy_g/en-us_image_0000003600201209.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DC1BE37EB369E8F44A40544F7DCE5A606493B6C4DF9A5680A1FBA4825A62576)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/H4xXX_xwTxGdd7jzh1kCNA/en-us_image_0000003600081721.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=5104A7E25E7051BBD2A87BD02B5DF763AF562B8B96CC05387BBC18F1A74622A4)|

  店铺页的4个基础区域介绍及实现方案如下表所示：

  |编号|简介|实现方案|
  |:-|:------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|店铺信息展示区|在父元素上使用[Flex](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-flex)组件实现挪移布局和visibility属性实现样式切换。|
  |2|菜单列表|使用[Tabs](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-tabs)组件嵌套[Scroll](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-scroll)组件实现顶部页签嵌套列表。|
  |3|购物车|使用[拉伸能力](https://developer.huawei.com/consumer/cn/doc/doccenter-multi-device/bpta-multi-device-adaptive-layout#拉伸能力)结合断点控制元素尺寸，在lg断点采用[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)组件填充中间空白区域。|
  |4|选规格弹窗|使用[bindSheet](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-sheet-transition#bindsheet)属性和[PopUp](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-popup)属性实现不同设备上的弹窗显示。|

* 店铺信息展示区

  使用Flex属性的direction属性根据断点切换上下或左右布局。使用visibility属性根据断点切换显隐。

  ```TypeScript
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

* 菜单列表

  使用Tabs嵌套Scroll组件实现菜单页签切换。

  ```TypeScript
  Tabs({ controller: this.topTabsController }) {
    ForEach(this.tabsList, () => {
      TabContent() {
        ShopMenu().width(CommonConstants.FULL_PERCENT)
      }
    })
  }
  ```

  ```TypeScript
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

  ```TypeScript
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
  |:--------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |商品详情页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/bBtV7m6CRD67VgMcIcVDog/en-us_image_0000003600141668.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFB799BCC8776E1D2CF3055E4E764165740B0A6B21014055CA4356441EB47535)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/Dp7drkzUQqOWgGWKf9WKQw/en-us_image_0000003600201210.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FE86CD539E49C98D52100BDE86250FEB853E7B25A083F158BB45FC6361738AB)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/OWbyeZLvRmKqCqW0-_wxIg/en-us_image_0000003600081722.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0226B3339F8626E0C7F4D7DCD71094F20F24C5450AC8FEA52A9D5E81CD491D2)|
  |商品详情页-侧边栏| |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/NLGS7ZclRBqRztLtM1on3g/en-us_image_0000003600141669.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9A33B991D872970D0FDC634173052A2D628ADCF469240C5F6CF70F1451EA40D)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/-ryaRg2ASHOxcCj3ORYhKg/en-us_image_0000003600201211.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=B470A04238BBCFCAC8A8118C78B3C9D0CE3848CC4B37D66ADF2E3A4D00964DAF)|

  商品详情页包含3个基础区域，具体介绍及实现方案如下表所示：

  |编号|简介|实现方案|
  |:-|:------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|商品信息展示区|绑定onScrollFrameBegin()监听滑动，改变图片高度，实现上下滑动查看缩略图的交互效果。|
  |2|商品信息区|[Column](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-column)组件实现，内部使用[拉伸能力](https://developer.huawei.com/consumer/cn/doc/doccenter-multi-device/bpta-multi-device-adaptive-layout#拉伸能力)结合断点控制元素尺寸，同时采用[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)组件填充中间空白区域。|
  |3|购物车|使用[拉伸能力](https://developer.huawei.com/consumer/cn/doc/doccenter-multi-device/bpta-multi-device-adaptive-layout#拉伸能力)结合断点控制元素尺寸，同时采用[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)组件填充中间空白区域。|

* 效果图-交互动画（上下滑动查看完整缩略图）

  绑定onScrollFrameBegin()监听滑动，以改变图片高度：

  ```TypeScript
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
|:---|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|微详情页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/cVPx73sIRMC1vPmim0Q4vQ/en-us_image_0000003600081723.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=7ACDA55139E508DAB9387C636F75A9DAF7C45758C99E05DA5A2A357046FD230F)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/kxKMLcMJTlO3WBIsipspZQ/en-us_image_0000003600141670.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B463AD866D811E26769A7244FC2FA1F09F59BD8910DF30271BCD928EA1BCC6F)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/MxQACfzMSOaqPs4KHXEByw/en-us_image_0000003600201212.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F985945F38B49556773B54AD232E849225DD00FB78103990D34FE0C4E5817B8)|

|简介|实现方案|
|:---|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|微详情页|使用[WaterFlow](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-waterflow)容器，实现一列到多列的切换。在sm断点下依赖断点控制设置WaterFlow的columnsTemplate属性为1，在md断点下设置columnsTemplate为2，在lg断点下设置columnsTemplate为3。|

**电影列表页**

电影列表页展示推荐的电影信息，为LG规格的屏幕提供了三种设计范式，开发者可自行选择参考。观察电影列表页在不同设备上的UX设计图，可以进行如下设计：

* 将电影列表页划分为3个区域，效果图如下：

  |示意图|sm|md|lg|
  |:--------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |电影列表页-范式1|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/y4c4EDqBRYSgJu06yv0UtA/en-us_image_0000003600081724.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6B715D68072EDDFAC939C9B5E14373EA323B50A1298B6A91C373C64164433E4)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/8A4gNhi4Si6DYhFwXg_mzA/en-us_image_0000003600141671.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=09F9918CBE9D865404EE29B3605079BC909C0691D9E597FA7B6B22D4D8807FC7)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/A_SqsQa5R_qGqW0aUb8Iug/en-us_image_0000003600201213.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=33C979B89D195AD23598FAA9B35C2555346AE27796207FECC064262251353096)|
  |电影列表页-范式2| | |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/Y0ioS-C3RPmjDYUU74dJtA/en-us_image_0000003600081725.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=5ADC93D2F106E81713A5F30D532C3C445CDA672DBBC27B0CCF83BC2000E5AB13)|
  |电影列表页-范式3| | |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/GegOtGlmR_qEDfA_WUoU2w/en-us_image_0000003600141672.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=F52BD27DADC41AFC5578C992B4DB027DFE46294F840A5DAD225F123BA4407A92)|

  电影列表页的3个基础区域介绍及实现方案如下表所示

  |编号|简介|实现方案|
  |:-|:----|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|顶部功能区|使用[拉伸能力](https://developer.huawei.com/consumer/cn/doc/doccenter-multi-device/bpta-multi-device-adaptive-layout#拉伸能力)结合断点控制元素尺寸，同时采用[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)组件填充中间空白区域。|
  |2|即将上映|[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件实现延伸能力，通过listDirection调整方向。|
  |3|正在热映|使用[WaterFlow](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-waterflow)容器，实现一列到多列的切换。在sm断点下依赖断点控制设置WaterFlow的columnsTemplate属性为1，在md断点下设置columnsTemplate为2，在lg断点下设置columnsTemplate为3。|

**电影简介页**

电影简介页展示电影的具体信息，在LG规格的屏幕上采用左右布局，充分利用空间。观察电影简介页在不同设备上的UX设计图，可进行如下设计：

* 将电影简介页划分为3个区域，效果图如下：

  |示意图|sm|md|lg|
  |:----|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |电影简介页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/JX2_B9KVT_W6pvJsChVRPw/en-us_image_0000003600201214.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=30EAF8BB6403D7D7F5B98EADC5BDB1427B4F40A5E72057932A9ED7E8B1A50285)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/8ZW5sh0KQNepJ2ahg0D_Xg/en-us_image_0000003600081726.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=50C1ED5E780552FCFB14F659F0402C4B057C8AF95B72C236A3A19CE90D77F146)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/7ZXIFZ0ZQJKumAdgzFMzvg/en-us_image_0000003600141673.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EB44D13438EEE814386CED0EAA02A38D77CFF8F0365DEEC88244AE34B0D6405)|

  电影简介页的3个基础区域介绍及实现方案如表所示：

  |编号|简介|实现方案|
  |:-|:----|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|顶部功能区|使用[拉伸能力](https://developer.huawei.com/consumer/cn/doc/doccenter-multi-device/bpta-multi-device-adaptive-layout#拉伸能力)结合断点控制元素尺寸。|
  |2|电影信息|利用响应式布局的栅格布局，使用[Grid](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid)组件实现挪移布局，设置aspectRatio属性实现缩放能力。|
  |3|电影详情区|使用tabs嵌套column，不同模块标题使用[拉伸能力](https://developer.huawei.com/consumer/cn/doc/doccenter-multi-device/bpta-multi-device-adaptive-layout#拉伸能力)结合断点控制元素尺寸，同时采用[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)组件填充中间空白区域。同多设备长视频界面 搜索发现，内容使用[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件实现延伸能力。|

**选影院页**

选影院页展示影院列表供用户选择，并提供电影海报预览。观察选影院页在不同设备上的UX设计图，可以进行以下设计：

* 将选影院页划分为3个区域。效果图如下：

  |示意图|sm|md|lg|
  |:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |选影院页-范式1|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/GmD64JNHQDGAK0xOKVj-iQ/en-us_image_0000003600201215.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A8E67D9F450EE4DD8915C9099878F983AE069F1B3C23E158D866863BFD933CC)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/YJwzEVxQQhe1Lga-Ru11SQ/en-us_image_0000003600081727.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=98D3C17FCB974670A6840F8325FE9653AEECC6F25BF7D7639300E848D37C969C)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/ZCITTRnuTFO-ITNq1kwu4Q/en-us_image_0000003600141674.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=6468EBCB9570635E9EF7CC698F5F09AD9DBAFF2DB2D28E1CF0ACCADC6FB2C986)|

  选影院页面的3个基础区域介绍及实现方案见下表：

  |编号|简介|实现方案|
  |:-|:----|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|顶部功能区|使用[拉伸能力](https://developer.huawei.com/consumer/cn/doc/doccenter-multi-device/bpta-multi-device-adaptive-layout#拉伸能力)结合断点控制元素尺寸。|
  |2|电影海报|[Swiper](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper)组件，指定displayCount属性实现占比能力，设置aspectRatio属性实现缩放能力。|
  |3|电影列表|使用[Tabs](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-tabs)组件+[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件，实现重复布局。|

**首页-推荐页**

首页-推荐页展示推荐的图文简略信息，不同设备上以不同列数呈现，增加信息量。观察首页-推荐页在不同设备上的UX设计图，可以进行如下设计：

* 将首页-推荐页划分为3个区域，效果图如下：

  |示意图|sm|md|lg|
  |:-----|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |首页-推荐页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/6q-7_P2LRiygJ3fwsM_i3g/en-us_image_0000003600201216.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=43217C499BEBF71DD8131DC32BFCE9A409FA2E2741D4A1FEA2AFFF7508C83ECF)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/JW5-xqPtQhWdqhDo96bRqw/en-us_image_0000003600081728.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=45A75BB9A48D7E28ED4765911367117852494CD1E9F424A323639D1FA3E812CB)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/u5owHWY0RN-Z4BGO8ZYZCA/en-us_image_0000003600141675.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6AE2CD10AD866B7423E726469371224D843244D0C977E08EF0E6D74E57BD461)|

  推荐页的3个基础区域及其实现方案见下表：

  |编号|简介|实现方案|
  |:-|:----|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|顶部功能区|使用[拉伸能力](https://developer.huawei.com/consumer/cn/doc/doccenter-multi-device/bpta-multi-device-adaptive-layout#拉伸能力)结合断点控制元素尺寸，同时采用[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)组件填充中间空白区域。|
  |2|推荐展示区|使用[WaterFlow](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-waterflow)容器，实现一列到多列的切换。在sm断点下依赖断点控制设置WaterFlow的columnsTemplate属性为2，在md断点下设置columnsTemplate为3，在lg断点下设置columnsTemplate为4。|
  |3|菜单导航栏|通过监听断点的变化来调整菜单导航栏的位置。|

  **首页-关注页**

  首页-关注页展示用户的关注列表及其最新发布的图文信息。提供了三种范式，开发者可自行选择参考。观察首页-关注页在不同设备上的UX设计图，可以进行如下设计：
  * 将首页-关注页划分为4个区域，效果图如下：

    |示意图|sm|md|lg|
    |:---------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    |首页-关注页-范式1|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/oo2U2MBDQJCC85LtWvmZow/en-us_image_0000003600201217.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=4825B432689D3A4F4D80FB4662941FBC0B71016F39B2604E8213BC201D103D6B)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/yYdLc2U5SQGqHbVLTQNswA/en-us_image_0000003600081729.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0AFFB9AEBA997D8F3877146E3D6921691A199A3B6D94F45E03EFBD903D6803B)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/8iGTvqR5RSGA1A6MOFAOtg/en-us_image_0000003600141676.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=989FD6E51CD0458AC7CB827B837126554B3319096C25DB0A27A379C362A14794)|
    |首页-关注页-范式2|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/Vpu61LkwTQGW4d3-3oUdGA/en-us_image_0000003600201218.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE9FC1361CEBF49828709A6770C99D555DDE299A9FD5397FAD4F9202EE774472)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/mmAgkfBVQ-m50Z_H3CZJfA/en-us_image_0000003600081730.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4CFEE7EF12111B0C0C815825023AFF258AFCF1E2F3477BEB07AFA93612468C9)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/VMqc7JmCTf6HQDy88_koCw/en-us_image_0000003600141677.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=31B4F3D1B048283856871D401EDE1A5E568847C13DCB1F5A7FF44CC8879D89EF)|
    |首页-关注页-范式3|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/VNga30m_QYK9F88wiHj_bA/en-us_image_0000003600201219.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9BEFEA2756C3190280C355F527C1110B26F65FBDEE0BA5C9A99D9160CC15A9B)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/ouW3U6nJTEe7GM7R-8yoVA/en-us_image_0000003600081731.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CF4757FEDDC51F7ED66DA1E575101AFAEBE111D822933D30DF00716E154DC36)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/aTT9b6UWSxCQ8Po05Bdgow/en-us_image_0000003600141678.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D526EC066887E9E9BE49B343075BFF5FE073F8AB3C608DF2DA6845A6BEBF6D5)|

    首页的4个基础区域介绍及实现方案见下表：

    |编号|简介|实现方案|
    |:-|:----|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    |1|顶部功能区|使用[拉伸能力](https://developer.huawei.com/consumer/cn/doc/doccenter-multi-device/bpta-multi-device-adaptive-layout#拉伸能力)结合断点控制元素尺寸，同时采用[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)组件填充中间空白区域。|
    |2|关注列表|[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件实现延伸能力。|
    |3|关注详情|使用[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件实现重复布局。|
    |4|菜单导航栏|通过监听断点的变化来调整菜单导航栏的位置。|

**短视频详情页**

短视频详情页提供视频播放及相关功能按钮，支持边看视频边看评论的页面设计。观察短视频页在不同设备上的UX设计图，设计如下：

* 将短视频页划分为4个区域，具体效果如下：

  |示意图|sm|md|lg|
  |:------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |短视频详情页-范例1|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/Ib4EhYXbTliBYfWzHDtS5A/en-us_image_0000003600201220.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=22E27F70F987042CFA5FF0476F65D7FDE010AF0F44CBC7A54107DBEA5A8FCADD)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/u_gX1bQ-QpC331Zvq0qyXQ/en-us_image_0000003600081732.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=248014162B8A102EF745E0B6F9E9823A0CD7B97A5A4C70589B50229FC3D76646)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/iH7OGr5lSEStEBV9TH43sw/en-us_image_0000003600141679.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AD752D6F286A7E8252A1F29792410CC32E1C5991C85DB99497E231C3CC47E8D)|
  |短视频详情页-范例2|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/RoMkpiLFR7OcY_y5eHGu4A/en-us_image_0000003600201221.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=2628A131A2F464EDBE65FBC6437FD63D52090229294B08DA0F1EC57F98CD57B2)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/YaX8GeYjRiSai3p_U4HzMA/en-us_image_0000003600081733.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=93D6DA8D810EBAAB7DAB84B64674FBD9C7A2E9FBC73F06E1E93A4D731EB3C614)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/temr-OORQ1yyo4_hh02e6A/en-us_image_0000003600141680.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=3908A705046BA26221F05D3DA9D23CC252625D66DBB8F6FE24E0384AA3E373B4)|
  |侧边栏-评论|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/rePz1-JTQd6LhQbcsoIwqQ/en-us_image_0000003600201222.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8765E02E75944F563FCEA1EB1E63B2EA6BF8C58BA145FC1D78CC4ADC1F7DFC6)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/k56f9jCxQaSIRKXLs4bArg/en-us_image_0000003600081734.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA93F69E7B2EB5E2F769A86B9F3232DEC273D16302E8E501985C6EE8BFD7E752)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/yu5ao1Y-Qmetyz_XrsFagg/en-us_image_0000003600141681.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=F173ACF919D27E059006331E806FD1E500CF208EB844D6B69B92B219035E9296)|
  |短视频详情页-标签页信息栏| |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/cFq-JW-BQLyy55TgyeJ1PQ/en-us_image_0000003600201223.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=978B95E56F7B0A3868865588936120B9D19692A17D5A5BF6E7E505C1AB4A190B)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/3wdQTJSaT9C4P6Mc4B0mYA/en-us_image_0000003600081735.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=29CA9566E2716036EA0728A6A6CD40BFFEA784D25840DE96196F178D5EAA1478)|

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
  |:--|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |直播页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/OZOAQwSbQUyL08JDP-qSVQ/en-us_image_0000003600141682.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E9B60BF34DC2F872D6CE964A793DBE699A8934BF25CD63853FC06636A5AC987)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/v71QqqICTKqrILaOzDGRIA/en-us_image_0000003600201224.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=728E90E71FE51F0DD0B8B1FD0293F0EA14BC6C98B16ADEC0B6EB6C33F10B81DB)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/ZLnHo5E1RzyAyC-xgLgf0Q/en-us_image_0000003600081736.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C60A8B54DA4EEE9E2D7A0C3351107AF1FF55DE50BE1EB51FD62DD29CD15B1E6)|

  直播页的基础区域介绍及实现方案如下表所示：

  |编号|简介|实现方案|
  |:-|:-----|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|直播区|使用[Stack](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-stack)容器组件实现Video组件和Text组件、Image组件的堆叠效果，其中Video组件使用.align(Alignment.Center)实现居中，背景模糊效果参考下方代码。|
  |2|评论区|使用[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件实现重复布局。|
  |3|评论输入区域|使用[TextInput](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-textinput)组件实现。|

* 直播区-背景模糊效果

  ```TypeScript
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
  |:---------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |图文详情页|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/GR2DK_0kQkCx5eFSxN83GQ/en-us_image_0000003600141683.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE7AABD3C1295E8C841164DD278BEF7088AFBDBEFC74BDD53EA0715CBFE88259)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/1d4qcCaXREy3dN_sd5o21g/en-us_image_0000003600201225.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1655E423091CD3350E14EF0742B8E23119AC5081D04E92FC57F18B3DFF5F9F6)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/xGT682SfQty2PeV_IIQheA/en-us_image_0000003600081737.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=A785C75844926E3E7333D835CA82FB13E3DCEE6406EE2D47DDE5813D77A3E583)|
  |图文详情页-上图下文| |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/oRPwkNISS1q282zDuKXTcQ/en-us_image_0000003600141684.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=430933A5FA56A66BED050007802F0EBC7360953C74EA4F2D6272E60E6A1CA86A)| |
  |侧边栏-商品详情| |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/xiTaMJ1fQ-Wn8avwgJY0JA/en-us_image_0000003600201226.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FE68A5E1DCDB0C35E6E9AD6032DE1CDE5C0F6A7DED78CD4FE80589DEBF29D64)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/gZtfm_FLQaC-RJZ1L-NQ6g/en-us_image_0000003600081738.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=5125DDDA0E43F46F71074599404EA8634EA953322D0BBC6ECF33B15C6CEED999)|
  |侧边栏-个人主页| |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/3EIiMlMEQUSRfUNn12I0rA/en-us_image_0000003600141685.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D7A82FB8AA3893EB79AC5D53F3D82EA5B1DD87D3D9597F6043069313BEBC32E)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/bYVp37HTTQmaj9NHdaJGwA/en-us_image_0000003600201227.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCC43FB7FD4BC0D46A803879FB12B12EBB517299FAD99FABC8CE046DA999707A)|

  图文详情页的7个基础区域及其实现方案如下表所示：

  |编号|简介|实现方案|
  |:-|:----|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|顶部功能区|使用[拉伸能力](https://developer.huawei.com/consumer/cn/doc/doccenter-multi-device/bpta-multi-device-adaptive-layout#拉伸能力)结合断点控制元素尺寸，同时采用[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)组件填充中间空白区域。|
  |2|图片展示区|[Swiper](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper)组件，设置aspectRatio属性实现缩放能力。|
  |3|文章详情|使用column组件展示文章详情。|
  |4|底部功能区|使用[拉伸能力](https://developer.huawei.com/consumer/cn/doc/doccenter-multi-device/bpta-multi-device-adaptive-layout#拉伸能力)结合断点控制元素尺寸。|
  |5|评论区|使用TextInput组件实现。|
  |6|商品详情|使用column组件，设置aspectRatio属性实现缩放能力。|
  |7|个人主页|使用[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件实现重复布局。|

* 上图下文有三种范式，可以通过调节swiper展示

  |范式一|范式二|范式三|
  |:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/iXScuXdIQcS8_LXfggRQ9A/en-us_image_0000003600081739.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FC45A96FE19055721B9895B5F05AE6BB937CD024C954DF6A3190CB9C7F10CA3)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/h53wlF84Qo-be6XoJalYqQ/en-us_image_0000003600141686.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=F82CCCAF39AD29C44530F1A47A71E6A9ACDC972E2F531F17D042EEC129976D41)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/QeY1NCK2SOms4Z-ahKUuDg/en-us_image_0000003600201228.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=45B3E5A1E33D4E7A4E71ABC7FB695765DEB6F64A7A5612ADB22D37C5316A8D0D)|

* 交互效果

  |点击缩放|双指滑动缩放|上滑沉浸式浏览|
  |:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/8HLo-AYUSj67o4cY352f3w/en-us_image_0000003600081740.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A18DF6EB3900A9619F5FF9119F4367D8C7645A59D6C20AD95A0F2481843EB8B)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/OQb6WVtXQZOmxaLufC7IUQ/en-us_image_0000003600141687.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=A10AD41956C62F2079EEFFD05F50F25BBE226DBF6022B083133B488F88DD91A7)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/ix8-vrCSQIW-Ix-mvZN2xQ/en-us_image_0000003600201229.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B07107A86773CCC9D17305F70E557A23B5BB2DF3BFBF0E9F6CA65B19F182D47)|

  ```TypeScript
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

