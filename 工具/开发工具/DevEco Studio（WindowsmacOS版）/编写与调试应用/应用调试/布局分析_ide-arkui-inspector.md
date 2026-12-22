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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/8u3CuKA4QZu-9pGqCREnNA/zh-cn_image_0000002810431604.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D26576D52F975CDB0920CFF5243D9E6319C55E781775E2E33A58C61309AA336)

2. 点击RUN![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/l6UHM1dcTRizzBitvrs6lQ/zh-cn_image_0000002838591483.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=12B8B5506C5315A10D9369F00462E7BFABA41D7EBDB8DD0FF8ABFD5F50BC44D7)或者DEBUG![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/EpqBwQxNTMOWRlfoFNi59Q/zh-cn_image_0000002838711529.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=0514A0DE7F4CFEBC5AD6D97041848C529625E015913D23876735F260BC8081ED)按钮，将应用推送安装到设备上，在设备的应用列表中选择当前显示在前台的UI进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/hgsmRmC8QRmqB9U9BdHTwA/zh-cn_image_0000002838591491.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=73BFB132AD19CC3B639683400C45CAB3E301B26B1D41EA9016E5F42DBF8C61E3)

3. ArkUI Inspector左侧为当前的组件树结构，中间栏显示当前设备的UI界面，右侧在选中组件的情况下为当前组件的属性信息。可以在左侧组件树上或在中间UI界面点击选择组件。当设备上UI发生变化时，可点击中间栏右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/mYvYf6kwSeqDk7GAY-2O4Q/zh-cn_image_0000002810591606.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=8017C019258B850EA62A3C791A5FC2EA1334A530510AD3172CFFCE5C9C453CB8)按钮同步设备上的UI效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/PzlToD8GRrqerkmOMD2Khg/zh-cn_image_0000002810431596.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=3999394781505627BFD4AF9234E7F9B34333C1F4B976567467F390BC178777FA)

4. 在设备框，点击设备列表的最后一项**Stop inspector**，可断开与设备的连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/ETHjesZCQY6LnVu85X00Rw/zh-cn_image_0000002838711497.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C961F22249E0FEB7E72A98D8EAF1545C678696767A34D09C5AD62C013118A0A)

## 显示组件信息

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/rWL3e7I1RYeIZqypeTkRMw/zh-cn_image_0000002838711533.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=29EE2B29996BA836422FA96F44C5F4188191808649CE1B4268EFB3B626EA38A9 "单击放大")，勾选**Show Tree Statistics** ，可显示组件树组件信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/uBvVNoACRuCWsy3Mxdgy9g/zh-cn_image_0000002810431568.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=D83F23CF6499F225E5B00836D098FCE48BDBA1E45727272AF9EFA6B03B85FD2C)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/UiKz0soETXSSlKEuJQ0_jw/zh-cn_image_0000002810591568.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFED24F3E6075E669FD50685DB7107E6B027CF1577FE76D992B503BE1AFCC54E "单击放大")，勾选**Show Hidden Components** ，可显示隐藏的组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/7Koyr8C-Tqe6JI50fPI0OQ/zh-cn_image_0000002838591469.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3FAFA45097F40A66065B0E66BFB81167517529A15EDF40E191B1AEA416C4AFE)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/ADBO6t9MTy6Y3fANz0sUVw/zh-cn_image_0000002810431582.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=32C84AAFE0163B6C91B34C04231D4892C7D17003187E9918C4E351F9AB304F80 "单击放大")，勾选**Show Custom Components** ，可过滤自定义组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/i1n-ukyqThuALXQKmved6Q/zh-cn_image_0000002810591610.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DBAB3C65FBB33B9E466701624FD2562185BC82A7C6E01C51394E02F4DF9566C)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/KEaHy_YZTnaGrD7dKzTwjA/zh-cn_image_0000002810431588.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=C22504F0A327137D33394AD4C62E99D6BED27EACE5EC67FBEDDA614FDE170388 "单击放大")，勾选**Show System Components** ，可过滤系统组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/1_NfiqtIRTKOESVpF4U7yQ/zh-cn_image_0000002838591529.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=7040CE558030FC6312CC74DF4371669C3339C592BCEC40497EF5660F6D1E7FD2)

## 导入/导出UI界面快照

ArkUI Inspector支持导出及导入应用UI界面快照，脱离设备查看应用UI界面显示效果。

* 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/RkkHERO7TfWyaojyLz9L8w/zh-cn_image_0000002810591588.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=C082D7B7F8A6408BE11EF9C2B42C4DDBD3272FA22A37D0A979EA96C06F82A3EA)可以导入本地的应用UI界面快照。导入成功后将在DevEco Studio中打开该快照。
* 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/keJyHBQKT-a01uPMmszr3g/zh-cn_image_0000002838711519.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=415171C62C9EF27A578FABED6C5EE4519948A48052B7A9B455DF39B1654A3711)可以将应用UI界面快照导出到本地。导出成功后将默认在DevEco Studio中打开该快照。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/uvBJ5s9OTGGuhv8N5TGzkA/zh-cn_image_0000002838591475.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=4403CED2E9DBD0954B22608430BA1B57BDF87999D1BBF131A1B568655E1071AE)

## UI组件源码跳转

1. 单击**Run > Edit Configurations** ，勾选"**Enable DebugLine** "，点击**OK** 保存后，重新运行工程，表示开启源码跳转功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/V_RD652rRPGlMJCw3HznTA/zh-cn_image_0000002838711535.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D95BD2B1C5931F72C71FB3B6D5F39EF8DA333BA33DCA01B960FE8923F8E20A4)
2. 在ArkUI Inspector中，选中要进行源码跳转的UI组件，点击右侧的源码跳转，即可跳转到UI组件源码位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/q_FQJutnRYGUuFP9hGcIDQ/zh-cn_image_0000002810431578.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=826534B81194ACFA174CCAF56A7508CD07238C153E8D9B2958739A1651D7336B)

## 显示布局边框

在UI显示设置上，勾选"**Show Component Border**"，可显示当前页面所有组件的布局信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/qt2-nBDTRi22Xmg6S0mGXQ/zh-cn_image_0000002838711543.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=210CF9CF19DE8445B86BD066B504046A2D8F310A91D4C8D574798006CE145453)

## 查看UI组件的状态变量

点击自定义组件，可以查看自定义组件的状态变量，以及状态变量影响的下一层组件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/16WUJdwsTq6k0A59L-xKyQ/zh-cn_image_0000002838591515.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=769A2467BE21342974C2E94D104F43390F3697E95D7544FD49EA2410431F9D6C)

## 查看窗口交互事件

从DevEco Studio 6.1.0 Beta1版本开始，支持查看[窗口交互事件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-interaction-capability-overview)，包括触屏、鼠标、按键、滚轮、窗口焦点变化事件，帮助开发者定位窗口发生失焦、获焦、重绘等问题。

选择**WindowEvents** 页签，点击Start按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/cHRrlzQVR9y0lbm0Z9Nmwg/zh-cn_image_0000002838711487.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=A17D80E276595F07676ACAD3A7F421BC1F5B9793E024446C0144588FC513C061)，开始上报事件消息，包括事件时间戳、窗口ID、事件类型、坐标等，支持按事件类型过滤。点击Stop按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/E1wkcaWeROCm1-d0HzaUYw/zh-cn_image_0000002838711491.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1C790E1F80A9F1D1E92DD5C66EB18CB06C42243CC7A4F6CFA3411DA343A082B)，即可停止上报事件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/ybJI2b_8S3KNKoOjgs4wUQ/zh-cn_image_0000002810591604.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A1D8462ECB94C21C4E1E7222B3887BDB71DFC47E97045FFF6781C761E2BCA34)

## 3D展开应用

ArkUI Inspector支持将应用按照组件粒度进行3D展开，即UI界面能够在Z轴展开，方便查看组件之间的嵌套、遮挡关系。

该功能从DevEco Studio 6.0.0 Beta1版本开始支持，同时设备系统版本需要升级到API 20。

### 使用场景

* 点击图层可以精准选中和查看被遮挡的组件，可用于定位组件是否被遮挡等问题。
* 3D视图展示的图层均是组件树上参与渲染的组件，可帮助开发者判断组件是否需要进行渲染，例如过长的列表、不可见区域是否需要渲染，帮助开发者优化渲染性能。
* 对于页面复杂、小组件较多的场景，在组件树或者2D视图中难以选中，通过3D视图增加图层之间的距离，能够有效地突出小组件，使其更易于选中。

### 进入3D视图

点击3D View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/hJfOvRfBTnmqCxk3hw89-w/zh-cn_image_0000002838711495.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=F488813208DDBB921DCFABC820D13A397D4DAF4A3C9C98A2AF214C87B25F4AC0)，进入3D视图。首次进入3D视图会加载3D数据，请等待数据加载完成。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/u-ObMCRpTdS3lmGV6XU5KQ/zh-cn_image_0000002838711499.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=B32E55F45F9324890044DE0EBC784B18E1837787EF0F6777C2DFD6FBEB794EEF)

### 基础操作

* 旋转视图：按住鼠标左键移动。
* 平移视图：按住鼠标右键移动。
* 放大/缩小视图：滚动鼠标滚轮。

### 隐藏前方图层

选中图层后，图层会显示蓝色边框，点击Hide Views in Front按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/PEGjkP9aREGbzNyUbW5sjw/zh-cn_image_0000002838591503.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=F487C716109ADD0DD18FD4403CD5E237A76BF11369AFE8D98D224269C982F090)，能够隐藏当前选中图层前方（朝向用户）的所有图层，避免不必要图层的干扰。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/cIdEynzqR3qRB9347qsgww/zh-cn_image_0000002838591507.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=160601C80A25FDFAF66250A828AD26665522ACAF531DCB702ED16DE3EFFB581E)

### 隐藏后方图层

和隐藏前方图层类似，选中图层后，点击Hide Views Behind按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/x8E9av5fRHyLfluedKNShg/zh-cn_image_0000002810591566.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=935959EA1400963F27A9DA5A2EAC186096ECBA10968C9811974A6237E19E593C)，能够隐藏当前选中图层后方的所有图层。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/HI7pY9OrQMSeQWDM52C3eg/zh-cn_image_0000002838591525.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C8BACA5DB8D9ECCF45D172072FF6C0C9AE54F0DD45010AFEF0E9FBBE9C832CB)

### 恢复隐藏图层

点击Restore Hidden Views按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/DCU3eJZJSyW7gtfAdOtVUg/zh-cn_image_0000002810591594.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=39C778C36E24C9FCC3990C3D17E9AE49F96C917AB3BD958C41B1FCC8E359D03B)，能够恢复所有隐藏的前方图层和后方图层。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/TCgNucFeRCG73eHmrUbSvg/zh-cn_image_0000002810431564.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9E2BB05C5A40315E4DFCA652CBB6450ABFE7D74C017C0134AA8643F84ED14F3)

### 切换图层排列顺序

图层有两种排列顺序，id顺序和层级顺序。

* id顺序：默认顺序，即渲染的顺序，也是组件真实显示的顺序，图层的遮挡关系和实际应用一致，每个图层显示在一个Z轴平面上，但如果图层数量较多，会导致Z轴过长，操作不方便。
* 层级顺序：组件树上同一层级的组件，在3D视图中会显示在相同Z轴平面上，能够有效减少3D视图下Z轴长度。

切换方式：点击Switch to Layer Order/Switch to Id Order按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/GNFOrm3xQtCzCVSY0XzKAg/zh-cn_image_0000002838711527.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=28143B9A8433E9ABE738530BA1227C0FD43F06808B082CBA4CBF6498A3F8DB06)，可以将图层的排列顺序分别切换至层级顺序/id顺序。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/oIUcOoSdSqea_hyN060doQ/zh-cn_image_0000002810591600.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=E093389953264534A146922B5170E97839DD41F378817DBC83CD3BF73DA7B72C)

### 调节图层间距

鼠标悬浮在Adjust the Gap of Layers按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/RLlV5eK9RwmODH481VR40g/zh-cn_image_0000002810431592.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=73B02FE9709D1EED3BD129CCF22CB389006AE3F02533F8CA8AA7DF00D01831CC)上，出现一个拖动条，拖动后可调节图层间的距离，范围是0~100px。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/DHNCua0RR9OZB61jA4jpCA/zh-cn_image_0000002810591570.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE6F592D7CC26001EC2D1B43AC9128E2C998B5AC413F4DDD30B098A8A862E2F3)

### 显示/隐藏图层边框

DevEco Studio默认给图层加了边框，此边框并非应用自身边框，便于查看透明图层。点击Hide Border按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/rRSCpROiQyqYLA-zKFzJPg/zh-cn_image_0000002810431612.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=1810F43C8ECE6E9D16CDB179518E1E543DC38D4BF1B06815080E9B4AEA33EF3A)或Show Border![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/msZt7WqPTumVZOR4qSvmBw/zh-cn_image_0000002810431584.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=5409BEA701FD5109BC53382109026EC1B217ADCDE48E613B0B65D3CE4133EAE6)可以隐藏或显示图层边框。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/_qsxXZ9kTymBQizYkEPmSQ/zh-cn_image_0000002838591493.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=39ACC78C101DADBABF8212333E67A49EC96E6CF45E18CDFF4DD9538662B222E6)

### 放大/缩小视图

点击Zoom In按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/5qLSGseEQx2QiAhWhw4ClQ/zh-cn_image_0000002810431576.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1498ECBDC043F736C0079CDF7566F4B9A8D7A19CC82600766FD8BF0EB57962A)或Zoom Out按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/A2JJsduzTpS8jly19CoOBQ/zh-cn_image_0000002838711523.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=90F32CB005DED7EBB8CC1BF3BCEB975400455FF50028C05194FADC574AC2E3ED)，能够放大或缩小3D视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/MI9nTELnRXiZy1qnrU_YyQ/zh-cn_image_0000002810591596.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=73D99EEE8C08139A849B85212087E5BFA4E4361F05879C00A79DFC763EDE9210)

### 自适应窗口

点击Zoom to Fit Screen按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/4FVmYX9hRHq0eVEoW0lHTg/zh-cn_image_0000002838591497.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=A97CA6656167AEC4131829797CE01FA2655159A50D3827AE8935ACD26A0D74B1)，能够自动根据窗口大小，调整3D图层的缩放比例，并使3D视图回到区域中间。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/_kHSchplRdy9zEglsPVFdw/zh-cn_image_0000002810591614.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=E06B0123F544B783325AD3B742406B852654769BBC2A7B6C86D89135E603B48C)

### 切换正面/侧面视图

DevEco Studio默认展示侧面视图，经过复杂的旋转后，可点击Switch to Front View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/11-9-vx6Rf29OrcH4hNWwg/zh-cn_image_0000002838711541.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=F18272B6FA3D853E1CBFEA40803AE2D45998DB792E7EE8E6D6C4E5B6FA403AE4)或Switch to Side View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/nUNIBRA0RsSqVskUS0jFsw/zh-cn_image_0000002810431556.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=8870B25146C817F9664DABA5F008193BC360A59AC5BA176086F20974501143CA)，将3D视图自动调整到预设的正面或侧面视角。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/zzENouooTj2fB5QvjmIgEw/zh-cn_image_0000002810591562.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C5B6A06DF6F5CD5EFCCEB3A8E80F272A182CB0D021D004540FD4BA69646E027)

### 返回2D视图

点击2D View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/BC31bOaGTN2xtvNPYi06uw/zh-cn_image_0000002838711483.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDE1D162EC2EA2B76A5CC406ECFEB2F7BA61FDC8A938409640C900F3FB0FBACD)，可切换至2D视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/pXXU-gR9QKKNyu3Mlv9G7w/zh-cn_image_0000002838591501.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE02E0829A2450A7B8B16481F423806679B12F89C786B91492E5223C8A0F0149)

