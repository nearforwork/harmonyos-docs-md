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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/y-qsGoZhTk619Fi17Pu3vw/zh-cn_image_0000002821822491.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7E96FC2492379CEF5913C0870E79F09C6167C999B7ADC4AC0B687F841B477AA)

2. 点击RUN![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/gGSPUz1IQkSYsMtYGBJWRQ/zh-cn_image_0000002821822525.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=FEF0615F071B01BB3FEDC0D8D7FC8DE3F46A019E80F8A32B9A8A665BA6F57CB9)或者DEBUG![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/f_gIyryjQqmiVqXhFXHFyQ/zh-cn_image_0000002793022600.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=80353D738973A3FFB53D1F6901D26AA6A7DE17784A82DCA19210C19D39076F0F)按钮，将应用推送安装到设备上，在设备的应用列表中选择当前显示在前台的UI进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/hwr3o0nNSsWosRKOauSw6g/zh-cn_image_0000002821822477.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=B69556D8FF2FE92A16159180FBA2D557DE377854A72956EC686B38D4BA3BCE43)

3. ArkUI Inspector左侧为当前的组件树结构，中间栏显示当前设备的UI界面，右侧在选中组件的情况下为当前组件的属性信息。可以在左侧组件树上或在中间UI界面点击选择组件。当设备上UI发生变化时，可点击中间栏右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/cYAzQdurRxmFwDvmDHcwPw/zh-cn_image_0000002792862626.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=502A1618D4338F4C0AADDC5E415733E5D4F030B7D928EE3840B7998A6E288A32)按钮同步设备上的UI效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/vlFBI877RmKP06Nra2mJZA/zh-cn_image_0000002821742501.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B81537ADC4EA0C8A435EA4120346BA4E535C5A458BFC2A159C11937CBD4C4D6)

4. 在设备框，点击设备列表的最后一项**Stop inspector**，可断开与设备的连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/d7f6mib_TMeT7a0gwe1g-Q/zh-cn_image_0000002821742513.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1FC486CA3A49ED7FD26F2FDB8EC6BFDC17C1EE6AC509F363D2E2C6451ED8FF5)

## 显示组件信息

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/rHjQf09tSSOCrUNEDFGnqA/zh-cn_image_0000002793022562.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=3EA8E3D828D295AC6765DBC18A94DF0B7649208AC1B8161633A173A1DA446A20 "单击放大")，勾选**Show Tree Statistics** ，可显示组件树组件信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/YJ2Kt1AoT0il_Q8pRTa0mQ/zh-cn_image_0000002821822521.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBEE34EA4B7B33794887FBB86151A7AB730D588B73F6A116F2E58C6FD7AD4E6D)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/6sKd44oTQdGe5Iv8ozpuMg/zh-cn_image_0000002821822517.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA6D9B20F80D7EF4E99C076FF02FE6BD2217D8A7D6D22D20CB576609534BB4AD "单击放大")，勾选**Show Hidden Components** ，可显示隐藏的组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/OGlRvNoyTyi0_vpwISL-4Q/zh-cn_image_0000002821822481.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=506A4FEA29DC5308442A9FB60B1DD8C782C13F2381FF5A1BA8DEC6B773A3AA00)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/fyOu7oMBRv-4OSpM0TeEJA/zh-cn_image_0000002792862566.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB1C43ACA5D8BE96B5255E46583D00EDC3EF9313F27B796FF944E55C22D3DD28 "单击放大")，勾选**Show Custom Components** ，可过滤自定义组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/y3R27IjmRmmRLbc1RYUVdw/zh-cn_image_0000002793022560.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9D648B61B41923838C006FFA0ED40A6C5E1589E74B09B1D9658300028C5C27E)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/EECHHAmgSwSn__6A-ol-pA/zh-cn_image_0000002821742525.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=29F79DA398121786810851B390877734F38895DA1F83AFE496CFD353CD5E53DD "单击放大")，勾选**Show System Components** ，可过滤系统组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/F05QwIvQTAuKnIR3VgySGg/zh-cn_image_0000002821822497.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=F79B599B1BF4038A539A750A0BB952997AE62E0E52E65AFD3726923CBFD9538D)

## 导入/导出UI界面快照

ArkUI Inspector支持导出及导入应用UI界面快照，脱离设备查看应用UI界面显示效果。

* 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/oaaQmqBmTp-pDaRy84dkNQ/zh-cn_image_0000002793022534.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E9FD837E4409BA39C2ED49D4924DA05C99C3D22443E9A6AE3D6BC31B77645EC)可以导入本地的应用UI界面快照。导入成功后将在DevEco Studio中打开该快照。
* 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/-kwfw50CQVK7_ZR7oexPvg/zh-cn_image_0000002792862630.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=830C22B9ACA679DEF00F2703027828CC16F3FFB030AFD399CA50C1087E52D7A0)可以将应用UI界面快照导出到本地。导出成功后将默认在DevEco Studio中打开该快照。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/7kVh17KYQcKvqMVW6fn8Uw/zh-cn_image_0000002793022594.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCABD264C3AFC67036355382960A60326910A6FA2635A4545AA063D85CDF0704)

## UI组件源码跳转

1. 单击**Run > Edit Configurations** ，勾选"**Enable DebugLine** "，点击**OK** 保存后，重新运行工程，表示开启源码跳转功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/8fFc_ckDS4eRKurH1yvQyA/zh-cn_image_0000002821822531.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C858341A601C826FF89BE08523CF3D44446C02970661C7CB41463BA8798165A)
2. 在ArkUI Inspector中，选中要进行源码跳转的UI组件，点击右侧的源码跳转，即可跳转到UI组件源码位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/MUxJFdYBTz2aLhgxLrMdLQ/zh-cn_image_0000002792862606.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1237D5FD449ABEBB7E5BC0BC4D6B6355857FF237831C21A47744E0BBFD971A2)

## 显示布局边框

在UI显示设置上，勾选"**Show Component Border**"，可显示当前页面所有组件的布局信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/gkNSA2RQRzGpRhzZV6xzNA/zh-cn_image_0000002821742507.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D2D922698E3C8DDE3AC1CACB679DD9FED007985977AEF69E572DBF3096C21BC)

## 查看UI组件的状态变量

点击自定义组件，可以查看自定义组件的状态变量，以及状态变量影响的下一层组件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/vL03iuQ2R56JiTh64zGCYQ/zh-cn_image_0000002792862590.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1FEFDE088BCB9D1EFC577E11DFD4652D1D2A53C028CC3FFBF53C8AFAFDEEC2C)

## 查看窗口交互事件

从DevEco Studio 6.1.0 Beta1版本开始，支持查看[窗口交互事件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-interaction-capability-overview)，包括触屏、鼠标、按键、滚轮、窗口焦点变化事件，帮助开发者定位窗口发生失焦、获焦、重绘等问题。

选择**WindowEvents** 页签，点击Start按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/T4yWLHi3T5O0KRJ2WhiN8g/zh-cn_image_0000002793022550.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=20D108694ED8A286904C10FD1E49A5F3A7D2B690700479B241BC9273614745CF)，开始上报事件消息，包括事件时间戳、窗口ID、事件类型、坐标等，支持按事件类型过滤。点击Stop按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/qxUTvd79R0C85PcwUEIUQQ/zh-cn_image_0000002821742521.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EB2244419B8A665F34A2A3247DDAE8EE7F977D4A273863BBEE9D6DC309834FD)，即可停止上报事件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/yXPinHGjT7-rOqFQbQ-K1w/zh-cn_image_0000002821742511.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C9927FCEBDE19D0392B0ED65873BBD1E88840DE1FA093B678CC9E1B122153D6)

## 3D展开应用

ArkUI Inspector支持将应用按照组件粒度进行3D展开，即UI界面能够在Z轴展开，方便查看组件之间的嵌套、遮挡关系。

该功能从DevEco Studio 6.0.0 Beta1版本开始支持，同时设备系统版本需要升级到API 20。

### 使用场景

* 点击图层可以精准选中和查看被遮挡的组件，可用于定位组件是否被遮挡等问题。
* 3D视图展示的图层均是组件树上参与渲染的组件，可帮助开发者判断组件是否需要进行渲染，例如过长的列表、不可见区域是否需要渲染，帮助开发者优化渲染性能。
* 对于页面复杂、小组件较多的场景，在组件树或者2D视图中难以选中，通过3D视图增加图层之间的距离，能够有效地突出小组件，使其更易于选中。

### 进入3D视图

点击3D View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/nJ_5SuKIQEaLnclgY2fmWA/zh-cn_image_0000002792862612.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EC806858D5CD7B09C6E061488C9A42DDFA5346DF023020D8B56FA1946AEE083)，进入3D视图。首次进入3D视图会加载3D数据，请等待数据加载完成。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/HRhea4dyRimU0oT4he2lEQ/zh-cn_image_0000002793022546.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=862479EB525BC4DF8AC32D2E284AB034B710CD7F6E1F345F1EBBCF1D2CFBDCD7)

### 基础操作

* 旋转视图：按住鼠标左键移动。
* 平移视图：按住鼠标右键移动。
* 放大/缩小视图：滚动鼠标滚轮。

### 隐藏前方图层

选中图层后，图层会显示蓝色边框，点击Hide Views in Front按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/JdoIYBIQTqONCt34lqoERg/zh-cn_image_0000002793022538.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7B99DBE9264924494B917DE2BCD929A906FA39F4DCD0AE83E3AAC392F9C1E3C)，能够隐藏当前选中图层前方（朝向用户）的所有图层，避免不必要图层的干扰。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/27HJ26YaSbCpPHQgJMk3cA/zh-cn_image_0000002792862598.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=695FFF76E4309CD05042000AB080533ADE2F772B820B8CC4921B1212B15E8F73)

### 隐藏后方图层

和隐藏前方图层类似，选中图层后，点击Hide Views Behind按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/wC4m_D5ZRZiPLhlBpvGEXw/zh-cn_image_0000002792862614.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF44883EDAC46A6CBB0E9A6309C0F701F2C1316BCA99FE167A5439F21BDE5DA2)，能够隐藏当前选中图层后方的所有图层。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/isB1uVKFQ9W4i6RQd1qLVQ/zh-cn_image_0000002821822499.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=0250303D759460ECBC0A618914CE9C8DCBE3FE9D413A395A9C0024458BEA303F)

### 恢复隐藏图层

点击Restore Hidden Views按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/dEfh28r1Saqac67vy5bgqA/zh-cn_image_0000002821742543.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=4316E3A5EAB754C27FFB9B05047A99EA05203200D1B00F7F41481E031FB59FDE)，能够恢复所有隐藏的前方图层和后方图层。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/LAd7p0vNSQutfhg18LeZog/zh-cn_image_0000002821822485.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7A9DF716CD49B58438F43857A1317CF6F40FA432B7F0DB2CCAA2A2DD594F495)

### 切换图层排列顺序

图层有两种排列顺序，id顺序和层级顺序。

* id顺序：默认顺序，即渲染的顺序，也是组件真实显示的顺序，图层的遮挡关系和实际应用一致，每个图层显示在一个Z轴平面上，但如果图层数量较多，会导致Z轴过长，操作不方便。
* 层级顺序：组件树上同一层级的组件，在3D视图中会显示在相同Z轴平面上，能够有效减少3D视图下Z轴长度。

切换方式：点击Switch to Layer Order/Switch to Id Order按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/bR24UNv7QHOBMOkFq_dzEg/zh-cn_image_0000002821742539.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=26B3D49A08C1269D4774BEC40A1A5E87C66C0337D72F5E8CE4492123528740A1)，可以将图层的排列顺序分别切换至层级顺序/id顺序。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/rlsCeMJMT82aNdkD-QF2tw/zh-cn_image_0000002792862584.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6568D7E4BD95193EC58F2C437DD7E74720877BFF77706F2A1CAD37C16331055)

### 调节图层间距

鼠标悬浮在Adjust the Gap of Layers按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/PH0cNDXQTf2dRddLp7szTw/zh-cn_image_0000002793022576.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=83AD9D02DC2877D701C2622F3B2435565809C598D4DEBFAEDD7CB5C0F36FB44C)上，出现一个拖动条，拖动后可调节图层间的距离，范围是0~100px。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/Xj_KxS80TMK17Bi3ctJzmw/zh-cn_image_0000002793022544.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7046C290D8B0D6D7EE2790C17F2EC0491C7B8320A7917030504F11A4CF62840)

### 显示/隐藏图层边框

DevEco Studio默认给图层加了边框，此边框并非应用自身边框，便于查看透明图层。点击Hide Border按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/QRt9p_OCRaq2zuSdEC0DrQ/zh-cn_image_0000002792862628.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=F961D71729BAE8E297B0DF05281B84E0B46B1752FF2A3D339751D30223F15F5D)或Show Border![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/d9HAPDd6Qa2_AmjFWGhFdg/zh-cn_image_0000002821822509.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0FDF249C4B95304B474857D74F16327E0F1475825A60758C03CC87B3A014092)可以隐藏或显示图层边框。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/j-g0jrCoRNS2EisZzcAVzA/zh-cn_image_0000002793022582.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=763AA331E512408DD459232914E38E74664114DDB50C70B05B9FB3829F1146EB)

### 放大/缩小视图

点击Zoom In按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/6NnIvoFDRZu-3KM_IWnyog/zh-cn_image_0000002821742531.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=99B06724DD8A8291E08521E6C5619FA048E8424C4AF622BD7D9F5A856B6D1811)或Zoom Out按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/sNmo_JONQduW_YaPNNKnzw/zh-cn_image_0000002821822501.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F15E22BA50B2831FBCBB3D49BC19D4FE9A69CB019143CC956EFDFABC9790667)，能够放大或缩小3D视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/gSIU3VJwRFqtiOX76aEINA/zh-cn_image_0000002821742537.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=20A54D675D4A190E3926E8CB3305E5A7F01281B9EA4AF15032A56E73456E2F5A)

### 自适应窗口

点击Zoom to Fit Screen按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/NJe57P1yRcK3DsuOIpU1hw/zh-cn_image_0000002821742493.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=4330480EC929E694C22748A7E1C1DA5BB8DF5328AB655B9D50823739496C5154)，能够自动根据窗口大小，调整3D图层的缩放比例，并使3D视图回到区域中间。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/pHlBKBA9SuuDGUnO-l_ucg/zh-cn_image_0000002792862618.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F6A37EA6C84AC16B737855B0CFF0A028DB12FF0521524E234D8CE64DD0FD5E3)

### 切换正面/侧面视图

DevEco Studio默认展示侧面视图，经过复杂的旋转后，可点击Switch to Front View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/KhO5tT11SW-44l1uPuwwbg/zh-cn_image_0000002792862622.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=318F3E2E40881253152CAA5447D263B7EA3EA4AB7F561436D4A88A06078C30DA)或Switch to Side View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/2e1KqPD9T-uaNkR62v6nxA/zh-cn_image_0000002793022598.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D5BCED9D2CA4F8FB00892A675CE38773B6C57917DDE07E224BA27738764C3DA)，将3D视图自动调整到预设的正面或侧面视角。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/0pO7m-RwSQ2TQU-YGWlguA/zh-cn_image_0000002821822483.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=79627FD7F3D1EE635AF31349300F9172B2AD0554C9E6060F41D6C35F80B7133F)

### 返回2D视图

点击2D View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/FY5UgItqTleWYHAx6bafOg/zh-cn_image_0000002793022556.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FF07C81F63D57BD7BF2A9B6FC453978D098992FB68EC0F390825FCFC8E418C5)，可切换至2D视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/vcC0e75jSQ6-zUBZV6PPrA/zh-cn_image_0000002821742527.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2C5C2B0CD04A2A5FBD204D98C2C0907F66A17CE99615D1301F1404BE1D5233F)

