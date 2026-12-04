# 布局分析

开发者可以使用ArkUI Inspector，在DevEco Studio上查看应用在真机上的UI显示效果，并通过查看多次操作后的界面状态，快速分析定位UI界面存在的问题。

ArkUI Inspector支持的功能包括：

* [查看设备上应用的UI显示效果](#section1645813371383)。
* [导出及导入应用UI界面快照](#section0442629153111)，脱离设备查看UI显示效果。
* 在组件树上选择组件，UI界面自动框选对应组件，属性列表显示当前组件的属性信息。
* 在UI界面点击选择组件，组件树对应组件变化为选中状态，属性列表显示当前组件的属性信息。
* [UI组件源码跳转](#section1226015494335)，选中UI组件后点击源码跳转按钮即可跳转至源码位置。
* [查看当前页面上所有组件显示区域](#section1137025915336)。
* 在组件树上选择自定义组件，属性列表显示当前组件配置的[状态变量信息以及影响组件](#section19923158103412)。
* [查看窗口交互事件](#section516993011576)，包括触屏、鼠标、按键、滚轮、窗口焦点变化事件。
* 按照组件粒度[3D展开应用](#section138812162416)，方便查看组件之间的嵌套、遮挡关系。

## 使用场景

针对界面较复杂的应用：

* 通过组件树查看组件的父子关系，检查是否存在冗余组件。
* 针对应用在真机或模拟器上运行出现UI界面显示异常，尤其经过多次界面复杂操作后产生的界面错误以及后台逻辑错误，进行问题分析定位。

## 使用约束

* 已通过USB或WLAN连接设备。
* 仅支持Stage工程。
* 仅支持全屏应用。
* 不支持应用市场上架的发布签名应用。

## 操作步骤

1. 在菜单栏点击**View > Tool Windows > ArkUI Inspector** ，或者在DevEco Studio下方点击**ArkUI Inspector**，打开ArkUI Inspector。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/zJDBU4-0S7GfQK3tdZxZFg/zh-cn_image_0000002821822491.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=B662D7B6233B1860D2F5AA040B487761936E6DD202E2426355814E8A26D7C84A)

2. 点击RUN![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/8N4UZx5eRpaGDBKX2J0NKg/zh-cn_image_0000002821822525.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=707BBFDEC37F484A48E370833DA3052570CD97513DA9E94B0FACEA92E954ADB7)或者DEBUG![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/yXeJLo5tQ3K0LsBuW49fSg/zh-cn_image_0000002793022600.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=99990A59A29576079835A944111851DD41F1F96744627959A1980F00AC26DA12)按钮，将应用推送安装到设备上，在设备的应用列表中选择当前显示在前台的UI进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/SZJjfaGDTUiuyNu6E4k3Ew/zh-cn_image_0000002821822477.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFFD06E91FD16FCA7E565A886D8FB9BF44E7DC91C3648DA8DD3A2FE7CBE3F80D)

3. ArkUI Inspector左侧为当前的组件树结构，中间栏显示当前设备的UI界面，右侧在选中组件的情况下为当前组件的属性信息。可以在左侧组件树上或在中间UI界面点击选择组件。当设备上UI发生变化时，可点击中间栏右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/ccj3gJbLR9eWWAiWyPJ9iw/zh-cn_image_0000002792862626.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B2EFCC1079296920BDA3EF7F51ECB10B1427B91FF0081B313B449B59D728D3F)按钮同步设备上的UI效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/vn75fMpXTqCKlupXdcQMxQ/zh-cn_image_0000002821742501.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4B1F6DCFDAD1A59911F626968E0352D72D50ED796BB4006697C831505E19E62)

4. 在设备框，点击设备列表的最后一项**Stop inspector**，可断开与设备的连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/A9oXgx71Q1-hq_YWHsU08Q/zh-cn_image_0000002821742513.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=113BF0ABC24B218C4B0CC8501E3EE8CE8BE0476A21994E2CB33D174D1E046679)

## 显示组件信息

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/OVI5yX28R_uVF927Kl1UhA/zh-cn_image_0000002793022562.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=8644449EA299F723DB7C273F2621F21AF22474C612008A5B9F7517D6C9829BEE "点击放大")，勾选**Show Tree Statistics** ，可显示组件树组件信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/kuG40KH0TJ-QKJ8Cc5JsaA/zh-cn_image_0000002821822521.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=208A19D4BE98D3F42E3BE2A29919B9A2C21C92A68527D438C5BF60717435EB03)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/A7XeCFbxT0uunBF_6wjKCw/zh-cn_image_0000002821822517.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=6721A2D183A38704026CAE85D2199E4766C261030D729161CDF075899B431918 "点击放大")，勾选**Show Hidden Components** ，可显示隐藏的组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/q8lzQ2bETi2XbQIAHuqAgg/zh-cn_image_0000002821822481.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA1B91323F9785AFD0F4FDA93ADE095FA477F510DB3278DE801E80AF9897CDD7)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/Ryg5TfABTC-jF9zv5ySAFg/zh-cn_image_0000002792862566.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=B18835CD7D98FDDE459A29134282A000866004C51198BA81B41DF5C24AE477BE "点击放大")，勾选**Show Custom Components** ，可过滤自定义组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/iK8AXERrTWWI8lcjLJSuuQ/zh-cn_image_0000002793022560.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=32D994EF0A662D1BA421D89B59DAF72462C8C78746DB5BD6B0DC54C693999D55)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/Q35UJaV8TPGV6XhCHRDC3w/zh-cn_image_0000002821742525.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=6932643464835BB77FC2EAB902881B68C2B320B78F48CFDFFC4867138BCBCF36 "点击放大")，勾选**Show System Components** ，可过滤系统组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/suq5XvtgRzSjpcQf6yLlCw/zh-cn_image_0000002821822497.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD180C89138E1615DC15158B49E0AF65EB7028D6302C75D60E2CEEF637C12C0D)

## 导入/导出UI界面快照

ArkUI Inspector支持导出及导入应用UI界面快照，脱离设备查看应用UI界面显示效果。

* 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/ssM9IFgTSBWHR0jJIkrjhQ/zh-cn_image_0000002793022534.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=94F09D54CEA3357C31CD39811D40DDCF843368C78D41E3E6E08854488556CE5E)可以导入本地的应用UI界面快照。导入成功后将在DevEco Studio中打开该快照。
* 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/m2tM-KNsTEKQ0OwG3dLj4g/zh-cn_image_0000002792862630.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD108C28C5B3838B7E086FE91708B9FFD1E9F2FE858E263FF991E2257AFCB50B)可以将应用UI界面快照导出到本地。导出成功后将默认在DevEco Studio中打开该快照。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/C8cPNO_7RHe58sLsSjD7JQ/zh-cn_image_0000002793022594.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=1648A654619B1378FEFB66C5DED699E4A4DDD27E903FE4F818B471119DF9E412)

## UI组件源码跳转

1. 单击**Run > Edit Configurations** ，勾选"**Enable DebugLine** "，点击**OK** 保存后，重新运行工程，表示开启源码跳转功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/2Hvh2qrgTvaf-6E4a5i_mg/zh-cn_image_0000002821822531.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFCEF9E2A5F9A42BCA45611F8E75BAB40E60890936D1CD75519B4D04CCB86928)
2. 在ArkUI Inspector中，选中要进行源码跳转的UI组件，点击右侧的源码跳转，即可跳转到UI组件源码位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/FXwSXvfhRsCCJazS6qdKjQ/zh-cn_image_0000002792862606.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=585BC331DB0D66A4EF4D94E1E361DB4980FE58D5B30B6DA2F0B7DB5093CCFE5A)

## 显示布局边框

在UI显示设置上，勾选"**Show Component Border**"，可显示当前页面所有组件的布局信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/_M5RZ92yQ02S6h1VV4W1DA/zh-cn_image_0000002821742507.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=502F8F688D4B2290F075CD6DA67B8E0B964071F4E1163BB845FAB463B9C4E4A3)

## 查看UI组件的状态变量

点击自定义组件，可以查看自定义组件的状态变量，以及状态变量影响的下一层组件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/RT7LA_wOTbK6mA2N3nQVgQ/zh-cn_image_0000002792862590.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8ADC8465790D813901F562C4534E278F056F6D60C9FA16797E45B5BE39A285C)

## 查看窗口交互事件

从DevEco Studio 6.1.0 Beta1版本开始，支持查看[窗口交互事件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-interaction-capability-overview)，包括触屏、鼠标、按键、滚轮、窗口焦点变化事件，帮助开发者定位窗口发生失焦、获焦、重绘等问题。

选择**WindowEvents** 页签，点击Start按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/uP_0ooWiSWKgpTsOY4Y0KA/zh-cn_image_0000002793022550.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=73F5578BCDD3B778ACCB3D3C77E89A74679720BAAD0916147D24E6B18D987124)，开始上报事件消息，包括事件时间戳、窗口ID、事件类型、坐标等，支持按事件类型过滤。点击Stop按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/CbEESEwVQdCIgI46h4nJDQ/zh-cn_image_0000002821742521.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CAA35ABD2AE181657FCDE8A639E22BF33CEA8C2CD4AD407C97F9E52A4B41554)，即可停止上报事件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/sOQ7PXwoSWGVpee5aVsiag/zh-cn_image_0000002821742511.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=19A5017E1C56A813FC5015671D6A6C39A59DBD364CF571FB744CE838E82C4CE1)

## 3D展开应用

ArkUI Inspector支持将应用按照组件粒度进行3D展开，即UI界面能够在Z轴展开，方便查看组件之间的嵌套、遮挡关系。

该功能从DevEco Studio 6.0.0 Beta1版本开始支持，同时设备系统版本需要升级到API 20。

### 使用场景

* 点击图层可以精准选中和查看被遮挡的组件，可用于定位组件是否被遮挡等问题。
* 3D视图展示的图层均是组件树上参与渲染的组件，可帮助开发者判断组件是否需要进行渲染，例如过长的列表、不可见区域是否需要渲染，帮助开发者优化渲染性能。
* 对于页面复杂、小组件较多的场景，在组件树或者2D视图中难以选中，通过3D视图增加图层之间的距离，能够有效地突出小组件，使其更易于选中。

### 进入3D视图

点击3D View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/2IVe8LujTb-6AwpSKtbzOw/zh-cn_image_0000002792862612.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=7100EE82A6A9D9F0B63F3ABEB7B29059DA20980A77DEBFDA9B2B3D080E66E70B)，进入3D视图。首次进入3D视图会加载3D数据，请等待数据加载完成。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/ifmoHF2eTG-jKwWe1XMyiA/zh-cn_image_0000002793022546.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=86371A9811E441E96C6DB0FDB10639DAF055801D7F71BA13F247F157D781B82A)

### 基础操作

* 旋转视图：按住鼠标左键移动。
* 平移视图：按住鼠标右键移动。
* 放大/缩小视图：滚动鼠标滚轮。

### 隐藏前方图层

选中图层后，图层会显示蓝色边框，点击Hide Views in Front按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/xx0yV5YEQqmUb_6th8bIRw/zh-cn_image_0000002793022538.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=85DA3CB6BA366DB6CFB637568266D3E9C2C9218CD6439169314A966E1EC8E707)，能够隐藏当前选中图层前方（朝向用户）的所有图层，避免不必要图层的干扰。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/mt-yMAj-TiOYbOkdzcyi4w/zh-cn_image_0000002792862598.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=EACD7B465391512F396CF6B67185ED333101B189ACDAC203B0B37534856AC7DC)

### 隐藏后方图层

和隐藏前方图层类似，选中图层后，点击Hide Views Behind按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/T28CjX7KRpWZ9PAUn1rvLg/zh-cn_image_0000002792862614.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D94EA0E4EB9BBE85B9223B3D78D51232ADC7B89D947511E82F12B1A316C4657)，能够隐藏当前选中图层后方的所有图层。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/Ys_0m7fyRJaryQydSCk2Ew/zh-cn_image_0000002821822499.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=32DF6F36F644F369FC31F030DD1473E3B2A6AA688437FEFAE9DF783BE9D8C726)

### 恢复隐藏图层

点击Restore Hidden Views按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/AgyL4Qr8T76hHXl2byL5mA/zh-cn_image_0000002821742543.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C6124188224742691A73652334ABD47494F8427063F5BE9D97EF38C924C20F5)，能够恢复所有隐藏的前方图层和后方图层。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/KsYvbU7pRmGltEzh2gyGrg/zh-cn_image_0000002821822485.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=08C4926F8A485283B254FE6940AC5B272528F372D871034B02146F391A2D82E0)

### 切换图层排列顺序

图层有两种排列顺序，id顺序和层级顺序。

* id顺序：默认顺序，即渲染的顺序，也是组件真实显示的顺序，图层的遮挡关系和实际应用一致，每个图层显示在一个Z轴平面上，但如果图层数量较多，会导致Z轴过长，操作不方便。
* 层级顺序：组件树上同一层级的组件，在3D视图中会显示在相同Z轴平面上，能够有效减少3D视图下Z轴长度。

切换方式：点击Switch to Layer Order/Switch to Id Order按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/2uAlVHe1TXGCsJ8mL2lTwA/zh-cn_image_0000002821742539.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9D3D4F083812647596978E08254DCB92EFD8A3EE4D0EAC0C7DA9C8DDC9BD02A)，可以将图层的排列顺序分别切换至层级顺序/id顺序。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/xMkLN4i4R8CweRJ6ZJD5UQ/zh-cn_image_0000002792862584.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DA406C6EBFDC91B4F0DFCBD9CF4E80372203E9F3847D19FDD923D6BDD1E544D)

### 调节图层间距

鼠标悬浮在Adjust the Gap of Layers按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/sx3aK0owT-iUn7mnlypPAw/zh-cn_image_0000002793022576.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C5570FE9F51924C60E688C0C53A223CF297EAB0F6B6F62A4791AD90BC4398A6)上，出现一个拖动条，拖动后可调节图层间的距离，范围是0~100px。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/0i5msSHLQpS5UN96pCkl2g/zh-cn_image_0000002793022544.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C8B8434539629C615B0D07279D890844FCA15487D5EFE5B185547BBEA6356A1)

### 显示/隐藏图层边框

DevEco Studio默认给图层加了边框，此边框并非应用自身边框，便于查看透明图层。点击Hide Border按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/tvpaHekeRvC5loY221hp8Q/zh-cn_image_0000002792862628.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=18F4D08B6514055791EE76CD0C2680DBC385DB97C9EF68853FFB828095755375)或Show Border![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/woMWuoZSS22NQglyltbFlA/zh-cn_image_0000002821822509.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=0828BCF405CB1D6F58D7ED24187038854B5F4B862A0F9A37D00F7A46DD5177BF)可以隐藏或显示图层边框。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/OvyfxVpjQ_WHp7AkoaR7PQ/zh-cn_image_0000002793022582.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC21FD90D9B79361C8405C263810BB8A41C411BE75E42D519F61187312ACF8D2)

### 放大/缩小视图

点击Zoom In按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/c18SWVL0S66rguf2hEWcMg/zh-cn_image_0000002821742531.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFDEAAE9F42884830DF9762D2874D2CF1BAC376FB519DF909EB917C3A7A8156C)或Zoom Out按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/Vu9tVuACT6ac-mLU32tQyQ/zh-cn_image_0000002821822501.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D1B639263CC0896A93853BF796135F124D252F800664CD571EC928D60189577)，能够放大或缩小3D视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/GeAOUHwwSkSenSQYKUWntQ/zh-cn_image_0000002821742537.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D483685929D8F37ED8BF3235D2C229EA9AD1C52035A4CE0E311B798848E2843)

### 自适应窗口

点击Zoom to Fit Screen按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/lrLUDpLqRFiA7DM65PhtEA/zh-cn_image_0000002821742493.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD38E7A630BD8D79471E95C8E7C72E21710B119774A4958EB297E181D386E10D)，能够自动根据窗口大小，调整3D图层的缩放比例，并使3D视图回到区域中间。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/PYELA_fcQbSnL5zNAQlL_w/zh-cn_image_0000002792862618.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8526126877CA87FF042E9076A85F4C2070BE452407FEF67BB20111FD49FD8A8)

### 切换正面/侧面视图

DevEco Studio默认展示侧面视图，经过复杂的旋转后，可点击Switch to Front View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/0G3NJ6vkRzu5_MBndgH_vg/zh-cn_image_0000002792862622.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=65402A0ED6B923F97F1DA2871A903E21B81C024D577566029E7F9D30F9175AC4)或Switch to Side View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/nELOrIR-Tf-pHTJzPXkPpA/zh-cn_image_0000002793022598.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7761A84E154E86702F5F5CA561AC172741820D986B7322684EEBF5989722896)，将3D视图自动调整到预设的正面或侧面视角。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/cEdtHJ2rTNqVYyJ401pXcQ/zh-cn_image_0000002821822483.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=80AABEFE3DEB429872BF9D96F69862507915A94C0963C6855449DF171E654EE4)

### 返回2D视图

点击2D View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/Ek2Vgl0fTXuPM6r-Z9iJDw/zh-cn_image_0000002793022556.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=B874E7085FAB66C3B3FD995FBC83DBFEA0BA7468DF30F732645726DBF4991E07)，可切换至2D视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/TrFKBbJQQN2Cm_Ha6J9WMg/zh-cn_image_0000002821742527.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DA764663503D680DE9A4699DD9C877BAE1B5BCDB8439256C7AFCD8C08F95907)

