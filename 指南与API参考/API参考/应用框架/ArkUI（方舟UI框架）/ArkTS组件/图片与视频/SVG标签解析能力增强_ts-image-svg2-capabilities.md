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
|系统会把8位的十六进制颜色当#ARGB格式解析并显示。 例如fill="#ff000030"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/LIXIHgwDTnyg-vD-9RpZ0g/zh-cn_image_0000002840746979.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=78FEC82A42C123428F6A1037D7BB5A06B5CAA7FA4045287D5DD0090872009E27)|系统会把8位的十六进制颜色当#RGBA格式解析并显示。 例如fill="#ff000030"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/jPM1zNRlT-2bc3gvLNbISg/zh-cn_image_0000002840626987.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=B99E3022346FF799D4EEC3DCDBAA16BE4EC9601386AE9D7667B1819D560FED69)|

SVG图源属性设置7位十六进制格式的颜色时，示例图源和效果如下：

```xml
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
        <rect x="10" y="10" width="180" height="80" fill="#BB88990" />
</svg>
```

|提升前|提升后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|系统会把7位的十六进制颜色当#ARGB格式解析并显示。 例如fill="#BB88990"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/KqS10HrfTHW_NtwX4hIKLw/zh-cn_image_0000002812587132.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E868A9FB2E9BF5F0CB8895A72EBE9B46559F881AE292F409C785F00D8795CCB)|系统会把7位十六进制颜色解析成默认黑色并显示。 例如fill="#BB88990"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/qeeupXBKTampiw3YKI-C1w/zh-cn_image_0000002812747138.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=B28B3348A804433F24F0489DF0C6D117263364427C68E60E7E374D4EECC21A78)|

SVG图源属性设置4位十六进制格式的颜色时，示例图源和效果如下：

```xml
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
        <rect x="10" y="10" width="180" height="80" fill="#0000" />
</svg>
```

|提升前|提升后|
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|系统会把4位的十六进制颜色当#ARGB格式解析并显示。 例如fill="#0000"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/SOm1gzeTQyKClOkFZo0l1A/zh-cn_image_0000002840746981.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5A02A23B6762F72155D11A6838A6C5DA8D1015E14399D0A25388586FE0AFE06)|系统会把4位的十六进制颜色当#RGBA解析并显示。 例如fill="#0000"的矩形显示效果（全透明）。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/AJcr8TW3Tcmp64Qq-uExBw/zh-cn_image_0000002840626991.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDA1C4FAEA04E2238FBC1CB6505899A3B88F6D31293709DFA6864A6458BD9359)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/fUS9gzcuSb6vY6vrbv0WiA/zh-cn_image_0000002812587134.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=71724FF7775E70460B39343290E421450265B33FA8E9516FCD1AF4FE3350CBB3)|Image组件的colorFilter属性只对图源的stroke边框起作用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/-kbyXZEATzyvuxyeBjAXoA/zh-cn_image_0000002812747140.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABFEFAC5FAD24F13F7AC916EBD62B36AEA8AED9512FE8EFCF8935A874F2C092A)|Image组件的colorFilter属性对整个SVG图源起作用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/wHvQmff7R8iH_-m4TgWaRA/zh-cn_image_0000002840746983.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=A48A0F5A51128931BC2C32EFB36F435C248553BE8BD7017DBF67E65EFCD4C571)|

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
|Image组件的fillColor属性只对SVG图源中fill='none'的元素仍然填充颜色。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/VpD4_dxJTiqWwcfQhxb_tQ/zh-cn_image_0000002840626993.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C90431077A7A64C147EF2F2EFDBB3A19876A6DDFA0B04E848E19025B25939C1)|Image组件的fillColor属性对SVG图源中fill='none'的元素不填充颜色。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/ZCIMAeYnSg6lWa9WMF3jpQ/zh-cn_image_0000002812587136.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3E539A312130C03BADC1CD9712CD94068E1FEC55C979BC02531E8E735115ED4)|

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
|transform属性设置rotate旋转功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="rotate(30)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/wPqrtOYzTbOYVcrPlYBYRQ/zh-cn_image_0000002812747142.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2053AFF1965A7B18524E13E13BA5BB925C121B670A60B297E1D868BC536C542)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/QG9sUIEaQmmISLeP0IxkaA/zh-cn_image_0000002840746985.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=689CD2D7580BCBCB63C3291C5BCA1CFD1BB5976CCEB842F529B598BFB56F6E34)|
|transform属性设置scale缩放功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="scale(0.77)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/2HC9hu2mRmWG0M94mPTLJg/zh-cn_image_0000002840626995.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=6129AEFAD1F5DB3F79F81C198A40CC6BFD6DCD3DE72AE4BD4A318E694A71A108)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/kUbgyr7TRtexDZdPZnpyYQ/zh-cn_image_0000002812587138.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD9FA4B925232C569BE8AF154037D44071035106F9D1CFDF82E2F246050C4391)|
|transform属性设置skewX按x轴倾斜的功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="skewX(30)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/dMFUX1QqQyCcNK740Jni6A/zh-cn_image_0000002812747144.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A7430FC433BFE0501A0DFF50E4FC29EF37F46610642D7888B13E2E3C9F070FD)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/CQG0niBkThC2myY4SlIOlw/zh-cn_image_0000002840746987.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=D37E61ED72F89BC984C489A248AD6A0C34ED04CD33E31229CD2CA9BE03413917)|
|transform属性设置skewY按y轴倾斜的功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="skewY(30)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/0ezDxxZ3SMSaR3sJOcJoFw/zh-cn_image_0000002840626997.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=93B419C00440795049B0CB37CB6ADE50B02E9C5A52EF7C91D21FC92F25A854C2)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/W17enuVlSM6krXwRiwhemw/zh-cn_image_0000002812587140.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2904434DCFF2D4ADB2B3F8494BEB2D8387A253BA0EFB12E39DF473ACE89AC30)|
|transform属性设置translate平移功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="translate(30,30)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/9Ap-dw7kSnOFWVjFRJPgWg/zh-cn_image_0000002812747146.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D3D69375C5E299CC4AC389DB42C02DEC64D4681F220AE941C25BC023B3B95F7)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/aVDP1aOZQMm3_7Z8z6dHqg/zh-cn_image_0000002840746989.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDE85A505CE61F6A264EE57E6FF93E493F3860863A73DC522C8E3CDC93DE045A)|
|transform属性链式调用多个功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="translate(10,10) rotate(10) scale(0.5) skewX(10)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/77US1NyzTamJQLNonxN0QQ/zh-cn_image_0000002840626999.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=07F991020ADA81D052B541F1FA24A5F35AAF3D57E572F4E0AD57EC3846F6AC8C)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/OrucI5c4QxmklWTbcC0LdQ/zh-cn_image_0000002812587142.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=759D82B22BC760A913A5216456D46E6DCFD3DEA205A5CA4A52F7B4261B67587E)|

### 支持rotate旋转功能局部中心点配置

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

SVG支持解析rotate旋转的局部中心点功能，例如'rotate(30, -10, -10)'的'30'是旋转角度，后2个参数'-10, -10'是旋转的局部中心点坐标。支持rotate局部中心点前后效果对比如下表格说明。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

|SVG场景|扩展前|扩展后|
|:------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|SVG基本图形同时配置两个属性： 局部中心点和transform-origin，如'transform="rotate(30, -10, -10)" transform-origin="150 150"'。|按照局部中心点：rotate功能的最后2个参数指定的坐标偏移(x,y)作为变换中心点进行旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/-AB8SrYwQF6480UGHN1g1Q/zh-cn_image_0000002812747148.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EF4EAF2273940484EC4E0B0A2EB3344FFBC5B3752EF54C148ADD08BEB7F5730)|按照全局中心点transform-origin属性指定的坐标偏移(x,y)加局部中心点坐标偏移的和作为变换中心点进行旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/Q-n6l-NjTsKSi2U6_K_5Eg/zh-cn_image_0000002840746991.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=60C3F93AF2D168B38D125742198CECB3738F87CB35C906371FEA147B7A5A66C8)|

### 支持矩阵(matrix)转换

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

SVG支持解析transform属性的matrix矩阵转换能力。matrix允许对元素进行复杂的线性变换，包括平移、旋转、缩放和倾斜等，例如matrix(a, b, c, d, e, f)。其中各个字段的元素作用如下：a‌控制元素在x方向上的缩放，b‌控制元素在y方向上的倾斜，c‌控制元素在x方向上的倾斜‌，d‌控制元素在y方向上的缩放‌，e控制元素在x方向上的平移‌，f控制元素在y方向上的平移。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

|SVG场景|扩展前|扩展后|
|:-----------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|transform属性设置matrix矩阵变换，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="matrix(0.812,0.278,0.139,0.763,5.000,5.000)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/fZE_p6M4TyKSGmdC4zFVnw/zh-cn_image_0000002840627001.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=D225B26F3BD78231EF545817087A8AC7D31A355C6824851BBB1199EFD2D3D788)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/OimVUSrKQYSq8UqpHunzuw/zh-cn_image_0000002812587144.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=27B7002E980F122A074DE6164CEED21F87294AED3ADF27108986BD8A5982FBAD)|

### 支持非法值校验

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

SVG支持校验transform属性非法值的能力。对于transform属性，当设置参数为非法值或者参数个数非法时，按如下表格说明处理：
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

|SVG场景|扩展前|扩展后|
|:----------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|当变形功能参数为非法值，如rotate旋转功能的角度参数为非法值：'transform="rotate(30deg)"'。|按照第一个参数可解析出的数值(30)作为旋转角度进行旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/Bv7z6rQyRlqe4Pw059e1_g/zh-cn_image_0000002812747150.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E146DE5B7DDCA9F7CCD2EB57FA912AB19C3CF779DC9C99FA40C5961B52CDE3F)|不做旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/K3T1pvSjQ12_oW93-b8d8A/zh-cn_image_0000002840746993.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCC5B29D3F93018F4874EBE63FB448AA15251830425DECCA968A6196BDBC21BC)|
|当变形功能参数为非法值，如rotate旋转功能的局部中心点参数为非法：'transform="rotate(30,abc,abc)"'。|按照SVG的ViewPort左上角坐标点(0,0)作为变换中心点，并根据旋转角度30度进行旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/AatRgbknTcC0VjnGoZpqwQ/zh-cn_image_0000002840627003.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=7ECB38C70C413C6112CA4D6AABC218E5FA0C9AD210FF111B869AC75DF11B9633)|不做旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/Yhnr8Jc4R1WNosLAt6NKwA/zh-cn_image_0000002812587146.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7C817FB8CC3BE6E42D0406199FB3B8F9D7D5727EC5DCBAB391A3B583DD1CE82)|
|当变形功能参数数量为非法时，如scale功能的参数个数为非法：'transform="scale(0.5, 0.5, 0.5)"'。|取前2个合法参数作为x轴和y轴的缩放比例(0.5,0.5)缩放。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/WiKbb8rtTqKTN4YjAjF0Qw/zh-cn_image_0000002812747152.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=70125792F2FEFE7988FAB440BDC97032A39B9478843B582ACFA9FDA9D97E1755)|不做变形。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/rPJdt223QcO2f_HnmBG1uQ/zh-cn_image_0000002840746995.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF41935F9F9E3B951B56547EFE8A6FB3DBA4DAD31A5BABD0892CCB1081F4D18E)|
|当链式调用多个变形功能，其中某个功能参数为非法，如'transform="rotate(30) skewX(abc) scale(0.5, 0.5)"'。|不处理非法的变形功能skewX，处理合法的变形功能rotate和scale。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/9hIBGtFFTjS0sxiBc3NMKQ/zh-cn_image_0000002840627005.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD13B4C0F4BA368EFAEEFC77C7EAD78317A49ED9941A7C2F36319F6211F82522)|所有的变形功能均不处理。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/SuxICVJAQEyRJXHlLSBzYA/zh-cn_image_0000002812587148.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C9C3516B7FEEB9211801640CCCB46103049EF8270ED999E5077849A3075D899)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/mMJQntp5QeiNjcR_rg5i8w/zh-cn_image_0000002812747154.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0111C3D69C0EF5DFA8F181119144F41E69C5134EF1580470F2DC7C284943D4F)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/SgpXDNO3Qj-anTXf5Vc4wg/zh-cn_image_0000002840746997.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9A9B2CEC5FC620F3557CD306212C83D3B3080273B07154199D64D4E6B487A17)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/JbiVbn-BRIuKA9y1-O1OPw/zh-cn_image_0000002840627007.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=62744B3731BEF68B73F412E4828586E9A86C5E12CFAEBE69E5747583418E67C2)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/s-KurlbGTWSYpcYsrWcXag/zh-cn_image_0000002812587150.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3E1AB5093FD56807CE615CF56B9E8CC746927C3886B35BBFB64EFDC9936A4D7)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/9wLZB81SRzWIZLc_QZI6wA/zh-cn_image_0000002812747156.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=2630F3A0249CA3FC9B4A346C61A10689EAE77E4FF83718921250C56F6D9E4C39)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/f6QokvevS9Ca_JZb7uLJ1w/zh-cn_image_0000002840746999.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1C60CD86156DFB10C9864129236830F7C89CB9592E2EC10B2958DD19C88C2D6)|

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
|none|按宽高比最小值进行统一缩放。 同时将SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， 将SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/B34en5-LSaSuc9tRDO10WA/zh-cn_image_0000002840627009.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5B70D868C7242EB9EC66223DC58B9EA437FBEA74925C4888840E14C4CFA4403)|缩放元素的图形内容，使元素的边界完全匹配视图矩形。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/Te1wSRcUSOuFjp90MgPI-w/zh-cn_image_0000002812587152.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=C17CF61518A8694520F45997DC1591AEAF276F43CAF9B78E850EB0051BB2A94C)|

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
|xMinYMin meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/UoaJKKpWRw-riqVMjTCTfw/zh-cn_image_0000002812747158.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F4D446F478603475E1DA1A856F52C19626D3DE611E5BE08A4874FFF5233E893)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/y_YKCz35R6-nsgqYdpNjHw/zh-cn_image_0000002840747001.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=C99E2E176D3A939A5AF6264958F49BD31DF3C0D65DEEB080BC3FA2CAA4EE3312)|
|xMaxYMin meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/FWQwHyj5RdCT86xp3VYkTg/zh-cn_image_0000002840627011.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=71775E024AE32F045CB99CFF4EE0078E964FCF9DDBEB70A8F120D9DE42E5E132)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/3sRWOp-kRFOkdS4J0Fx3-w/zh-cn_image_0000002812587154.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A5A87D25EB7A914452903EDD444C50F86C70777DBD2F803C6A609DEE8EAFA26)|
|xMinYMid meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/42AouPpbSyqTqfD7FiBoWg/zh-cn_image_0000002812747160.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D1805D82EAB9414D59EEB718C325BB11FC6DBD676E009BFFA97D3154381BA43)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/9OIFOF1CRBm9AuVxOuChJg/zh-cn_image_0000002840747003.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=92DE7F2C680FE7F417E9ADAFDB0F793E017F87EF39FA943DA2A1F6E91DD926BC)|
|xMaxYMid meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/C54dT9zbRcibLDd7MzASXA/zh-cn_image_0000002840627013.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BE0D327F48DD40063B21B629244A0A2E1D619A5725C8B8E6AA4C6A5F0C4D413)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/2EzmpDRmQRyXnejbGKzJzA/zh-cn_image_0000002812587156.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=2149CEC36E3115604283568774E66A3CC1F93C79C1565D717CB370BE6B4887BF)|
|xMinYMax meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/7Qb9BRRDQ9ac5mXOgbpUng/zh-cn_image_0000002812747162.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E877DDCAF0079B512F42DE6A0C9B2070688EE867CBF56F7B64E70114DB4F3CA)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/iKlP5GK7TTC9M4RERdq2nw/zh-cn_image_0000002840747005.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C114B196408596FC149D4C513D6BED16E7AD1CB92D4283C24CF204C099D88E0)|
|xMaxYMax meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/-qI1HINkSzqmfDiKBz_w7g/zh-cn_image_0000002840627015.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=059EB6447D28E8266516AC8949B5D1187D4F4964177EA44FE5CA891C73B59B98)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/6oNDn5iRQwOllKz-dMQcyQ/zh-cn_image_0000002812587160.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EC3C86EB802D53C32C1D0AB151A436A7FA27BF28DA1AC81407519D92A477F14)|
|xMinYMin slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/-0_tePVaSTKMZwny2t4VMQ/zh-cn_image_0000002812747164.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=5720B2A8613738C17AF833598FACCE64AC1BFA8235980029A4206778340B5C2C)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/ZDT2Fn6JSlyANijBd6eeHA/zh-cn_image_0000002840747007.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=C33CB81645FC936127A74742C874EA2331421139B0FDF6FD1A90282017C09F96)|
|xMidYMin slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/pUmkcqckT0Gpoyv95kWkpw/zh-cn_image_0000002840627017.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F414A1A34443C34CB478082A00CC301341DEB88761E63B9849573A80D40B6AB)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/5u1LLZ6WSj687ysjNRTEXg/zh-cn_image_0000002812587162.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=3123AE05477263469C11A0259AC4A1AF003DD1FF79C14D9B6D0C5721DB61B2F9)|
|xMaxYMin slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/aW1jTacUSzG26KdmWyGGmw/zh-cn_image_0000002812747166.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C61DDEE7C61FAEC7B94B8A65352CD3BE12954C861183FF4A13D034208C6D595)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/GqZC9QmCSruUCaRUGIpmQw/zh-cn_image_0000002840747009.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=35D70918738696BFEC476BEC59992369DA01DECB02CF5EFA5A77A47D4CF4FC2C)|
|xMinYMid slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/iN-LYbIiTMiIFiRC0nekrA/zh-cn_image_0000002840627019.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DCCE7DEDF2EA20BD1F59B6E79125E28DDF752119B87ABBC9F4EF80CA01BCF49)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/R7gJleRwRna7ZMtVjQwHMQ/zh-cn_image_0000002812587164.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=B140DFDCCE8DBB1C4180E763E7F235E8A1E698D8B8165F94A96969EE73179DEB)|
|xMidYMid slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/8kcI0U8MQaSPUOBHMDlmlA/zh-cn_image_0000002812747168.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=39B152A66477D0D5A3A7B6C3D75554105C821BFE8ECC8FE552DE37B920EDF7D5)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/R0tMw67yREe6O0hNIHmMcQ/zh-cn_image_0000002840747011.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AC6589C197FDF5562D4DB2059E30A9A079CC003E29492F47F4C8DA3493383EA)|
|xMaxYMid slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/5qfVvKADQ-a0g-M7H3sLAQ/zh-cn_image_0000002840627021.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C292F9D50B98C0E2BE2D8943CADF73281900B5A7C5E4E7DCF834F12D759535F)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/T-5hiYj_QoOu5T5fN2DMrA/zh-cn_image_0000002812587166.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=11B0A20CEDA7C03D9E43CC5F11E144E78A30E3CE9701C4D67F5EBD8E279435B2)|
|xMinYMax slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/UOaH_XC9RXCvXqeZJjGomA/zh-cn_image_0000002812747170.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=462B21404137A32F69244D1A238640D144C0FB9924FA41BCE24312C624AD44FB)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/R-srt9LnQ9GfqEQzviAxHg/zh-cn_image_0000002840747013.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=06DE89752DF9B7B8E8DC0DC08CF8E39EDA046039BEFEB1D4BDFAE2A9778C1568)|
|xMidYMax slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/Au3PtkWrTmO6smLI86PgPw/zh-cn_image_0000002840627023.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=A86A3BCE8443131CF1E7E1CC2C735EE424B337D84B4B073593F2C344BA65F4E7)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/iESJCV5LRvK48wkhy-yCjw/zh-cn_image_0000002812587168.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=95A82F37195983177DB3CE3570B4E801F44F2A49CE00D1CC26E3606C003405D0)|
|xMaxYMax slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/RjdP9n-iTZC48jfn4BCiAg/zh-cn_image_0000002812747172.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E8013A1B4D52538402E82B88CEA1B5D5D00FFBBCADC8A449D8427E1E2439D41)|按宽高比最大值进行统一缩放。 将SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/1iT8VKCaQwG1XaGS7i1pcA/zh-cn_image_0000002840747015.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=95C4E3BD084878D3EDF3558798B01B20EB7CC2F4CAEB3B3C4448970A981C923A)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/2H7Gf4hRRgW5896R3Se74Q/zh-cn_image_0000002840627025.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=21ABAF2DEB39E4C37E5BC03F1404973D422A8A7DB9550F9355883EB56F7E7F3D)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/WRFhNUI5Q3y7cnZ7qOoinw/zh-cn_image_0000002812587170.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=537CC7F0FFD4BEB11198731E4E9F0249F58CC1791329041DCEE3017BDDE29A46)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/vzFFxqzWQjCe8c4igwTv6g/zh-cn_image_0000002812747174.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=5094DFA090DA32CE7E7B5F6D22B1EC9944CD54D090034E5AC1D1153301F62288)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/U3ZwXPtZTIiEs482OIz94A/zh-cn_image_0000002840747017.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=97075A49B59E53AB82BEE2CE2528BB6A3F31C83CDEAD81C34DC1207C8B137106)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/s_d5S_WSQiya3JQuW6d_Pg/zh-cn_image_0000002840627027.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=87DDD93281BE75856FD244966F15C1F608129CD02073766A980DD51E5819C303)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/WWkbWf3LQwy9lcaabB5-5w/zh-cn_image_0000002812587172.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=7319988121F2FA0FE58BDFB8FA1C6B4489540F98DB34A453069D8CCCF177A2D6)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/xyGspVLsS0eKigztcVgMzQ/zh-cn_image_0000002812747176.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA6D3067D907E982E4AC61C807D5000BBC5A8C40B321AB5F21270B4C71D62546)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/p4jtJo-fTJi1TrpZpgtl3A/zh-cn_image_0000002840747019.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DF2B9878EAB0B4C49D96733D4D0506758C490D3373C72B5B9A3EECCAF4B50C2)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/6QOo39F3TsazjhXoNTw-ag/zh-cn_image_0000002840627029.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3AF037B12223B9312D03E79369807C8C4534ABC88FC190ADCDB70275B6C0ACB)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/VDC6dY2KScaAcEintDc2_A/zh-cn_image_0000002812587174.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=10181D9DCE8EADF7D519DB8FF6C70FB1BBE09C2C87F7A4FEFFAA9DFEC75945BE)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/UdhkpzNxTKiVPXJ6K7yMrw/zh-cn_image_0000002812747178.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=D053725C9B16D6AF6A72EE2B06676D6894E7CFC724EC1124F50B728C3CBC62F6)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/obafFqleTGSQc6cKWCdO1Q/zh-cn_image_0000002840747021.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF9E007CC546C9FD11186748E8BD2B721CC2E1F05F8C757F060F8A94A9EC0414)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/MbY2CXFBSJexQN7gg07R9g/zh-cn_image_0000002840627031.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=F82E1D19183FF8ED265C9F1490A8A4B54D07CB1366ACDAAB209F2863F12457A9)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/xerU27k0TcSlXFyGn5CA4g/zh-cn_image_0000002812587176.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B8891BAB8DAD8D245EBD54D5FA4EB777D8B53DB059F6E67D673BC89113CC31C)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/7a2HW6ICSoeF-XsctKKxgw/zh-cn_image_0000002812747180.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=B87A950D54C4FD9B1866BBEC9F10A3D0B7EBFDCA88606F4928C8DF42EDD40780)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/6VES2eXYSSOKTXIuzFgSlA/zh-cn_image_0000002840747023.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=702794A348EB87CA0AE965EF6B175D9903A796DFBA713CD693B263C06AAABBD5)|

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
|图案不支持重复平铺。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/0M6WwjWhRz2XjRiPK0I53w/zh-cn_image_0000002840627033.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF2AF404218165409E3BCF5680BD2659CA0B484D1DD6BD766C94C2639A597575)|图案支持重复平铺 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/fFB2ObNuTYGL8p51wIUnuQ/zh-cn_image_0000002812587178.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2B1F78FF8BF8AC7897567C4DAEBF9EC5D24FB24905BD7D59501DC7A3C09C3B9)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/8QBRQ-nMSAOc181jBpKCMw/zh-cn_image_0000002812747182.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=8746987BB765796016C98350BC2BBC04B99F53EF12B2F606BF34303F49EC7969)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/bao1iPlRRAK8Lnj5aEdUfg/zh-cn_image_0000002840747025.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A1A8353A7D586108063F7DD0D19C998DCEEE66A88364253D6AFB20D47C81F76)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/FRjujrWnQsWfn4xG7np_fw/zh-cn_image_0000002840627035.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=651A5CB24019024EDF7979651AC0D18251CED154422FC556B0E3D5E09070B1E4)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/t80nPm5FREKq1HSqZ6pwgg/zh-cn_image_0000002812587180.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=F17184602B5245B073387D28D4DEBFF535ED23DB11A17B9747416917ECEFC85C)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/QmEmB5XqQLySRdGQ0J5QJA/zh-cn_image_0000002812747184.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=11CF4578AC2659A14F4651F18FE3C2B91C9F1F9649201051FC91EABC31354D2B)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/M2KMmmvdSOWkdn_avm7_JQ/zh-cn_image_0000002840747027.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D196B2D2C3924AE1B68392A5AB7E47655BDA2D0A1EF4E4DA4ADA08289A25944)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/0c5dGJCwSDihxdvnw3cH1w/zh-cn_image_0000002840627037.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AFDB11A9D2E355B3598486EBCD347DE96AA1A2ED4F5DECA06BDAA55397D1A91)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/1Hjt5GYcQ1uN8-xH0hQFaw/zh-cn_image_0000002812587182.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BB9E78926EDE7C5F2704814219DEA0B3E62E09002D9F2373DB92C5B932FC3BE)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/erobW3_tRyeTSEt8sjtRIA/zh-cn_image_0000002812747186.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C379613990934097685ACE696D205BA5B39453FC89862BBA0B836267F2E43E0)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/nsqf9lqzQ_C044oRXiDv-g/zh-cn_image_0000002840747029.png?HW-CC-KV=V1&HW-CC-Date=20261221T083148Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8CBA332383A73EB3911AFD0D191E986C8515C7F6794D298DE5E9DE1738E49EA)|

