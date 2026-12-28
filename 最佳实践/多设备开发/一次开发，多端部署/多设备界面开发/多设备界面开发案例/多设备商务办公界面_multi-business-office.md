# 多设备商务办公界面

## 概述

本文从目前流行的垂类市场中，选择商务办公类应用作为典型案例，详细介绍"一多"在实际开发中的应用。主要包含入口、备忘录、笔记汇总、笔记、日历等典型页面。

* 核心功能：

  侧边栏显隐：监听断点变化，设置[SideBarContainer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer)组件的SideBarContainerType属性或改变showSideBar属性参数，实现侧边栏根据不同断点显示隐藏及显示类型的变化。

  分栏布局：分栏布局通过[Navigation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation)实现，监听断点变化，根据不同断点或状态改变Navigation的mode属性，实现单双栏切换的效果。

  宫格卡片：用网格布局[Grid](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid)组件，在不同断点下将父组件分为不同列数，来实现适应性布局的占比能力，可参考多设备长视频界面中首页的推荐视频实现方案，详细请见[推荐页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-video-app#推荐页)。
* 关键场景：

  入口-多实例：监听断点变化，设置[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件的listDirection属性。在断点为sm时，设置为Vertical纵向展示；其余断点为Horizontal横向展示。实现入口组件根据不同断点切换横向/纵向排列的效果。使用[startAbility()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#startability)实现点击子组件时拉起新实例的效果。

  备忘录-侧边栏显隐：监听断点变化，设置SideBarContainer组件的SideBarContainerType属性或改变showSideBar属性参数，实现侧边栏根据不同断点显示隐藏及显示类型的变化。

  日历-navigation的单双栏变化：监听断点变化，根据不同断点或状态改变[Navigation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation)的mode属性，实现单双栏切换的效果。

下面的章节将分别从[UX设计](#ux设计)、[架构设计](#架构设计)、[页面开发](#页面开发)三个角度给出推荐的参考样例，介绍"一多"商务办公类应用在开发过程中的最佳实践。
> 说明
>
> 阅读本文前，开发者需熟悉[ArkUI（方舟UI框架）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkui)和页面开发的"一多"能力（参考[一次开发，多端部署概览](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-overview)）。下文将详细介绍它们在"一多"开发实践中如何使用。

## UX设计

本示例中的商务办公应用包含入口、备忘录、笔记汇总、笔记、日历等页面。以平板端为例，应用的基本业务逻辑如下所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/MlXieXl_RRSIEkbozR3Wtg/en-us_image_0000003600081668.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7A14879253E510316D9A64F8C5122BC625E49A0D57519F7FD6D41DBA530F567)

## 架构设计

HarmonyOS的分层架构主要包括产品定制层、基础特性层和公共能力层，为开发者构建了清晰、高效、可扩展的设计架构。详细信息请参考[分层架构设计](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-layered-architecture-design)的逻辑设计。

## 页面开发

本章介绍商务办公类应用中如何使用"一多"布局能力，完成页面层级的单页面和多端适配。下文将从不同页面展开，介绍每个页面区域使用的具体布局能力，帮助开发者从零开始进行商务办公类应用的开发。

### 入口

* 将入口页划分为两部分，效果图如下：

  |横向断点|sm|md|lg|xl|
  |:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/hrwzJgvIRHCPo8y8kWPchQ/en-us_image_0000003600141615.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=2270876817C1BCCA4B5A3FCAC9DC792AE01C0051C322F352CDB7B75CD1BADA79)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/XCE2G5ZZT6uNg68O5BAVHg/en-us_image_0000003600201157.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=E81A9CAA0207472C1BB49A20374E935D89AAA629A1BA884AF31F3725A869D2CF)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/p2E1-kx7RI6g9BeGOO2V0Q/en-us_image_0000003600081669.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A25B9A0CF8A7635490060E8D79779B300D7205D960854E63FF1F3CA32D1C489)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/vrEPFWh6QFWg_F0ohpaItw/en-us_image_0000003600141616.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=894F07C26DE7E6289E0EE0169DA9411CA3C9EB6F07E2E9CC0E4EF3713FD64C3F)|

* 对各个区域使用的一多能力进行分析，实现方案如下表：

  |区域编号|简介|实现方案|
  |:---|:----|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|标题|[Text](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text)组件实现。|
  |2|多实例入口|设置[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件的listDirection属性在断点为sm时为Vertical纵向展示，其余断点为Horizontal横向展示，同时点击子组件使用[startAbility()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#startability)拉起新实例。|

* 多实例入口的实现：

  监听断点变化，设置List组件的listDirection属性。当断点为sm时，设置为Vertical纵向展示；其余断点时，设置为Horizontal横向展示，实现入口组件根据不同断点横向或纵向排列的效果。使用startAbility()实现点击子组件时拉起新实例的效果。

  ```TypeScript
  Column() {
    // ...
    List() {
      ForEach(this.directory, (item: DirectoryItem, index: number) => {
        ListItem() {
          Column() {
            // ...
          }
          // ...
          .onClick(() => {
            if (index === CommonConstants.COMMON_ZERO) {
              let want: Want = {
                bundleName: this.bundleName,
                abilityName: 'SecondAbility'
              };
              let option: StartOptions = { displayId: CommonConstants.COMMON_ZERO };
              this.context.startAbility(want, option);
            } else {
              let want: Want = {
                bundleName: this.bundleName,
                abilityName: 'ThirdAbility'
              };
              let option: StartOptions = { displayId: CommonConstants.COMMON_ZERO };
              this.context.startAbility(want, option);
            }
          })
        }
        // ...
        })
      }, (item: DirectoryItem) => JSON.stringify(item))
    }
    // ...
    .listDirection(this.breakPoint === CommonConstants.BREAK_POINT_SM ? Axis.Vertical : Axis.Horizontal)
  }
  ```

### 备忘录

* 将备忘录页划分为6个部分，效果图如下：

  |横向断点|sm|md|lg|xl|
  |:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/EalZsux9Q8Wwb1xsLA_1xw/en-us_image_0000003600201158.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CFE9B27C7CCA25900632EBE0E7AA4A627CB900005F79FDE428B5074E8375CF0)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/krbeoQLkSLeG2gRNWMOcDA/en-us_image_0000003600081670.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=0350C43C387F056963BFCABDE21E4614008B87961F90F2EA892B55105849444B)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/GcJpzH7cSwi0YDXHjhKMDQ/en-us_image_0000003600141617.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F278B0EBF90E2A0D3CCCFFD74225EA21C4EC66D54BEF6AE4A3DCA8223B518F3)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/oxsETMM7RRSozTkZdBuuSg/en-us_image_0000003600201159.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=04860708CCF20AD65B0CE9D6068A890693A0FF52CD6AEDA0B0FC455631831272)|

* 对各个区域使用的适配能力进行分析，实现方案如下表：

  |区域编号|简介|实现方案|
  |:---|:-----------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|侧边栏|监听断点变化，设置[SideBarContainer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer)的SideBarContainerType属性在断点为lg时为Embed，其余断点为Overlay，实现侧边栏根据不同断点显示类型变化的效果，代码可参考侧边栏显示类型变化。|
  |2|侧边栏显隐控件|监听断点变化，设置SideBarContainer组件的showSideBar属性，实现侧边栏根据不同断点显示隐藏的效果，代码可参考侧边栏显隐变化。|
  |3|navigation导航页|通过[Navigation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation)路由栈[NavPathStack](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation#navpathstack10)，将NavDestination页面信息入栈，实现NavDestination页面的展示。|
  |4|navigation内容页|NavDestination页面信息。|
  |5|navigation内容页-控制按钮|给控制按钮添加onClick()事件，通过自定义变量notesNavMode改变Navigation中mode属性的值，控制单双栏的变化，并通过自定义变量sideBarStatus改变SideBarContainer组件中showSideBar属性的值，控制侧边栏的显隐，实现内容页全屏展示或退出全屏的效果，代码可参考navigation内容页-控制按钮。|
  |6|按钮组件|监听断点变化，不同断点展示的位置不同。|

* 侧边栏显示类型变化

  监听断点变化，同时设置SideBarContainer组件的SideBarContainerType属性在断点为lg时为Embed，其余断点为Overlay，实现侧边栏根据不同断点显示类型变化的效果。

  ```TypeScript
  SideBarContainer(this.breakPoint === CommonConstants.BREAK_POINT_LG ? SideBarContainerType.Embed :
  SideBarContainerType.Overlay) {
    // ...
  }
  ```

* 侧边栏显隐变化

  监听断点变化，同时设置SideBarContainer组件的showSideBar属性，实现侧边栏根据不同断点显示隐藏的效果。

  ```TypeScript
  .showSideBar(this.breakPoint === CommonConstants.BREAK_POINT_LG ? this.arrowStatus : false)
  ```

* navigation内容页-控制按钮

  给控制按钮添加onClick()事件，通过自定义变量notesNavMode改变Navigation中mode属性的值，控制单双栏的变化，并通过自定义变量sideBarStatus改变SideBarContainer组件中showSideBar属性的值，控制侧边栏的显隐，实现内容页全屏展示或退出全屏的效果。

  ```TypeScript
  Row() {
    if (this.arrowStatus && this.breakPoint !== CommonConstants.BREAK_POINT_SM) {
      Column() {
        // ...
      }
      // ...
      .onClick(() => {
        this.notesNavMode = NavigationMode.Stack;
        this.arrowStatus = false;
        this.sideBarIsShown = false;
      })
      // ...
    } else {
      Column() {
        // ...
      }
      // ...
      .onClick(() => {
        if (this.breakPoint === CommonConstants.BREAK_POINT_SM) {
          this.notesPageInfos.pop();
        } else {
          this.notesNavMode = NavigationMode.Split;
          this.arrowStatus = true;
        }
        this.sideBarIsShown = true;
        if (this.breakPoint === CommonConstants.BREAK_POINT_LG) {
          this.sideBarStatus = true;
        }
      })
      // ...
    }
    // ...
  }
  ```

* 整个页面使用的是分栏布局，点击navigation导航页的某一备忘清单时，可分栏显示备忘内容，该功能在多设备银行理财界面中有详细介绍。

### 笔记汇总

* 笔记汇总页划分为4个部分，效果如下图所示：

  |横向断点|sm|md|lg|xl|
  |:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/oDTI5KUGQG6581H3IDNuPw/en-us_image_0000003600081671.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=55476FF2BF7264A9B2C4F449E193E8A2FD8BEF1977B7E6BF83E9F0731DE8C286)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/PUMQpRALSXqeYd7CwhrleA/en-us_image_0000003600141618.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=493B0CDCACA4DF0DCEF699EB9CAB52BC8CBD52DBB21528930BF4B4758E599EDC)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/BGvjQ9UWSaajpwHPYXa4tw/en-us_image_0000003600201160.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD073796D89B0CD1171A02486EEBFF61D1BD39DE59D5DE0F5410C8D413B9FED5)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/fUrDxrvHTGWBAqfi_uj6Uw/en-us_image_0000003600081672.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FB31C94B25B76E148221B82C26A8147FEF9D21A7FB19F5604F4315AAF9F4BD7)|

* 对各个区域使用的多种能力进行分析，实现方案如下表：

  |区域编号|简介|实现方案|
  |:---|:------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|侧边栏|监听断点变化，设置[SideBarContainer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer)组件的SideBarContainerType属性在断点为lg时为Embed，其余断点为Overlay，实现侧边栏根据不同断点显示类型变化的效果。|
  |2|侧边栏显隐控件|监听断点变化，设置SideBarContainer组件的showSideBar属性，实现侧边栏根据不同断点显示隐藏的效果。|
  |3|标题栏|空白部分使用[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)组件填充，实现拉伸能力。电脑设备需设置setWindowDecorVisible()接口，隐藏标题栏后避让系统绘制的右上角三键区域。|
  |4|笔记汇总|使用网格布局[Grid](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid)组件，在不同断点下将父组件分为不同列数，来实现适应性布局的占比能力，可参考多设备长视频界面中首页的推荐视频实现方案，详细请见[推荐页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-video-app#推荐页)。|

* 整个页面使用的是宫格卡片，点击某一个笔记时，可打开笔记实例。

### 笔记

* 将笔记页划分为3个部分，具体效果见下图：

  |横向断点|sm|md|lg|xl|
  |:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/d01rfHJeTNiK3Sena3ZJVw/en-us_image_0000003600141619.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=62457B52EBC18CE31B50CA5FBC5EC5C8E4D87D661DB6749F5263E4A1B4364432)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/bYsu11bgQo6kBEMSJzmUdg/en-us_image_0000003600201161.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C333E72721AF1B898E1EDB22904817D9FE89238163DF75858613F56DE016A5F)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/4Hy1up2MSXmQdqj6F4LNog/en-us_image_0000003600081673.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=21BEC547B3BD37587892A22157DD3027F970B542F4F5AEF29C69876FA3ECF862)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/Zt1bBmxcSsK1QbmFW2PrQA/en-us_image_0000003600141620.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E1A398E1BE6706C20F973980CABAA99E1531FFE7DC6179570F1AA3206CED141)|

* 对各个区域使用的多种能力进行分析，实现方案如下表：

  |区域编号|简介|实现方案|
  |:---|:---|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|标题栏|点击加号，增加[Tabs](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-tabs)标签及[TabContent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-tabcontent)，实现多实例的效果，空白部分使用Blank组件填充，实现拉伸能力。|
  |2|编辑按钮|监听断点变化，改变[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件下子组件的间隔宽度，同时设置固定宽度，当List组件下的Tabs内容超过设定宽度时隐藏部分Tabs，延伸显示更多。|
  |3|笔记内容|Tabs标签下的TabContent。|

### 日历

* 将日历页划分为6个部分，效果图如下：

  |横向断点|sm|md|lg|xl|
  |:---|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/oIvjdAF4QlmIOTutvsW21g/en-us_image_0000003600201162.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=C27DD635941A8AED2551C37855EA3A5D30FA896BCC0B995AA475CCD82A5E13EA)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/F3KpDyDUSDu15Fd9pWdvog/en-us_image_0000003600081674.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F30920E2759AE3FD21A99DCC2D91C7BFFB671EB9C2D365801AB5233ED67626F)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/didoVFssQhaDrrbIpp6RIA/en-us_image_0000003600141621.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=653D92DFD079D74E29E5C55E45DA37D75CF7AB2E95A5F24682C8B03A7E52362B)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/NbGrgbafRxWYMI1iT6ecNg/en-us_image_0000003600201163.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D75021B2425F38BFA2BA9F25F78E6577055A7553F9E3A0FFD14BE7874C23FC1)|

* 对各个区域使用的多种能力进行分析，实现方案如下表：

  |区域编号|简介|实现方案|
  |:---|:-------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|侧边栏|设置[SideBarContainer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer)组件的SideBarContainerType属性在断点为lg时为Embed，其余断点为Overlay，实现侧边栏根据不同断点显示类型变化的效果。|
  |2|侧边栏显隐控件|设置SideBarContainer组件的showSideBar属性，实现侧边栏根据不同断点显示隐藏的效果。|
  |3|标题栏|空白部分使用[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)组件填充，实现拉伸能力。电脑设备需设置setWindowDecorVisible()接口，隐藏标题栏后避让系统绘制的右上角三键区域。|
  |4|navigation导航页|使用[Grid](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid)组件设置columnsTemplate和rowsTemplate属性，实现五行七列的适应性布局。 通过[Navigation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation)路由栈[NavPathStack](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation#navpathstack10)，将NavDestination页面信息入栈，并监听断点变化，根据不同断点或状态改变Navigation的mode属性，实现单双栏切换及navigation内容页显隐的效果。|
  |5|navigation内容页|NavDestination页面信息。|
  |6|navigation控制按钮|给控制按钮添加onClick()事件，用来改变Navigation的mode属性，实现单双栏切换及控制navigation内容页显隐的效果，代码可参考单双栏切换。|

* 单双栏切换

  监听断点的变化，通过控制按钮的点击事件，用来改变Navigation的mode属性，实现单双栏切换及navigation内容页显隐。同时监听navigationMode变化，控制页面是否跳转。

  ```TypeScript
  Row() {
    // ...

    if (this.breakPoint !== CommonConstants.BREAK_POINT_SM) {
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
  Navigation(this.calendarPageInfos) {
    CalendarView()
  }
  .navDestination(this.pageMap)
  .mode(this.breakPoint === CommonConstants.BREAK_POINT_SM ? NavigationMode.Stack : this.navMode)
  // ...
  .onNavigationModeChange((mode: NavigationMode) => {
    if (this.breakPoint === CommonConstants.BREAK_POINT_SM || mode === NavigationMode.Stack) {
      this.calendarPageInfos.clear();
    } else if (mode === NavigationMode.Split) {
      this.calendarPageInfos.pushPath({ name: this.selectedItem.date, param: this.selectedItem }, false);
    }
  })
  ```

* 整个页面使用的是分栏布局，点击navigation导航页的某一日期时，可分栏显示行程内容，该功能在多设备银行理财界面中有详细介绍。

## 示例代码

* [多设备商务办公界面](https://gitcode.com/harmonyos_samples/MultiBusinessOffice)

