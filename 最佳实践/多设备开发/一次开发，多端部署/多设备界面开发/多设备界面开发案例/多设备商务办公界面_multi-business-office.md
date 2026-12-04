# 多设备商务办公界面

## 概述

本文从目前流行的垂类市场中，选择商务办公类应用作为典型案例，详细介绍"一多"在实际开发中的应用。主要包含入口、备忘录、笔记汇总、笔记、日历等典型页面。

* 核心功能： 侧边栏显隐：监听断点变化，设置[SideBarContainer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer)组件的SideBarContainerType属性或改变showSideBar属性参数，实现侧边栏根据不同断点显示隐藏及显示类型的变化。

  分栏布局：分栏布局通过[Navigation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation)实现，监听断点变化，根据不同断点或状态改变Navigation的mode属性，实现单双栏切换的效果。

  宫格卡片：用网格布局[Grid](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid)组件，在不同断点下将父组件分为不同列数，来实现自适应布局的占比能力，可参考多设备长视频界面中[首页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-video-app#section109591922155720)的推荐视频实现方案。


* 关键场景： 入口-多实例：监听断点变化，设置[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件的listDirection属性。在断点为sm时，设置为Vertical纵向展示；其余断点为Horizontal横向展示。实现入口组件根据不同断点切换横向/纵向排列的效果。使用[startAbility()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#startability)实现点击子组件时拉起新实例的效果。

  备忘录-侧边栏显隐：监听断点变化，设置SideBarContainer组件的SideBarContainerType属性或改变showSideBar属性参数，实现侧边栏根据不同断点显示隐藏及显示类型的变化。

  日历-navigation的单双栏变化：监听断点变化，根据不同断点或状态改变[Navigation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation)的mode属性，实现单双栏切换的效果。

下面的章节将分别从[UX设计](#section896911343456)、[架构设计](#section35961357151114)、[页面开发](#section183977201404)三个角度给出推荐的参考样例，介绍"一多"商务办公类应用在开发过程中的最佳实践。
> 说明
>
> 阅读本文前，开发者需熟悉[ArkUI（方舟UI框架）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkui)和页面开发的"一多"能力（参考[一次开发，多端部署概览](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-overview)）。下文将详细介绍它们在"一多"开发实践中如何使用。

## UX设计

本示例中的商务办公应用包含入口、备忘录、笔记汇总、笔记、日历等页面。以平板端为例，应用的基本业务逻辑如下所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/1sGSLL0OSfC_PRp0SECSTA/zh-cn_image_0000002229337365.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FE6079855F283F1CDA4E349B3450D6F82271973F235C89C4A00E9AB9A972D65 "点击放大")

## 架构设计

HarmonyOS的分层架构主要包括产品定制层、基础特性层和公共能力层，为开发者构建了清晰、高效、可扩展的设计架构。详细信息请参考[分层架构设计](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-layered-architecture-design)的逻辑设计。

## 页面开发

本章介绍商务办公类应用中如何使用"一多"布局能力，完成页面层级的单页面和多端适配。下文将从不同页面展开，介绍每个页面区域使用的具体布局能力，帮助开发者从零开始进行商务办公类应用的开发。

### 入口

* 将入口页划分为两部分，效果图如下：

  |横向断点|sm|md|lg|xl|
  |:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/7-EPJTkFSruGjjBjANXJGw/zh-cn_image_0000002193851956.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=6390626A4FBB93C504A2EB091313F94400679D7E6CE664316C0A4BE13C29D7B4 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/aN943estS06b_49W2IfR8w/zh-cn_image_0000002193851964.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=92B11D850AE7EF5E72354665B0B5531C46DEB23AB020A468E1C5EA06FF43082D "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/O3S1ioZZQVyyGyxeX2XPdg/zh-cn_image_0000002194011556.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A92E767E0B5082E5632E02CF50E881F5D9F9D0F121BBD09FFC233F5998FF8E6 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/D9-VSxnVQfCQ7zQLcXAFUg/zh-cn_image_0000002193851948.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=17EBA641536EBEF5AFBDFC87158A04E073C57523E48462F5A9F18DB7854BB24F "点击放大")|

* 对各个区域使用的一多能力进行分析，实现方案如下表：

  |区域编号|简介|实现方案|
  |:---|:----|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|标题|[Text](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text)组件实现。|
  |2|多实例入口|设置[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件的listDirection属性在断点为sm时为Vertical纵向展示，其余断点为Horizontal横向展示，同时点击子组件使用[startAbility()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#startability)拉起新实例。|


* 多实例入口的实现： 监听断点变化，设置List组件的listDirection属性。当断点为sm时，设置为Vertical纵向展示；其余断点时，设置为Horizontal横向展示，实现入口组件根据不同断点横向或纵向排列的效果。使用startAbility()实现点击子组件时拉起新实例的效果。

  ```typescript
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
  |:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/CqhxdinnTaaWiT8w60JgMQ/zh-cn_image_0000002194011568.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=E174F721B73DB18800EEFF8BC41D9A1DCC55B67BD65AF5DDB462A6559384593A "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/9QPVycSxQmCXn7_KWqfBUA/zh-cn_image_0000002194011540.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=50F6EF487FCB70B8FFD1B1EC2DDABC4C89FB674364E724550D184F496E6822ED "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/SYBWSnCsTL6bqfZot8IvrA/zh-cn_image_0000002229451829.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F79D1AC1B1DC70664F7A16018BE76057A452BB02D09CADDA4BDC24E5771D709 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/eAueM6S8QAukguYG4i5DCA/zh-cn_image_0000002193851980.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECAC0E23AD13F310FC57386C421B23CB5A585EFBA80145D5A7CB563C71607751 "点击放大")|

* 对各个区域使用的适配能力进行分析，实现方案如下表：

  |区域编号|简介|实现方案|
  |:---|:-----------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|侧边栏|监听断点变化，设置[SideBarContainer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer)的SideBarContainerType属性在断点为lg时为Embed，其余断点为Overlay，实现侧边栏根据不同断点显示类型变化的效果，代码可参考[侧边栏显示类型变化](#li46232105014)。|
  |2|侧边栏显隐控件|监听断点变化，设置SideBarContainer组件的showSideBar属性，实现侧边栏根据不同断点显示隐藏的效果，代码可参考[侧边栏显隐变化](#li68811147079)。|
  |3|navigation导航页|通过[Navigation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation)路由栈[NavPathStack](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation#navpathstack10)，将NavDestination页面信息入栈，实现NavDestination页面的展示。|
  |4|navigation内容页|NavDestination页面信息。|
  |5|navigation内容页-控制按钮|给控制按钮添加onClick事件，通过自定义变量notesNavMode改变Navigation中mode属性的值，控制单双栏的变化，并通过自定义变量sideBarStatus改变SideBarContainer组件中showSideBar属性的值，控制侧边栏的显隐，实现内容页全屏展示或退出全屏的效果，代码可参考[navigation内容页-控制按钮](#li14995047141210)。|
  |6|按钮组件|监听断点变化，不同断点展示的位置不同。|


* 侧边栏显示类型变化

  监听断点变化，同时设置SideBarContainer组件的SideBarContainerType属性在断点为lg时为Embed，其余断点为Overlay，实现侧边栏根据不同断点显示类型变化的效果。

  ```typescript
  SideBarContainer(this.breakPoint === CommonConstants.BREAK_POINT_LG ? SideBarContainerType.Embed :
  SideBarContainerType.Overlay) {
    // ...
  }
  ```


* 侧边栏显隐变化

  监听断点变化，同时设置SideBarContainer组件的showSideBar属性，实现侧边栏根据不同断点显示隐藏的效果。

  ```typescript
  .showSideBar(this.breakPoint === CommonConstants.BREAK_POINT_LG ? this.arrowStatus : false)
  ```


* navigation内容页-控制按钮

  给控制按钮添加onClick事件，通过自定义变量notesNavMode改变Navigation中mode属性的值，控制单双栏的变化，并通过自定义变量sideBarStatus改变SideBarContainer组件中showSideBar属性的值，控制侧边栏的显隐，实现内容页全屏展示或退出全屏的效果。

  ```typescript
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
  |:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/f8l9QHTaTFSqQJTSo5_GrA/zh-cn_image_0000002229451861.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=545EE94B68C33FCA3D2204AC62D856322894857477F883C5653976B90318C317 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/tvjuvYSwTCyAx-Rezfc7aQ/zh-cn_image_0000002193851968.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=D258B380D4D4EEE0E097482A26D3F15226818C9C3AF25EA4643660BCC916D488 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/69AcVFl2R4Wv-iW6HohMvw/zh-cn_image_0000002362020341.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=716ADA1994CC1502419E3CB501BBE3A87FB28C4270CE0E93FD0D2DF230CE97B4 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/8H7oF4BqT3i85f1ZIu0eeA/zh-cn_image_0000002362021569.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=51999011A00CB1A3632E5D8658D750602CD57F97DF5992875AAAC8B489C48EAB "点击放大")|

* 对各个区域使用的多种能力进行分析，实现方案如下表：

  |区域编号|简介|实现方案|
  |:---|:------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|侧边栏|监听断点变化，设置[SideBarContainer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer)组件的SideBarContainerType属性在断点为lg时为Embed，其余断点为Overlay，实现侧边栏根据不同断点显示类型变化的效果。|
  |2|侧边栏显隐控件|监听断点变化，设置SideBarContainer组件的showSideBar属性，实现侧边栏根据不同断点显示隐藏的效果。|
  |3|标题栏|空白部分使用[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)组件填充，实现拉伸能力。电脑设备需设置setWindowDecorVisible()接口，隐藏标题栏后避让系统绘制的右上角三键区域。|
  |4|笔记汇总|使用网格布局[Grid](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid)组件，在不同断点下将父组件分为不同列数，来实现自适应布局的占比能力，可参考多设备长视频界面中[首页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-video-app#section109591922155720)的推荐视频实现方案。|


* 整个页面使用的是宫格卡片，点击某一个笔记时，可打开笔记实例。

### 笔记

* 将笔记页划分为3个部分，具体效果见下图：

  |横向断点|sm|md|lg|xl|
  |:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/YBSfZx9VRMupGRd8P_dWIw/zh-cn_image_0000002229451825.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=009B0C5C20DAB7965C4ADE7B80EEF5DEB2CCCC7C1CAAB8C2A7CDACC774FF6313 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/pbe0rx2JRQq_zIdwLp4w2w/zh-cn_image_0000002229337345.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=C758FEF0919076848FA52A3DF542DB996C19568BBE8AFA8FCE9F3D149CD9D5C9 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/bhrm3jzsQb2n6Ki7Wj2kiA/zh-cn_image_0000002193851960.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=81CA8B6DFA4453FB7F8B0FC85B70AD8AE2F3DCD0A4E730003D33291F56BC9BAD "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/fe4ZR4hDQCOm_ikNegvW-Q/zh-cn_image_0000002194011532.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6C187D7D213B6C79A254BB603E3A0A0EF208120AB97DE4480430B8A0302E575 "点击放大")|

* 对各个区域使用的多种能力进行分析，实现方案如下表：

  |区域编号|简介|实现方案|
  |:---|:---|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|标题栏|点击加号，增加[Tabs](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-tabs)标签及[TabContent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-tabcontent)，实现多实例的效果，空白部分使用Blank组件填充，实现拉伸能力。|
  |2|编辑按钮|监听断点变化，改变[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件下子组件的间隔宽度，同时设置固定宽度，当List组件下的Tabs内容超过设定宽度时隐藏部分Tabs，延伸显示更多。|
  |3|笔记内容|Tabs标签下的TabContent。|

### 日历

* 将日历页划分为6个部分，效果图如下：

  |横向断点|sm|md|lg|xl|
  |:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/8dsZGpZjQTeTkqIdn5bf5Q/zh-cn_image_0000002193851992.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE5B81BF69C63A22E0B242D867E2A5665F311A6D866A4CFC25ECBCA8B7FFB0A6 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/nNVReEmDSCGq09TvuWJIcQ/zh-cn_image_0000002229451849.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=E105CC2BF35FD09EC2F14E535BFDB14DFF6FB8182073D461A6AA0C5AFF8FC104 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/OpY509tKSPamEZ9eWvI2tw/zh-cn_image_0000002229337337.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=86C07B74A374EEC8E47E9B05CB184842CCC8B7D6DB533D0543A8D6F10838C59F "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/5oRN_rSlQGqt401ENLHKYw/zh-cn_image_0000002194011544.png?HW-CC-KV=V1&HW-CC-Date=20261130T080534Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9DBC2CE43CDCDD60170F4668A4ACE0312E48F8DE64503A4BBBDD510F2005D58 "点击放大")|

* 对各个区域使用的多种能力进行分析，实现方案如下表：

  |区域编号|简介|实现方案|
  |:---|:-------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|侧边栏|设置[SideBarContainer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer)组件的SideBarContainerType属性在断点为lg时为Embed，其余断点为Overlay，实现侧边栏根据不同断点显示类型变化的效果。|
  |2|侧边栏显隐控件|设置SideBarContainer组件的showSideBar属性，实现侧边栏根据不同断点显示隐藏的效果。|
  |3|标题栏|空白部分使用[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)组件填充，实现拉伸能力。电脑设备需设置setWindowDecorVisible()接口，隐藏标题栏后避让系统绘制的右上角三键区域。|
  |4|navigation导航页|使用[Grid](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid)组件设置columnsTemplate和rowsTemplate属性，实现五行七列的自适应布局。 通过[Navigation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation)路由栈[NavPathStack](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation#navpathstack10)，将NavDestination页面信息入栈，并监听断点变化，根据不同断点或状态改变Navigation的mode属性，实现单双栏切换及navigation内容页显隐的效果。|
  |5|navigation内容页|NavDestination页面信息。|
  |6|navigation控制按钮|给控制按钮添加onClick事件，用来改变Navigation的mode属性，实现单双栏切换及控制navigation内容页显隐的效果，代码可参考[单双栏切换](#li12736428201)。|

* 单双栏切换

  监听断点的变化，通过控制按钮的点击事件，用来改变Navigation的mode属性，实现单双栏切换及navigation内容页显隐。同时监听navigationMode变化，控制页面是否跳转。

  ```typescript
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

