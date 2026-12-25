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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/_XsQRSwdTcCWBP5ZG87zbw/zh-cn_image_0000001990815790.png?HW-CC-KV=V1&HW-CC-Date=20261225T082435Z&HW-CC-Expire=31536000000&HW-CC-Sign=175F11F1CBA8A586D2A2ACFC75BBFBE23C0EE08C17ECE474E73B2A59F5F8158B)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/1stcAluFSyOTnrQTKkfmKw/zh-cn_image_0000002027415461.png?HW-CC-KV=V1&HW-CC-Date=20261225T082435Z&HW-CC-Expire=31536000000&HW-CC-Sign=07D21BA0FE6EDBF508007A7698B7F477B468380D3E930898479AE59D738A0F1C)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/sA9pHOqyTKaBwr_OSKmb3w/zh-cn_image_0000002027334985.png?HW-CC-KV=V1&HW-CC-Date=20261225T082435Z&HW-CC-Expire=31536000000&HW-CC-Sign=85B50352485AD45DEC0A482C65A70FADBCCCE8C49E0FD01B9E94570740B5D7CA)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/RI-UHLDESbOH-YuvMJLQGQ/zh-cn_image_0000001990975554.gif?HW-CC-KV=V1&HW-CC-Date=20261225T082435Z&HW-CC-Expire=31536000000&HW-CC-Sign=7167F9EF2399A1A2404C41452A6B0B2D22CF89C3D83D92D2093C1F8661B498C6)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/bY20MqD6SA-rgi0oDPSipg/zh-cn_image_0000001990815794.gif?HW-CC-KV=V1&HW-CC-Date=20261225T082435Z&HW-CC-Expire=31536000000&HW-CC-Sign=C851B6DE2EF982ECA76E019C0230E14BB5C70686067E62EB07BBD99CAE991FAA)|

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/TJ7zFlbOT3ucFipVhol_KA/zh-cn_image_0000002027415465.gif?HW-CC-KV=V1&HW-CC-Date=20261225T082435Z&HW-CC-Expire=31536000000&HW-CC-Sign=25D1AB3D5EFB5AB35B0DE8A0EAB6F0E8BB57A46303FB9B7FB7B847BB7552FC39)

变更后：RichEditor非用户手动点击收起键盘按钮收起键盘时，仅小窗模式下触发组件失焦，其他场景不触发组件失焦，不关闭菜单，不复位选中区。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/8i-75Hw8Tb6XHK8XoIY52g/zh-cn_image_0000002027334989.gif?HW-CC-KV=V1&HW-CC-Date=20261225T082435Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EC9878269651F556002109E8FFE467C60F615F5BAB122C11B1485C0B16A8B04)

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/oevNsOBtTQSmbhf9ioRQHg/zh-cn_image_0000001990975558.png?HW-CC-KV=V1&HW-CC-Date=20261225T082435Z&HW-CC-Expire=31536000000&HW-CC-Sign=82CE16DC6AD7D3320F4B720BBB040E56C712689F61108E6CD3740472FCA6F537)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/XAwqQEIzQFOIxfwWrksA0A/zh-cn_image_0000001990815798.png?HW-CC-KV=V1&HW-CC-Date=20261225T082435Z&HW-CC-Expire=31536000000&HW-CC-Sign=F09FA603A50BD443C3E30A802B20941DEC6A6EFF6D75AB80111C91A1287F23F7)|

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/SZbCIL1iQsuVDRqJw6cDeg/zh-cn_image_0000002027415469.png?HW-CC-KV=V1&HW-CC-Date=20261225T082435Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB00D88373CD6DF65E32E771F21EDBD0F0752BA96A0826BC9CE39B7D6FC3DB1B)

变更后：

若安全控件设定的宽度小于当前属性组合下允许的最小宽度时，此时安全控件受限于所设定的宽度信息，包括父组件的宽度约束，实际布局宽度即所设定的宽度，按钮文本信息会自动换行，以保证安全控件显示的完整性。安全控件按钮文本信息换行后，相关布局的高度会增大，如果布局的变化不能满足当前需要，需要对安全控件的高度或宽度值做相应调整。

例如：

变更后，在相同的参数条件下，安全控件完整显示的最小宽度超过所设定的宽度，按钮文本信息会自动换行，控件高度会自适应增大，以保证安全控件显示的完整性。换行后，组件的高度增大，如果布局不满足实际要求，需要根据实际需要对安全控件的宽度和高度做调整。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/Z92f7wRIQQibG1TGw7trsg/zh-cn_image_0000002027334993.png?HW-CC-KV=V1&HW-CC-Date=20261225T082435Z&HW-CC-Expire=31536000000&HW-CC-Sign=85A40C8AA5D50BB0F0DDE581492EA48DE6F3386ADF9F63527D2D7BCBF9D2BC1B)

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

