# 双折叠应用开发

相对于直板机，双折叠有以下明显特点：

* 设备屏幕尺寸可变，具有不同大小和形态的UX界面。
* 具有特殊的折叠状态和交互事件。包含三种状态：折叠态，展开态和悬停态。
  * 展开态：双折叠完全展开后的形态。有更大的屏幕尺寸，可充分显示应用内容。
  * 折叠态：双折叠折叠后的形态。折叠后屏幕尺寸变小。
  * 悬停态：双折叠处于完全展开和折叠的中间状态，可平稳放置。
* 不同折叠状态下，相机的可用状态和位置会发生变化。

双折叠目前主要的产品有Mate X系列，示意图如下。

|产品名称|示意图|
|:-------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|Mate X系列|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/viPiEuUVQpy4caopQVlXaw/zh-cn_image_0000002835548229.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C7161CDF8A8EF901EAD96C5990519299F01F44F3EB873EB060D59F1866F35A2 "单击放大")|

> 说明
>
> 本文聚焦于双折叠应用的体验提升开发指导。如需多设备开发的基础通用能力指导，请参考"[一次开发，多端部署概览](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-overview)"系列文章。

## 产品硬件说明

本章以Mate X5产品为例，介绍双折叠的屏幕方向、屏幕尺寸以及相机硬件参数等信息。

### 屏幕规格信息

**折叠态屏幕规格信息**

|屏幕旋转角度(rotation)|0(0度)|1(90度)|2(180度)|3(270度)|
|--------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|折叠态示意图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/j8yLuegdSOCexV3SEHhATw/zh-cn_image_0000002835388233.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=58EC715E4CBA9295CEAD20358989E256B84B509CAF90C59AAABBB1DA4493B9CC)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/iWbXJfULSw-e-oNv_cpH3w/zh-cn_image_0000002835388257.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDA4369E228F414FC2634872D918A9723EA47BD9414976F21D3E61A9F79E278C)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/z1NYeAMxQ22hai1zK-PwUg/zh-cn_image_0000002806948598.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF3EB25D862AE5B4CBD9042CDB13DB64479BAF21C1BCC0FB3EEB51767B46BE75)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/tFooYn2nROGoWiirI_DQJg/zh-cn_image_0000002835388237.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=495C978C143DA94ED06ABBA23F853107B88F66EAF8000A7917A542C85779C4EF)|
|屏幕方向([Orientation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#orientation10))|竖屏PORTRAIT|横屏LANDSCAPE|反向竖屏PORTRAIT_INVERTED|反向横屏LANDSCAPE_INVERTED|
|屏幕ID|0|0|0|0|
|分辨率(vp)(向下取整)|345*801|801*345|345*801|801*345|
|分辨率(px**)(宽*高**)|1080*2504|2504*1080|1080*2504|2504*1080|
|横纵断点|横向断点sm，纵向断点lg|横向断点md，纵向断点sm|横向断点sm，纵向断点lg|横向断点md，纵向断点sm|

**展开态屏幕规格信息**

|屏幕旋转角度(rotation)|0(0度)|1(90度)|2(180度)|3(270度)|
|--------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|展开态示意图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/VqA3U0PETGmYLizwnfP0Gg/zh-cn_image_0000002835388241.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=88A59DE0D9AAA1D418BADF4F3CE3E53250E50ABDDB2543E29D2D3308E2CE5892 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/0c6UUpRRSxGYW9zvz-VFdw/zh-cn_image_0000002806948592.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAEB05974EA94AA6D47F6F4EB223E15845312C6771E1AA3994D0947189CCB721 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/GVhBJFITSwiWJXAUmnc3NA/zh-cn_image_0000002835388239.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F73D46D3A3DE929D6F903D011CABFB0101B2DB5D79991F5E6AD687A38C5E6C3 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/y68Jclh8SOSRLOfWetndAw/zh-cn_image_0000002835388255.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D11C749EACE0C6BB380A26688E9AB7BE0AFC51AA6DF1DAC0DE2C9F18ED71A87 "单击放大")|
|屏幕方向([Orientation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#orientation10))|竖屏PORTRAIT|横屏LANDSCAPE|反向竖屏PORTRAIT_INVERTED|反向横屏LANDSCAPE_INVERTED|
|屏幕ID|0|0|0|0|
|分辨率(vp)(向下取整)|711*798|798*711|711*798|798*711|
|分辨率(px**)(宽*高**)|2224*2496|2496*2224|2224*2496|2496*2224|
|横纵断点|横向断点md，纵向断点md|横向断点md，纵向断点md|横向断点md，纵向断点md|横向断点md，纵向断点md|

> 说明
>
> * 上述双折叠屏幕尺寸参数以Mate X5产品为例展示属性，其它双折叠产品可通过[display](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display)的[getDefaultDisplaySync()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#displaygetdefaultdisplaysync9)方法获取设备屏幕分辨率(px)，再调用[px2vp()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-uicontext-uicontext#px2vp12)接口转换为vp值。
> * 悬停态在不同旋转角度下的硬件参数和展开态一致，适配悬停态可参考[折叠屏悬停态](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-folded-hover)。
> * 设备屏幕和窗口方向详细信息可参考[窗口方向](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-direction)。

### 相机硬件信息

双折叠有默认的[相机镜头安装角度](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-rotation-term#相机镜头安装角度)，在使用时需要考虑镜头角度和设备的旋转角度，具体定义可参考[预览旋转角度](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-rotation-term#预览旋转角度)。双折叠相机前置和后置镜头角度以及需要设置的预览流旋转角度如下，折叠态和展开态下的相机参数一致。

**折叠态相机硬件信息**

|屏幕旋转角度(rotation)|0(0度)|1(90度)|2(180度)|3(270度)|
|----------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|折叠态示意图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/-6PRKk8pQquMnzjiYXp-BQ/zh-cn_image_0000002835388235.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=877C3650096E81CA2B0D66E4307CD45F7A48E92EB069650E703C3D5E4BAB195A "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/zJtfalRsQ7Wcra37BnhMdQ/zh-cn_image_0000002806948584.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E9081ABBA92C2EBA497F37F5BDEBF14850DFDCAABD221E5767E7188628C2D9E "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/PmWgHaLhTZC0kj8SrHuEMQ/zh-cn_image_0000002835388261.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=D449A8E7B941F2D00C2F8BB09BB441DBF4AAA5D79C9E70657999BF4860845CEA "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/uxYGjn5iRxGzBGmccoVC4Q/zh-cn_image_0000002806948580.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0150E3F8BAFE226E39364F2C6CEB5AC202F54DFE0519649B5C23E106685B40E "单击放大")|
|后置相机镜头角度|90度|90度|90度|90度|
|后置相机拍摄预览流旋转角度|90度|180度|270度|0度|
|前置相机镜头角度|270度|270度|270度|270度|
|前置相机拍摄预览流旋转角度|270度|0度|90度|180度|

**展开态相机硬件信息**

|屏幕旋转角度(rotation)|0(0度)|1(90度)|2(180度)|3(270度)|
|----------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|展开态示意图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/6EloqsQ0SqqeanBFHHxXcA/zh-cn_image_0000002806948582.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDCAA81904CD896EDE7FB2F5BA29D7C0BFB1F2CAF79A2E001ED77F075969C712 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/YHoZLI46SH6OU3CvwtTjsg/zh-cn_image_0000002806948596.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EA0FE7C6169465DE5E218F93163C421F35C7962F24C546EDDCD5A61EA52E44E "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/j_LadoehQl-YBWTe6oo0QA/zh-cn_image_0000002806948600.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DAEE3A3FA56455F6A3F6526A156DD88F5018500EF3BE8E86F9F3B7E63CB5602 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/9Be9JZEOQ5uWU7LLhPRgEA/zh-cn_image_0000002806948594.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EE39BF7B2AA423B638BC43F821CB0591C1EA196ECDFD96C82CA5C2698545979 "单击放大")|
|后置相机镜头角度|90度|90度|90度|90度|
|后置相机拍摄预览流旋转角度|90度|180度|270度|0度|
|前置相机镜头角度|270度|270度|270度|270度|
|前置相机拍摄预览流旋转角度|270度|0度|90度|180度|

> 说明
>
> * 双折叠后置相机安装角度为90°，前置相机安装角度为270°，和折叠状态无关。可通过[CameraDevice](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-i#cameradevice)接口获取相机安装角度cameraOrientation。
> * 更多相机硬件差异和开发详情可参考[相机硬件差异](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-camera)。

### 设备折叠能力

双折叠具备独特的折叠功能，在不同折叠状态下展现出不同的特性。

通过[display.isFoldable()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#displayisfoldable10)接口可判断设备是否支持折叠，若支持则返回true，否则返回false。通过[display.getFoldStatus()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#displaygetfoldstatus10)接口可获取折叠设备当前的折叠状态，返回结果可参考[FoldStatus](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#foldstatus10)。下表以Mate X5产品为例，展示了双折叠的折叠状态和属性。

|  |折叠态|悬停态|展开态|
|:-------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**示意图**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/pwHsIHqbQH-Cni0vo6gG_g/zh-cn_image_0000002806948576.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=B21BD43AC47BC125287A665BE66B40006C3251C655AD400C6766907B4C6710FC "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/QFwJC4q4SV2MdSqsAK3WlQ/zh-cn_image_0000002807108498.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=88E310923D0DC6BA993740B0DBC80165AB627A2959E5A7030452A78B14402396 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/gAEfit3rQyeGGW-caXbHtA/zh-cn_image_0000002835548221.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=339408C2CA9F3BBD97DAA341C1F1C97F180152F184D9AE81D7FF2FABCA1DD605 "单击放大")|
|**isFoldable**|true|||
|**FoldStatus**|FOLD_STATUS_FOLDED|FOLD_STATUS_HALF_FOLDED|FOLD_STATUS_EXPANDED|

### 小折叠硬件说明

**概述**

相对于直板机，小折叠有以下特点：

* 具有特殊的折叠状态和交互事件。包含三种状态：折叠态，展开态和悬停态。
  * 展开态：小折叠完全展开后的形态。形态为直板机。
  * 折叠态：小折叠折叠后的形态。折叠后屏幕尺寸很小，有一定的交互空间。
  * 悬停态：小折叠处于完全展开和折叠的中间状态，可平稳放置。

小折叠目前共有两款产品，Pocket系列和Nova Flip系列，示意图如下。

|产品名称|示意图|
|:----------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|Pocket系列|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/ekAVB-SmSfKgbktUmA6_Lg/zh-cn_image_0000002835388251.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A71FC97A281A5E9F57C1791153CC9820B29ABA8D59062B5322CE77F9582ABAE "单击放大")|
|Nova Flip系列|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/0Bzk3A4JQVWDhDPjshuiKw/zh-cn_image_0000002807108504.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=96C6ED5172B4D7AB203EA4BE4038121AB9235DE8F93263C8965F004E320200B9 "单击放大")|

**设备折叠能力**

通过[display.isFoldable()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#displayisfoldable10)接口可判断设备是否支持折叠，若支持则返回true，否则返回false。通过[display.getFoldStatus()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#displaygetfoldstatus10)接口可获取折叠设备当前的折叠状态，返回结果可参考[FoldStatus](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#foldstatus10)。下表以Pocket系列产品为例，展示了小折叠的折叠状态和属性。

|  |折叠态|悬停态|展开态|
|:-------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**示意图**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/P1x-q-JnQGWuWfuJz35aCw/zh-cn_image_0000002807108492.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F89FEF5BBDF7CD6A8AD8BFEB5A92BD4A1B7D064E7F3A5D864C300CD0D5E7193 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/BN8fvN7oQNWoLek_xWUQZg/zh-cn_image_0000002807108490.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=C79BBCBE750F7C66CDAC5CA3176203B7020F39E4F3EE138C6AE7580713167A17 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/k8TNo0cHTWmJ9_IDUCyFtw/zh-cn_image_0000002835548219.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=87A037C6B3533ECBDBB9080B7B57FF9C0FF50A5765FD4C953BA6FFBC41E6895A "单击放大")|
|**isFoldable**|false|||
|**FoldStatus**|FOLD_STATUS_FOLDED|FOLD_STATUS_HALF_FOLDED|FOLD_STATUS_EXPANDED|

> 说明
>
> 小折叠折叠态外屏屏幕较小，外屏的开发与ArkTS卡片开发一致，实现可参考[ArkTS卡片开发](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-ui)，需要注意将form_config.json配置文件中的supportShapes字段设置为"circle"。卡片的设计标准可参考[服务卡片](https://developer.huawei.com/consumer/cn/doc/design-guides/system-features-service-widget-0000002087671904)。

## 创新与体验提升

### 交互跟手

双折叠展开态拥有更宽广的显示视野，信息承载量更大，用户可操作范围也更广。为进一步提升双折叠的使用体验，建议适配系统全新交互能力，通过接入智感握姿、跟手弹框和跟手半模态等新特性，让用户操作更快捷、高效。

1. **智感握姿** ：系统提供感知用户当前握持手信息的能力，应用可依据获取的手部信息，自适应调整核心交互组件的显示位置，有效提升用户单手操作便捷性。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/KGoNtNGCS5iVqHHsaJO21g/zh-cn_image_0000002806948578.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8E9423369E46BF7926A89DD67C2CD3D478A4C2CE067C559902B269D28145867 "单击放大")

   通过订阅握持手状态变化感知事件[motion.on('holdingHandChanged')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-awareness-motion#motiononholdinghandchanged-20)，获取到握持手信息后，更改组件的显示位置。
2. **跟手弹框** ：为了减少用户操作路径过长的情况，在折叠态和展开态可通过跟手弹框进行展示，弹出框的弹出位置离手更近，以便用户能够快速操作。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/rXSZ1-_6QPaAiYoD0t641g/zh-cn_image_0000002835388259.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AD3C6C2E1807742665AB4636B3237514A339A55641BEDB688D962F1A16B06E0 "单击放大")

   构建UI布局时，可通过条件表达式判断：当横向断点为sm时，使用普通居中弹框；否则，使用跟手弹框[PopoverDialog](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-dialog#popoverdialog14)，提升大屏设备的操作效率。
3. **跟手半模态** ：在折叠态，半模态窗口通常从屏幕底部弹出；在展开态，可以考虑跟手半模态窗口或者居中半模态窗口显示，具体根据业务需要选择。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/qSEZdwO0SUy-C1kux6YZZg/zh-cn_image_0000002835388247.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=92E66D61644932840783FE0C355A038EDC9BD85D02C8350F039B446FD9C8FB47 "单击放大")

   使用[bindSheet](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-sheet-transition#bindsheet)绑定半模态转场时，设置半模态属性preferType为[SheetType](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-sheet-transition#sheettype11枚举说明).POPUP。设置该属性后，窗口宽度小于600vp的设备将默认显示底部半模态弹窗，其他设备则自动适配为跟手半模态弹窗。

### 悬停态适配

双折叠展开态时可切换至悬停态。悬停态支持设备平稳放置于桌面，实现免手持体验，常用于视频通话、视频播放、拍照、听歌等不需要频繁交互的场景。这种状态下，应用需要对中间折痕区域进行避让，并对上下两个界面进行悬停态布局适配。悬停态的实现方案可参考[折叠屏悬停态](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-folded-hover)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/_agzgObvSzi_uieWqmNsvg/zh-cn_image_0000002806948590.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=1140F22ABB2344041E43C9B32BE3EE043F9E3D5915D27C4F5963CC19C4C1B85C "单击放大")

### 开合适配

开合连续指应用在屏幕形态与窗口状态切换时，保持页面内容连贯，延续任务进度与运行状态。支持用户快速接续切换前的操作，打造流畅的切换体验。例如双折叠设备在折叠态和展开态之间切换时，应用页面内容保持不变、状态无缝接续，保障使用体验不受影响。具体实现方案，可参考[开合连续](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-screen-diff#section16541144511135)章节。

### 悬浮组件

在双折叠设备上，可以借助[HdsTabs](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs)组件的[barFloatingStyle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs#barfloatingstyle)属性实现悬浮导航栏，可适配各类形态切换场景，充分释放屏幕可视区域；通过悬浮材质参数[SystemMaterialParams](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs#systemmaterialparams)配置透明磨砂材质效果，提升界面通透感，适配沉浸式浏览体验。搭配[HdsTabsMiniBar](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs#hdstabsminibar)可扩展迷你标签栏，拓展多维度快捷入口，适配展开态的分区操作，同时保障折叠态和展开态下交互逻辑统一，降低用户切换成本，有效提升操作效率与使用体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/khVE53s7SR6m9GCU8b3JJA/zh-cn_image_0000002835388243.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B823959CDEBE41F89A8BD49658E57DECB1AE99A071DFD82883DD2FE9C4E71BB "单击放大")

### 视频自适应沉浸

双折叠设备可以切换折叠态和展开态，且窗口模式可以转换分屏、悬浮窗，为避免视频播放画面在形态切换时出现拉伸、裁剪、显示比例错乱等问题，可采用自适应沉浸全屏播放方案，精简界面元素、减少视觉干扰，让用户聚焦视频画面，充分利用大屏开阔视野，有效提升观看体验。具体实现方案，可参考[视频适配不同尺寸屏幕](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-screen-diff#section1452572513130)章节。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/0FG9PbhmQpuC-f5v64FjTA/zh-cn_image_0000002806948586.gif?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=30C75BFD1092E42DD04A1F796D6424A5273DADA85A6FBAACF7FF35EB996A5F3F "单击放大")

### 全景多窗

[全景多窗](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/multi-window-intro#全景多窗)旨在帮助用户高效处理多个任务。通过全景多窗，用户可以突破物理屏幕局限，在同一屏幕内并行运行多款应用，实现应用间快捷切换，提升操作效率。双折叠可依托全景多窗能力，充分利用大屏空间优势，最高支持三个窗口同屏并行运行，助力用户一边浏览资讯、一边编辑内容、一边沟通办公，多任务同步处理、互不冲突，实现办公、娱乐、日常操作一站式协同。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/lxHMXpNJThyVE_S9C57ACQ/zh-cn_image_0000002835388263.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=D49E8BE7722E9BD821595A1E75FE3CE65E6B13B3D1D6479EF6FB2A3E27FA3BCB "单击放大")

## 设备常见适配问题

### 截断/留白

**应用启动页面未铺满屏幕或出现异常布局**

问题描述：在双折叠展开态启动应用时，应用的启动页面未铺满整个屏幕，出现白屏区域或者启动页面被截断。

解决方案：应用需要[配置增强启动页](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/launch-page-config#配置增强启动页)，配置后启动页面中的背景、图片和图标等资源能根据窗口大小自适应填充，保证启动页面在不同设备形态上正常显示，配置中各标签的说明可参考[startWindow标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#startwindow标签)。

**如何实现不同折叠状态下的页面布局**

问题描述：应用页面布局在不同折叠状态下适配方式不明确或适配出现异常。

解决方案：推荐使用断点适配页面布局。依据不同断点对应的UX设计规范，分别开发对应的页面布局。通过[window.on('windowSizeChange')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#onwindowsizechange7)监听页面的断点变化，即可实现不同折叠状态下的页面布局适配，详细开发方案参考[断点](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout#section1532120147301)的开发案例。

