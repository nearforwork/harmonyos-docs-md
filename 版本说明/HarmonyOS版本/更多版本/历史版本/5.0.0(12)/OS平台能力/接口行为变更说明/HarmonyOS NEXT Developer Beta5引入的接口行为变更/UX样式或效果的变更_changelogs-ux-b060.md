# UX样式或效果的变更

## 移动窗口布局模式瀑布流行为变更

**变更原因**

优化[移动窗口布局模式](https://developer.huawei.com/consumer/cn/doc/harmonyos-references-V5/ts-container-waterflow-V5#waterflowlayoutmode12枚举说明)瀑布流使用LazyForEach增删节点时布局方式。

**变更影响**

此变更涉及应用适配。

变更前：在显示范围上方增加节点，显示范围节点会下移；在显示范围上方删除节点，显示范围节点会上移。

变更后：在显示范围上方增删节点，显示范围不变。

下表显示在显示范围上方增加一个节点时变更前后的效果对比：

|增加节点前|变更前：图7显示到原图8的位置|变更后：图8位置不变|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/_XsQRSwdTcCWBP5ZG87zbw/zh-cn_image_0000001990815790.png?HW-CC-KV=V1&HW-CC-Date=20261230T065435Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CFF992C4AEB1AAD5AC61365AC2224B1ACB036DE73C29DEF5F68A9661461E09E)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/1stcAluFSyOTnrQTKkfmKw/zh-cn_image_0000002027415461.png?HW-CC-KV=V1&HW-CC-Date=20261230T065435Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB81DC9DA9D1CC116F64E23DC035A040A6F8162AF58EE97BEDC177EE67B4B45C)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/sA9pHOqyTKaBwr_OSKmb3w/zh-cn_image_0000002027334985.png?HW-CC-KV=V1&HW-CC-Date=20261230T065435Z&HW-CC-Expire=31536000000&HW-CC-Sign=B06CABA183DB4C4DCB67A536007BF49A4EE6D7DDB4B1283675C2A317F99ED649)|

**起始API Level**

12

**变更的接口/组件**

WaterFlow组件布局模式WaterFlowLayoutMode.SLIDING_WINDOW。

**适配指导**

默认行为变更，应注意变更后的行为是否对整体应用逻辑产生影响。

## 滚动类组件默认最大抛划限速变更

**变更原因**

滚动类组件（List、Scroll、Grid、WaterFlow）快速抛划时，划动距离太近，需要优化为快速划动，提升体验。

**变更影响**

此变更涉及应用适配。

变更前：滚动类组件最大抛划限速默认为4200vp/s

变更后：滚动类组件最大抛划限速默认为12000vp/s

下表变更前后快速抛划效果对比：

|变更前|变更后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/RI-UHLDESbOH-YuvMJLQGQ/zh-cn_image_0000001990975554.gif?HW-CC-KV=V1&HW-CC-Date=20261230T065435Z&HW-CC-Expire=31536000000&HW-CC-Sign=22CBB90E9FDCA18173FA8C6E7136F1BD63945A9C0D894591B4AEAE1E5E492070)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/bY20MqD6SA-rgi0oDPSipg/zh-cn_image_0000001990815794.gif?HW-CC-KV=V1&HW-CC-Date=20261230T065435Z&HW-CC-Expire=31536000000&HW-CC-Sign=6421372D5EDB2C20FD01D8813BD27214ACE31BF64C1BBE733D55F1B1A469E5A5)|

**起始API Level**

11

**变更的接口/组件**

滚动类组件[flingSpeedLimit](https://developer.huawei.com/consumer/cn/doc/harmonyos-references-V5/ts-container-scrollable-common-V5#flingspeedlimit11)属性。

**适配指导**

无需适配，如果滚动速度过快导致性能问题，可以使用[flingSpeedLimit](https://developer.huawei.com/consumer/cn/doc/harmonyos-references-V5/ts-container-scrollable-common-V5#flingspeedlimit11)接口设置最大抛划限速。

```ts
@Entry
@Component
struct ListItemExample {
  private arr: number[] = []

  aboutToAppear(): void {
    for (let i = 0; i < 50; i++) {
      this.arr.push(i)
    }
  }

  build() {
    Column() {
      List({ space: 20, initialIndex: 0 }) {
        ForEach(this.arr, (item: number) => {
          ListItem() {
            Text('' + item)
              .width('100%')
              .height(100)
              .fontSize(16)
              .textAlign(TextAlign.Center)
              .borderRadius(10)
              .backgroundColor(0xFFFFFF)
          }
        }, (item: string) => item)
      }.width('90%')
      .flingSpeedLimit(4200) // 设置抛划限速
    }.width('100%').height('100%').backgroundColor(0xDCDCDC).padding({ top: 5 })
  }
}
```

## RichEditor收起键盘后，选中区状态变更

**变更原因**

UX规格变更

**变更影响**

此变更涉及应用适配。

变更前：RichEditor非用户手动点击收起键盘按钮收起键盘时，触发组件失焦，关闭菜单，复位选中区。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/TJ7zFlbOT3ucFipVhol_KA/zh-cn_image_0000002027415465.gif?HW-CC-KV=V1&HW-CC-Date=20261230T065435Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9E092C26CF365E1D3409D35F29272AD8BFB1A64CD7D73C2A37D8B0FD76FC5C5)

变更后：RichEditor非用户手动点击收起键盘按钮收起键盘时，仅小窗模式下触发组件失焦，其他场景不触发组件失焦，不关闭菜单，不复位选中区。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/8i-75Hw8Tb6XHK8XoIY52g/zh-cn_image_0000002027334989.gif?HW-CC-KV=V1&HW-CC-Date=20261230T065435Z&HW-CC-Expire=31536000000&HW-CC-Sign=175CD3C869D687642957A09CE717AB89E87A073C401734AEAC4DE5D82F2CF5B5)

**起始API Level**

10

**变更的接口/组件**

RichEditor组件。

**适配指导**

非用户手动点击收起键盘按钮收起键盘时收起键盘时焦点状态变更，应用无需适配。

## Toast弹窗UX样式变更

**变更原因**

UX规格变更

**变更影响**

此变更涉及应用适配。

* API version 11及之前，Toast弹窗背景色为深黑色、字色为白色，最大高度没有限制，界面语超长没有截断。

* API version 12及之后，Toast弹窗在常规亮色显示风格下toast透明模糊背景、字色黑色，暗色显示风格下透明模糊背景、字色白色。

  Toast的最大高度 =（屏幕高度-信号栏-导航条）*0.65，最大宽度：基于屏幕宽度-2侧margin，根据容器自适应，最大到400vp不再变化。

  界面语超长逐级缩小字号至12fp，超出截断。
* API version 11及之前对比API version 12及之后属性变更如下

|属性名|变更前|变更后|
|:-------------|:-----------------------|:--------------------|
|背景色|bg_color|COMPONENT_ULTRA_THICK|
|圆角|toast_border_radius|corner_radius_level9|
|padding-left|toast_padding_horizontal|padding_level8|
|padding-top|toast_padding_vertical|padding_level4|
|padding-right|toast_padding_horizontal|padding_level8|
|padding-bottom|toast_padding_vertical|padding_level4|
|字体大小|text_font_size|Body_M|
|字体颜色|text_color|font_primary|
|字重|toast_text_font_weight|font_weight_regular|

示例如下：

如下图所示为变更前后效果对比：

|变更前|变更后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/oevNsOBtTQSmbhf9ioRQHg/zh-cn_image_0000001990975558.png?HW-CC-KV=V1&HW-CC-Date=20261230T065435Z&HW-CC-Expire=31536000000&HW-CC-Sign=B00A27689721120C6A7674D0B9320615A2D126AD6E28B637B7122C11286E608B)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/XAwqQEIzQFOIxfwWrksA0A/zh-cn_image_0000001990815798.png?HW-CC-KV=V1&HW-CC-Date=20261230T065435Z&HW-CC-Expire=31536000000&HW-CC-Sign=287310A5E78F92BBDADCFBC6F36D773FD2BC406329867B483C1BE081F97F35E6)|

**API Level**

12

**变更的接口/组件**

promptAction.showToast

**适配指导**

UX默认行为变更，无需适配。可以通过[promptAction中ShowToastOptions接口](https://developer.huawei.com/consumer/cn/doc/harmonyos-references-V5/js-apis-promptaction-V5#showtoastoptions)自定义Toast背景色、字色等。

## 安全控件宽度设定默认行为变更

**变更原因**

若安全控件设定的宽度小于当前属性组合下允许的最小宽度（安全控件完整显示的最小宽度）时，此时安全控件的背托宽度会自适应增大，实际布局宽度会大于所设定宽度，以保证安全控件显示的完整性。Menu等组件集成安全控件后，若安全控件的实际宽度大于父组件的设定宽度，安全控件的按钮信息会被截断，导致安全控件不可用。

**变更影响**

此变更涉及应用适配。

变更前：

若安全控件设定的宽度小于当前属性组合下允许的最小宽度时，此时安全控件背托宽度会自适应增大，实际布局宽度会大于所设定宽度，以保证安全控件显示的完整性。

例如：

在适老化场景，Menu集成保存控件"保存图片"，由于字体的尺寸增大，保存控件的实际布局宽度会大于所设定宽度，可能会出现截断情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/SZbCIL1iQsuVDRqJw6cDeg/zh-cn_image_0000002027415469.png?HW-CC-KV=V1&HW-CC-Date=20261230T065435Z&HW-CC-Expire=31536000000&HW-CC-Sign=9EE773D02A37F09736719C5B23F5D25399FE601C490F8CB90B65E56425F6867E)

变更后：

若安全控件设定的宽度小于当前属性组合下允许的最小宽度时，此时安全控件受限于所设定的宽度信息，包括父组件的宽度约束，实际布局宽度即所设定的宽度，按钮文本信息会自动换行，以保证安全控件显示的完整性。安全控件按钮文本信息换行后，相关布局的高度会增大，如果布局的变化不能满足当前需要，需要对安全控件的高度或宽度值做相应调整。

例如：

变更后，在相同的参数条件下，安全控件完整显示的最小宽度超过所设定的宽度，按钮文本信息会自动换行，控件高度会自适应增大，以保证安全控件显示的完整性。换行后，组件的高度增大，如果布局不满足实际要求，需要根据实际需要对安全控件的宽度和高度做调整。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/Z92f7wRIQQibG1TGw7trsg/zh-cn_image_0000002027334993.png?HW-CC-KV=V1&HW-CC-Date=20261230T065435Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DEA12FF975CA9875CD5AEDC38B80B153CC1EECC7B8164C082A74EADC1F946F4)

**起始API Level**

12

**变更的接口/组件**

@internal/component/ets/location_button.d.ts中 LocationButton接口。

@internal/component/ets/save_button.d.ts中 SaveButton接口。

@internal/component/ets/paste_button.d.ts中 PasteButton接口。

**适配指导**

接口使用的示例代码可参考：

[LocationButton接口指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-references-V5/ts-security-components-locationbutton-V5#接口)

[SaveButton接口指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-references-V5/ts-security-components-savebutton-V5#接口)

[PasteButton接口指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-references-V5/ts-security-components-pastebutton-V5#接口)

