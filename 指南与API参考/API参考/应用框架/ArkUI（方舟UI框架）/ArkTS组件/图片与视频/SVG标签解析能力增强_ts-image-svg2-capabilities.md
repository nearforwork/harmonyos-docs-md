# SVG标签解析能力增强

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

从API version 21开始，当Image组件的[supportSvg2](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-image#supportsvg221)属性设置为true时，将启用SVG标签解析能力增强功能，该增强功能主要包含SVG1.1规范中的以下功能。

* 易用性提升：SVG图源颜色默认解析格式从#ARGB变更为符合SVG标准规范的#RGBA；引用的URL类型进行严格校验；Image组件的[colorFilter](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-image#colorfilter9)属性对整个SVG图源生效；Image组件的[fillColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-image#fillcolor20)属性不对SVG图源中fill = 'none'的元素填充颜色。

* 仿射变换能力扩展：支持变换全局中心点可配置；支持rotate旋转的局部中心点；支持矩阵(matrix)转换方式；支持非法值的校验；裁剪路径内支持仿射变换操作；组合场景支持仿射变换操作。

* 解析能力扩展：[viewBox](#viewbox属性支持对齐和缩放规则可配置)属性支持对齐和缩放规则的自定义配置；支持裁剪路径单元的解析；支持渐变单元的解析；支持遮罩单元和遮罩内容单元的解析；支持图案单元和图案内容单元的解析；支持滤镜单元和原语单元解析。

* 显示效果扩展：分组标签g元素中透明度opacity对整个分组下的多层子元素生效；增强g标签内clip-path裁剪路径规则的处理；pattern增强平铺效果和偏移值处理；线性渐变和径向渐变增强平移和缩放效果；mask和filter的参数异常时默认效果变更。

## SVG标签解析能力增强对SVG图源标签和属性的影响

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

启用增强的解析处理能力后，影响的SVG元素和属性说明如下：

|元素|属性|说明|
|:-------------|:------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|clipPath|clipPathUnits|clipPathUnits裁剪路径单元，指定裁剪路径的坐标系统基准。 clipPathUnits属性可取值： userSpaceOnUse（基于绝对坐标系）、objectBoundingBox（被应用元素的边框作为基准的坐标系）。|
|filter|filterUnits primitiveUnits x y width height|filterUnits滤镜单元，定义滤镜效果（如模糊、阴影）的坐标和尺寸基准。 primitiveUnits滤镜原语单元，定义滤镜内元素效果的坐标和尺寸基准。 filterUnits和primitiveUnits两个属性均可取值： userSpaceOnUse（基于绝对坐标系）、objectBoundingBox（被应用元素的边框作为基准的坐标系）。 x：滤镜区域x轴偏移分量，默认值：-10% y：滤镜区域y轴偏移分量，默认值：-10% width：滤镜区域宽，默认值：120% height：滤镜区域高，默认值：120%|
|mask|maskUnits maskContentUnits x y width height|maskUnits遮罩单元，指定遮罩的坐标系统参考基准。 maskContentUnits遮罩内容单元，指定遮罩内元素的坐标系统参考基准。 maskUnits和maskContentUnits两个属性均可取值： userSpaceOnUse（基于绝对坐标系）、objectBoundingBox（被应用元素的边框作为基准的坐标系）。 x：遮罩区域x轴偏移分量，默认值：-10% y：遮罩区域y轴偏移分量，默认值：-10% width：遮罩区域宽，默认值：120% height：遮罩区域高，默认值：120%|
|radialGradient|gradientUnits|gradientUnits渐变单元，决定渐变（线性/径向）的坐标参考系。 gradientUnits属性可取值： userSpaceOnUse（基于绝对坐标系）、objectBoundingBox（被应用元素的边框作为基准的坐标系）。|
|linearGradient|gradientUnits|gradientUnits渐变单元，决定渐变（线性/径向）的坐标参考系。 gradientUnits属性可取值： userSpaceOnUse（基于绝对坐标系）、objectBoundingBox（被应用元素的边框作为基准的坐标系）。|
|pattern|patternUnits patternContentUnits|patternUnits图案单元，指定图案整体（<pattern>）的坐标系统参考基准。 patternContentUnits图案内容单元，指定图案内部元素的坐标系统参考基准。 patternUnits和patternContentUnits两个属性均可取值： userSpaceOnUse（基于绝对坐标系）、objectBoundingBox（被应用元素的边框作为基准的坐标系）。|
|g|opacity clip-path|opacity透明度：对整个分组下的多层子元素生效，取值范围[0,1]，0表示完全透明，1表示完全不透明。超出范围时自动钳制到边界值。 clip-path裁剪路径：对整个分组下的多层子元素生效。|
|通用|transform|用于对SVG元素进行2D变换（如平移、旋转、缩放、倾斜等）。 translate(x, y)‌：沿X/Y轴平移元素。 ‌ rotate(angle, [cx], [cy])‌：旋转元素（可选参数指定旋转中心）。angle参数单位为deg（度）。 ‌scale(sx, [sy])‌：缩放元素（单参数时X/Y轴等比缩放）。 ‌skewX(angle)/skewY(angle)‌：沿X/Y轴倾斜元素。 ‌ matrix(a, b, c, d, e, f)‌：通过矩阵定义复杂变换。|
|通用|transform-origin|用于定义变换的基准点。需和[transform](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-transformation#transform)属性配合使用。 当配置transform-origin时，按照全局中心点（transform-origin）属性指定的坐标偏移(x,y)作为变换中心点进行仿射变换。|

## SVG易用性提升

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

SVG图源颜色默认解析格式从#ARGB变更为符合SVG标准规范的#RGBA；引用国际化资源标识（IRI）类型严格校验；调整Image组件的[colorFilter](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-image#colorfilter9)属性生效范围；调整Image组件的[fillColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-image#fillcolor20)属性生效范围。

### 颜色解析格式变更

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

当Image组件的SVG图源使用十六进制格式的颜色时，颜色默认解析格式从#ARGB变更为符合SVG标准规范的#RGBA，涉及的SVG属性包括fill、stroke、stopColor、stop-color。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置[objectFit](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-multimedia-movingphotoview#objectfit)参数。

SVG图源属性设置8位十六进制格式的颜色时，示例图源和效果如下：

```xml
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
        <rect x="10" y="10" width="180" height="80" fill="#ff000030" />
</svg>
```

|提升前|提升后|
|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|系统会把8位的十六进制颜色当#ARGB格式解析并显示。 例如fill="#ff000030"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/bExAKcbRQxSYkRG4tcJRgQ/zh-cn_image_0000002843779865.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=61DF564A4695C90BC8ED1A13D65CFF6CFAC47C8B6E2A08D91D9B4399D181CD42)|系统会把8位的十六进制颜色当#RGBA格式解析并显示。 例如fill="#ff000030"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/N1wranSkSSGWkpU9HKGzqQ/zh-cn_image_0000002815740074.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA21E7FFCA15175E45414EAA41B040A5DCD925BF28CF43EBCA9C664741F5C103)|

SVG图源属性设置7位十六进制格式的颜色时，示例图源和效果如下：

```xml
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
        <rect x="10" y="10" width="180" height="80" fill="#BB88990" />
</svg>
```

|提升前|提升后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|系统会把7位的十六进制颜色当#ARGB格式解析并显示。 例如fill="#BB88990"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/qhSyYg68QIy447XYh8qj5g/zh-cn_image_0000002815580104.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D2944D53767E8DFF4C434C463457B4CB57B2751500E06EA7FDE687FC2BACA29)|系统会把7位十六进制颜色解析成默认黑色并显示。 例如fill="#BB88990"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/S1K3nnCSRtmfmgoxdo8S3A/zh-cn_image_0000002843859847.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=00E39ADDEB60F787A23B542F48E177C38913DD192973B211A6C96C933B83771E)|

SVG图源属性设置4位十六进制格式的颜色时，示例图源和效果如下：

```xml
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
        <rect x="10" y="10" width="180" height="80" fill="#0000" />
</svg>
```

|提升前|提升后|
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|系统会把4位的十六进制颜色当#ARGB格式解析并显示。 例如fill="#0000"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/W7Ef43C4RB2VFaiLJ9G12A/zh-cn_image_0000002843779867.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=52359785641F7E4A9FBBD9E2FE2EECE0E2B7918D7D4B4973BF0FE617DD74C536)|系统会把4位的十六进制颜色当#RGBA解析并显示。 例如fill="#0000"的矩形显示效果（全透明）。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/VEorjjSpSQ-zZTCianbo-w/zh-cn_image_0000002815740076.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB6486DA697C78AB36BCDAA130C5E55025C3637790B9422ABED9AF9F465C0BE3)|

### 引用国际化资源标识（IRI）类型严格校验

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

严格校验filter滤镜/clip-path裁剪路径/mask遮罩引用的URL类型，避免引用类型不匹配。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

|提升前|提升后|
|:-------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|滤镜/裁剪路径/遮罩引用的URL类型不匹配，导致错误的显示效果。|滤镜/裁剪路径/遮罩引用的URL类型不匹配时，不显示对应效果。 例如，mask、clipPath、filter、pattern、渐变等标签都有各自的id，filter、clip-path和mask属性绑定其它类型的标签id时，对应效果不生效。只有mask属性绑定mask标签id、clip-path属性绑定clipPath标签id和filter属性绑定filter标签id时，对应效果才生效。|

当URL类型不匹配时，遮罩效果不生效，示例图源如下：

```xml
<svg width="200" height="100" xmlns="http://www.w3.org/2000/svg">
  <!-- 定义遮罩 -->
  <defs>
    <clipPath id="myClipPath">
      <circle cx="50" cy="50" r="40"/>
    </clipPath>
    <mask id="myMask">
      <rect x="0" y="0" width="100" height="100" fill="red"/>
    </mask>
  </defs>

  <!-- 使用遮罩 -->
  <rect x="10" y="10" width="180" height="80" fill="blue" mask="url(#myClipPath)"/>
</svg>
```

### 调整colorFilter生效范围

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

Image组件的[colorFilter](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-image#colorfilter9)属性从只对stroke边框生效调整为对整个SVG图源生效。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

|原始图源|提升前|提升后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/-rUF0UoMQuGob0VEyMNHAw/zh-cn_image_0000002815580106.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=B47BE2ACF8BAFCF9EE34D22E7159C06BC6035EB4DDB0B43589C9DF216A371F27)|Image组件的colorFilter属性只对图源的stroke边框起作用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/L67c5nZvThqE-h84zH0eGg/zh-cn_image_0000002843859849.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=56C0F53BA5740971C1D6B0F58825289163013ADC7BA7D695BD89A5410E98C9F1)|Image组件的colorFilter属性对整个SVG图源起作用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/R7jcO2ooTk-8fOMpAMqLUQ/zh-cn_image_0000002843779869.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF74C0ADBE4E838E73F10FF9FE80A4D0F192A89C13B37AEF2404E930965C19F7)|

示例图源和示例代码如下：

```xml
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
    <!-- 矩形 -->
    <rect x="10" y="10" width="180" height="80" stroke="gray" stroke-width='16' fill="orange"/>
</svg>
```

```ts
@Entry
@Component

struct Index {
  build() {
    Row() {
      Column() {
        Image($rawfile('image111.svg'))
          .width(220)
          .height(220)
          .colorFilter(
            [ 0.6, 0,   0,   0, 0,
              0.2, 0.8, 0,   0, 0,
              0.2, 0.2, 1.2, 0, 0,
              0,   0,   0,   1, 0 ]
          )
          .supportSvg2(true)
      }
      .width('100%')
    }
    .height('100%')
  }
}
```

### 调整fillColor生效范围

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

当SVG图源中元素的fill属性为none时，Image组件的[fillColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-image#fillcolor20)属性从填充颜色变更为不填充颜色。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

|提升前|提升后|
|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|Image组件的fillColor属性只对SVG图源中fill='none'的元素仍然填充颜色。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/39EOgkxnQ1C9wnJTJD8KNA/zh-cn_image_0000002815740078.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=06047D5B2790F7BF0985B017D681149D2A60EA1DEE496F164732FEA8A13D4EBD)|Image组件的fillColor属性对SVG图源中fill='none'的元素不填充颜色。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/Tca7tUzLSQavI6EzjrXkvQ/zh-cn_image_0000002815580108.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFE79E52178D188F41128D608D54E10ECC0AC58E2856DA28489F1C2A55BC4D5D)|

示例图源和示例代码如下：

```xml
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
  <!-- 矩形 -->
  <rect x="10" y="10" width="180" height="80" fill="none"/>
</svg>
```

```ts
@Entry
@Component

struct Index {
  build() {
    Row() {
      Column() {
        Image($rawfile('image11.svg'))
          .width(220)
          .height(220)
          .fillColor('blue')
          .supportSvg2(true)
      }
      .width('100%')
    }
    .height('100%')
  }
}
```

## 仿射变换能力扩展

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

对于[transform](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-transformation#transform)属性：支持变换全局中心点可配置；支持rotate旋转的局部中心点；支持矩阵(matrix)转换方式；支持非法值的校验；裁剪路径内支持仿射变换操作；组合场景支持仿射变换操作。

### 支持变换全局中心点配置

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

SVG支持解析transform-origin属性来配置全局中心点的能力，前后效果对比如下表格说明：
> 说明
>
> SVG图片最终显示效果受Image组件的[objectFit](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-image#objectfit)参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

|SVG场景|扩展前|扩展后|
|:------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|SVG基本图形配置变换功能和transform-origin属性。|固定按照SVG的ViewPort左上角坐标点(0,0)作为变换中心点进行仿射变换。|按照全局中心点（transform-origin）属性指定的坐标偏移(x,y)作为变换中心点进行仿射变换。|
|transform属性设置rotate旋转功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="rotate(30)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/wspcxMMCQIiHUGIEE1d1aA/zh-cn_image_0000002843859851.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B8E8813B52786A5ABAB5716AF35DEA2930CA363952FC20662EC62798C84B93E)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/HvEIheJIRImcBUMuQiDn-g/zh-cn_image_0000002843779871.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=75A3BC34AFA5E9A3B6558509C9FD3451D5581E2CA3B0C9C2F90FA9D1ED694215)|
|transform属性设置scale缩放功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="scale(0.77)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/GpY3xIHURlWR59jNrbsjKw/zh-cn_image_0000002815740080.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D7FD8EEE7306963D12832588677C56E63D2A01921E4B2F012F7CE95DACFA612)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/9Zu73ZqCT2iqg2qB1TClIg/zh-cn_image_0000002815580110.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B30264022696E5E628F9660A9670B2482678EF930D2DB2B68E308B07BB55394)|
|transform属性设置skewX按x轴倾斜的功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="skewX(30)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/S3SomChNSuWCt3bpk5kaqw/zh-cn_image_0000002843859853.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB4AC888AF49C116FE3BBB0685A5A06672C02774F33E9A53DCD2BE56D92FAC4A)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/jle4zzakSC-t232Ri4CRIA/zh-cn_image_0000002843779873.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=29B0205E9AB09F6960733FA754A6A97E812E9792BBE647DF5516330AB4E1DEBC)|
|transform属性设置skewY按y轴倾斜的功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="skewY(30)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/jPDTvC70RzaPAdKVGHLnKA/zh-cn_image_0000002815740082.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=9619C691406CE01E431E9A42A41C8EB3363F291A2797B0602F70FC497C92E5DC)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/Ntd-1X60QnGn7qWmKys2zQ/zh-cn_image_0000002815580112.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=094842BBC2C0DCBC8975A8A6D767DB6112D9E05324E142D6E6AAEE19168D03EF)|
|transform属性设置translate平移功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="translate(30,30)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/6D7EKIgwTsqz527sPvTI8Q/zh-cn_image_0000002843859855.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=82956B670CE004EC71F5BB38B32519863F5CA786C0531036A102E08139D2BC09)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/pDaLJPeaR3WXvC1ARn7nEQ/zh-cn_image_0000002843779875.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=27C3E923F08DA5C81E1C912AB0255CFB1B13C00CC362E49BC124ED205914366C)|
|transform属性链式调用多个功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="translate(10,10) rotate(10) scale(0.5) skewX(10)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/lj5Qxe1wRwaXVp7M-BB-5Q/zh-cn_image_0000002815740084.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=B67CBE02E31EE7ADFF44B5009CF65D38D01CB8F57F63BDC33C8E7CFF2037F1CC)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/E0ZKXgvSTz6iv4H5qEAA_A/zh-cn_image_0000002815580114.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CEF57C1EBA05C2F630E6ACE17F0D0171FE07389B78232FEEBFDF3118CE1782C)|

### 支持rotate旋转功能局部中心点配置

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

SVG支持解析rotate旋转的局部中心点功能，例如'rotate(30, -10, -10)'的'30'是旋转角度，后2个参数'-10, -10'是旋转的局部中心点坐标。支持rotate局部中心点前后效果对比如下表格说明。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

|SVG场景|扩展前|扩展后|
|:------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|SVG基本图形同时配置两个属性： 局部中心点和transform-origin，如'transform="rotate(30, -10, -10)" transform-origin="150 150"'。|按照局部中心点：rotate功能的最后2个参数指定的坐标偏移(x,y)作为变换中心点进行旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/bMg8T1YqSc6E7B4q9chREA/zh-cn_image_0000002843859857.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC0EEA3C95132712352651A476596B1E56934D421BCEA390C4380FA682D23ED6)|按照全局中心点transform-origin属性指定的坐标偏移(x,y)加局部中心点坐标偏移的和作为变换中心点进行旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/ETUz-oBBRtmK-yTZeMOKog/zh-cn_image_0000002843779877.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=D41098DC19E82930E65F320634448C4C2CACCE5E076E76497259199910761154)|

### 支持矩阵(matrix)转换

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

SVG支持解析transform属性的matrix矩阵转换能力。matrix允许对元素进行复杂的线性变换，包括平移、旋转、缩放和倾斜等，例如matrix(a, b, c, d, e, f)。其中各个字段的元素作用如下：a‌控制元素在x方向上的缩放，b‌控制元素在y方向上的倾斜，c‌控制元素在x方向上的倾斜‌，d‌控制元素在y方向上的缩放‌，e控制元素在x方向上的平移‌，f控制元素在y方向上的平移。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

|SVG场景|扩展前|扩展后|
|:-----------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|transform属性设置matrix矩阵变换，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="matrix(0.812,0.278,0.139,0.763,5.000,5.000)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/FmgfhL4NTEaNjHpzpu7AYg/zh-cn_image_0000002815740086.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A3401ABEFFD645B903FB7A199A9F17700A4CA3783C852C84959D33076829D7C)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/UiNa5PNSRr-QcoJdv-SmiA/zh-cn_image_0000002815580116.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=36F49064444F311945B98908311F65FF09500086ED0D53D1305DDB722D209805)|

### 支持非法值校验

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

SVG支持校验transform属性非法值的能力。对于transform属性，当设置参数为非法值或者参数个数非法时，按如下表格说明处理：
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

|SVG场景|扩展前|扩展后|
|:----------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|当变形功能参数为非法值，如rotate旋转功能的角度参数为非法值：'transform="rotate(30deg)"'。|按照第一个参数可解析出的数值(30)作为旋转角度进行旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/PnqJ85XlRMKhRd_zi4rN_A/zh-cn_image_0000002843859859.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BB55A4E390B97C1127A3D68C910CEF3F7E596A6BEA0EE413538FAE36C70F7A7)|不做旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/DX1NWcxFRJ2hWplGEdIeSw/zh-cn_image_0000002843779879.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=F714BE953E24A1B0E0E3B41D7A271D6E7402B87C12FF5E326F5EFC4B83955546)|
|当变形功能参数为非法值，如rotate旋转功能的局部中心点参数为非法：'transform="rotate(30,abc,abc)"'。|按照SVG的ViewPort左上角坐标点(0,0)作为变换中心点，并根据旋转角度30度进行旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/LfsUp5uOQruRNxgADrzNPg/zh-cn_image_0000002815740088.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=F12E03F66DF7E7A130D750C4739780F0764C6AF9FC7A2C51F251558594803E08)|不做旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/hff8HwQtQx6HlRMp3Gabkw/zh-cn_image_0000002815580118.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA285DD4D98459CE207A9B8642625D765E39DA9984B92458DBEA2E5479855638)|
|当变形功能参数数量为非法时，如scale功能的参数个数为非法：'transform="scale(0.5, 0.5, 0.5)"'。|取前2个合法参数作为x轴和y轴的缩放比例(0.5,0.5)缩放。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/WN_a3TpsQv2CZs2zIsWFtA/zh-cn_image_0000002843859861.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4669101825CEFF48A6E0EE7B3DC5273F93995E0043BDFD494C4FC0C1A9DB3B0)|不做变形。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/6cJQ3gGNRymGkmEIZaQAeg/zh-cn_image_0000002843779881.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=29A16C783F6D598BDC9F31A9D1F4A630E6FCB24D7EB46653022C8649E541F4DB)|
|当链式调用多个变形功能，其中某个功能参数为非法，如'transform="rotate(30) skewX(abc) scale(0.5, 0.5)"'。|不处理非法的变形功能skewX，处理合法的变形功能rotate和scale。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/_lD9Bp68Tiu7DjcJpPILAg/zh-cn_image_0000002815740090.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1CFE567BB5F6760F3610FD5F1CD2DCDFAA5245C72A04B116809F205584F2CB5)|所有的变形功能均不处理。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/VXCbHkS4QXeef6_fa_5MMg/zh-cn_image_0000002815580120.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=248937DEDA284FFCF779A7E150E249B81AF57322A2F36679D00C41A549453B41)|

### 裁剪路径内支持仿射变换操作

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

支持clip-path裁剪路径内的transform仿射变换操作。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

```xml
<svg width="300" height="300" xmlns="http://www.w3.org/2000/svg">
  <!-- 定义一个ID为circleClip的clipPath，使用objectBoundingBox单位 -->
  <defs>
    <clipPath id="circleClip" clipPathUnits="objectBoundingBox">
      <!-- 圆心在(50,50)，半径为40，经translate(50 50)平移 -->
      <circle cx="50" cy="50" r="40" transform="translate(50 50)" />
    </clipPath>
  </defs>

  <!-- 应用clipPath到一个矩形上 -->
  <rect x="10" y="10" width="250" height="250" fill="blue"
        clip-path="url(#circleClip)" />
</svg>
```

|扩展前|扩展后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/UCosIM2MRumZgl72049U1g/zh-cn_image_0000002843859863.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=18D5413C3E463732F24A6E7A38274549E63523BA765BBFDDC83F4A9F7F29E2A9)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/TUF5thgoT-ek1XbzloE3_Q/zh-cn_image_0000002843779883.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=86E8992DE53EE52810E9F80529576067512362860D13DC384916C560D12DDEBE)|

### 组合场景支持仿射变换操作

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

支持多种元素组合场景的仿射变换操作。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

transform操作在use中，use对象也在相同的mask元素内。

```xml
<svg width="300" height="300" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
  <defs>
    <mask id="mask1"  width="1" height="1" maskContentUnits="objectBoundingBox">
      <use xlink:href="#rect1" transform="translate(0.6, 0.000000) scale(0.5 0.5)" />
      <rect id="rect1" x="0" y="0" width="0.5" height="0.5" fill="red"  />
    </mask>
  </defs>
  <rect x="0" y="0" width="300" height="100" fill="red"  mask="url(#mask1)" />
  <rect x="0" y="0" width="300" height="100" fill="none"  stroke="black" stroke-width="2" />
</svg> 
```

|扩展前|扩展后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/OgPDzG8VRPm3wSOxffHXkg/zh-cn_image_0000002815740092.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=429100F99C0AE0145E7376124801E11B21399C1A7E8BDD942D82C2C8926A644D)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/5uinZryzRPGigeGvn-thgg/zh-cn_image_0000002815580122.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E55E90B3D9F2D289D2688ACE6E145D462175BE3D913D1C3B01CCD51AD269F41)|

transform操作在g标签中，且不包含scale操作。

```xml
<svg width="300" height="300" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
  <defs>
    <mask id="mask1"  width="1" height="1" maskContentUnits="objectBoundingBox">
        <g transform="translate(0.6, 0.000000)">
      <rect id="rect1" x="0" y="0" width="0.5" height="0.5"  fill="red"  />
      </g>
    </mask>
  </defs>
  <rect x="0" y="0" width="300" height="100" fill="red"  mask="url(#mask1)" />
  <rect x="0" y="0" width="300" height="100" fill="none"  stroke="black" stroke-width="2" />
</svg> 
```

|扩展前|扩展后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/TOmd4q5fTCOnPsM7EQ37_A/zh-cn_image_0000002843859865.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1329616CB849F45C70CF8940AA8F1B97E6A4D431E11CFFCF7C870EC18C1125B)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/9gFDJLZrSw6ELAGs6aX6Og/zh-cn_image_0000002843779885.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=3064827F0D4D9F31C1118DA481FA6D4C75384ED5495A0F9CDC84268569005986)|

## SVG解析能力扩展

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

[viewBox](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-image-svg2-capabilities#viewbox属性支持对齐和缩放规则可配置)属性支持对齐和缩放规则的自定义配置；支持裁剪路径单元的解析；支持渐变单元的解析；支持遮罩单元和遮罩内容单元的解析；支持图案单元和图案内容单元的解析；支持滤镜单元和原语单元解析。

### viewBox属性支持对齐和缩放规则可配置

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

viewBox主要用来控制在SVG动态拉伸效果，可以通过参数preserveAspectRatio来控制内容区显示的对齐和缩放规则。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

SVG包含"preserveAspectRatio"属性且值为"none"，示例图源和行为变更如下：

```xml
<svg width="200" height="100" viewBox="0 0 100 100" preserveAspectRatio="none" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50" cy="20" r="20" fill="red"/>
  <line x1="0" y1="0" x2="0" y2="500" stroke="black" stroke-width="2" /> <!-- y 轴 -->
  <line x1="0" y1="0" x2="500" y2="0" stroke="black" stroke-width="2" /> <!-- x 轴 -->
</svg>
```

|参数值|扩展前|扩展后|
|:---|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|none|按宽高比最小值进行统一缩放。 同时将SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， 将SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/VImbzilGT-uYPC0zRVeoaw/zh-cn_image_0000002815740094.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC37AB647627BB2B99B30B23F2A77807B56EC648AF2D4490929DFC120F841261)|缩放元素的图形内容，使元素的边界完全匹配视图矩形。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/lBPSF8CuSdi4YRSasnb0ZQ/zh-cn_image_0000002815580124.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=861CCDD1804DEBD7FC4A4404C477D1410412E5D648A257254000080E91BD1D24)|

SVG包含"preserveAspectRatio"属性且值为"<align> [<meetOrSlice>]"，示例图源和对齐方式、缩放比例变更如下：

```xml
<svg width="200" height="100" viewBox="0 0 100 100" preserveAspectRatio="xMinYMin meet" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50" cy="20" r="20" fill="red"/>
  <line x1="0" y1="0" x2="0" y2="500" stroke="black" stroke-width="2" /> <!-- y 轴 -->
  <line x1="0" y1="0" x2="500" y2="0" stroke="black" stroke-width="2" /> <!-- x 轴 -->
</svg>
```

|参数值|扩展前|扩展后|
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|xMinYMin meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/JKIietNmRRK6SYOA2BXzVQ/zh-cn_image_0000002843859867.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB3530497A73DA0AEBD79A0A3B50140F683B671B79C253B8C72F67AB51139C3D)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/aFlDoDmXRKiQzs-XR92QHQ/zh-cn_image_0000002843779887.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=9471E92360D0AA6542542C1E5E83810412BCCD71F20BEE194F178304DF4E36E1)|
|xMaxYMin meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/eUj80mOXRoO-zYMRnHQFKg/zh-cn_image_0000002815740096.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=533D077FDB79175211399B567067F049855892E236161454CE800E83A2F4637D)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/HkFOABsvQ4uqWmDkaNShMg/zh-cn_image_0000002815580126.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3480B1DE4E7EA846593744DC34673575A808D7AE2CAE27AF12C30B39CF6EDB2)|
|xMinYMid meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/F9mnbCqCQKmuOdAyaM6vWw/zh-cn_image_0000002843859869.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=10D5C0F79CDC12E392D1933F979FF6B2698AB714CA5E9A7974DC1D80FCD3BC77)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/ccIs8lKBQvKybCpPh2oZ2A/zh-cn_image_0000002843779889.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=98BB0F56B6156B0D4A0C920AD12CA049FF014BD9EB6A173EBF8E97A1C9AAA7DB)|
|xMaxYMid meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/bUzxLpSRSuOpC0-4ya6H3A/zh-cn_image_0000002815740098.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=897D1F2CF125C3C1246BA5DBA4412C95993670366CFD074029657B9167FC1A0F)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/T7goQm8SQz66mWbfyzbizQ/zh-cn_image_0000002815580128.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=F906A86ACD21879B976E78F9850E73E40C54D42D77F154E8866F1261B2B7C282)|
|xMinYMax meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/mJc7aLJnQgSG11KXAS-98Q/zh-cn_image_0000002843859871.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=78E70C020B1922406F962B77175459067D0AC3E06A161A70C75360540F52438C)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/oPRlBVbuSee3seZLU9tY0A/zh-cn_image_0000002843779891.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D195470C44D4D8EBEDF2ECAD4C6DB4B2B81E8738131576F2965071544723E94)|
|xMaxYMax meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/uwcIfe1dRf2q8mGDD8VrMA/zh-cn_image_0000002815740100.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=312DBDD118239EAAE98C6699E61CF33CA66684A53ECC18EE2CDA85CB25AFD3BB)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/6tdtkR6pRP64Q0Ns3KAQsA/zh-cn_image_0000002815580130.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D122F006D1E4EC35F5B4351F1BC2901C901B2FBA6F35B9066F945273315BDBE)|
|xMinYMin slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/ie5cttNeR3eQBW2AmBSTIA/zh-cn_image_0000002843859873.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=4107697C043A06E0DA654C7BBF27DDF785716A5AFFC61C5C9A0A2E3E19034E96)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/sGmFPf8EQkaZjfW4xhzvlw/zh-cn_image_0000002843779893.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=31BE4C4021402D3486594FDF82953728E5D4A8E278390590CC98B24B374C0267)|
|xMidYMin slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/LZrEheO6RKqVzxfFvnitPQ/zh-cn_image_0000002815740102.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=44361521C636FAF349A63EFA1ADF65AE14386129D8077CB67592A31BE835522A)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/l8Y3sAzSSMOP9Vy_Q2e3ug/zh-cn_image_0000002815580132.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=924B8B22179FEB4319B745FFFBF01566D72F33FDB452A75A0E19A0F84DB1EF73)|
|xMaxYMin slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/bbG-YdWRT2Ohtci9POINBA/zh-cn_image_0000002843859875.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=56A665D8B4C0C6B436882BED4F7A7EB045C7038C60A93AFEC298EF3AA1215FDE)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/6nnHbFu6QtiL3jeCpMyjvw/zh-cn_image_0000002843779895.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1BD4E9D7F367035E9E585625333BB07BB6551D5C654536958C4F592F412D2D9)|
|xMinYMid slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/Jd9KcLFlQaOWoetLY_bcBQ/zh-cn_image_0000002815740104.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0AA7D8B6FB4F5FBD31C399C16296739035BF5106E170A4D04F6520EC3A2F70A)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/kqWRydbJTCSHCq06a0Jz7g/zh-cn_image_0000002815580134.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0108B7BD7DEAC7D2D6AABAD63DA2FA72A7310A7A12CC35BC64A0FD333696A4C)|
|xMidYMid slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/Cw_1mUcFTBypZ2bbxdlDSg/zh-cn_image_0000002843859877.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=244D1C4551FC99611D8B2D957D2A507C42A34B4ED42D89A40E7CBAC5727EF46B)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/QJ84fpxeRZC7SChfq9EVrA/zh-cn_image_0000002843779897.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BBF752819782FCFC0A4B36D24E8EF53E431F2ED1FC8A9325AE34D30A6EFE962)|
|xMaxYMid slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/wZalPktBSmq28mSa7H32Qg/zh-cn_image_0000002815740106.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=14A6148BCBA1D94FBA82FD051C04E8029E2231C52F66A465CD7F3D5842B9CEA0)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/SI9asf1DRj2mYc-trrXDAw/zh-cn_image_0000002815580136.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8C9CE261EAABE3C3367F3628FA54C20F571B97DBB24D653C4A57BBDD5A0DA46)|
|xMinYMax slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/eyF5nyoHTUuKP_dGvLq0aQ/zh-cn_image_0000002843859879.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=7699E57BB5106D3602ABEC159DF76427345898CB1E2ABBDCF3D9CECAA7A9527D)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/RsEWrBtnQZe2KgHsa35s_Q/zh-cn_image_0000002843779899.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=40F06890E36AB8A00EC2D7F37CA00ADDC65171D2328CF45DC5A7718D2AC63CE7)|
|xMidYMax slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/qSYim9hNQDiT21jSOopvtw/zh-cn_image_0000002815740108.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=377202EFE8233BE54E19F04DE3ED2A309D0B163E479A5B7AE0A625394D59A811)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/vgLVhzq5T6OyikQl8kjMPQ/zh-cn_image_0000002815580138.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=178D13D571939088A75E08A1D54499D5D9AA5A37E54D6C149318235A0C9705F3)|
|xMaxYMax slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/xFgpdq3uSRKea7lCdvB2-w/zh-cn_image_0000002843859881.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE8C08A7041A0D02EBCA104AB878BDD788DEF9D67517B6DD935EF7A61062DD35)|按宽高比最大值进行统一缩放。 将SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/NiQhUHClQ72tKs_JOhtIpg/zh-cn_image_0000002843779901.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=84CEA704CCD67679B92D12F87493BBFDF886D3F5406232D70D87EA666E945F01)|

### 支持裁剪路径单元的解析

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

支持裁剪路径单元值clipPathUnits的解析，增加clipPathUnits为objectBoundingBox（被应用元素的边框作为基准的坐标系）场景的处理。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

下面图源示例当裁剪路径单元为"objectBoundingBox"时，长方形裁剪路径位于应用裁剪路径长方形图形左上角x,y乘以图形包围盒宽度和高度。尺寸为width乘以图形包围盒的宽度，height乘以图形包围盒的高度。

```xml
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <clipPath id="clip1" clipPathUnits="objectBoundingBox">
      <rect x="0.2" y="0.2" width="0.7" height="0.6" />
    </clipPath>
  </defs>
  <rect x="10" y="10" width="100" height="100" fill="blue" clip-path="url(#clip1)" />
</svg>
```

|扩展前|扩展后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/2-2Hbe57RbKD1z-pLi8ZTg/zh-cn_image_0000002815740110.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=25DB0B2EF4C8BBCE2431EF8BA92FDB779EE057AA98AFC4F979B12F37DC724B25)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/debGQD6fSbGhUSxIOSe0Hw/zh-cn_image_0000002815580140.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD02A0BD79CB69E18DA054C793A2299A2E66F940A7B0773CDC8490887B759581)|

### 支持渐变单元的解析

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

支持渐变单元值gradientUnits的解析，增加gradientUnits为objectBoundingBox（被应用元素的边框作为基准的坐标系）场景的处理。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

图源示例显示一个线性渐变从绝对坐标(10, 10)到(180, 180)的长方形范围内。

```xml
 <svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <linearGradient id="grad1" x1="10" y1="10" x2="180" y2="180"  gradientUnits="userSpaceOnUse">
      <stop offset="0%" style="stop-color:rgb(255,0,0);stop-opacity:1" />
      <stop offset="100%" style="stop-color:rgb(0,0,255);stop-opacity:1" />
    </linearGradient>
  </defs>
  <rect x="10" y="10" width="180" height="180" fill="url(#grad1)" />
</svg>
```

|扩展前|扩展后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/oQx6oYVJRO-QYIrPjnpz2Q/zh-cn_image_0000002843859883.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA0018C18069AF641A25B685CFE79F73E789EE43A8019BD672A62550CE785F62)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/Dub1SupJSY-EoUWpMhegJg/zh-cn_image_0000002843779903.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=42E0E7C2203FC5E60E9AA32B4895D7350A271D91FA603AAE0C040A8787DF9DDB)|

图源示例显示一个径向渐变从绝对坐标圆心(100, 100)开始，半径为90的渐变效果。

```xml
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
  <defs>
     <radialGradient id="grad2" cx="100" cy="100" r="90" gradientUnits="userSpaceOnUse">
      <stop offset="0%" style="stop-color:rgb(255,0,0);stop-opacity:1" />
      <stop offset="100%" style="stop-color:rgb(0,0,255);stop-opacity:1" />
    </radialGradient>
  </defs>
  <circle cx="100" cy="100" r="90" fill="url(#grad2)" />
</svg>
```

|扩展前|扩展后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/tSD4j3GcRY2_rLSYItCU7w/zh-cn_image_0000002815740112.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA4635D7B63CC3FE2513731EF806C5B4BFBD3DC26B6E534EC72C87630D45FD3E)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/WRjXUgG6Shy-HYDoZmwVhg/zh-cn_image_0000002815580142.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=799E6E19B08E3807A7E77CEFA19071721FD54761251B7707D5DE544E00354BE1)|

### 支持遮罩单元和遮罩内容单元的解析

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

支持遮罩单元maskUnits和遮罩内容单元maskContentUnits的解析，增加maskContentUnits和maskUnits为objectBoundingBox（被应用元素的边框作为基准的坐标系）场景的处理。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

图源示例显示一个五角星遮罩范围从绝对坐标(10, 10)到(200, 200)，遮罩内容相对于应用矩形左上角，水平尺寸乘以图形包围盒宽度，垂直尺寸乘以图形包围盒高度。

```xml
<svg width="220" height="220" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <mask id="mask1" maskUnits="userSpaceOnUse" x="10" y="10" width="200" height="200" clip-rule="evenodd" maskContentUnits="objectBoundingBox">
        <path d="M 0.5,0.05 L 0.2,0.99 L 0.95,0.39 L 0.05,0.39 L 0.8,0.99 Z" fill="blue" fill-rule="nonzero"/>
    </mask>
  </defs>
  <rect x="10" y="10" width="200" height="200" fill="red" mask="url(#mask1)" />
</svg>
```

|扩展前|扩展后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/YV5c1PLVS7OKhSSzk4rwBg/zh-cn_image_0000002843859885.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=0148D0D6DB05DBDBA7A4D4DB5AB5476DD723C7F947A66815CD91AC84CEAF2390)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/_SvV_g8ATeeYTWz0XZdR_w/zh-cn_image_0000002843779905.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=79CC8A3C6FC4A0132C8E1BFB6520B81009B0A2C5D1BD034F9C3D518F1FB1CE0A)|

### 支持图案单元和图案内容单元的解析

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

支持图案单元patternUnits和图案内容单元patternContentUnits的解析，增加patternUnits和patternContentUnits为objectBoundingBox（被应用元素的边框作为基准的坐标系）场景的处理。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

示例图源图案单元位置尺寸为绝对坐标，图案内容位置、尺寸相对于应用图案的图形，横轴乘以图形包围盒宽度，纵轴乘以图形高度。

```xml
<svg width="220" height="220" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <pattern id="pattern1" patternUnits="userSpaceOnUse" x="10" y="10" width="100" height="100" patternContentUnits="objectBoundingBox" >
      <rect x="0" y="0" width="0.25" height="0.25" fill="red" opacity="0.5" />
      <rect x="0.25" y="0.25" width="0.25" height="0.25" fill="blue" opacity="0.5" />
    </pattern>
  </defs>
  <rect x="10" y="10" width="200" height="200"  stroke="red" stroke-width="2" fill="url(#pattern1)"/>
</svg>
```

|扩展前|扩展后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/9ZLlXZlUTkW_-X84AuzDfA/zh-cn_image_0000002815740114.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA0EC386383B94D2CD64A5E175E0672A543720BC7FE26EB0CD9A49DA35B38B5A)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/XCpOT2UBTg6nQ8xZdQ_nvA/zh-cn_image_0000002815580144.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DA5839B8160BEACC390367CF5929819BFEE9CD6918C766C23A6C417B1407632)|

### 支持滤镜单元和原语单元解析

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

支持滤镜单元filterUnits和原语单元primitiveUnits的解析，增加filterUnits和primitiveUnits为objectBoundingBox（被应用元素的边框作为基准的坐标系）场景的处理。目前支持到的原语有feFlood,feOffset,feGaussianBlur,feBlend,feColorMatrix,feComposite。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

图源示例：原语值为"objectBoundingBox"时，feGaussianBlur的模糊标准差X，Y轴的stdDeviation数值分别需要乘以应用滤镜图形包围盒的宽度和高度。滤镜原语子区间x，y坐标相对图形左上角分别乘以图形包围盒的宽度和高度，滤镜原语子区间尺寸的width，height参数分别乘以图形包围盒的宽度和高度。

```xml
 <svg width="400" height="400" xmlns="http://www.w3.org/2000/svg"> 
 <defs>
   <filter id="blend" primitiveUnits="objectBoundingBox">
     <feGaussianBlur in="SourceGraphic" stdDeviation="0.1, 0.1" x="25%" y="25%" width="50%" height="50%" />
   </filter>
 </defs>
 
 <g fill="none" stroke="blue" stroke-width="4">
    <rect width="200" height="200" fill="none"/>
    <line x2="200" y2="200"  stroke="blue" stroke-width="4" />
    <line x1="200" y2="200"  stroke="blue" stroke-width="4"/>
 </g>
 <circle fill="green" filter="url(#blend)" cx="100" cy="100" r="90"/>
 </svg>
```

|扩展前|扩展后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/7hTloC3tQkS3XKcqnkRttA/zh-cn_image_0000002843859887.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2EF78C803906A1D5C1313980F763DB341D798D1AF4019CC32D7A0D92089A65D)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/whOWTbCUSeSBaZwHXepoLA/zh-cn_image_0000002843779907.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=478D484BAE64299FC3EF573E047018030747027117483126899345DAF43D2A68)|

## 显示效果扩展

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

分组标签g元素中透明度opacity对整个分组下的多层子元素生效；增强g标签内clip-path裁剪路径规则的处理；pattern增强平铺效果和偏移值处理；线性渐变和径向渐变增强平移和缩放效果；mask和filter的参数异常时默认效果变更。

### 分组标签中透明度

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

分组标签g元素中透明度opacity从对整个分组下的一层子元素生效到对整个分组下的多层子元素生效。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

示例图源有两层分组标签嵌套，被裁剪路径截取的半圆形的透明度为0.4。

```xml
<svg  width="200" height="200" viewBox = "0 0 200 200" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <clipPath id="myClip" clipPathUnits="userSpaceOnUse">
      <rect x="25" y="0" width="60" height="60" />
    </clipPath>
  </defs>
  <g opacity="0.4" clip-path="url(#myClip)"  fill="red"  > 
    <g >
    <circle cx="25" cy="25" r="25"  />
    </g>
  </g>
</svg>
```

|扩展前|扩展后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/gOViIQqXTfOwFjr6SHMljA/zh-cn_image_0000002815740116.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=159864EE7F2161641A3AFD7FB4BE800DA3B5AF3C2F6E2CF75E6A2890962E6AB2)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/ybCp_t7_TWqZ_JoMd7W4hQ/zh-cn_image_0000002815580146.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FF4C64967080BD5AED8F2D04FAC66C96F3F8023FDF0A0016BE7ECCA817BCDC0)|

### 分组标签内引用裁剪路径规则

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

增强g标签内clip-path裁剪路径规则的处理。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

示例图源裁剪路径引用于g标签里，默认裁剪路径规则为"nonzero"，路径标签里的填充规则为"evenodd"，左图实际的填充规则为"evenodd"，右图的填充规则为裁剪路径的默认规则，也就是"nonzero"。

```xml
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
  <!-- 定义五角星裁剪路径 -->
  <defs>
    <clipPath id="heartClipPath" >
   <path d="M 100,10 L 40,198 L 190,78 L 10,78 L 160,198 Z" fill-rule="evenodd" /> 
    </clipPath>
  </defs>

  <!-- 应用裁剪路径到矩形 -->
  <g opacity="0.4" clip-path="url(#heartClipPath)" >
  <rect x="0" y="0" width="200" height="200" fill="red"  />
  </g>
</svg>
```

|扩展前|扩展后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/AXlblwfRRzSvZ7Sg6cj2uA/zh-cn_image_0000002843859889.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC7BD83AC19E43FB3DFFD07A866BF0B92A15CC4274B2FFDA508D542A1D6743E5)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/qlP73TbERdGGKqEzP2OQfA/zh-cn_image_0000002843779909.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC5283D8821DEDD6B3195304B11783CB587E09F261ECBAD7A1093AA43E64ED2C)|

### pattern支持平铺效果

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

pattern图案支持重复平铺效果。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

示例图源如下：

```xml
  <svg width="210" height="210" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <pattern id="pattern1"  x="0" y="0" width="0.5" height="0.5"  >
      <rect x="0" y="0" width="50" height="50" fill="red" />
      <rect x="50" y="50" width="50" height="50" fill="blue" />
    </pattern>
  </defs>
  <rect x="10" y="10" width="200" height="200" fill="url(#pattern1)" />
</svg>
```

|扩展前|扩展后|
|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|图案不支持重复平铺。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/YGW6gmyQRDy0k5LaxrHr3A/zh-cn_image_0000002815740118.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=003401CD5954E5EC119F1128F41EAC2741DDBF6949425EB77DA6A9E7E678B8D9)|图案支持重复平铺 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/Dy-9ri09TTyswlAw5e2zgA/zh-cn_image_0000002815580148.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=A098FB2CA91C84302BCF2D07C91025E9B3743CD7EEA57C29387EE076072778C0)|

### pattern偏移值处理

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

支持pattern图案在x，y参数非0时，扩展前仅显示按偏移量平移后的局部图案（部分被裁切）；扩展后完整显示平移后的图案（不再裁切），并支持重复平铺。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

```xml
<svg width="40" height="40" viewBox="0 0 40 40" fill="none" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
  <rect width="40" height="40" fill="url(#pattern0_0_37)"/>
  <defs>
    <pattern id="pattern0_0_37" patternContentUnits="objectBoundingBox" x="0.5" width="1" height="1">
      <use xlink:href="#image0_0_37" transform="scale(0.00833333)"/>
    </pattern>
    <image id="image0_0_37" width="120" height="120" xlink:href="data:image/png;base64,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"/>
  </defs>
</svg>
```

|扩展前|扩展后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/yvPwNfOMT1aXKELK6E5A7g/zh-cn_image_0000002843859891.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=B43FDBAE413AB15E04E7DDB95E5A0136A6FB6674087CBB377D90BF7E7D5F7578)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/a6nFa8LhTGqEgekenzV7TA/zh-cn_image_0000002843779911.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=72B8DE6AC0EE2AB9CDFB4D421492D38A4380B88FD97F7E775BA630428814D9FD)|

### 线性渐变

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

linearGradient线性渐变支持做平移和缩放。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

```xml
<svg xmlns="http://www.w3.org/2000/svg" version="1.1">
    <defs>
        <linearGradient id="grad1" x1="50%" y1="0%" x2="0%" y2="50%">
            <stop offset="0%" style="stop-color:rgb(255,255,0);stop-opacity:1" />
            <stop offset="100%" style="stop-color:rgb(255,0,0);stop-opacity:1" />
        </linearGradient>
    </defs>
    <rect x="115" y="15" width="170" height="110" fill="url(#grad1)" />
    <line x1="200" y1="15" x2="115" y2="70" stroke="black" />
</svg>
```

|扩展前|扩展后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/z9mvgHIqQ92LfvDccSVONg/zh-cn_image_0000002815740120.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=0450780214C5BFF93D006DDE0649339A88EA8F794D2CA3FCC65ACDAC2846DDFF)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/afuR2KrWQsqP2QnZ5EEDoA/zh-cn_image_0000002815580150.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7F975479FCBAB96C7D220949ED3E4150447E7AC7B2D2C3683AFE4A4C9BDE7DE)|

### 径向渐变

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

radialGradient径向渐变支持做平移和缩放。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

```xml
<svg xmlns="http://www.w3.org/2000/svg" version="1.1">
    <defs>
        <radialGradient id="grad1" cx = "50%" cy="50%" r= "50%" fx="40%" fy="40%"  >
            <stop offset="0%" style="stop-color:rgb(255,255,255);
      stop-opacity:0" />
            <stop offset="100%" style="stop-color:rgb(0,0,255);stop-opacity:1" />
        </radialGradient>
    </defs>
    <rect x="10" y="10" width="100" height="80" fill="url(#grad1)" />
</svg>
```

|扩展前|扩展后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/Cswr-SjnRxi_sb9iGNBIWg/zh-cn_image_0000002843859893.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=1273BCB75F47E8927A5CE70936AE8CCCF59E4D6DE271A95C5FA9302E7EAA0A30)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/BjT-N6dVTauWlMinxNq_iw/zh-cn_image_0000002843779913.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC47087855F489D03F24CB006FB8240BCD95BE1B8DE7BC1159BBCD3994106CD8)|

### mask参数异常时默认效果变更

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

mask遮罩的x、y、width、height等参数允许是数字、百分数、小数，当参数赋予错误类型时，从取0值变更为取默认值{-10%，-10%，120%，120%}。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

```xml
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <mask id="mask1" x="0%" y="0%" width="100" height="100" maskUnits="userSpaceOnUse" maskContentUnits="userSpaceOnUse">
      <circle cx="50" cy="50" r="50" fill="red" />
    </mask>
  </defs>
  <rect x="0" y="0" width="200" height="200" fill="blue" mask="url(#mask1)"/>
</svg>
```

|扩展前|扩展后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/MztV-uHaSYOXw12pnArQxQ/zh-cn_image_0000002815740122.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFC7F34C502BDD026B2164A048142A7E4E7818293F9B9D9A3DE49CF5DB12AB9E)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/KbZpxcriReOTsdDP3NO8Nw/zh-cn_image_0000002815580152.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BE7F4A1C9C1A6AFBE7F45B309791E385AFDD8A33C20BB9AD3127F6AF2A81864)|

### filter参数异常时默认效果变更

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

filter滤镜的x、y、width、height等参数允许是数字、百分数、小数，当参数赋予错误类型时，从取0值变更为取默认值{-10%，-10%，120%，120%}。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

```xml
<svg viewBox="0 0 300 300" xmlns="http://www.w3.org/2000/svg" width="300" height="300">
  <defs>
    <filter id="blurMe" x="0%" y="0%" width="100%" height="100%">
      <feColorMatrix in="SourceGraphic" type = "hueRotate" values="180"/>
    </filter>
  </defs>
  <circle cx="60" cy="60" r="50" fill="blue" filter="url(#blurMe)"/>
</svg>
```

|扩展前|扩展后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/lo34hwEuR2OdAtwBPDqSXA/zh-cn_image_0000002843859895.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=D418339DFE7BE6A98D5FDAE6DF76E6A439886A31944566F881F649C6002329DE)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/EDSCtj3PRVKlBY4kX3EGCA/zh-cn_image_0000002843779915.png?HW-CC-KV=V1&HW-CC-Date=20261225T101742Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDBF223382A8459D91DE131986AF9B785BBAC3F25B1E70E0327546B729850A5E)|

