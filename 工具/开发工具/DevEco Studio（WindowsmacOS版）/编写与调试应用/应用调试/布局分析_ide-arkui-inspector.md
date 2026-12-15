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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/42IkH8TiQ46w3vAUaW6kWA/zh-cn_image_0000002821822491.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3B706230BCF74473DD6DDBEE483917CE757640BC53AEAF8621490280EE166F1)

2. 点击RUN![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/75zJidxFSBm2vKBhcE9tUw/zh-cn_image_0000002821822525.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=47017B54DD94E55952F3205AA1099494679340E0683B0F4D004C5AED1CADC373)或者DEBUG![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/Mvbc4y0zScSX5GVlsKoU3g/zh-cn_image_0000002793022600.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=D173165CF6C0DABA9D2C60C391A77C7CDB720F38DDF340F40FA21FD27A0C1F08)按钮，将应用推送安装到设备上，在设备的应用列表中选择当前显示在前台的UI进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/zae5br8SQW2vv3_9oUK9Xw/zh-cn_image_0000002821822477.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=01264B374E376B7F28C5662DD6D457F4701744E4B92426E51E329AB4A56FC37A)

3. ArkUI Inspector左侧为当前的组件树结构，中间栏显示当前设备的UI界面，右侧在选中组件的情况下为当前组件的属性信息。可以在左侧组件树上或在中间UI界面点击选择组件。当设备上UI发生变化时，可点击中间栏右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/3hy5dfwMSS-jGC5fRioNEg/zh-cn_image_0000002792862626.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A100130E4E1A1B200CF30D9E87B3CA2AD0FBEC8746AD7CD04C71FC07B631980)按钮同步设备上的UI效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/oEX0vko-QH--Iykj4_De_g/zh-cn_image_0000002821742501.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB37F66AC8BA8DAEA6125F6DA05ED0969A7E947396074A35E846BFCB34532006)

4. 在设备框，点击设备列表的最后一项**Stop inspector**，可断开与设备的连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/UMhk6tdcRma7wOzfbcF1Lg/zh-cn_image_0000002821742513.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C9BF1E4A2709C350E0811D0CD8C7F953E017FCB3B4C91D6470D61AEB21883A2)

## 显示组件信息

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/olJMWCG_RVO6vhYr2ScLdg/zh-cn_image_0000002793022562.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2E11391AE8A82E6411E11D799B87BC7B2EA4A11FAF86F666FFC7E06381D58A1 "单击放大")，勾选**Show Tree Statistics** ，可显示组件树组件信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/TtOkjNWOSBCmT-MQdzTBeg/zh-cn_image_0000002821822521.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B9AD222977AB1C1EF6EAD35174E843F307AD604AABF48A50F31C031D5EF1208)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/Np9O7VuUR7yERTMFGfN6_Q/zh-cn_image_0000002821822517.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=FEF7242ECE6B36A337A30DE4CCFECF46025892F26CA56C0F9AA9EF7C503E3E98 "单击放大")，勾选**Show Hidden Components** ，可显示隐藏的组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/-7-Vss_MQJ-L8xtKvx1StQ/zh-cn_image_0000002821822481.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAD2A23D27D35558D3EE462167389ECDD7D0114C53111077B23C4C6397AFDC40)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/Yz3W_rOeQQicFhHMlH1Gsw/zh-cn_image_0000002792862566.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC029C0F24D91220B9FDEA36959CA80C1286778D0EE7941493D2FDF944F374E7 "单击放大")，勾选**Show Custom Components** ，可过滤自定义组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/4Z2ufqCfRVijrzKSdkMsng/zh-cn_image_0000002793022560.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=7081A809E2C9D7DF7AA9D1DDA66D7E8035BD130AF0993E7473F158415CB91CFC)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/amGLIjH7QjmZm67pSti3dA/zh-cn_image_0000002821742525.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BB6F875A930B289CA5D7C13FDC2CA7FC8C49EF50E4B497C7F5B51D04DFCD684 "单击放大")，勾选**Show System Components** ，可过滤系统组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/JZtqMsqLQzi7WFDJrH3Otg/zh-cn_image_0000002821822497.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DDE4192255A8245F528FC3681468E73F1F74468D05CA35A68947ADF301B60D8)

## 导入/导出UI界面快照

ArkUI Inspector支持导出及导入应用UI界面快照，脱离设备查看应用UI界面显示效果。

* 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/-8zsg5MATAaB7GtE9s4WPQ/zh-cn_image_0000002793022534.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=B41532ED5188A800E65F052EC0F8C4F1E79BD544B2A02810CD31ED79A5402281)可以导入本地的应用UI界面快照。导入成功后将在DevEco Studio中打开该快照。
* 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/ULG1-QDfRWmvU1B7tRiQfg/zh-cn_image_0000002792862630.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC8EF3564A51FD47E08B6DF5582269A7AEF232E975C2586C300A0492CE04DD5D)可以将应用UI界面快照导出到本地。导出成功后将默认在DevEco Studio中打开该快照。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/ZsdzitWqTSiQmWc5psGzhA/zh-cn_image_0000002793022594.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2E55CD0055C6EAF88AE10AC6DEE2171A90C0D38C66DD6A893C7F06E2A63D98D)

## UI组件源码跳转

1. 单击**Run > Edit Configurations** ，勾选"**Enable DebugLine** "，点击**OK** 保存后，重新运行工程，表示开启源码跳转功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/ChpoUf6NQ8O4B_o_HbXaJw/zh-cn_image_0000002821822531.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DD0249DF9AFFA4401FE60704A52ECC7A3013A6F67E24BCC5F991C7B23594710)
2. 在ArkUI Inspector中，选中要进行源码跳转的UI组件，点击右侧的源码跳转，即可跳转到UI组件源码位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/SRIlInlcSNq_LLzih0WhsQ/zh-cn_image_0000002792862606.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=884391DAC5CE6D4147D4384405B34B8AD3BB7C99D6314DCE26AC8DAE9ABAAE78)

## 显示布局边框

在UI显示设置上，勾选"**Show Component Border**"，可显示当前页面所有组件的布局信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/_z6rnVeZTHOpWhEZqJ1CCA/zh-cn_image_0000002821742507.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=A690546FD7F3EDC48896133D48CBC03BA07782AD87E3FDE299CB1AD700457069)

## 查看UI组件的状态变量

点击自定义组件，可以查看自定义组件的状态变量，以及状态变量影响的下一层组件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/-VzntU76SSmD1fwzTM-jww/zh-cn_image_0000002792862590.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=C03C703862047F66F66AC6D0F06DD7A4911C536DEEAB5A98DD85D3C0273DA3BF)

## 查看窗口交互事件

从DevEco Studio 6.1.0 Beta1版本开始，支持查看[窗口交互事件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-interaction-capability-overview)，包括触屏、鼠标、按键、滚轮、窗口焦点变化事件，帮助开发者定位窗口发生失焦、获焦、重绘等问题。

选择**WindowEvents** 页签，点击Start按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/e5ui9eFbTWCdcvVVlsYI2Q/zh-cn_image_0000002793022550.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=202465185F58C7AAE2C371766E14B8888844DF1245083121F528F99C34B46DCF)，开始上报事件消息，包括事件时间戳、窗口ID、事件类型、坐标等，支持按事件类型过滤。点击Stop按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/JznNclgGRNuUHIlIk2QGkA/zh-cn_image_0000002821742521.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2343266CBF3A4069BBCD48734DBE3672527EA14A27A0B71C90D340E9440B930)，即可停止上报事件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/VRUk8__gSqe449FWXEXtQg/zh-cn_image_0000002821742511.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=022FF2F20233A7F7D39F0919997ED17822053D3213B3AEA1FC0B45DD7BBEB2DB)

## 3D展开应用

ArkUI Inspector支持将应用按照组件粒度进行3D展开，即UI界面能够在Z轴展开，方便查看组件之间的嵌套、遮挡关系。

该功能从DevEco Studio 6.0.0 Beta1版本开始支持，同时设备系统版本需要升级到API 20。

### 使用场景

* 点击图层可以精准选中和查看被遮挡的组件，可用于定位组件是否被遮挡等问题。
* 3D视图展示的图层均是组件树上参与渲染的组件，可帮助开发者判断组件是否需要进行渲染，例如过长的列表、不可见区域是否需要渲染，帮助开发者优化渲染性能。
* 对于页面复杂、小组件较多的场景，在组件树或者2D视图中难以选中，通过3D视图增加图层之间的距离，能够有效地突出小组件，使其更易于选中。

### 进入3D视图

点击3D View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/WeyoqCDuTFWDda5QaNNmbQ/zh-cn_image_0000002792862612.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=1490F190564FD4B44305A804E422C811EE5DC7193AD0476E6B2CD00B57C22D80)，进入3D视图。首次进入3D视图会加载3D数据，请等待数据加载完成。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/4kcQPrJlT8yXHkuyokD4ug/zh-cn_image_0000002793022546.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5BDA41F6B1ECBCEDFE03635724406644B470455A5A76EE7247C70A41C3BCF55)

### 基础操作

* 旋转视图：按住鼠标左键移动。
* 平移视图：按住鼠标右键移动。
* 放大/缩小视图：滚动鼠标滚轮。

### 隐藏前方图层

选中图层后，图层会显示蓝色边框，点击Hide Views in Front按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/Q1KlACd0RoG_A486FxBlHg/zh-cn_image_0000002793022538.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D9906DD122FD1C08024B0E3E170D7EDC617F89DA2E519B67271CC4C810B9CF3)，能够隐藏当前选中图层前方（朝向用户）的所有图层，避免不必要图层的干扰。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/a2fqHnAcTYO0rfvcDkK1Ow/zh-cn_image_0000002792862598.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=54310D3A2DA879A0923AA02A8E12AFD103E447BE9D62A33FACF1C4667FCD4ACB)

### 隐藏后方图层

和隐藏前方图层类似，选中图层后，点击Hide Views Behind按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/YyKjqHRETY6RfQY9_43wvw/zh-cn_image_0000002792862614.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=37034F87AF45816F7EEBE9D5C2DCE89C7259B9CD450CA76E169A77928A1188E0)，能够隐藏当前选中图层后方的所有图层。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/2ZZ8KGJmRlyHWH0hD0nkRw/zh-cn_image_0000002821822499.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E78DAB6BD89B8F2452F626E4F75AE93BDB26E401DA284B89BC1E904651E1D47)

### 恢复隐藏图层

点击Restore Hidden Views按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/V-i7WUzyTUG3Te_2az71iQ/zh-cn_image_0000002821742543.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=4387FBF6744CC6323A993C7BA9CBEACBB98C99F0D1D365FBB357CD34D8A26DE6)，能够恢复所有隐藏的前方图层和后方图层。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/fDDw5NbwQCm6UQJPthlyBw/zh-cn_image_0000002821822485.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=34481EAA0F2276FE7B2BDA9A94415EB9B36EE2DD027545109F3AB67EC5D3F2A5)

### 切换图层排列顺序

图层有两种排列顺序，id顺序和层级顺序。

* id顺序：默认顺序，即渲染的顺序，也是组件真实显示的顺序，图层的遮挡关系和实际应用一致，每个图层显示在一个Z轴平面上，但如果图层数量较多，会导致Z轴过长，操作不方便。
* 层级顺序：组件树上同一层级的组件，在3D视图中会显示在相同Z轴平面上，能够有效减少3D视图下Z轴长度。

切换方式：点击Switch to Layer Order/Switch to Id Order按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/ErgUrYI5S6uPAy5GtC8Z9w/zh-cn_image_0000002821742539.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=608F3A2D208DEF48C42E9DE8257337F0771D31590A2D0426491CB1DD95D7D428)，可以将图层的排列顺序分别切换至层级顺序/id顺序。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/0O6KZZPdRR27YyBW9Vnyaw/zh-cn_image_0000002792862584.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=946372380EE1B28E74AA551C4980EA186C3C254D697B25018067894798C97143)

### 调节图层间距

鼠标悬浮在Adjust the Gap of Layers按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/3yt_avCnROOeuMJuTmLWpA/zh-cn_image_0000002793022576.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F0EB1D6488BE924E6145388BD5574051596B384ABA18A52DD6C568C9E76678E)上，出现一个拖动条，拖动后可调节图层间的距离，范围是0~100px。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/ELtNDreCS0mHexp1paiETw/zh-cn_image_0000002793022544.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9E7984D52AF7C8654B83B824E5F69A092AA28B0A625A6F089E6794607F24C13)

### 显示/隐藏图层边框

DevEco Studio默认给图层加了边框，此边框并非应用自身边框，便于查看透明图层。点击Hide Border按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/-__6lBrTRoqVs_d9g-KXuA/zh-cn_image_0000002792862628.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD0B6B7B8EB762919CF6AE88AFA95D2BED3AD19F04D9B6E9FE75B8B7FB3D6E00)或Show Border![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/R0ZKlj-cT02zk4ARN56rKQ/zh-cn_image_0000002821822509.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C9FCA0CC681BC9D278CE3327D37ED42AE978B105D8F714FA026221F6A735971)可以隐藏或显示图层边框。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/47MF7yQESLW9DCt-PKYaNg/zh-cn_image_0000002793022582.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A963C6B31AAC4032B1804D796977E9F918909067F573505646B83C5762F7201)

### 放大/缩小视图

点击Zoom In按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/2w31byTbTmiFB1waKuy2Ag/zh-cn_image_0000002821742531.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=11DD8B3CF3CA837037FA271E94E2FE4394A15822850F672EA8CB7096850F564A)或Zoom Out按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/tx8pTPyfRHWY7AN0bsvvug/zh-cn_image_0000002821822501.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=602F4EE1B3ADA9D22AA496F4D3C3ABAB04F069DBCCAE3818EA674E8BD77754D6)，能够放大或缩小3D视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/x5LmohDbTgO3_x4zly7AFw/zh-cn_image_0000002821742537.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A668C829B68FB1D55F86B8C4B14E3BC389E964E9D8B14D226C94654F7092434)

### 自适应窗口

点击Zoom to Fit Screen按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/v8B6wiHxT8CHfMb_48AlmQ/zh-cn_image_0000002821742493.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=6977B08A7682F75ABF975825844A66C70DCC2D093D01B2268EB25670FF9AA984)，能够自动根据窗口大小，调整3D图层的缩放比例，并使3D视图回到区域中间。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/Q3qQHrkXS1Wy9NhMgG_40A/zh-cn_image_0000002792862618.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=231D8206FD8CD2BAFB4D1996473D8867D0511F3DBF5805B9F378F97D7616CFE0)

### 切换正面/侧面视图

DevEco Studio默认展示侧面视图，经过复杂的旋转后，可点击Switch to Front View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/tYzh2reEQhmGaCljZKW5dg/zh-cn_image_0000002792862622.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5A356CE941C6B5707B008B2F493582511FACB1E398B6C1BB4C289BAD0538EC2)或Switch to Side View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/M8-BTNUrQfq7_KxgCIxIaA/zh-cn_image_0000002793022598.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AF4FBC7521B37AF073B4782B1EE16F870DD045B8235C10AFDE52F7966496C23)，将3D视图自动调整到预设的正面或侧面视角。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/eYnmVs8qQd6qMVv6eBbPfw/zh-cn_image_0000002821822483.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FE24ACBA99BC81EDDE1A1103D7120E17A78ADE0891FF59A6D2B886232BDBE4F)

### 返回2D视图

点击2D View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/WxYWScZdTfe9TLABW3ANfA/zh-cn_image_0000002793022556.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=A76F53721C0DA811099577DA96D2886995F416B33509B503DEFE841F666A36C1)，可切换至2D视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/sqTD8frjR1Sa_ec9g1qAsw/zh-cn_image_0000002821742527.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=25DB4B59F6C18EBBDBA5988B08928C7DB9F84ABE649465B0E02E246544D3809F)

