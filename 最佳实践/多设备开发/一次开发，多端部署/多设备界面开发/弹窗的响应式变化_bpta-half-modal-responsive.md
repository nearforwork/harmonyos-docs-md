# 弹窗的响应式变化

## 概述

弹窗是一种覆盖在当前页面上方、用于展示信息或接收用户操作的界面形式。ArkUI提供多种弹窗能力，开发者可根据业务场景灵活选择，详见[自定义弹窗选型与开发](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/custom-dialog-select-develop)。弹窗的主要分类如下：

|弹窗名称|应用场景|
|:---------------------------------|:---------------------------------|
|弹出框（Dialog）|展示用户当前需要或必须关注的信息或操作，例如二次退出应用|
|菜单（Menu/openMenu）|为用户提供可执行的操作，例如长按图标展示操作选项|
|气泡提示（Popup/openPopup）|为用户提供提示信息，例如单击问号图标弹出帮助提示|
|绑定模态页面（bindContentCover/bindSheet）|以新界面覆盖旧界面且旧界面不消失的转场方式，例如单击缩略图查看大图|
|即时反馈（Toast）|在小窗口中提供当前操作的简单反馈，例如提示文件保存成功|
|设置浮层（OverlayManager）|完全自定义内容、行为、样式的浮层展示，例如音乐、语音播放悬浮球或胶囊|

其中，弹出框（Dialog）、菜单（Menu）、气泡提示（Popup）等弹窗在不同设备上的默认样式保持一致。半模态弹窗通过[bindSheet](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-universal-attributes-sheet-transition#bindsheet)实现，具有preferType参数，能够跟随窗口宽度自动切换弹窗样式。因此，针对需适配跨设备样式差异的弹窗场景，更推荐采用半模态弹窗进行响应式变化。

本文将介绍半模态弹窗如何随横向断点进行响应式变化，覆盖以下两个典型场景：

* [购物场景](#购物场景)

* [日历场景](#日历场景)

## 实现原理

半模态弹窗通过preferType参数配置弹窗样式，取值与弹窗样式对应关系如下：

|取值|弹窗样式|
|:----------------------|:-----------------------|
|SheetType.BOTTOM|底部弹窗|
|SheetType.CENTER|居中弹窗|
|SheetType.POPUP|跟手弹窗,弹窗面板不支持跟手滑动，下滑面板不关闭|
|SheetType.SIDE|侧边弹窗|
|SheetType.CONTENT_COVER|全屏弹窗|

表格中的SheetType.POPUP是半模态弹窗的跟手弹窗，与概述中的"气泡提示（Popup/openPopup）"组件仅名称相似，二者概念不同。

未设置preferType时，半模态弹窗在不同断点下的默认样式如下：

|横向断点|默认弹窗样式|
|:---------------|:-----|
|sm（320vp-600vp）|底部弹窗|
|md（600vp-840vp）|居中弹窗|
|lg（840vp-1440vp）|跟手弹窗|
|xl（1440vp及以上）|跟手弹窗|

开发者可以根据业务需要，将preferType与横向断点关联，为不同断点设置不同的弹窗样式，实现弹窗的响应式变化。

对于md及以上的横向断点，当需要用户聚焦弹窗内容、专注完成当前操作时，推荐使用居中弹窗。例如，[购物场景](#购物场景)中单击【加入购物车】按钮进行加购，在md及以上横向断点采用居中弹窗。

当单击按钮拉起弹窗，需让用户感知弹窗与该按钮的对应关系时，可选用跟手弹窗。例如，[日历场景](#日历场景)中单击【+】按钮新建日程，在md及以上横向断点采用跟手弹窗。

## 购物场景

### 场景描述

购物场景中，用户浏览商品详情后，单击底部的【加入购物车】按钮拉起加购半模态弹窗。在横向断点为sm的窗口上，加购弹窗以**底部弹窗** 样式呈现，自下而上滑出。在横向断点为md及以上的窗口上，同样的加购弹窗以**居中弹窗**样式呈现，如下表所示：

|----|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|横向断点|sm|md|lg|xl|
|弹窗样式|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/7FcUN25SRmCepbjF4fJLkw/zh-cn_image_0000002835387779.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=3068FC51CC9431CBE03F4272E0D5364EB49E67646B64E10C395E836890D02C71)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/BdTsgvdmTv64BBsl5yGBsA/zh-cn_image_0000002806948114.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F6AD7043340440409CA2D299DAD25EA84F5E2F53E328ADC6713F2F43AE591A6)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/4rW2P8ccSAirlAi1uwYpJw/zh-cn_image_0000002835547757.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=246286E8E82D23CC6913F072313DE596960E16BE24745DEC6880B1480B7300C8)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/ApADcGxTRdKdjUwww9pxgg/zh-cn_image_0000002806948112.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=80614597D5A4A85AB1BDCF30C9743BB472D5C4CDB0A9B85E0FF3E43AC640CAF1)|

### 开发步骤

加购弹窗通过bindSheet()绑定，弹窗样式由横向断点决定。options中的preferType使用三元表达式按断点自动切换。

* 横向断点为sm时，preferType取SheetType.BOTTOM，弹窗以**底部弹窗**样式自下而上滑出。
* 横向断点为md及以上时，preferType取SheetType.CENTER，弹窗以**居中弹窗**样式呈现。

代码如下所示：

```TypeScript
.bindSheet($$this.isShowSheet, this.sheetBuilder(), {
  // ...
  preferType: this.breakpoint.widthBreakpoint <= WidthBreakpoint.WIDTH_SM ?
    SheetType.BOTTOM : SheetType.CENTER,
  // ...
})
```

## 日历场景

### 场景描述

日历场景中，用户单击右上角的【+】按钮，打开新建日程半模态弹窗。在横向断点为sm的窗口上，新建日程弹窗以**底部弹窗** 样式呈现。在横向断点为md及以上的窗口上，弹窗以**跟手弹窗**样式呈现，锚定在【+】按钮下方。如下表所示：

|----|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|横向断点|sm|md|lg|xl|
|弹窗样式|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/cAwo58EqTHyQMq2ZHfpt1A/zh-cn_image_0000002807108026.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=301CE26F08D7FB60A211E1512DC6DBF7EBE2E6ECAAF1FD159324E649C435B1BD)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/rIQEa_7JQ9SDFWnRq1RDww/zh-cn_image_0000002806948110.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FEE38A6ED08326E1F26410FF7B3ABD2CA2DEBC06F1E6ACD9980D2630E1703BA)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/989MxzXGQCidQHWS7NGkOQ/zh-cn_image_0000002835387777.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0FEE4D579F70EEDA2A8595FC4482287574EA4E7CCCE9E8C8FFADBB9BD09C08A)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/EWkuNzIMSr-5bpZ-DFS5Ng/zh-cn_image_0000002835547759.png?HW-CC-KV=V1&HW-CC-Date=20261215T110834Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA6CBB8D31438C62F90357736249457F7D42F3462183058FBA3D529BB3BF41FD)|

### 开发步骤

新建日程弹窗通过半模态弹窗bindSheet()实现，弹窗样式由横向断点决定。options中的preferType使用三元表达式按断点自动切换。

* 横向断点为sm时，preferType取SheetType.BOTTOM，弹窗以**底部弹窗**样式自下而上滑出。
* 横向断点为md及以上时，preferType取SheetType.POPUP，弹窗以**跟手弹窗**样式呈现。使用跟手弹窗时，默认允许与其下层页面进行交互。若要阻断弹窗外部的单击交互，使用户专注于弹窗内容，需显式设置enableOutsideInteractive字段为false。

代码如下所示：

```TypeScript
.bindSheet($$this.isShowSheet, this.sheetBuilder(), {
  // ...
  preferType: this.breakpoint.widthBreakpoint <= WidthBreakpoint.WIDTH_SM ?
    SheetType.BOTTOM : SheetType.POPUP,
  // ...
  enableOutsideInteractive: false,
  // ...
})
```

## 示例代码

[实现半模态弹窗的响应式变化](https://gitcode.com/HarmonyOS_Samples/ResponsiveModal)

