# 多设备商务办公界面

## 概述

本文从目前流行的垂类市场中，选择商务办公类应用作为典型案例，详细介绍"一多"在实际开发中的应用。主要包含入口、备忘录、笔记汇总、笔记、日历等典型页面。

* 核心功能：

  侧边栏显隐：监听断点变化，设置[SideBarContainer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer)组件的SideBarContainerType属性或改变showSideBar属性参数，实现侧边栏根据不同断点显示隐藏及显示类型的变化。

  分栏布局：分栏布局通过[Navigation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation)实现，监听断点变化，根据不同断点或状态改变Navigation的mode属性，实现单双栏切换的效果。

  宫格卡片：用网格布局[Grid](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid)组件，在不同断点下将父组件分为不同列数，来实现自适应布局的占比能力，可参考多设备长视频界面中首页的推荐视频实现方案，详细请见[推荐页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-video-app#推荐页)。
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/HXWUfNBuR1abNzTVEvB62w/zh-cn_image_0000002838651633.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=16B1F195CEE8CA42FFC0E376D9EC897EAAA3471FE90E79E98257215096F353A8)

## 架构设计

HarmonyOS的分层架构主要包括产品定制层、基础特性层和公共能力层，为开发者构建了清晰、高效、可扩展的设计架构。详细信息请参考[分层架构设计](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-layered-architecture-design)的逻辑设计。

## 页面开发

本章介绍商务办公类应用中如何使用"一多"布局能力，完成页面层级的单页面和多端适配。下文将从不同页面展开，介绍每个页面区域使用的具体布局能力，帮助开发者从零开始进行商务办公类应用的开发。

### 入口

* 将入口页划分为两部分，效果图如下：

  |横向断点|sm|md|lg|xl|
  |:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/pzgycLOzRiu5iOco3Qeqzg/zh-cn_image_0000002838771655.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DF0A515A74D3AE3A96B7690EE46F6B4CB20E1A4981A8059CDAF60012751CB12)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/dpvH-T9DRX2XM5xF1KkXYA/zh-cn_image_0000002810491724.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAD04C0B6A68C3FF3A84D9B0FCE164612381FE7AFE83F59426158ED8302F5901)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/hytC_kntQ0SfLjvDv7_CQg/zh-cn_image_0000002810651716.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=B524F0E73A924C56F7B444A9267405E93DD0DCCF5E6158E76D88357112F9840E)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/T4A8KQmuTnWopeGDtuavKQ/zh-cn_image_0000002838651635.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFC945AEAF905DAD8DC29DE020A7AB2C9FE428F364C1439B93F05F9121512B97)|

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
  |效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/RgOinQ2HS0aGUSE8nJgQ8w/zh-cn_image_0000002838771657.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=A74CB6170DA8287E4E802309753EA17C35A3FED0EBC4DD0203B07C4CC5622CD1)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/RpDSsCP9Q7OEI8Sx360tZQ/zh-cn_image_0000002810491726.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=C23D4E743B806E07FD8EB5C20B065F8B2B2CFA209EC74E286DC06D3410A4B634)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/bJcEfNArQUyETw3LWd6ebA/zh-cn_image_0000002810651718.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB60A1978A15FD8990CDAC4FC2111D015343E8B3F312F791EEEA5E247D81173F)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/kJYEIHEWRfmP0SlHbnkzxg/zh-cn_image_0000002838651637.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B7A7FB59C5A9400CD387569299A7541BACAE6F98E8D2AD4720387E150D41DB1)|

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
  |效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/d7UPwE5TQEywIZCJwwiVeQ/zh-cn_image_0000002838771659.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F3C9E8642B4C422D2A0465682E4CBF4288EE4338A3DDBB1E736FDAEC348D4EC)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/lnjWY10MQKiNFvqaHaT1eQ/zh-cn_image_0000002810491728.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=81E654D8173E2B4890E757121CCA951353C354DDC2A016324377A37CD313D572)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/aL14kvkuSZudQCxmg6IlcA/zh-cn_image_0000002810651720.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FC4F6118CE75F93CC1A9F556C177882FCC53D130C70D485C9E6EDB965866842)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/5c6oXzTWSzWzDf6SIATpsA/zh-cn_image_0000002838651639.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=C04F94CFFF86C0754FD4A859DE37155A41D70526A02E7D11A02768BE474C1303)|

* 对各个区域使用的多种能力进行分析，实现方案如下表：

  |区域编号|简介|实现方案|
  |:---|:------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|侧边栏|监听断点变化，设置[SideBarContainer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer)组件的SideBarContainerType属性在断点为lg时为Embed，其余断点为Overlay，实现侧边栏根据不同断点显示类型变化的效果。|
  |2|侧边栏显隐控件|监听断点变化，设置SideBarContainer组件的showSideBar属性，实现侧边栏根据不同断点显示隐藏的效果。|
  |3|标题栏|空白部分使用[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)组件填充，实现拉伸能力。电脑设备需设置setWindowDecorVisible()接口，隐藏标题栏后避让系统绘制的右上角三键区域。|
  |4|笔记汇总|使用网格布局[Grid](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid)组件，在不同断点下将父组件分为不同列数，来实现自适应布局的占比能力，可参考多设备长视频界面中首页的推荐视频实现方案，详细请见[推荐页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-video-app#推荐页)。|

* 整个页面使用的是宫格卡片，点击某一个笔记时，可打开笔记实例。

### 笔记

* 将笔记页划分为3个部分，具体效果见下图：

  |横向断点|sm|md|lg|xl|
  |:---|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/UrYQUWS-RUOUgH-2uKP24g/zh-cn_image_0000002838771661.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E36C89BF5300C03F03D944510A2E904C3BC856247CE275BC035B415D8724C1B)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/AiqT-3M0TS-bzjFUPnT9pA/zh-cn_image_0000002810491730.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=75868FC48C0A6DD7AAE056FC4B92CC01D5BC9005D6CAD9BB3FF0357B21A39E7B)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/DD7IAhypRNa21fR7jcVrng/zh-cn_image_0000002810651722.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7157F01B1E0F6D8FE7ED140309BB9EAC2A3BDCD6FF5C5BA3F08E6CA80568AA9)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/CRGMhuaSSUOqFrKmvGR08A/zh-cn_image_0000002838651641.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=F17AAF183DF2BB7548F54EF504507C80CCB1DFA506EADE346DCBE736994049B7)|

* 对各个区域使用的多种能力进行分析，实现方案如下表：

  |区域编号|简介|实现方案|
  |:---|:---|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|标题栏|点击加号，增加[Tabs](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-tabs)标签及[TabContent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-tabcontent)，实现多实例的效果，空白部分使用Blank组件填充，实现拉伸能力。|
  |2|编辑按钮|监听断点变化，改变[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件下子组件的间隔宽度，同时设置固定宽度，当List组件下的Tabs内容超过设定宽度时隐藏部分Tabs，延伸显示更多。|
  |3|笔记内容|Tabs标签下的TabContent。|

### 日历

* 将日历页划分为6个部分，效果图如下：

  |横向断点|sm|md|lg|xl|
  |:---|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/YfheKw8tTiShh-8CFpbKwA/zh-cn_image_0000002838771663.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A3155728903C911AC116C676CF144A4CED852D2286C98EBCBDD90C84BE2ED4B)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/coMVy2FNQ3W1FeAHmhHACQ/zh-cn_image_0000002810491732.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBDC2EAA4E471BBFE55AD418DD7CF39745E6EF2B7EC1EF0ED952371D77CCC8C2)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/fqm4BbxGR66mjcsC9zzS_Q/zh-cn_image_0000002810651724.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A26C7D0CDFAE46DC3DB75DE9E30E256EDBCC4AE97D068156DBFBA5E2CB81E90)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/I99p7K_XTR2O4HDJp73ODQ/zh-cn_image_0000002838651643.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E08CF1CC11CFBB0D7BB5D8D78310F8A99718389ED23C883EA465E85005A3B1B)|

* 对各个区域使用的多种能力进行分析，实现方案如下表：

  |区域编号|简介|实现方案|
  |:---|:-------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |1|侧边栏|设置[SideBarContainer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-sidebarcontainer)组件的SideBarContainerType属性在断点为lg时为Embed，其余断点为Overlay，实现侧边栏根据不同断点显示类型变化的效果。|
  |2|侧边栏显隐控件|设置SideBarContainer组件的showSideBar属性，实现侧边栏根据不同断点显示隐藏的效果。|
  |3|标题栏|空白部分使用[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)组件填充，实现拉伸能力。电脑设备需设置setWindowDecorVisible()接口，隐藏标题栏后避让系统绘制的右上角三键区域。|
  |4|navigation导航页|使用[Grid](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-grid)组件设置columnsTemplate和rowsTemplate属性，实现五行七列的自适应布局。 通过[Navigation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation)路由栈[NavPathStack](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation#navpathstack10)，将NavDestination页面信息入栈，并监听断点变化，根据不同断点或状态改变Navigation的mode属性，实现单双栏切换及navigation内容页显隐的效果。|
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

