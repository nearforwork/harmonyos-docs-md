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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/tTcP5SFrSNi-eG7E2yqTzw/zh-cn_image_0000002821822491.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=9907817D5EE401DB3141828BC4C70E91531DFEA454FE575BB8790C1E2D4F63C3)

2. 点击RUN![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/O5HRvKGMSpOqcqPp0BrTlw/zh-cn_image_0000002821822525.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=534C6B35D7A625D27C29DAFF55BA4096624864907CD53B54FA405FE777C32A74)或者DEBUG![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/itjvZsRWR0SjfbNwqNCUnw/zh-cn_image_0000002793022600.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C9AE736FC1888C3184CEDC741BC63C963ECAF3B2BE1F9BF2C746BD5AEDF9478)按钮，将应用推送安装到设备上，在设备的应用列表中选择当前显示在前台的UI进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/6Fva4s7NSc21vzRPQKCYVA/zh-cn_image_0000002821822477.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EB7053DDF5DFF48DD651741CDDEA26D23E74D154F43AA0C1C1DC0772450DA09)

3. ArkUI Inspector左侧为当前的组件树结构，中间栏显示当前设备的UI界面，右侧在选中组件的情况下为当前组件的属性信息。可以在左侧组件树上或在中间UI界面点击选择组件。当设备上UI发生变化时，可点击中间栏右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/eo9sti2MSYaOBhBtu2oBqw/zh-cn_image_0000002792862626.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5C7390709C3FBAE4050D36C73534D62D5A5B1E7DFED9259C1859015F5AFEBCD)按钮同步设备上的UI效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/xT5bAGJOR22oks26Kydeaw/zh-cn_image_0000002821742501.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=10E01BF6DB7BBBB20C6E60A2BB19266818A729DA193CF1A4C6CD864846B6719B)

4. 在设备框，点击设备列表的最后一项**Stop inspector**，可断开与设备的连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/aKcQ0bY5Q1W7KezANROPMg/zh-cn_image_0000002821742513.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=A45386D8B20833056AA7EF595D8AD09F04F1F692679477FC6C4D815437644A0C)

## 显示组件信息

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/_asuPF2BTQmxWm7TmRappQ/zh-cn_image_0000002793022562.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=F709AAB7B85B4E030C26601F01ABE13319CD5162D8EE41DDABA37D7D3454540E "单击放大")，勾选**Show Tree Statistics** ，可显示组件树组件信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/XB1tOzMJQuCz1r7M59R40Q/zh-cn_image_0000002821822521.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=17A38FE481F8EB6AE90B26C4203CA57467445518A355B9CD72937AF15AA1F7E8)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/Rva4pb9fRimpsq-43Agt7w/zh-cn_image_0000002821822517.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7B677222D5353863D736DFD0FB7D91A28528F4F328D1E0CCCD3B1936B0DAD78 "单击放大")，勾选**Show Hidden Components** ，可显示隐藏的组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/UgWZtczFQvmpVX7JnNYNzg/zh-cn_image_0000002821822481.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=C32B709A807C020009A12CE5DC079DB7F96A8F6561F2BB9A3B19596EC94D543E)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/FCO7r2Y5QF26H11iwnxp2w/zh-cn_image_0000002792862566.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=526CDD06D1F5BEB19C6CD9B4222F5D2EE6E6B821250C0DC386CB6D06DF9E5659 "单击放大")，勾选**Show Custom Components** ，可过滤自定义组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/WLUd9vIaTZeeDLOejG1aKA/zh-cn_image_0000002793022560.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=00A83B833619D5FDE7DA8ABDCC97B342F6BA9F5774A2257C0CB82BD88E4A6F7B)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/wUGlHf7yRTCjvtIhF3aWHg/zh-cn_image_0000002821742525.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=428C753891CC414BA98A4634348E769912AEA62EDCEECCDFFB34F5D04119646C "单击放大")，勾选**Show System Components** ，可过滤系统组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/qmdNs4wCQbqrhcQOoHNy1A/zh-cn_image_0000002821822497.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B472019BE5A1AE7B4CC04ED7C31EEB0B6A2F52CF18809C44C881176C396CED0)

## 导入/导出UI界面快照

ArkUI Inspector支持导出及导入应用UI界面快照，脱离设备查看应用UI界面显示效果。

* 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/zwItDqEgTzWpqyfl5AtafQ/zh-cn_image_0000002793022534.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=98702A9A0567771C9D5C784710ABE930BAB72AD4D6E0D5CAB54922D308054AFE)可以导入本地的应用UI界面快照。导入成功后将在DevEco Studio中打开该快照。
* 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/DY2yzxfsQkWx8BcqwFPVew/zh-cn_image_0000002792862630.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C8A390AB9A5CDA757706426AD79C4E3A96644AC6B5C01667910DE687C943173)可以将应用UI界面快照导出到本地。导出成功后将默认在DevEco Studio中打开该快照。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/XCXCT5QURhexwBW-5u3PIg/zh-cn_image_0000002793022594.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8AEAD06261A689FDFB67A23F9E9B4F1FC689C25A24CC7D59FC123A1E08DE5ED)

## UI组件源码跳转

1. 单击**Run > Edit Configurations** ，勾选"**Enable DebugLine** "，点击**OK** 保存后，重新运行工程，表示开启源码跳转功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/KQJRh6ydS66YkjOAa6frTw/zh-cn_image_0000002821822531.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFFD9DB22DC014105DFA25F3452865F1253B2661D67F4D62336CB2C72989AAC6)
2. 在ArkUI Inspector中，选中要进行源码跳转的UI组件，点击右侧的源码跳转，即可跳转到UI组件源码位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/qM2q9gsRQqCz5TrVVnkLQg/zh-cn_image_0000002792862606.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=08FDF838F179FFF082CDC0D2D1189091B8AE0DBEF817DB1B1E0159C3626775B4)

## 显示布局边框

在UI显示设置上，勾选"**Show Component Border**"，可显示当前页面所有组件的布局信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/ozP1t7FpRrC0Ch_nTHHm5g/zh-cn_image_0000002821742507.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B421E0932A1DFEBA2537D4B0D961B5C1E0536E294333D3A991131DF80465A00)

## 查看UI组件的状态变量

点击自定义组件，可以查看自定义组件的状态变量，以及状态变量影响的下一层组件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/3Z0pxEu8SIyMXNL8tMa0sg/zh-cn_image_0000002792862590.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=72A26B5EDA8EAEBEC71D668E842A021BDBAB862EEAE7F6ABE4155D2C8BD319B3)

## 查看窗口交互事件

从DevEco Studio 6.1.0 Beta1版本开始，支持查看[窗口交互事件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-interaction-capability-overview)，包括触屏、鼠标、按键、滚轮、窗口焦点变化事件，帮助开发者定位窗口发生失焦、获焦、重绘等问题。

选择**WindowEvents** 页签，点击Start按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/nrsdPobJRM6nWNcf7dfJMQ/zh-cn_image_0000002793022550.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=E45C43E42E0D1427C7D96AEC00B8A7926C847010F55007B0E86CFFFFB54E690F)，开始上报事件消息，包括事件时间戳、窗口ID、事件类型、坐标等，支持按事件类型过滤。点击Stop按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/CesPd-xWTnmwrCJ7IhuqJg/zh-cn_image_0000002821742521.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F176ED803B5C59BBE9C8CEAD43DEDA01A6784519CAE8E01BAD0FCED8FAE185C)，即可停止上报事件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/KefC5oA7TkGTmnwBkjK3MQ/zh-cn_image_0000002821742511.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=A124CC8AF4B289BE1461C77C029D51AB0026DC613827E0ED442F8C582185B5E4)

## 3D展开应用

ArkUI Inspector支持将应用按照组件粒度进行3D展开，即UI界面能够在Z轴展开，方便查看组件之间的嵌套、遮挡关系。

该功能从DevEco Studio 6.0.0 Beta1版本开始支持，同时设备系统版本需要升级到API 20。

### 使用场景

* 点击图层可以精准选中和查看被遮挡的组件，可用于定位组件是否被遮挡等问题。
* 3D视图展示的图层均是组件树上参与渲染的组件，可帮助开发者判断组件是否需要进行渲染，例如过长的列表、不可见区域是否需要渲染，帮助开发者优化渲染性能。
* 对于页面复杂、小组件较多的场景，在组件树或者2D视图中难以选中，通过3D视图增加图层之间的距离，能够有效地突出小组件，使其更易于选中。

### 进入3D视图

点击3D View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/SZzgs1VUQw2wB7h20FjAAA/zh-cn_image_0000002792862612.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E39BDAB627B7F1F205CC07EF2A340A01E67C080C191C7CF83DE3EF40FDCBBE0)，进入3D视图。首次进入3D视图会加载3D数据，请等待数据加载完成。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/XwgWH1s_SuKp3ll7bUT0Qw/zh-cn_image_0000002793022546.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=89F46C50FE07989BF8D91956EB40DC7652B256790FBD477DE24D66D806FCB9AE)

### 基础操作

* 旋转视图：按住鼠标左键移动。
* 平移视图：按住鼠标右键移动。
* 放大/缩小视图：滚动鼠标滚轮。

### 隐藏前方图层

选中图层后，图层会显示蓝色边框，点击Hide Views in Front按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/_CTh0ShxSFi-DZLj22rKTA/zh-cn_image_0000002793022538.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=2567D7AF4299D7237B64368F3288EBB90D2E36A84515A33AF5AB3835031F3500)，能够隐藏当前选中图层前方（朝向用户）的所有图层，避免不必要图层的干扰。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/gjEFptwoRBu1xnAIZGO97w/zh-cn_image_0000002792862598.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A4984179733DC02F08C7E3594ED11D89CCB986A641EE0A2B4830C7171505942)

### 隐藏后方图层

和隐藏前方图层类似，选中图层后，点击Hide Views Behind按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/_SAnKxpuQNGgO6jf_ie3IQ/zh-cn_image_0000002792862614.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=57B508D1A1825FBB059726B4B23B86892DBB899D93A5CB6B430823EA51535C5E)，能够隐藏当前选中图层后方的所有图层。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/S4O3d4EXQ2yxGjBtRrDALA/zh-cn_image_0000002821822499.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DBC53FDB859F2640619DC55A3637FD0EFA0F99F1221A1B34F600DDCDAC10196)

### 恢复隐藏图层

点击Restore Hidden Views按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/JMonA3zWRDOPjQV5O8Di4w/zh-cn_image_0000002821742543.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=B16888BA6ADCBFE4EDAB5678F72A127B34CC81917274000449D9B8CEECCB9CF2)，能够恢复所有隐藏的前方图层和后方图层。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/XeULvSvnSxaN9waEF-NKuw/zh-cn_image_0000002821822485.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=48C0E88970A37948C16D5D5E96DDB347DBD99A24616A096B134D790C4BD598EE)

### 切换图层排列顺序

图层有两种排列顺序，id顺序和层级顺序。

* id顺序：默认顺序，即渲染的顺序，也是组件真实显示的顺序，图层的遮挡关系和实际应用一致，每个图层显示在一个Z轴平面上，但如果图层数量较多，会导致Z轴过长，操作不方便。
* 层级顺序：组件树上同一层级的组件，在3D视图中会显示在相同Z轴平面上，能够有效减少3D视图下Z轴长度。

切换方式：点击Switch to Layer Order/Switch to Id Order按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/PGCaj8Z9QqOVhMfXKRd9Xw/zh-cn_image_0000002821742539.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4C27DD0D24FDA3477AD4819C2A7904F84908CDCFF969C04D79775B06D0826EF)，可以将图层的排列顺序分别切换至层级顺序/id顺序。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/hN7S1AcxTz6sBUpw9vOShA/zh-cn_image_0000002792862584.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=807C8D7E960432C885F255EBB0D6271CBD8FE722D6D879E88B64D38AF3F775E3)

### 调节图层间距

鼠标悬浮在Adjust the Gap of Layers按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/PVkZocoTSgSVYaYQzaOf1A/zh-cn_image_0000002793022576.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=014645C584C9ACB03588383B48E69496CBBA2B92DCB306F6E27CFFDC602D3BF5)上，出现一个拖动条，拖动后可调节图层间的距离，范围是0~100px。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/Id7Ix-eTT825VFfeIpQOVg/zh-cn_image_0000002793022544.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=8830BC3FC98DCEBA47CF783F0E15949AB4A35416DCA2A402B1415C3BE7C6C1B2)

### 显示/隐藏图层边框

DevEco Studio默认给图层加了边框，此边框并非应用自身边框，便于查看透明图层。点击Hide Border按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/hE8XoSKST8-ighXVWZv9-g/zh-cn_image_0000002792862628.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=E90A1AC6F4C2C1A166FE4A8B6F92320B368DE52DCDA764C6DE9F568E84349FAB)或Show Border![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/7KVA2hLaS1mewJh5amUpzg/zh-cn_image_0000002821822509.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=A38C5D6F8E9BD8C638D963EBE56497EFDBEE923E443ADAAB873AD63F78D3AC23)可以隐藏或显示图层边框。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/xKkW0fSrQf2iRExSR64i5A/zh-cn_image_0000002793022582.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=16033B743322DB21EF4DB9F59C0A2C77E31F76EBC91EB40366BDBCF2FCAF5579)

### 放大/缩小视图

点击Zoom In按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/xG58bdMzTJifNQ3GUo1P2w/zh-cn_image_0000002821742531.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCF7D211D178CE00A2C456D76941ACA2A07A634BBA1B50DDE2AF099146A86EDD)或Zoom Out按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/ypnptgbMSziAHy20BOR1pQ/zh-cn_image_0000002821822501.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2BB94C77661FEEB1E4EE3B7E1F24810A0A357469A655A2D3EABF8066CC2E248)，能够放大或缩小3D视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/gnlODlz1QrOrB_Dpw7zFMw/zh-cn_image_0000002821742537.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=37EB7E99D534033A1CDFDA518648C35AC2F748F34A4F77DBE0432F5177F6E384)

### 自适应窗口

点击Zoom to Fit Screen按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/vqeCAmKTT0Cogpu9_sym8g/zh-cn_image_0000002821742493.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=12A3E2B9903C01EC6D96E6F15688DC1709C1DDCAEDD4C65C744664D154FC107E)，能够自动根据窗口大小，调整3D图层的缩放比例，并使3D视图回到区域中间。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/g9aS_K8CR_anoHrtWOLyvg/zh-cn_image_0000002792862618.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=3327932D16A305405C2ED4D3692233011356E5F74170C74C4C971C77BE6B892C)

### 切换正面/侧面视图

DevEco Studio默认展示侧面视图，经过复杂的旋转后，可点击Switch to Front View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/fgVp_UdbQhmnrfkoGPU2Pw/zh-cn_image_0000002792862622.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=0854E9F6FF8661C4D77C3BB6548156E9A8F66DB15DD35E0E4EE1D5B9E012B5DD)或Switch to Side View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/kbu4QalKSaWdJkKgpMywGw/zh-cn_image_0000002793022598.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=483B4B0FC20E255C52ECED875EB84358BC2EAD3DA073583D4E6C5F2E61948AFF)，将3D视图自动调整到预设的正面或侧面视角。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/VkjAtJTzTQaqt-jHbbMxLg/zh-cn_image_0000002821822483.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=81307323E0637241723579A2B468194054BB898F0783A1945E45163BEDC9AC17)

### 返回2D视图

点击2D View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/wCot6Zu8TVe8AoWd1g8b1w/zh-cn_image_0000002793022556.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=39083F773A3A98B6EE0CB262662A5B967735629FB55CDF6FE48E6823BA0D3BE8)，可切换至2D视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/tfQQj8ETTWqzoir6ISePIg/zh-cn_image_0000002821742527.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BA1C9A8C4987497CCCCE26A0C2374BEB6BB7AC8870AB5E6D042AEB1C57ED57A)

