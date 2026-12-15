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
|系统会把8位的十六进制颜色当#ARGB格式解析并显示。 例如fill="#ff000030"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/jfmCQV8USMatY-iVuxN6Ig/zh-cn_image_0000002806147446.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2543C1D1520E172B202F8422796D603C1DBB58703CF01687578DF9592F0B0AF)|系统会把8位的十六进制颜色当#RGBA格式解析并显示。 例如fill="#ff000030"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/741Rw9hLTSquPkUQxMUtrQ/zh-cn_image_0000002834387203.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=0105BAE7CDC1AD36B244EA74A042E5688BEE0BD341A04294D165ED934EE85AF8)|

SVG图源属性设置7位十六进制格式的颜色时，示例图源和效果如下：

```xml
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
        <rect x="10" y="10" width="180" height="80" fill="#BB88990" />
</svg>
```

|提升前|提升后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|系统会把7位的十六进制颜色当#ARGB格式解析并显示。 例如fill="#BB88990"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/Hk-EsbaySOuChLcfhVz_lQ/zh-cn_image_0000002805987514.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A35E9F32BFEF8F9B80313BA1932A6FD1D9D9B08A3381C3F560A90E9F7748EBA)|系统会把7位十六进制颜色解析成默认黑色并显示。 例如fill="#BB88990"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/iGK39vN1RPuHZnn3QS0EvQ/zh-cn_image_0000002834467203.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BD4B93FEE6CC45396D515B13919F1581D3D43B39D91944251934360693F8EB1)|

SVG图源属性设置4位十六进制格式的颜色时，示例图源和效果如下：

```xml
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
        <rect x="10" y="10" width="180" height="80" fill="#0000" />
</svg>
```

|提升前|提升后|
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|系统会把4位的十六进制颜色当#ARGB格式解析并显示。 例如fill="#0000"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/B8m8hf9VSSOzJR3xcOTrhw/zh-cn_image_0000002806147448.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=397E2001DB6D005F50C085609AB8ACBA37E9C500B85A9571A70CA8C2388BEEDF)|系统会把4位的十六进制颜色当#RGBA解析并显示。 例如fill="#0000"的矩形显示效果（全透明）。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/1yQGo5PZREixl_fYONgg2Q/zh-cn_image_0000002834387205.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3ED45933EF5629FD567001E4AB41C49A406894B54522D978C6A6F52DB8B785C)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/Uhztwqa6R-26L_-8DMt3Gg/zh-cn_image_0000002805987516.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=5608AAEA156732F5B5744962C259F2B8533C0A99B5280CE9E9A8943CC03329A1)|Image组件的colorFilter属性只对图源的stroke边框起作用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/HE8pixY7S4OLu9f3leYItQ/zh-cn_image_0000002834467205.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=6632DA0532349342D8951C9C89806F0790FCF58C52C18D9F1D4C40351F8919BF)|Image组件的colorFilter属性对整个SVG图源起作用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/VK-XFNqCQmyoziOLbkmLeg/zh-cn_image_0000002806147450.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=C262B5D7EAEE03DF9BB9386F3DAF91649FD64BCC166AB909841DECD73DFC3601)|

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
|Image组件的fillColor属性只对SVG图源中fill='none'的元素仍然填充颜色。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/iI4hKXSFS6mibN-pV1MhlA/zh-cn_image_0000002834387207.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=95CFD83DB763F99F7FCE891E4027E0ADBC89ADEEC96CB893B9CCC50D80FEFE3B)|Image组件的fillColor属性对SVG图源中fill='none'的元素不填充颜色。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/qgVZGmnoSuydEOVepMDiDg/zh-cn_image_0000002805987518.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=D98840EB30A7BD001EA2DDAA249CD220B2EB1479C659FE9094281224E4D47FA0)|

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
|transform属性设置rotate旋转功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="rotate(30)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/rINSXBgKQ72hd42QmXODzw/zh-cn_image_0000002834467207.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=8805304CFD39E3C1ED4367822959F7F4C65482E79E34D8A1A88473B2BEFDC040)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/_LiuA5ScTRiHCIlN7EGA0w/zh-cn_image_0000002806147452.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=44689FA17F672E29E443CE84D12B19B95486F284D1C95D48511DF745AC8C059C)|
|transform属性设置scale缩放功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="scale(0.77)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/pHWAlsNhTK6liklMSLzX9g/zh-cn_image_0000002834387209.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=709CD54E1778E97645FFCF60C1990CA461AEC6DF9A3F03479B9A6BBF3E40602D)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/7HxF6_HDTfOVZ1j35AjPXw/zh-cn_image_0000002805987520.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=263759D63FE0D6B3CAD8FA4C12ED15E5429BF2FBF94733F35458C9D1540FE696)|
|transform属性设置skewX按x轴倾斜的功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="skewX(30)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/LIBYL3wMT_-QLmHrX3li5A/zh-cn_image_0000002834467209.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AC0308E3AD328814C0CA0E5DA1C7F1EF75B7C7014A132BA6478835026C57251)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/BmkmPtH7RhWnLnwVaOEkSA/zh-cn_image_0000002806147454.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=F905D78E44D2A3CA5AC953E148F12A0079BFB4080B7D0AC3202BE1CA2B56C23C)|
|transform属性设置skewY按y轴倾斜的功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="skewY(30)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/X7N6uV5FTveC_2AV-yoOGA/zh-cn_image_0000002834387211.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=3115D9728BA1B5E6D699DE5DD2BBA62C387B460B19F6E93D154F7F974DC9CCD6)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/s9URDFLhT0uujRqjKxXeOA/zh-cn_image_0000002805987522.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=681C5B16BE578A8C46E6BECB965B650D0F43E349D2FB6C4176CBAED6C3A4BE77)|
|transform属性设置translate平移功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="translate(30,30)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/Kd30hlFYT42tQzS1SygKGA/zh-cn_image_0000002834467211.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=49CE343BAC9FB3A814BE5B901D519264873D3E3AF27E278131DB011364DB47FA)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/ucpw6RxYSvaAogVIpuRGrA/zh-cn_image_0000002806147456.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=61F7A32A92268414F95CB1973D85B12F4EDC3CCC0C6D74028579E9B6046F930B)|
|transform属性链式调用多个功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="translate(10,10) rotate(10) scale(0.5) skewX(10)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/dsUsiq5oSfepuHk_x_yjag/zh-cn_image_0000002834387213.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E4898E67C95306F1194DD7476681B5D4B1A0D7DEAA4814290A55B7CA070641D)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/mWLI3mIDTLqqU6xgG_uI2g/zh-cn_image_0000002805987524.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=87F40D2B8CB834AB9557D3D6BA9D7117052FFBDF86E662940BCD5C58ECEAC350)|

### 支持rotate旋转功能局部中心点配置

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

SVG支持解析rotate旋转的局部中心点功能，例如'rotate(30, -10, -10)'的'30'是旋转角度，后2个参数'-10, -10'是旋转的局部中心点坐标。支持rotate局部中心点前后效果对比如下表格说明。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

|SVG场景|扩展前|扩展后|
|:------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|SVG基本图形同时配置两个属性： 局部中心点和transform-origin，如'transform="rotate(30, -10, -10)" transform-origin="150 150"'。|按照局部中心点：rotate功能的最后2个参数指定的坐标偏移(x,y)作为变换中心点进行旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/HYn8dWM6Rr2p5aDnyuqETA/zh-cn_image_0000002834467213.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5CBC9EA1AF5464255E77F8C1EAEA4BECB085776CE129C2F353FBA4513FD82B9)|按照全局中心点transform-origin属性指定的坐标偏移(x,y)加局部中心点坐标偏移的和作为变换中心点进行旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/XM27nx93R4qJDK7EZk6D-g/zh-cn_image_0000002806147458.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=78DCDA22E61ABDA55A8DAF1D540C8BE1B0452810251C7D41E721B32827C5BD87)|

### 支持矩阵(matrix)转换

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

SVG支持解析transform属性的matrix矩阵转换能力。matrix允许对元素进行复杂的线性变换，包括平移、旋转、缩放和倾斜等，例如matrix(a, b, c, d, e, f)。其中各个字段的元素作用如下：a‌控制元素在x方向上的缩放，b‌控制元素在y方向上的倾斜，c‌控制元素在x方向上的倾斜‌，d‌控制元素在y方向上的缩放‌，e控制元素在x方向上的平移‌，f控制元素在y方向上的平移。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

|SVG场景|扩展前|扩展后|
|:-----------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|transform属性设置matrix矩阵变换，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="matrix(0.812,0.278,0.139,0.763,5.000,5.000)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/rOBKwFwISIucDhca5YUthw/zh-cn_image_0000002834387215.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB5A2F3AB2A6ABD9F71A1A4DA600406AD9207494CC45CF27FDD48ED7A12E34BF)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/xD2NW5fITh6HFBEW9fwPdw/zh-cn_image_0000002805987526.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F4942DCC641E7FB28A3B0B3D04F67D2506917BBB80E4291D630F658EBD47FFD)|

### 支持非法值校验

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

SVG支持校验transform属性非法值的能力。对于transform属性，当设置参数为非法值或者参数个数非法时，按如下表格说明处理：
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

|SVG场景|扩展前|扩展后|
|:----------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|当变形功能参数为非法值，如rotate旋转功能的角度参数为非法值：'transform="rotate(30deg)"'。|按照第一个参数可解析出的数值(30)作为旋转角度进行旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/59XZXfFTR0aZEYh102rCpg/zh-cn_image_0000002834467215.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDC9F1245339753F09F68CB2918B68AFDC9C2A4D6DAB9C3817FF0B9EF6A4579D)|不做旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/2buCgppbSM6-ilZdsxUJtw/zh-cn_image_0000002806147460.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC23CC3D5CCDB760342868D9323E8FC812E49039A902F0A2C0A300807071E441)|
|当变形功能参数为非法值，如rotate旋转功能的局部中心点参数为非法：'transform="rotate(30,abc,abc)"'。|按照SVG的ViewPort左上角坐标点(0,0)作为变换中心点，并根据旋转角度30度进行旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/5u8CQgoLQb2bEUF3fZhcgg/zh-cn_image_0000002834387217.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6475A1ACF75295EA6F169B2C444BEF4D47339027CAAB3DBA4E39A5DA4E74266)|不做旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/q2TixPO7QTGUvv_GsJVWqQ/zh-cn_image_0000002805987528.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A1E7C03580CF7D690350BCC442210B72D500205E0E845C8BA0908AC7F1E1114)|
|当变形功能参数数量为非法时，如scale功能的参数个数为非法：'transform="scale(0.5, 0.5, 0.5)"'。|取前2个合法参数作为x轴和y轴的缩放比例(0.5,0.5)缩放。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/k_7m6qLLRiq4MU1oFdPJAQ/zh-cn_image_0000002834467217.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A5AAAB3A4B0DC02EBAB48D7CC03E515A108E413DA063CA90AF248DBA638DE22)|不做变形。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/LTVfePOpTFmDM0FWYwJxEg/zh-cn_image_0000002806147462.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=161E44DCBED3D735CCD306E68D0DB6428702F2A9A425D2857BD4F2780867A6EA)|
|当链式调用多个变形功能，其中某个功能参数为非法，如'transform="rotate(30) skewX(abc) scale(0.5, 0.5)"'。|不处理非法的变形功能skewX，处理合法的变形功能rotate和scale。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/chjl6dXCRqe25L2GdjKpig/zh-cn_image_0000002834387219.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=94752AC12A609F00D65BC183BC86F20AC210238E3A2B644429C769730B64EC74)|所有的变形功能均不处理。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/xhLDXSQkT5CL2xVLvRqlGw/zh-cn_image_0000002805987530.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5A7326226EA18F57A121477E5108CAD0D847D72F46678D42FA4D5670957B318)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/POEnK4VRTJie3yicIoS40w/zh-cn_image_0000002834467219.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9F2EA525C37A61A67D446DC3A7F82427264FE93CC06523C8A21663D4A75972C)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/juWhW0UfT8KpyRSwBrlVcA/zh-cn_image_0000002806147464.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=9261A18D5DD831F70CC58DC29FA38B5A43F108887D7E13B1A6AAD4E03D4FF5AB)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/wogBcMqpQzOV7H9u0jaDlg/zh-cn_image_0000002834387221.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=63940D4B1A9BB6869EE786E8808BAE4EEF7B5DFC56961294BA7118F241F34613)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/APjc8a5vTuyCcrpkAUV0nQ/zh-cn_image_0000002805987532.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0DECF9D746118C41294BE17BB3F543EF58F3FC2FEFCF9428F739D7780767A5C)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/8dC_tkL3QKGF523vpOlyYg/zh-cn_image_0000002834467221.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D0FAB8B0CCDFA710009D5563CAF3D24F4EA51D1FFA9B0B21CAAC5D494C56D00)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/Kyp8xF9YQTSIYuCd4mjn1A/zh-cn_image_0000002806147466.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A12705D513DCB6CEC3EF39616D2DA0393B30B5CBB07EAF85DB6D6749C42A4B5)|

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
|none|按宽高比最小值进行统一缩放。 同时将SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， 将SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/cIVewy1pQpeYXf3y75X0qA/zh-cn_image_0000002834387223.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E166BD635F99C17713A7891695A4B6BD0EE9DF9731296A9A41DBF8EA672FE18)|缩放元素的图形内容，使元素的边界完全匹配视图矩形。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/LhmfUftMR--VEEmhaDBFeg/zh-cn_image_0000002805987534.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDE9C48FDF9DB54766EBF9E2FECDE56E2050479C455693A81B0D8DBCB4781A77)|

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
|xMinYMin meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/zpSoKmoHQIq5wgVHLZTbjA/zh-cn_image_0000002834467223.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=76DB3CC590D7F0B2602A60F66DC5397E20B76983DAB1CDC9011C5FF7939AFB54)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/zmNeqVbtSciknAziT1ES2g/zh-cn_image_0000002806147468.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=9285BA2CBA11F8A5A482616DDB43E39D44F192631C60B15B190C7B1A8AF346B6)|
|xMaxYMin meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/aSRkV-XjQQ2BwqjOgqYr_Q/zh-cn_image_0000002834387225.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF94589994644C1E5350678AD62B6DC1F9AA90DD553CCBA61FB6CD6A84B02458)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/0dMsJz3BSCWFtk3LQDtcMA/zh-cn_image_0000002805987536.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DDCA479FEE39B1A8105481608D20106D556EDE0AFEF66F2EEE6CAF5BC6F29BD)|
|xMinYMid meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/y2oxANQ2RyK9i3bKSnSONA/zh-cn_image_0000002834467225.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=FEFE89305578457139A62419071F6A0C0CE0AD1132AA6E00A3A118728E8CE205)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/5QvyYEvRQk6LunjaCPbmcQ/zh-cn_image_0000002806147470.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF55A1B26D899FCFE3899EDDA04EF882989C52C5780535C8D01D2E855B6D93A1)|
|xMaxYMid meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/RKVifp9eREuHo4-QdhEfOQ/zh-cn_image_0000002834387227.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AB0FE195839327E7B5813EEEFF44F1B4413A5912BFAA672D7097DFEA9395ED1)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/10PCwnYRRqi9twIAxNEFNw/zh-cn_image_0000002805987538.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B8D98DF0AF7A6C5C0E868272941E75E9BB2E20F5DE33343EBA4168F1A421B48)|
|xMinYMax meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/Aqy63eDtQSKyItV1cqNOgw/zh-cn_image_0000002834467227.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE17F7700750847F8F4C63AF037B95DC0F1B02216DF06D1D6E398A3B694F7B6D)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/dvtEJptFRky37f41xGCi2A/zh-cn_image_0000002806147472.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=44F155ADE59DB7998CAB74B93F985148C72E120519D841BBAAB0CCB65689BBEC)|
|xMaxYMax meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/tAMdGblDSu2RuNntOO8toQ/zh-cn_image_0000002834387229.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=34EEF7D86F7B41819CB8F9B669FAD0AC5845DB25958FFF6AD0F7F0A762F1790F)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/tdtEJPcnS0aV6cZzki5qng/zh-cn_image_0000002805987540.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BE09E32E51A9A8EE2AE7A633827A460348556696288C26884682169D532F7C1)|
|xMinYMin slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/W1_WY6bYT3efIaIbaz-LUg/zh-cn_image_0000002834467229.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD445E3CFFC8E6883ED81A810C8AE19432924813AA82EC802F59305C3B62665A)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/cQc7FFsWR7CYmTpzkPLqCw/zh-cn_image_0000002806147474.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=0278CF085D92D8F3B2D8176E3583FEFAB2DB0604B6BC1A31ECC7F8F790A57CFE)|
|xMidYMin slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/a3O0Rz5nRXKuf9y4aWGcLQ/zh-cn_image_0000002834387231.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=F96D374E7C3CA990ADBB01A5445A78703D3B5233E9FF9A2508C1C032CF2CAF13)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/k3VdbiwTQCqRpCDRfOhEmA/zh-cn_image_0000002805987542.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=668E958E73EF0A6E703FA26AF111AF17AD2D04D7D89AA194F3FC8B7481E078C2)|
|xMaxYMin slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/n33aQx76S2-g_xxkq5eB6A/zh-cn_image_0000002834467231.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACE92C965672E7412685142047BF4897E032E8960622C5859325A22372FEACB0)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/HjLg-IQzRIe-dqJK5GD_yw/zh-cn_image_0000002806147476.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EAD0BF5A577DDA39CB9137E5504EB7899516491E85727EDDE53BE5BCD6EC24C)|
|xMinYMid slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/oCB0ISqtTh-mGgGylCN4Gw/zh-cn_image_0000002834387233.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=716DD7AFD071BE4A63D2421BDFBBCD3C2A6D3FE5456C7A62059029637363AF57)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/RpaBKgb-QmeYeU4yWKlclw/zh-cn_image_0000002805987544.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=C51328C17721C69BFD4C62E659EA15EDBBCCA2BA9DC8CD0AF19C924648B2F48E)|
|xMidYMid slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/uSVOUg0ISLiiPctCodj90w/zh-cn_image_0000002834467233.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=9724B7AB326DDEE14AD0A1E5B0855DB51002D5BF83B12C346D5E2987000726FC)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/G_oKEH2WTy6z-6IwevoGjw/zh-cn_image_0000002806147478.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=721D12761645B54DA83C88AF2B01860EF522358C5467BE59E17D620CAB5FC092)|
|xMaxYMid slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/KdKUVWVtQtW1twj6N3rS8w/zh-cn_image_0000002834387235.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DA41C2A2254F5B7A6934943BDF0E7F7CA834A360C955C91EBDDE50A1754C861)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/sLCpaAzZSVyCGyNffBLmVg/zh-cn_image_0000002805987546.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=6597B479EA33DA643A4C7231BE4EE9CA47FED7A1C9A616C498C3DDBCCD0E8C90)|
|xMinYMax slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/NDkOi6UMQEC08_eUTnPcfQ/zh-cn_image_0000002834467235.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=667887AD1A235B7B86669F335FDAA73FFA5637E9003EAFA893AC60CC4255F3AD)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/ju4wtcovQr2vdN3hmx8c0Q/zh-cn_image_0000002806147480.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=230BE98AF2A9479BA23F2BBB9CF17291939227ADCA0AF68373B8969E5D2CE776)|
|xMidYMax slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/Y6ZAfhqUQCCaRTAafnNagg/zh-cn_image_0000002834387237.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=16E54DEE72193D30769EE90950162C7B28BF8F5749981E074B52A31DD1B6951C)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/v-4Pa0B_SZ2asAfwPM-qGw/zh-cn_image_0000002805987548.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDBBAB22A6AC79370CD6D4EA889E7DEAF1026D0EB4968B4C9589E1A48B6E2C78)|
|xMaxYMax slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/dpWfCshTSj2yMo9h1AKcZg/zh-cn_image_0000002834467237.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E84E08CCCFD848C10C079261BBC4AA24CF9999EE502E3F31F1E4BFC08625EAF)|按宽高比最大值进行统一缩放。 将SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/OS1sMwH7Q6W3DSw1THm4FQ/zh-cn_image_0000002806147482.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=682DF17FC9C4D2A93EDC984443C344663A23EB8D5E0410E0576D4720E62EF482)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/z3SyiLfkTYSHuCif8-UqDw/zh-cn_image_0000002834387239.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C87B441A22EAA29A78B646D8CD335B5097831CB22A9F31261CCA6368BEE99CC)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/9u7VGPM-Ty23Frzfr9KL6Q/zh-cn_image_0000002805987550.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEFAD9CE881E7EA0A97296844BA40DA78C05D0AB12BC6314FE2ECE02CC9A4C79)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/iHBqMMEeTxGr9DpEtH5G2Q/zh-cn_image_0000002834467239.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=B23510AECBA0184931FB5B29EEF8587FF5CA2DDD9D6ED268FC29026BE859E36E)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/2cfcUpfLTyaSjLdoWlT3xA/zh-cn_image_0000002806147484.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=028C8DDB999C6D45DFF1E5CF53278FE17E6741F1FBA076FBAB497A0643E7BCD1)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/5RefkpP9SzCBQ0MLtTRZLw/zh-cn_image_0000002834387241.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0BB58D2CA22B7C9D650B0FB398F41CBA3455B9319F093C62ED82477E6D29D7F)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/YXB-MgXTTY2mOuNUj4-Tuw/zh-cn_image_0000002805987552.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=66DF6384FC5FBF661AC7CA07D1303F4EE9363D85C3CB52B20916881E5C772E51)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/OX23HKM9QomfBRz1XRgX4A/zh-cn_image_0000002834467241.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=46396B7B804384A965105EA8A13FBEE7C2EA9C2AB79440D3EFC6148D02D82998)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/zxfWMdnHSZqVfLR7FRRuBw/zh-cn_image_0000002806147486.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4E223DA56D9E31FAD7620E0398D65083BD06781AE0E726AB4278C3930D4C67E)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/kqhyXbRbTDWCXL09kzWaWw/zh-cn_image_0000002834387243.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BDA24289BDD1D5B4A6B700375199E167736BE7C8BBF8E9B41B493DD9FC739B7)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/F-6U4CO_T3WAMgql9GYsXw/zh-cn_image_0000002805987554.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=30CEA763845756B9B2CA93AC71FE81090A934C7F2747EAD8321953AF3206DB52)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/AIknzye8RwSlEluUYbmEPA/zh-cn_image_0000002834467243.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A192CAAD13A701643C3020739535FD2CCB7DFDE7D08AFBC3CC6BA899E7B65C9)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/KEonZ-2eReqgAQutBFbrBQ/zh-cn_image_0000002806147488.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6EC93B22C6AF1ADB3714CDBC2ED05127089B6F548552ABD22E0A9DF69DA2D75)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/36H8aTC6TxyV6_I1D5w6JA/zh-cn_image_0000002834387245.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0E83400AD0168C1213F1BF90F74C6FB979E8C7246E6005C19F6900716F1A21F)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/5rE3yrvNQDWvhBnca866xw/zh-cn_image_0000002805987556.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=4682E42913DBF8DCAC8CFF0E2C02978D472AF288076B9F1FA24F0244CC3E148D)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/ypps_wEcQMiVBIacMcCHJA/zh-cn_image_0000002834467245.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED12833EEECE3460883A3D2E2C4B66488CAF54BF346AA52B6E73AA15187ECE40)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/ACT_MmsYTr6ts7nx9X_JcQ/zh-cn_image_0000002806147490.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB7BC38F6A9EC607438CBF70498FE5B2E21547B166CB2DCB6736737D1A4FCB8E)|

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
|图案不支持重复平铺。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/Zt7fdwbPT2qOz0MsnJU4Jw/zh-cn_image_0000002834387247.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=614771EA89CF603064D70B5C25F4FF2C65E6B17FDB3C01BA11F93A4F4E7173D7)|图案支持重复平铺 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/G0gEi-F-Q7-wBgCTzl-bdQ/zh-cn_image_0000002805987558.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=D649737857EDA1168B5CF784EE9D45B54092711ED8D00C212807A5DC0DF95761)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/Z7kto0jdTeaHcFXdUEh06g/zh-cn_image_0000002834467247.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=889EFCEF9D03D52318F19170600E3E83348A8FADCC9A04BA788BDB588A85A524)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/zCfoC1E4SbKwfRaTbb_U2A/zh-cn_image_0000002806147492.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=3ADBD0D3307A491C0174364050E9F5156D749DF9131B6A01DC08A3EE2808FE1F)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/5O8MP2LhQMOc2uh_imYHvQ/zh-cn_image_0000002834387249.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=3271847B0652B2F65A98BEBA25A419479CD13DED71D26833E9A949FB6061FC2F)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/S-wsuKFQT12BBurHdL19aA/zh-cn_image_0000002805987560.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF7E06D494867DDF77398617F5657F262C0106B4FC9573AFCBB865B74B11FD89)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/RitZXYJtTpSuE39aXhUt9Q/zh-cn_image_0000002834467249.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DCE0854C554CA442C7C32A9CE24BB4D42737295C509C904916073A513C23E85)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/DNruZImZQE-CgxHah9ipmw/zh-cn_image_0000002806147494.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB25328FD7E2C030D9755999867F17B0E2F119F1C4D6B9158C9852BC83EF1861)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/Yw-QtZvFSAST_7T2qlr41w/zh-cn_image_0000002834387251.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=10F8BDBBFE72704480F1455FCE3D68CDD40FA870852A28B46CEC0A4ED4D4C953)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/rlTWgBOYR_ehtViW-i9Nng/zh-cn_image_0000002805987562.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7EA45035514D6915221AA94E080155BBFD1F646E1BF9009B960428964CF9EC0)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/hdM-WJ-HRuyg6bpq0w_G7w/zh-cn_image_0000002834467251.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB2A87D0FE99A7B820CFF984744E59D0E8B5D3288DBDC33FB0ABDCC62090C191)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/a0IyLI5sRy2NSyM1GSmPlw/zh-cn_image_0000002806147496.png?HW-CC-KV=V1&HW-CC-Date=20261215T061754Z&HW-CC-Expire=31536000000&HW-CC-Sign=38E252ACD316D48ADA8C2A1283A5CBF6AD783CE3DEB1BF326A006C4F554985ED)|

