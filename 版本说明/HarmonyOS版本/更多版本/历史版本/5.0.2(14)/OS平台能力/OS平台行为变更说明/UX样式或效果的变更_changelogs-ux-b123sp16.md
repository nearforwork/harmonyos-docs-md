# UX样式或效果的变更

## borderImage的outset属性按照实际的延伸距离来绘制边框向外扩展的效果

**变更原因**

borderImage中的边框外延距离（outset属性）在无需绘制的区域不会被绘制，这与预期行为不符。

**变更影响**
> 说明
>
> 此变更已做版本隔离，变更仅在应用的targetSdkVersion设置为大于等于5.0.2(14)时生效。

变更前：borderImage中的边框外延距离（outset属性）在无需绘制的区域不会被绘制。

变更后：borderImage中的边框外延距离（outset属性）按照实际延伸距离进行绘制。

**起始API Level**

9

**变更的接口/组件**

[borderImage](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-border-image#borderimage)中的outset属性。

**适配指导**

默认效果变更，应注意变更后的默认效果是否符合开发者预期，如不符合则应自定义修改效果控制变量以达到预期。

## Canvas使用toDataURL接口生成图片，对于带有透明度的图片，创建为"image/png"或"image/webp"格式时，其效果可能会发生变更

**变更原因**

变更前效果未达到预期。

**变更影响**
> 说明
>
> 此变更已做版本隔离，变更仅在应用的targetSdkVersion设置为大于等于5.0.2(14)时生效。

变更前：Canvas使用toDataURL接口生成图片，对于带有透明度的图片，创建为"image/png"或"image/webp"格式时，带透明度部分会与黑色背景混合，效果与原图有色差。

变更后：Canvas使用toDataURL接口生成图片，对于带有透明度的图片，创建为"image/png"或"image/webp"格式时，变更为与原图一致。

|变更前|变更后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/w5tmjaC8QISBIlosDGDXdQ/zh-cn_image_0000002300332856.png?HW-CC-KV=V1&HW-CC-Date=20261222T091037Z&HW-CC-Expire=31536000000&HW-CC-Sign=96D8BDDBBE4E813B404F627A50361C1F158174971F75CF1BD81F0EBDC1592A96)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/Ynse65oVTz-sR3Xxkzp2Dw/zh-cn_image_0000002334332005.png?HW-CC-KV=V1&HW-CC-Date=20261222T091037Z&HW-CC-Expire=31536000000&HW-CC-Sign=E88AC88761106DA5F1EEDD73A5B8CC88AC1F9B1E951820916253F92102BEE6D6)|

**起始API Level**

8

**变更的接口/组件**

Canvas组件的toDataURL接口。

**适配指导**

默认效果变更，但开发者需审视此变更是否对自身相关业务代码逻辑产生影响，若有影响需根据自身业务代码进行对应适配。示例代码详情请看[toDataURL接口示例](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-canvasrenderingcontext2d#todataurl)。

## bindSheet半模态面板视觉样式增加

**变更原因**

增强视觉效果。

**变更影响**
> 说明
>
> 此变更已做版本隔离，变更仅在应用的targetSdkVersion设置为大于等于5.0.2(14)时生效。

设备宽度在600-840vp间时，SheetOptions中的preferType设置为SheetType.POPUP，原先显示居中弹窗样式，现在显示跟手弹窗样式。

API version 14及以后，设备宽度在600-840vp间时，默认显示居中弹窗样式，增加跟手弹窗样式。

变更前：设备宽度在600-840vp间时，SheetOptions中的preferType设置为SheetType.POPUP，实际显示居中弹窗样式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/yDxhLu0qQPaz5ZO1KW4gUw/zh-cn_image_0000002334372189.png?HW-CC-KV=V1&HW-CC-Date=20261222T091037Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F7727041AB77D74F46C92699314E7FE2CF6FE022F270548512D127F8B117266)

变更后：设备宽度在600-840vp间时，SheetOptions中的preferType设置为SheetType.POPUP，实际显示跟手弹窗样式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/hcEBNlUCRZWQis8hSFaKpw/zh-cn_image_0000002334332009.png?HW-CC-KV=V1&HW-CC-Date=20261222T091037Z&HW-CC-Expire=31536000000&HW-CC-Sign=C49188F84F239DE6B778906DD616171B0FBE4675605219CE46B9261F927F8AF0)

**起始API Level**

11

**变更的接口/组件**

bindSheet半模态面板。

**适配指导**

设备宽度在600-840vp间时，如需显示跟手弹窗样式，则SheetOptions中的preferType设置为SheetType.POPUP；如需显示底部弹窗样式，则preferType设置为SheetType.BOTTOM；如需显示居中弹窗样式，则preferType设置为SheetType.CENTER或者不设置。

## bindSheet半模态面板标题与关闭按钮布局变更

**变更原因**

增强视觉效果。

**变更影响**
> 说明
>
> 此变更已做版本隔离，变更仅在应用的targetSdkVersion设置为大于等于5.0.2(14)时生效。

API version 14及以后，关闭按钮不显示时，关闭按钮区域放开限制给标题栏区域布局。

变更前：关闭按钮不显示时，关闭按钮区域未放开限制给标题栏区域布局。

变更后：关闭按钮不显示时，关闭按钮区域放开限制给标题栏区域布局。

|变更前|变更后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/QKV7nma0QaKf_aXp3yuNAA/zh-cn_image_0000002300332860.png?HW-CC-KV=V1&HW-CC-Date=20261222T091037Z&HW-CC-Expire=31536000000&HW-CC-Sign=81499235FB2B7643E1E4CBEFB7F4D7AB2CAD97CCD12BA87AA937058AF2CF5743)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/T4LG3hWhT4-wBdiAQ-ItEQ/zh-cn_image_0000002300492540.png?HW-CC-KV=V1&HW-CC-Date=20261222T091037Z&HW-CC-Expire=31536000000&HW-CC-Sign=15AAB797D9FC00B40346BB1EDA3FDCB07E710E22356649C03D4E27C860764565)|

**起始API Level**

11

**变更的接口/组件**

showClose

