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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/ex1Y_iZ4QR2XFFF34k8EBA/zh-cn_image_0000002821822491.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4F4E301668B95E23A097272C606E73DD5DF9A5A1AA4483393A9A0FAA21B79C7)

2. 点击RUN![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/ek_Njs5xSViEprw4LC4wVA/zh-cn_image_0000002821822525.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7AD56DE5C0A58C9BC3BB7B840669A321B4EE04F82E0240216F46ED8011CE1C2)或者DEBUG![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/vmHz_hB9TJKlKqvtqPohLw/zh-cn_image_0000002793022600.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC8D8B41D2719D732AFFABD2A73CF1B649D471556CA65861B79551CABACF862D)按钮，将应用推送安装到设备上，在设备的应用列表中选择当前显示在前台的UI进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/sh8l5WYTQYSKHkKodMxtEA/zh-cn_image_0000002821822477.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CC14BEA34C9952F5AD80FF78CBA83D9C18C792FD8518369F01EE886E81F4E92)

3. ArkUI Inspector左侧为当前的组件树结构，中间栏显示当前设备的UI界面，右侧在选中组件的情况下为当前组件的属性信息。可以在左侧组件树上或在中间UI界面点击选择组件。当设备上UI发生变化时，可点击中间栏右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/74IMmZBsRQ6iyz3FynHVLA/zh-cn_image_0000002792862626.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=1228F04FFC0CDAE7634A4261E9DD62A588D6B9D185AAE5E5B2FAC4E9E6BD3097)按钮同步设备上的UI效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/wjWQOgsmSjyssSvz3EMS2w/zh-cn_image_0000002821742501.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=918E123E2AC9AB6AFB19957F3CC198485FF143A1DAC31D30D116BA8DB122DA66)

4. 在设备框，点击设备列表的最后一项**Stop inspector**，可断开与设备的连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/k7gOhXi0TX6upaPOAatrzw/zh-cn_image_0000002821742513.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8202D8A6AF793F4FA071C64404592BC7312617E9CDD5F89306E7E8D5F8E77DF)

## 显示组件信息

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/9BPKs3-tQ4SBcsik-y6_MQ/zh-cn_image_0000002793022562.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=46956918276E09482DE81B2B6C1F0ADB16823A3B05FCF984E75C3BA01AABAF44 "单击放大")，勾选**Show Tree Statistics** ，可显示组件树组件信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/HqmfPAc3T6eEqLCOXodxlA/zh-cn_image_0000002821822521.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B8AD99497CB1F76150B7BEA763392A5C35A3F2ACF5FBD72BF7D7391F44B946C)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/nUQ2VstKRlezBrpDaEdYNg/zh-cn_image_0000002821822517.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=06996D074A26C7DCB4212DE4DDEA62EF4291D213F235A3C2D8D73C8D80D9DDFE "单击放大")，勾选**Show Hidden Components** ，可显示隐藏的组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/ZE7SSDmRRuSaGw0GRt_Lyg/zh-cn_image_0000002821822481.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=26306459CCB5B2C08A7ACE6387D3855416972B8F50AE6A9CAB7679D03CC8449B)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/0iez-6C6TL-5H3jNjzUgAg/zh-cn_image_0000002792862566.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=E44947128FD89B5ED06FDF8EF96C14FC60A40DC464C73E9D4C9A6C26CF66ACD3 "单击放大")，勾选**Show Custom Components** ，可过滤自定义组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/KhAQwTOiQe2KkbXuA7bJUg/zh-cn_image_0000002793022560.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3A2C4D002B52878D6853E02863D24E62DFFE71A8D9052A3D579643D8A6ED5D4)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/2yWxSNciSSefQQ7A9rg79A/zh-cn_image_0000002821742525.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC923EA9B7E69CEDEABBA71FE636945EC1954226A727FB10DDA927BA7ABF30D5 "单击放大")，勾选**Show System Components** ，可过滤系统组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/P3heEb2pS5KQ753k71bD3g/zh-cn_image_0000002821822497.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B29647E07AF41BA7BD51828280CBDC6C3A5D9C0B90E3E65766B7EA92C055DEA)

## 导入/导出UI界面快照

ArkUI Inspector支持导出及导入应用UI界面快照，脱离设备查看应用UI界面显示效果。

* 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/kz6JsKXBTLO_r20szb31Nw/zh-cn_image_0000002793022534.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=3748BA8FDF4548062A49D4E90959BD6D85842F4CEEBF5077B27DD253D90013D5)可以导入本地的应用UI界面快照。导入成功后将在DevEco Studio中打开该快照。
* 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/0Ez7A59pTAGvQOQHbl8kRg/zh-cn_image_0000002792862630.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE61E894BCE0AC668728A63A88655EA4899CD309B3F5C34916A0261B3DF2DC6A)可以将应用UI界面快照导出到本地。导出成功后将默认在DevEco Studio中打开该快照。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/LN5tlhG5SKKRIsTYp-ePhw/zh-cn_image_0000002793022594.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D03D27BEB8D7F611E879C34729C7169D241EE6DF2BC3B6C263C56B378D4E933)

## UI组件源码跳转

1. 单击**Run > Edit Configurations** ，勾选"**Enable DebugLine** "，点击**OK** 保存后，重新运行工程，表示开启源码跳转功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/OlHxGbxKSV2LknEyKS6kTg/zh-cn_image_0000002821822531.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=534758BB7F56BAE70C58150B26B556FBEDB06D50F636C688F79B5817402D5534)
2. 在ArkUI Inspector中，选中要进行源码跳转的UI组件，点击右侧的源码跳转，即可跳转到UI组件源码位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/zdHc2E2ASwaLMj-944frOA/zh-cn_image_0000002792862606.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB6D749232FC3C70A7AD94E4962B93C8E6265F9139B4735A3F0F58E0CBC5DD79)

## 显示布局边框

在UI显示设置上，勾选"**Show Component Border**"，可显示当前页面所有组件的布局信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/uWtnmhq-QBi2r-dS4ZX2lA/zh-cn_image_0000002821742507.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=74A74A6FD9AADF399A597767FBCAF2C29085C73D0B9B5CCE3876530C8F8018E7)

## 查看UI组件的状态变量

点击自定义组件，可以查看自定义组件的状态变量，以及状态变量影响的下一层组件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/6-cGDITrSeq28E_3zD5ybg/zh-cn_image_0000002792862590.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=79D55CD1FF9AEF07977354F316A383269E28B432ADA32A3AD857841C74760E80)

## 查看窗口交互事件

从DevEco Studio 6.1.0 Beta1版本开始，支持查看[窗口交互事件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-interaction-capability-overview)，包括触屏、鼠标、按键、滚轮、窗口焦点变化事件，帮助开发者定位窗口发生失焦、获焦、重绘等问题。

选择**WindowEvents** 页签，点击Start按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/aUQAGf5wR16yWyK9pTiG0g/zh-cn_image_0000002793022550.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=440600330A82AD19A2B352553C2993082AA3D6CE477CFC02772E3D049554E350)，开始上报事件消息，包括事件时间戳、窗口ID、事件类型、坐标等，支持按事件类型过滤。点击Stop按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/ATP8kGSSS_qw5U7fS06rhQ/zh-cn_image_0000002821742521.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3594556A29262B97D8F46B24B098FE44EBCCB3FD20F777A0881F63E4733310A)，即可停止上报事件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/70qaHGeBTEqAsF_FLzcabw/zh-cn_image_0000002821742511.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=97DE2B35196144A92F0CDC1A3FBBF405959C23B59C708251F52CDEE4DF4E989A)

## 3D展开应用

ArkUI Inspector支持将应用按照组件粒度进行3D展开，即UI界面能够在Z轴展开，方便查看组件之间的嵌套、遮挡关系。

该功能从DevEco Studio 6.0.0 Beta1版本开始支持，同时设备系统版本需要升级到API 20。

### 使用场景

* 点击图层可以精准选中和查看被遮挡的组件，可用于定位组件是否被遮挡等问题。
* 3D视图展示的图层均是组件树上参与渲染的组件，可帮助开发者判断组件是否需要进行渲染，例如过长的列表、不可见区域是否需要渲染，帮助开发者优化渲染性能。
* 对于页面复杂、小组件较多的场景，在组件树或者2D视图中难以选中，通过3D视图增加图层之间的距离，能够有效地突出小组件，使其更易于选中。

### 进入3D视图

点击3D View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/ENvmvAyYRWq1vxmCwne77Q/zh-cn_image_0000002792862612.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFA2005D2E7BDF08331E99B10FDAE5F69369EA1C75BB97BB281F24105E111241)，进入3D视图。首次进入3D视图会加载3D数据，请等待数据加载完成。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/fKnwz9vrRiKUgaanpaVOYw/zh-cn_image_0000002793022546.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=E465E4E7F75AF099E0602F413C87249890F15F8D70AFE4780A40562B04666495)

### 基础操作

* 旋转视图：按住鼠标左键移动。
* 平移视图：按住鼠标右键移动。
* 放大/缩小视图：滚动鼠标滚轮。

### 隐藏前方图层

选中图层后，图层会显示蓝色边框，点击Hide Views in Front按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/p5-USMQYTqyw1pEP8xqXYQ/zh-cn_image_0000002793022538.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C93EA7089145D5086D8243E12A42BD8845011175642127EB41E7A50E9EAB468)，能够隐藏当前选中图层前方（朝向用户）的所有图层，避免不必要图层的干扰。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/gK4BBrOUQf6ty5dugmLFmA/zh-cn_image_0000002792862598.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F7D085F14305AA2C3C828C64099617C6B1FE82F2E7A3C9D6B94B47483A9945F)

### 隐藏后方图层

和隐藏前方图层类似，选中图层后，点击Hide Views Behind按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/LgVEQ-B0TP2uJwsc35_0vQ/zh-cn_image_0000002792862614.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CF728F5A2203A81E11C0CE5AE0626BBC47ECCDCC3936623CCE5CDAE6126CD7A)，能够隐藏当前选中图层后方的所有图层。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/C2ohz2ioTxa9L9nrlw8Hgw/zh-cn_image_0000002821822499.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD3CAA3721F1BCB7693F2D4C7C518F75CC3701FEE8767C055E31D1F39E0002DC)

### 恢复隐藏图层

点击Restore Hidden Views按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/CwSN_bpkS9ekVigU_zc02A/zh-cn_image_0000002821742543.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=87BAC4E877E560536F3488BAD2AA0F461DC7A9379A49E834057D8C805EC8C919)，能够恢复所有隐藏的前方图层和后方图层。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/N2NMw8HBS5qWV0ti8noH0w/zh-cn_image_0000002821822485.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=79CC51B80C44484502FE8B6AE085563368F08684696D86334BBBCD625661DE9C)

### 切换图层排列顺序

图层有两种排列顺序，id顺序和层级顺序。

* id顺序：默认顺序，即渲染的顺序，也是组件真实显示的顺序，图层的遮挡关系和实际应用一致，每个图层显示在一个Z轴平面上，但如果图层数量较多，会导致Z轴过长，操作不方便。
* 层级顺序：组件树上同一层级的组件，在3D视图中会显示在相同Z轴平面上，能够有效减少3D视图下Z轴长度。

切换方式：点击Switch to Layer Order/Switch to Id Order按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/2KPV4xkiSIWdUw4gGs-bPA/zh-cn_image_0000002821742539.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=36C8A2AB1F82598E86FBE94BFF93DF9BC33025A3921B9DED730202D5DE4DF4D8)，可以将图层的排列顺序分别切换至层级顺序/id顺序。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/wBatYnlgQiiVNEpViFV9vw/zh-cn_image_0000002792862584.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=93C6847953B5537D5BC9C6951263B4B8CD0BB0F2E7EC9952B7FDC983DC6BD234)

### 调节图层间距

鼠标悬浮在Adjust the Gap of Layers按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/Pg0bYVH7RjezQJo6Nvwf7g/zh-cn_image_0000002793022576.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AA45E8865173586BDED9D71174138DDCA9144E57A02070B8802CECF7A621A3F)上，出现一个拖动条，拖动后可调节图层间的距离，范围是0~100px。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/5Ozdo_zjQ6WDh0YloFrfaA/zh-cn_image_0000002793022544.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=5609075C7E624E5A96B5EC977E93ED5BB6C12D4586FF4203224686FCD0598F1C)

### 显示/隐藏图层边框

DevEco Studio默认给图层加了边框，此边框并非应用自身边框，便于查看透明图层。点击Hide Border按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/rc-fFJMmTuKP5JMhAtIw2g/zh-cn_image_0000002792862628.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=914D24A44BF0BB5FFBECBA305645AE3B4BBC063D98388252DA967DE2E1679683)或Show Border![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/cYDIhfy5T2aAGVElvChSsg/zh-cn_image_0000002821822509.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=98D5D0CBE5B080430CCA0F771E7B4EB6635335EE87B0FBEB5853E70D9748DCC7)可以隐藏或显示图层边框。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/NT1Q0nwRTOywVlBAZfVEuw/zh-cn_image_0000002793022582.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A9050D7F9815BCB89AD44BBC7313E16938DE153D47CD29686090BC4CAE2EE3D)

### 放大/缩小视图

点击Zoom In按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/jWZyTY3pQSqXlbal4vPmsA/zh-cn_image_0000002821742531.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5E0BF453F027F9ABBB99FA03B4B70274D530D6E6C5BB36B7399580466F80BA5)或Zoom Out按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/Po9lVGwCSr2ZzEs8DSNSNg/zh-cn_image_0000002821822501.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D1C410544DD0B94A561A0C9F09AEC1FF5787B14C8DB8604CA369A798373CD3E)，能够放大或缩小3D视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/VXjwmR1GSNa2i2hbOfxM2w/zh-cn_image_0000002821742537.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C1094BC99EB30008357D54632B81FD5DA7B6F362383DCA26BE47CAAF708E5BB)

### 自适应窗口

点击Zoom to Fit Screen按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/lgBYbidxTUGMywPv75PdSw/zh-cn_image_0000002821742493.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=772EFDF20794B3247AB55B1186CD6EE2DC3ED6928B6CF01FF5017A3E1A1A9A40)，能够自动根据窗口大小，调整3D图层的缩放比例，并使3D视图回到区域中间。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/UHLWQxlhTzeLQu_4ldqE5g/zh-cn_image_0000002792862618.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=97F36D6A840AD3E4CE94699AA419B031F6C9BBD16FAC5A557C1305ABDE77AA7B)

### 切换正面/侧面视图

DevEco Studio默认展示侧面视图，经过复杂的旋转后，可点击Switch to Front View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/oF_CcNTXS9irvBl57V4GFg/zh-cn_image_0000002792862622.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=006131EF70FCBDA63627C75F04C41981066500FFE8D8CC209D85B0772A6D043F)或Switch to Side View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/7EF7ZDvVQ3CHJmsOOUHrjQ/zh-cn_image_0000002793022598.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E3712831900841516306E35E5038FAB434237FE0046FADED1272343C1C192AC)，将3D视图自动调整到预设的正面或侧面视角。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/yDJ7wX7dSyqp1RXlT8wF1A/zh-cn_image_0000002821822483.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0063E0B3AFA566EA2C981F5EE0B280862367A57137520ACA76F267E7214BB8D)

### 返回2D视图

点击2D View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/agrGuF_SRg-InLJt2XwR9A/zh-cn_image_0000002793022556.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=36AE860EBF99C8F2CF81C0EE4807D66077109280F0AFFE12068EBAD0B9EDDDCF)，可切换至2D视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/dFi511OdRPar53dnA_ochg/zh-cn_image_0000002821742527.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=33E4823EDDB42967BC8766F288C47597A47EF48750EDA6F6322F527AB01AB568)

