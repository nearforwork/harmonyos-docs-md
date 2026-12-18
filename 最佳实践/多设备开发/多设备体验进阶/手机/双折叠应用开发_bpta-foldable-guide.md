# 双折叠应用开发

相对于直板机，双折叠有以下明显特点：

* 设备屏幕尺寸可变，具有不同大小和形态的UX界面。

* 具有特殊的折叠状态和交互事件。包含三种状态：折叠态，展开态和悬停态。

  * 展开态：双折叠完全展开后的形态。有更大的屏幕尺寸，可充分显示应用内容。
  * 折叠态：双折叠折叠后的形态。折叠后屏幕尺寸变小。
  * 悬停态：双折叠处于完全展开和折叠的中间状态，可平稳放置。
* 不同折叠状态下，相机的可用状态和位置会发生变化。

双折叠目前主要的产品有Mate X系列，示意图如下：

|产品名称|示意图|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|Mate X系列|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/0LxiXEVCSi2luiDIfj3Wqw/zh-cn_image_0000002838651031.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=863DC908D4AAB011ECA7825F2665782B5DEE8B77D9489952D70521E76E3BE8F6)|

> 说明
>
> 本文聚焦于双折叠应用的体验提升开发指导。如需多设备开发的基础通用能力指导，请参考"[一次开发，多端部署概览](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-overview)"系列文章。

## 产品硬件说明

本章以Mate X5产品为例，介绍双折叠的屏幕方向、屏幕尺寸以及相机硬件参数等信息。

### 屏幕规格信息

**折叠态屏幕规格信息**

|屏幕旋转角度(rotation)|0(0度)|1(90度)|2(180度)|3(270度)|
|:-------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|折叠态示意图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/VNHd3z-DSRic9-c1xksxjw/zh-cn_image_0000002838771043.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD9E6013D56F7F11E30CB0C5CA652CFF192C8D249B63F6D121B67AB1F5A95F73)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/dzr8bh9_TS-tm8J5qr4e6w/zh-cn_image_0000002810651114.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CF45ED416225A9711235C0F22008A90020610B4B0CC37890F62FA0526812373)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/JDwkTinkRbumy3g4yWWfAQ/zh-cn_image_0000002810491112.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB21438C861DB0414B50E3CD403CB48511384D2F12C89AE1F37E3EE1BAF9AB12)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/Uh6VfzkZQ-SVTsSRFNlwRg/zh-cn_image_0000002838651033.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6B90D437E69A991090F968EC42F744798F5A376EDFAA4F68406B0B0ECD5FD7D)|
|屏幕方向([Orientation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#orientation10))|竖屏PORTRAIT|横屏LANDSCAPE|反向竖屏PORTRAIT_INVERTED|反向横屏LANDSCAPE_INVERTED|
|屏幕ID|0|0|0|0|
|分辨率(vp)(向下取整)|345*801|801*345|345*801|801*345|
|分辨率(px **)(宽*高**)|1080*2504|2504*1080|1080*2504|2504*1080|
|横纵断点|横向断点sm，纵向断点lg|横向断点md，纵向断点sm|横向断点sm，纵向断点lg|横向断点md，纵向断点sm|

**展开态屏幕规格信息**

|屏幕旋转角度(rotation)|0(0度)|1(90度)|2(180度)|3(270度)|
|:-------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|展开态示意图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/I5wk2ydpSHyWU6D3NiaMbw/zh-cn_image_0000002838771045.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=1337CF4E753AAF6F0E7C58085EF78F95286403E53A8C4CF10270144CBE060CAF)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/Wy8MjPKmQNODjC2y4I87UQ/zh-cn_image_0000002810651116.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8438BF29773720B260933722FA321B574DD46427E820DD7AA647965BB3752A2)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/hIVRgwmBSXKhlLqVj2mM6w/zh-cn_image_0000002810491114.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8E37926D4CAE8495921356BE00F9063BC4D5565D18B9BF1133CB7DDB07FF735)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/NlUqcvkvRfCVZmZ7A6FTZA/zh-cn_image_0000002838651035.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4CB7AFAC48833A29066A5E77442D1112613BC557E01BD224AB2B8D84C799A99)|
|屏幕方向([Orientation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#orientation10))|竖屏PORTRAIT|横屏LANDSCAPE|反向竖屏PORTRAIT_INVERTED|反向横屏LANDSCAPE_INVERTED|
|屏幕ID|0|0|0|0|
|分辨率(vp)(向下取整)|711*798|798*711|711*798|798*711|
|分辨率(px)(宽*高)|2224*2496|2496*2224|2224*2496|2496*2224|
|横纵断点|横向断点md，纵向断点md|横向断点md，纵向断点md|横向断点md，纵向断点md|横向断点md，纵向断点md|

> 说明
>
> * 上述双折叠屏幕尺寸参数以Mate X5产品为例展示属性，其它双折叠产品可通过[@ohos.display (屏幕属性)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display)的[display.getDefaultDisplaySync()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#displaygetdefaultdisplaysync9)方法获取设备屏幕分辨率(px)，再调用[px2vp()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-uicontext-uicontext#px2vp12)接口转换为vp值。
>
> * 悬停态在不同旋转角度下的硬件参数和展开态一致，适配悬停态可参考[折叠屏悬停态](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-folded-hover)。
>
> * 设备屏幕和窗口方向详细信息可参考[窗口方向](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-direction)。

### 相机硬件信息

双折叠有默认的[相机镜头安装角度](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-rotation-term#相机镜头安装角度)，在使用时需要考虑镜头角度和设备的旋转角度，具体定义可参考[预览旋转角度](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-rotation-term#预览旋转角度)。双折叠相机前置和后置镜头角度以及需要设置的预览流旋转角度如下，折叠态和展开态下的相机参数一致。

**折叠态相机硬件信息**

|屏幕旋转角度(rotation)|0(0度)|1(90度)|2(180度)|3(270度)|
|:---------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|折叠态示意图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/af3TxqhrSP-6uTCD1ieimA/zh-cn_image_0000002838771047.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DB2BCAE89F05B6F3A628DF1A36462E66513863B45BE2A0B4B4281EEFF2D9B6B)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/EBYKw40cSsaI4LPKOVqQ-w/zh-cn_image_0000002810651118.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=00450F04F4533FDCCEAE120B886408C5C2CDDD1B874E703971E9BF38D621347C)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/9W6l6xJtSayjCA1RuU-H7w/zh-cn_image_0000002810491116.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=47BFBBA893406768EA2167317FEF565F234ECD1A628BBBA29733914908336501)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/MRYI3BxuQL6HbwZAKkxKaA/zh-cn_image_0000002838651039.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=984B651E77202623A03B2922BDB189CB643B86E6D993603BAC9C045096B58A08)|
|后置相机镜头角度|90度|90度|90度|90度|
|后置相机拍摄预览流旋转角度|90度|180度|270度|0度|
|前置相机镜头角度|270度|270度|270度|270度|
|前置相机拍摄预览流旋转角度|270度|0度|90度|180度|

**展开态相机硬件信息**

|屏幕旋转角度(rotation)|0(0度)|1(90度)|2(180度)|3(270度)|
|:---------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|展开态示意图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/k_FxQorGS2iqTl6g99SQag/zh-cn_image_0000002838771049.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=E91F12A5E7F5D81E4AEE39F35BEC1C4761796A445207B2BB899153E42A130090)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/hO0tVOv8QV6ccU7Gio6KgQ/zh-cn_image_0000002810651120.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=F172B1CC7E232B9FF3E0D371F0C9B970B4ADB56D64F60637823A0684E216B5C0)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/5eZrPNh9R7G8GC_fTzV_fg/zh-cn_image_0000002810491118.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=76843CCB520AEB4E3B4CDEA3BEF08A0BA42CD2218061AFFB50D8E99B0645A163)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/_cJipJzwS8unyWViHmi4Zg/zh-cn_image_0000002838651041.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=42349A8B6182B8635F032BBB5223303AC864BC7B2B068FB4FD0B9C41B7196A6A)|
|后置相机镜头角度|90度|90度|90度|90度|
|后置相机拍摄预览流旋转角度|90度|180度|270度|0度|
|前置相机镜头角度|270度|270度|270度|270度|
|前置相机拍摄预览流旋转角度|270度|0度|90度|180度|

> 说明
>
> * 双折叠后置相机安装角度为90°，前置相机安装角度为270°，和折叠状态无关。可通过[CameraDevice()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-i#cameradevice)接口获取相机安装角度cameraOrientation。
>
> * 更多相机硬件差异和开发详情可参考[相机硬件差异](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-camera)。

### 设备折叠能力

双折叠具备独特的折叠功能，在不同折叠状态下展现出不同的特性。

通过[display.isFoldable()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#displayisfoldable10)接口可判断设备是否支持折叠，若支持则返回true，否则返回false。通过[display.getFoldStatus()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#displaygetfoldstatus10)接口可获取折叠设备当前的折叠状态，返回结果可参考[FoldStatus](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#foldstatus10)。下表以Mate X5产品为例，展示了双折叠的折叠状态和属性。

| |折叠态|悬停态|展开态|
|:-------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**示意图**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/UDoOdXffSEy7Mk6RZVIg1w/zh-cn_image_0000002838771051.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EBDEC41228BB350DC49EDE2243307C26572C8DE760FEE2BA1CF3B079B915EB2)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/YPIJumfuTgOlTGEYxAlHVg/zh-cn_image_0000002810651122.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2C33F6AA23FFE2C92290461DA19FEC72DE0181764321041F55209D12E8FE104)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/a-5R7XHOSiWcaNggIzn-cA/zh-cn_image_0000002810491120.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=834BA38005B63DF6E314BBF0D2B31C4DAD59B925242A51D36B4B56C7592288CA)|
|**isFoldable**|true|true|true|
|**FoldStatus**|FOLD_STATUS_FOLDED|FOLD_STATUS_HALF_FOLDED|FOLD_STATUS_EXPANDED|

### 小折叠硬件说明

**概述**

相对于直板机，小折叠有以下特点：

* 具有特殊的折叠状态和交互事件。包含三种状态：折叠态，展开态和悬停态。
  * 展开态：小折叠完全展开后的形态。形态为直板机。
  * 折叠态：小折叠折叠后的形态。折叠后屏幕尺寸很小，有一定的交互空间。
  * 悬停态：小折叠处于完全展开和折叠的中间状态，可平稳放置。

小折叠目前共有两款产品，Pocket系列和Nova Flip系列，示意图如下：

|产品名称|示意图|
|:----------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|Pocket系列|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/6jLNpRmPTwuGYKKD9lFztg/zh-cn_image_0000002838651043.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE359464225E3F50CCEAC5501F89E6D5233551C458F9E101F3EE83783F60596F)|
|Nova Flip系列|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/UbboEi9zSEyI8bhOOvemSg/zh-cn_image_0000002838771053.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=EEAD432678374FC73E15B0F7805DC86948505536956BC60FA7D74FABC098105D)|

**设备折叠能力**

通过[display.isFoldable()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#displayisfoldable10)接口可判断设备是否支持折叠，若支持则返回true，否则返回false。通过[display.getFoldStatus()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#displaygetfoldstatus10)接口可获取折叠设备当前的折叠状态，返回结果可参考[FoldStatus](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#foldstatus10)。下表以Pocket系列产品为例，展示了小折叠的折叠状态和属性。

| |折叠态|悬停态|展开态|
|:-------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**示意图**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/bOMW7pNSTaG8fm_Mdl3sdg/zh-cn_image_0000002810651124.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=791E2ADEA94DE75BDBFFF8D71ECB9711572318F86AFB2253FA65E06EBD4C1405)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/ZcCRz8u3Rs6c8Sq2Je2pOQ/zh-cn_image_0000002810491122.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB718311418AE9A218D667D8FC4F009CEDC5AD77231E2020775D3777320463A8)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/WUPH7yvGSGCcyT8czoMpsA/zh-cn_image_0000002838651045.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB52161D767BE7B3BBDD238C4FE5AEE4F1BB028AAB076F795A743E87F17E99F9)|
|**isFoldable**|false|false|false|
|**FoldStatus**|FOLD_STATUS_FOLDED|FOLD_STATUS_HALF_FOLDED|FOLD_STATUS_EXPANDED|

> 说明
>
> 小折叠折叠态外屏屏幕较小，外屏的开发与ArKTS卡片开发一致，实现可参考[ArkTS卡片开发（推荐）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-ui)，需要注意将form_config.json配置文件中的supportShapes字段设置为"circle"。卡片的设计标准可参考[服务卡片](https://developer.huawei.com/consumer/cn/doc/design-guides/system-features-service-widget-0000002087671904)。

## 创新与体验提升

### 交互跟手

双折叠展开态拥有更宽广的显示视野，信息承载量更大，用户可操作范围也更广。为进一步提升双折叠的使用体验，建议适配系统全新交互能力，通过接入智感握姿、跟手弹框和跟手半模态等新特性，让用户操作更快捷、高效。

1. **智感握姿**：系统提供感知用户当前握持手信息的能力，应用可依据获取的手部信息，自适应调整核心交互组件的显示位置，有效提升用户单手操作便捷性。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/qhuTLRMtR-2NKN31xcMrBw/zh-cn_image_0000002838771055.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=2705EA36F02BF84EB129506BF5C87D8A6E030BB94B4C83E80FD05E3F25414E82)

   通过订阅握持手状态变化感知事件[motion.on('holdingHandChanged')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-awareness-motion#motiononholdinghandchanged-20)，获取到握持手信息后，更改组件的显示位置。
2. **跟手弹框**：为了减少用户操作路径过长的情况，在折叠态和展开态可通过跟手弹框进行展示，弹出框的弹出位置离手更近，以便用户能够快速操作。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/NTTTf-wsTkyYyXbsZoIvhw/zh-cn_image_0000002810651126.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B3AA14E2674D1399F22E9AEA9D21236DD45D917C90A08CD6E3FA4F1C92DE426)

   构建UI布局时，可通过条件表达式判断：当横向断点为sm时，使用普通居中弹框；否则，使用跟手弹框[PopoverDialog](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-dialog#popoverdialog14)，提升大屏设备的操作效率。
3. **跟手半模态**：在折叠态，半模态窗口通常从屏幕底部弹出；在展开态，可以考虑跟手半模态窗口或者居中半模态窗口显示，具体根据业务需要选择。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/Ja5hryf9QuytkzPNsMLfIw/zh-cn_image_0000002810491124.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=60E48DB661B55DF41BA155E1F8DD31738597284C4E0AEFFFF9EE732101982CD4)

   使用[bindSheet](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-sheet-transition#bindsheet)绑定半模态转场时，设置半模态属性preferType为[SheetType枚举说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-sheet-transition#sheettype11枚举说明).POPUP。设置该属性后，窗口宽度小于600vp的设备将默认显示底部弹窗，其他设备则自动适配为跟手半模态弹窗。

### 悬停态适配

双折叠展开态时可切换至悬停态。悬停态支持设备平稳放置于桌面，实现免手持体验，常用于视频通话、视频播放、拍照、听歌等不需要频繁交互的场景。这种状态下，应用需要对中间折痕区域进行避让，并对上下两个界面进行悬停态布局适配。悬停态的实现方案可参考[折叠屏悬停态](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-folded-hover)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/bhMcjDouTbugE8XzQWdNCw/zh-cn_image_0000002838651047.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=35DCF9391A473F91255B55ACA6F88813E5BBAA95E5753AD71850345D1088C3D1)

### 开合适配

开合连续指应用在屏幕形态与窗口状态切换时，保持页面内容连贯，延续任务进度与运行状态。支持用户快速接续切换前的操作，打造流畅的切换体验。例如双折叠设备在折叠态和展开态之间切换时，应用页面内容保持不变、状态无缝接续，保障使用体验不受影响。具体实现方案，可参考[开合连续](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-screen-diff#section16541144511135)章节。

### 悬浮组件

在双折叠设备上，可以借助[HdsTabs (底部页签)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs)组件的[barFloatingStyle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs#barfloatingstyle)属性实现悬浮导航栏，可适配各类形态切换场景，充分释放屏幕可视区域；通过悬浮材质参数[SystemMaterialParams](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs#systemmaterialparams)配置透明磨砂材质效果，提升界面通透感，适配沉浸式浏览体验。搭配[HdsTabsMiniBar](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs#hdstabsminibar)可扩展迷你标签栏，拓展多维度快捷入口，适配展开态的分区操作，同时保障折叠态和展开态下交互逻辑统一，降低用户切换成本，有效提升操作效率与使用体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/c3TPnteoR3aoG5OVVYQkGg/zh-cn_image_0000002838771057.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC555E8839C33E7E611E17D62E75E83BD5C9C62DFEF87C97A3779C7A001AA774)

### 视频自适应沉浸

双折叠设备可以切换折叠态和展开态，且窗口模式可以转换分屏、悬浮窗，为避免视频播放画面在形态切换时出现拉伸、裁剪、显示比例错乱等问题，可采用自适应沉浸全屏播放方案，精简界面元素、减少视觉干扰，让用户聚焦视频画面，充分利用大屏开阔视野，有效提升观看体验。具体实现方案，可参考[视频适配不同尺寸屏幕](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-screen-diff#section1452572513130)章节。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/9mlDIze4Ta2TQz5hZaVVPg/zh-cn_image_0000002810651128.gif?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCD87907D739643530E669AFFCF42AE6F1B6D1623C059E0C4676192E4E58875C)

### 全景多窗

[全景多窗](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/multi-window-intro#全景多窗)旨在帮助用户高效处理多个任务。通过全景多窗，用户可以突破物理屏幕局限，在同一屏幕内并行运行多款应用，实现应用间快捷切换，提升操作效率。双折叠可依托全景多窗能力，充分利用大屏空间优势，最高支持三个窗口同屏并行运行，助力用户一边浏览资讯、一边编辑内容、一边沟通办公，多任务同步处理、互不冲突，实现办公、娱乐、日常操作一站式协同。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/Ljg7skrHTl-ljaZf8VVeGQ/zh-cn_image_0000002810491126.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA1EE32C1CEF3C72FBDB696ECAEAC30F75AEAF3BB2F57E25EAE46C4E841674DA)

## 设备常见适配问题

### 截断/留白

**应用启动页面未铺满屏幕或出现异常布局**

问题描述：在双折叠展开态启动应用时，应用的启动页面未铺满整个屏幕，出现白屏区域或者启动页面被截断。

解决方案：应用需要[配置增强启动页](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/launch-page-config#配置增强启动页)，配置后启动页面中的背景、图片和图标等资源能根据窗口大小自适应填充，保证启动页面在不同设备形态上正常显示，配置中各标签的说明可参考[startWindow标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#startwindow标签)。

**如何实现不同折叠状态下的页面布局**

问题描述：应用页面布局在不同折叠状态下适配方式不明确或适配出现异常。

解决方案：推荐使用断点适配页面布局。依据不同断点对应的UX设计规范，分别开发对应的页面布局。通过[on('windowSizeChange')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#onwindowsizechange7)监听页面的断点变化，即可实现不同折叠状态下的页面布局适配，详细开发方案参考[断点](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout#section1532120147301)的开发案例。

