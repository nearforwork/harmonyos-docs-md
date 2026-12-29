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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/aALe58A6QOOBPtYbhdi7qQ/zh-cn_image_0000002821822491.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=59C4E1730E092AFE77DA8840ACE28662538E60DB1622678F8D17DBB7912584F2)

2. 点击RUN![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/o7KFFCfyRRKS9Yrilc_Rbw/zh-cn_image_0000002821822525.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=10838F7747ECCC080D8A7248974AE13029671D960C0FF7C3CD27991706C61405)或者DEBUG![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/cUbQes0BTOeti1aUaWXltg/zh-cn_image_0000002793022600.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=1209BCC5798D2B5D34883E46214559F8B885790494890A88902A97F66E4B2169)按钮，将应用推送安装到设备上，在设备的应用列表中选择当前显示在前台的UI进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/HglwX1LOTxOAx_ar3Lu7DQ/zh-cn_image_0000002821822477.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=43AEF3DD0C6933AFD31C905897FB04D00FAAB38EC075B0EACF787A44AFC7ACF2)

3. ArkUI Inspector左侧为当前的组件树结构，中间栏显示当前设备的UI界面，右侧在选中组件的情况下为当前组件的属性信息。可以在左侧组件树上或在中间UI界面点击选择组件。当设备上UI发生变化时，可点击中间栏右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/aW8zQAY4TBWLuOLflMYr8A/zh-cn_image_0000002792862626.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=F31D869947EC5229930D019E74CB41AA53C0A8F2D975F71CCE8B83846D6CF7CB)按钮同步设备上的UI效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/gVAKBQhmSkWCARBL1RGPuQ/zh-cn_image_0000002821742501.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2071C61E19CF9288C3BD2E18EEEFACBCCA03847C496635F0FFFB99E47FFBE7A)

4. 在设备框，点击设备列表的最后一项**Stop inspector**，可断开与设备的连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/igbttOhiQIy8i38j_QPTtg/zh-cn_image_0000002821742513.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C7195DA8C18BD7E4FF6B1DAEB026B62F698648F0C9F13BF7F8D22027CFCE0CF)

## 显示组件信息

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/dK6rrXjPSmGG8Y9k3F9OFA/zh-cn_image_0000002793022562.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=99BDD4F232FADB459A334CFF8181E78524F0A8932921FBEF32278888356E7615 "单击放大")，勾选**Show Tree Statistics** ，可显示组件树组件信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/YVShBRDYQ7CXk_v2Kh3wYQ/zh-cn_image_0000002821822521.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=84CE38343994A92E7A3430B7B859FA366164AF4C7BCD459CF4D23BDF4DC5F98D)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/LzsQDI29RJmrG588gsMp7Q/zh-cn_image_0000002821822517.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=F66F8EA801D5AE98A18B3D89E24C0E7683E20B7A9534866E212617F6CD00C412 "单击放大")，勾选**Show Hidden Components** ，可显示隐藏的组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/ZmURy4OFRhWy_x4yC8cuPA/zh-cn_image_0000002821822481.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=45C6B0CDC68B8CD08D8A8825B11E7FDC63163AC6AA82E0C3FEBEFFC9ECFE14DE)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/n4uMnElIR1Wqe5GIvDiuMw/zh-cn_image_0000002792862566.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=65E921F786513F4679A8B5BE196495B1D2C9D9EEBBA88E8B1F013020524BE93E "单击放大")，勾选**Show Custom Components** ，可过滤自定义组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/ES9bjAsGTriOfwwn4ES2Tw/zh-cn_image_0000002793022560.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=28F1A0B2820D9CA986F5280713545752B82A9688E60CA1BD52AE93BA86B7CA53)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/1FfpS-ZJRuqpMrhb46XtWA/zh-cn_image_0000002821742525.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7753C333F0286344AD2D756C900C4A3162FB8B89A620F43F7695A183966F367 "单击放大")，勾选**Show System Components** ，可过滤系统组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/jTgoDihjQ1arVzYOHH5Qtg/zh-cn_image_0000002821822497.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3187353CA0280A39A9CE8E5EE2503206FBE3B178A7BD58CB3304A4823EB18F6)

## 导入/导出UI界面快照

ArkUI Inspector支持导出及导入应用UI界面快照，脱离设备查看应用UI界面显示效果。

* 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/ANuhxgF_RfyPtjulg8Y-8Q/zh-cn_image_0000002793022534.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=642D8726B98C439F2CD6AB0CA098F822AC1A83A19D037BCECF3A6F1FCC34BD81)可以导入本地的应用UI界面快照。导入成功后将在DevEco Studio中打开该快照。
* 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/yhetyLn2Q--PmauVP0BAfQ/zh-cn_image_0000002792862630.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=B689CC922E031C07EFC11759E69A780A40CB4FDD2F2FC9727491C3F6B1201FD7)可以将应用UI界面快照导出到本地。导出成功后将默认在DevEco Studio中打开该快照。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/ULGYsFe1TJ6LZLF1o0zBNA/zh-cn_image_0000002793022594.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=38281C5264E6FAA7997021B740AB399293666AC41EC09E3E16763E028895612A)

## UI组件源码跳转

1. 单击**Run > Edit Configurations** ，勾选"**Enable DebugLine** "，点击**OK** 保存后，重新运行工程，表示开启源码跳转功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/UrK3ctMHRXeQFxooJcMhTg/zh-cn_image_0000002821822531.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CB48C2A097D5810EE57197D3E95A87BE3F7CE0EDA36D0743315DE6D1990FDB2)
2. 在ArkUI Inspector中，选中要进行源码跳转的UI组件，点击右侧的源码跳转，即可跳转到UI组件源码位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/oRzqO7PGSz2yuEqvErprjQ/zh-cn_image_0000002792862606.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAB5EFA934CF9CCB9F2AA6FDE01A53E7B49C403BA306C7114FEB79BA748B5E98)

## 显示布局边框

在UI显示设置上，勾选"**Show Component Border**"，可显示当前页面所有组件的布局信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/cFJCoJTfRECu3aq8hqpnpw/zh-cn_image_0000002821742507.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=B815319C4872DA7D05B2B568DF4C5D02F107399E531A4C0EE142CF2585B6E504)

## 查看UI组件的状态变量

点击自定义组件，可以查看自定义组件的状态变量，以及状态变量影响的下一层组件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/S1m527eNRXioPnfQnQODDw/zh-cn_image_0000002792862590.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4F98DD82B35E01FB39C92BCCC443C06F95FAD4280FF8E739AB72ED99A9EA971)

## 查看窗口交互事件

从DevEco Studio 6.1.0 Beta1版本开始，支持查看[窗口交互事件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-interaction-capability-overview)，包括触屏、鼠标、按键、滚轮、窗口焦点变化事件，帮助开发者定位窗口发生失焦、获焦、重绘等问题。

选择**WindowEvents** 页签，点击Start按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/xHI-mwAHTuOMQNESSwN2qg/zh-cn_image_0000002793022550.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=17CDDAEBEB6DA031CB4D9626792F561BFB783CC96E54359914B5B7BF75E2AE6B)，开始上报事件消息，包括事件时间戳、窗口ID、事件类型、坐标等，支持按事件类型过滤。点击Stop按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/IoESnCoZRQS56h9g6lSXKQ/zh-cn_image_0000002821742521.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=2741C2FEC23F34C92FD4C5BDB305166EA4165664AE8C62D4A2A380CCD3CC4F3E)，即可停止上报事件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/xYFXKKMBRLGOm_fhOkn-Gg/zh-cn_image_0000002821742511.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=C557020101E1A39FFE4B8DC3AABB21838898441895A04C754D8A9E6A8C7F0DC4)

## 3D展开应用

ArkUI Inspector支持将应用按照组件粒度进行3D展开，即UI界面能够在Z轴展开，方便查看组件之间的嵌套、遮挡关系。

该功能从DevEco Studio 6.0.0 Beta1版本开始支持，同时设备系统版本需要升级到API 20。

### 使用场景

* 点击图层可以精准选中和查看被遮挡的组件，可用于定位组件是否被遮挡等问题。
* 3D视图展示的图层均是组件树上参与渲染的组件，可帮助开发者判断组件是否需要进行渲染，例如过长的列表、不可见区域是否需要渲染，帮助开发者优化渲染性能。
* 对于页面复杂、小组件较多的场景，在组件树或者2D视图中难以选中，通过3D视图增加图层之间的距离，能够有效地突出小组件，使其更易于选中。

### 进入3D视图

点击3D View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/n3K9c9YcQnyxbfepy1BWfA/zh-cn_image_0000002792862612.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=C34CCFE3976A4B97918B1F98BDE4381318297AEE8686F0375738920FFE8AE1FF)，进入3D视图。首次进入3D视图会加载3D数据，请等待数据加载完成。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/kVvx1kpPTIeFMDYweJOMPQ/zh-cn_image_0000002793022546.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=2ACFB92284292499F85ADA64127BC6EE1CB27C16C9230D150C68D82501AAFF85)

### 基础操作

* 旋转视图：按住鼠标左键移动。
* 平移视图：按住鼠标右键移动。
* 放大/缩小视图：滚动鼠标滚轮。

### 隐藏前方图层

选中图层后，图层会显示蓝色边框，点击Hide Views in Front按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/Gk3ktKTlTTyM0NSyeOSXcg/zh-cn_image_0000002793022538.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0CF9FEB6EA6337BA80FBAC4C8E5E8E81149DFEFE77632AD1D7B8FEDEBFDFA44)，能够隐藏当前选中图层前方（朝向用户）的所有图层，避免不必要图层的干扰。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/dCVhGfzyQ_WTMYsCXvD45g/zh-cn_image_0000002792862598.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=39C9DFB721A3DFC9E09552E6E1988873B2C734D43E51CC96E21CDE9FEB438D1B)

### 隐藏后方图层

和隐藏前方图层类似，选中图层后，点击Hide Views Behind按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/KB3ZgzyNREy1kUNKimY78A/zh-cn_image_0000002792862614.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=F87A3E877072BBCE9ADDC50317282CFE641FA72ACB9B227FC4E39F311DB09219)，能够隐藏当前选中图层后方的所有图层。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/OXtNbZdxTUOJYmps1Jc1ZA/zh-cn_image_0000002821822499.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EE9BAE09B84B53681CA9D3EFE327C4B5804DAD645118C9F257B234C452A291E)

### 恢复隐藏图层

点击Restore Hidden Views按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/kAb8LLH6SvC0kbiwOOUbSw/zh-cn_image_0000002821742543.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=76EA1A39F1811F3D28E55F4B569235260C57CD1D31CC030C71DC98FBFCD05C6C)，能够恢复所有隐藏的前方图层和后方图层。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/1tLhKVMVTTuGvg57QtZFrw/zh-cn_image_0000002821822485.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9E2A69512D432DE46F4D8B6AB844CA38224FED170A88D68BEB4E4EB357239BB)

### 切换图层排列顺序

图层有两种排列顺序，id顺序和层级顺序。

* id顺序：默认顺序，即渲染的顺序，也是组件真实显示的顺序，图层的遮挡关系和实际应用一致，每个图层显示在一个Z轴平面上，但如果图层数量较多，会导致Z轴过长，操作不方便。
* 层级顺序：组件树上同一层级的组件，在3D视图中会显示在相同Z轴平面上，能够有效减少3D视图下Z轴长度。

切换方式：点击Switch to Layer Order/Switch to Id Order按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/IIXKTkKhSwmsH-7HBQSirA/zh-cn_image_0000002821742539.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F22A5D559680290FF8978B7A17442BA0E5E11816BF2E9C66EDFF47E3D2C2640)，可以将图层的排列顺序分别切换至层级顺序/id顺序。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/EstyWaWLTg-rcYthQnTlsQ/zh-cn_image_0000002792862584.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=30674DD7735D62504F5483A3E2BB8F0D61639F24DBB936A025967FB06526B5E3)

### 调节图层间距

鼠标悬浮在Adjust the Gap of Layers按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/dmUXm0uaTsOuW-6aNKWr0g/zh-cn_image_0000002793022576.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=A78F30C8764A87438BDAC632F28F6E964B71BE3DD74320D7F43325609A5172A6)上，出现一个拖动条，拖动后可调节图层间的距离，范围是0~100px。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/BQmeQVlCTaqLOX4AtRKbKQ/zh-cn_image_0000002793022544.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC7B3A13934F2C3C4F36FAF2B85BA9ADED3D1369EC27CDB33CE98964153EE53C)

### 显示/隐藏图层边框

DevEco Studio默认给图层加了边框，此边框并非应用自身边框，便于查看透明图层。点击Hide Border按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/VHO7MVa1S2u7uWqKNNOrXQ/zh-cn_image_0000002792862628.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=97E977CA16A9D916BB52CFBB5D0490588154E013929EFA04B20064200AC59753)或Show Border![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/tqwp1yXgRL6vvISv28zvBA/zh-cn_image_0000002821822509.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=5319A28F7C518FCF10FD21F134194E3C854ED367D50AED51F0EC490C959EB1CF)可以隐藏或显示图层边框。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/7r-H8pNbSOqA2DjucD9OCA/zh-cn_image_0000002793022582.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=C57993E2B1FA42D6DA1FDEDCDCA1C915640E53C002826AA9E6F692BB80AFB5A1)

### 放大/缩小视图

点击Zoom In按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/FOxXCTWXReqRQmzBLbUAaw/zh-cn_image_0000002821742531.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FFA6C13B27306C07B01C5CB3A30A2FF47297AA2BA9043037233E2B01CA6DB9A)或Zoom Out按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/Wchf4AfaQ5yLvi2QkEaHFg/zh-cn_image_0000002821822501.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8E41680A9DA3B73BB5B900506D8FB888805714CF6F18DA0632F5A2454304CF8)，能够放大或缩小3D视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/5jb5JhR0TRyMGS7idghNYA/zh-cn_image_0000002821742537.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B54E8D7A2273A4AC7B87FD0633C7A2442586380892E4FC15721728B210259C2)

### 自适应窗口

点击Zoom to Fit Screen按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/joTfTWkKT0GufuCzLzKS4Q/zh-cn_image_0000002821742493.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6CC30FC54AEC8F0AE884FB3D28C33A645AC36029353AAADCEFE8A9AE377FE7A)，能够自动根据窗口大小，调整3D图层的缩放比例，并使3D视图回到区域中间。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/zOha9QmKRMmpOt2vuFFgTg/zh-cn_image_0000002792862618.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=908FA4488CE315849C937468CD624D937648123C74C8EF50489CF34D4C44BA05)

### 切换正面/侧面视图

DevEco Studio默认展示侧面视图，经过复杂的旋转后，可点击Switch to Front View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/zRrJLekkSJiLZEqV8xg3tw/zh-cn_image_0000002792862622.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=89B9763CCFA0DAA951A4E7B7D24C510DCA847BC540254F96C3DA21D299B40941)或Switch to Side View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/u40Qb9mpSxmwMBRELSJ0-A/zh-cn_image_0000002793022598.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=83104C74843CAD82C5E9FC535E843335E98EA3221457A19E311261A19A5AD578)，将3D视图自动调整到预设的正面或侧面视角。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/DzMaHJtbRHSLj_5SpJc3ew/zh-cn_image_0000002821822483.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=4117BF087831A79BBD6F39AB4FCAB8236904675E36BBC242535D4A8C429192C0)

### 返回2D视图

点击2D View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/00dDgD_jSU6e4SaM2rcNLA/zh-cn_image_0000002793022556.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF3765B4D0119A52785CD1B9FADEA38A6FCEE235D511D0445E0A4F6F9B7DF470)，可切换至2D视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/EvFTxALTQM6aReNCZ02ssQ/zh-cn_image_0000002821742527.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=732083BEA8C89644FCE050E01F9BA3693F72CA038721A17F9D2F13E539FD0393)

