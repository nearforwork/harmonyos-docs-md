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

<table>

<tr>横向断点smmdlgxl

<tr>弹窗样式![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/LXyx8RPQTkGaXTszHRbOYA/en-us_image_0000003600081628.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=1AD2D97CD5914798844F3F8885FB39BAA10873BA92DC641DC5BA89956B520EB0 "Click to enlarge")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/Dt6qTf5FTGKQFLdeOHp0Ig/en-us_image_0000003600141575.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=0971FE45714BDD55404DDAD85330BAF072D9A2F003E12614E37C13B7CBD7BF3D "Click to enlarge")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/SYn6cahjTsGqp-SeVb34cw/en-us_image_0000003600201117.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=F824AB91BFDB69CDEC181F3FDA413F511922F40CE4BDAD8828A67AD6B9AE1E46 "Click to enlarge")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/WdEB0ajpRPixxN3nEFHD5Q/en-us_image_0000003600081629.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6BB31DBDBC735065952F0DB1D1549A763FF63CF6D023135451861576DF101F4 "Click to enlarge")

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

<table>

<tr>横向断点smmdlgxl

<tr>弹窗样式![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/KMqESH68Q1yj2LuDjQhwMw/en-us_image_0000003600141576.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=47854CBF2C6584EF404EC3C01690482AECE8FC7B9A4103877A866D4577FE6D7E "Click to enlarge")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/RHwILoBMSRa4sbrQzs5ExA/en-us_image_0000003600201118.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E46B30F25A3065EE4C75C2F4DA116594D4E2C1DB4099F6103D5E9D933CE2734 "Click to enlarge")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/CVWVcTlQTTSXIKOAZCf3Rg/en-us_image_0000003600081630.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBD2E0A4F5F6BDAAD3ED2CAA95E35390F5F20142C6AF0368270C8CDAB5EB5362 "Click to enlarge")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/kcXUzwK9QWma2xhF9CPhOw/en-us_image_0000003600141577.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=32B5041426F50A4E7DA630E2F479AB3A8320C598C8523EAB444402D014A12648 "Click to enlarge")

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

