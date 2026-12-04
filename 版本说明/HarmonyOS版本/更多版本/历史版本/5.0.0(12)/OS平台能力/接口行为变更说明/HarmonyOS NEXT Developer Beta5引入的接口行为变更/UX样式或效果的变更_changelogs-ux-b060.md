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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/145P98_1QHSiOJBLVQesrA/zh-cn_image_0000001990815790.png?HW-CC-KV=V1&HW-CC-Date=20261130T094510Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A0BB54B5451C808EED719F74D6F0184578C18C0BEF7CB49CCAB3363ADA5CE7F)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/mh3oWgNpRNGSngXXY7AjgQ/zh-cn_image_0000002027415461.png?HW-CC-KV=V1&HW-CC-Date=20261130T094510Z&HW-CC-Expire=31536000000&HW-CC-Sign=3EB7D53D6190859710A1F92202951B12EE4BA35A3862459E9584CFC5A43606BF)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/FibM5atuQhOkNRaLfLaXrw/zh-cn_image_0000002027334985.png?HW-CC-KV=V1&HW-CC-Date=20261130T094510Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5F3EA1F3AD832BBB28F63326029F9342BF0DCF5FB8AA8762C6CCBC7DF9D4014)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/XKMpoqtDSKOdn0SgVQNyUw/zh-cn_image_0000001990975554.gif?HW-CC-KV=V1&HW-CC-Date=20261130T094510Z&HW-CC-Expire=31536000000&HW-CC-Sign=AADE6AA010F7A7431EA941FEDECCBD93219A3178EF319A49B72E5494F221B819)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/6Aa8WzAfT06WSURqN-w-vA/zh-cn_image_0000001990815794.gif?HW-CC-KV=V1&HW-CC-Date=20261130T094510Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D7B0468D6EDC632A8601B8F60302EF37F455A7074F6CE5D982FAD442754EAC3)|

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/49HqYXltSGaeNAGbgV89Xw/zh-cn_image_0000002027415465.gif?HW-CC-KV=V1&HW-CC-Date=20261130T094510Z&HW-CC-Expire=31536000000&HW-CC-Sign=D74D303A2179818FE06440657F3E355F7DE15F196DF8536E4E665C26F5642B84)

变更后：RichEditor非用户手动点击收起键盘按钮收起键盘时，仅小窗模式下触发组件失焦，其他场景不触发组件失焦，不关闭菜单，不复位选中区。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/EAMhAYzcScOKDfHrEtBkPw/zh-cn_image_0000002027334989.gif?HW-CC-KV=V1&HW-CC-Date=20261130T094510Z&HW-CC-Expire=31536000000&HW-CC-Sign=9753D856AF58BEC417E2367B04A3E26A1ADE9B9692B102F24006427AAEE19884)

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/OxdJ-L1gTdGJmq2cIpc_8A/zh-cn_image_0000001990975558.png?HW-CC-KV=V1&HW-CC-Date=20261130T094510Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF884228D8BAE6ABF7F13F2FD179B9C10AA45CC820811FBFD548695111116234)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/MkH0x87PRRC8qxR6oinsbg/zh-cn_image_0000001990815798.png?HW-CC-KV=V1&HW-CC-Date=20261130T094510Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3862ECBA1B9BB48D689BF92D0B1BC07AADC73D2E6E8108E30EDA0A566A9674F)|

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/7L7bgr2nT2-N4P5m3Vn22w/zh-cn_image_0000002027415469.png?HW-CC-KV=V1&HW-CC-Date=20261130T094510Z&HW-CC-Expire=31536000000&HW-CC-Sign=04A430550247F692FA3F6CD54D4C6A42BA8B244C3E91FE54B0389D1112599E20)

变更后：

若安全控件设定的宽度小于当前属性组合下允许的最小宽度时，此时安全控件受限于所设定的宽度信息，包括父组件的宽度约束，实际布局宽度即所设定的宽度，按钮文本信息会自动换行，以保证安全控件显示的完整性。安全控件按钮文本信息换行后，相关布局的高度会增大，如果布局的变化不能满足当前需要，需要对安全控件的高度或宽度值做相应调整。

例如：

变更后，在相同的参数条件下，安全控件完整显示的最小宽度超过所设定的宽度，按钮文本信息会自动换行，控件高度会自适应增大，以保证安全控件显示的完整性。换行后，组件的高度增大，如果布局不满足实际要求，需要根据实际需要对安全控件的宽度和高度做调整。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/4XGkq3m2RVSjVES3XaWUJg/zh-cn_image_0000002027334993.png?HW-CC-KV=V1&HW-CC-Date=20261130T094510Z&HW-CC-Expire=31536000000&HW-CC-Sign=91A5869A21D08F06FB058FCC75913E696EEA22CF6228962BA6679280B916D63F)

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

