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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/sntcSnCQScCbGvfVru5sig/zh-cn_image_0000002829085309.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=554E5A19CE4183A4182C06D74F7A94414E24771B0A1B8C20D77C2D611220EF3F "单击放大")

## 架构设计

HarmonyOS的分层架构主要包括产品定制层、基础特性层和公共能力层，为开发者构建了清晰、高效、可扩展的设计架构。详细信息请参考[分层架构设计](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-layered-architecture-design)的逻辑设计。

## 页面开发

本章介绍商务办公类应用中如何使用"一多"布局能力，完成页面层级的单页面和多端适配。下文将从不同页面展开，介绍每个页面区域使用的具体布局能力，帮助开发者从零开始进行商务办公类应用的开发。

### 入口

* 将入口页划分为两部分，效果图如下：

  |横向断点|sm|md|lg|xl|
  |:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/Gq1V29tIQwSsDOrsI2UCvw/zh-cn_image_0000002800525442.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDBAFFBA43978BB28FD244DE2801282E81C28EDD4FF3CFB6B8AC782253EC6C87 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/nfRFXgO2SKeajktpNG1kFQ/zh-cn_image_0000002800685392.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=66EE5C715A9AB17FCB6769A3BDB2B020959469B35CDCF2C785319278A2BB69FF "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/p8kN_cjhQDCOmlsoec9SaA/zh-cn_image_0000002829205251.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=D95F215335F6676814CE8A5DE3501F291CB1FAF846BE1A1EA95A2D36CFCD3082 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/r48QvHF3TgG4UR3kght29g/zh-cn_image_0000002800685394.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF26193AB50A301CC5910DAE879ABAD5E9B6E949298BB7DFBAFCB369E7637D33 "单击放大")|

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
  |:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/bohdTg_LRa-adWGI9Xr1mw/zh-cn_image_0000002829085303.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7F9A602C86D325D30DE9425181D7ADFB204618BE69BF93B46152D7F8FA78F5E "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/qnSvU2ibT2mpG4wsnfIWeg/zh-cn_image_0000002829205261.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C5E3182D664A10554E699BC3B65A4DBEE7CF0498190CAB60D075E6DB2E26A67 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/7pj8qyuiSuuf688mGqBtjA/zh-cn_image_0000002800525448.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB7D6660547FBDE846732B5A2F6BDFAA5B27B301BE057E7195CEAE955BDD120A "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/aX3uNA_kQyeX2vjGMCJ8JA/zh-cn_image_0000002829085321.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=C27160A31C31A881FE261C313973A6C53F17EA0C3F62DD31D55BBC640E8DD750 "单击放大")|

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
  |效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/fFN9mx8RQsC061hG21N8IQ/zh-cn_image_0000002829205249.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=B101BA724BA40186F15EA16AA79E8303A9520DF441D12E1E5018CA1C1663BE70 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/wvvr9C3lSX-a1TVV9BVfIw/zh-cn_image_0000002829085313.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=A69B2E5812131A06863815E50DAD9205CE894AE815BBDF83EC46B06C2D167558 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/0TKRlfp_ThW5BJBm9llSig/zh-cn_image_0000002800685404.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B1E7AC699E6468A9F5A4830E1D783BAD82B6EAB0185F37F6280B76CC0A05C92 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/SMkRZqTVQPmVPr_yhLmERA/zh-cn_image_0000002800685406.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=329DE0DEB3D0778E08F08AEDDD09C2E5A33FC30D3E574D02C7C2D75246A9D2BF "单击放大")|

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
  |:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/sqijI7BaTr6GuuV8IpUOlw/zh-cn_image_0000002800685396.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=40FC8D6B9AE42425C12E648841FB72C27C249A72F3DC2E9EB244F4FAF7F6BE19 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/4mp6DXTwRYqXi31UGyGPNQ/zh-cn_image_0000002829205263.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=89AC15ADABB99A6B3CF8B31C4435677FBB78BC4FBBD1BD772DBE8E794912963A "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/23JruVLJTXml79p-f4y7rg/zh-cn_image_0000002829085307.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=87BBC85DC49FBED4BDCBAC82E1DCFAB8E364CFC3A3D60374C92BE7EA8DAB0E71 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/mpt6GTZ1QauITaADTiNGSA/zh-cn_image_0000002829085315.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F8C52F03C83074EFB2854A79A4A243A15F78387BB8DA4BDEC2EE2D633A58BF2 "单击放大")|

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
  |效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/vAhFNphsQaCloVzBnBLkTQ/zh-cn_image_0000002800685388.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1E9E1D9D75F0826CDF312259CE3F92098C3F0C1C096F644BA540750FBF6E02C "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/IgDY_G5NRkSR4_SkVx5yNg/zh-cn_image_0000002800685398.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=7ED674191E3ACC69A4942E60F58F375B358A4F46E1741FE118F1E523838F7541 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/S3w96uGZSqS2Hwdxip3qSQ/zh-cn_image_0000002800525450.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=1783518A4B4BF792D8AEC492E9B1B9F0725115F4ABCDF8E5E9CC454627AD05B6 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/e2TLmQBrTcuTQsUOB1y6-A/zh-cn_image_0000002800525436.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=D28478673C95E3576A1D26E17EE9F94FFDF77F4D4595938AC2E1F94919CD6BFC "单击放大")|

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

