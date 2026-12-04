# 输入框获焦时不显示光标

## 问题现象

打开应用，点击搜索，输入框没有光标。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/a0KT0iOPSuS4wXdOVmvlLg/zh-cn_image_0000002658852643.png?HW-CC-KV=V1&HW-CC-Date=20261201T073115Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CB1144F792C51234F8593CED44AE778ABE2EDBD7A6A81CE6BD4FBB16983E22A "点击放大")

## 背景知识

* [TextInput](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-textinput)输入框组件可通过设置[caretColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-textinput#caretcolor)属性改变输入框光标颜色。
* 十六进制颜色表示解析：

  |部分|长度|含义|值示例|说明|
  |:-|:-|:------------|:--|:--------------|
  |0x|前缀|十六进制标识符。|-|声明后续数字是十六进制。|
  |00|2位|透明度（Alpha通道）。|00|00=完全透明，FF=不透明。|
  |33|2位|红色分量（Red）。|33|十六进制值（0-255）。|
  |33|2位|绿色分量（Green）。|33|十六进制值（0-255）。|
  |33|2位|蓝色分量（Blue）。|33|十六进制值（0-255）。|

  完整格式：0x+AARRGGBB（AA=透明度，RR=红色，GG=绿色，BB=蓝色）。
* TextInput组件的默认背景色为#0C000000。

## 问题定位

1. 使用DevEco Testing查看问题组件，该组件为TextInput组件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/5_n0Gn7FSDWzVTmpmKX-Vg/zh-cn_image_0000002628773280.png?HW-CC-KV=V1&HW-CC-Date=20261201T073115Z&HW-CC-Expire=31536000000&HW-CC-Sign=CAF64D05D6D9E18FF303397D33D2A357143FA61BB84ADC9BF1A90B7AA1CA3549 "点击放大")

2. 全局搜索caretColor，排查输入框光标颜色设置。
   * 颜色设置为#0C000000，与搜索框背景色一致。

     ```screen
     @Entry
     @Component
     struct Index {
       build() {
         Column() {
           TextInput({ placeholder: '请输入搜索内容' })
             .fontSize(14)
             .fontWeight(FontWeight.Bold)
             .backgroundColor('#f1f3f5')
             .placeholderFont({
               size: 14,
               weight: 400
             })
             .caretColor('#0C000000')
             .height(40)
             .enableKeyboardOnFocus(true)
             .width('80%')
             .margin({ top: 20 })
         }
         .height('100%')
         .width('100%');
       }
     }
     ```

   * 颜色设置为#00000000，文字颜色完全透明。

     ```screen
     @Entry
     @Component
     struct Index {
       build() {
         Column() {
           TextInput({ placeholder: '请输入搜索内容' })
             .fontSize(14)
             .fontWeight(FontWeight.Bold)
             .backgroundColor('#f1f3f5')
             .placeholderFont({
               size: 14,
               weight: 400
             })
             .caretColor('#00000000')
             .height(40)
             .enableKeyboardOnFocus(true)
             .width('80%')
             .margin({ top: 20 });
         }
         .height('100%')
         .width('100%');
       }
     }
     ```

## 分析结论

光标颜色设置不合理，导致光标不显示。

## 修改建议

合理设置光标颜色，如黑色不透明。

```screen
@Entry
@Component
struct TextInputCaretColor {
  build() {
    Column() {
      TextInput({ placeholder: '请输入搜索内容' })
        .fontSize(14)
        .fontWeight(FontWeight.Bold)
        .backgroundColor('#f1f3f5')
        .placeholderFont({
          size: 14,
          weight: 400
        })
        .caretColor('#000000') // 黑色不透明
        .height(40)
        .enableKeyboardOnFocus(true)
        .width('80%')
        .margin({ top: 20 });
    }
    .height('100%')
    .width('100%');
  }
}
```

效果图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/01_F-g-FTRCvRZo5fVeRWg/zh-cn_image_0000002628613386.png?HW-CC-KV=V1&HW-CC-Date=20261201T073115Z&HW-CC-Expire=31536000000&HW-CC-Sign=3753FE00B7E98D951FD046884CBD1CA9797F34A046D3A0A1FE868DE9601D3580 "点击放大")

