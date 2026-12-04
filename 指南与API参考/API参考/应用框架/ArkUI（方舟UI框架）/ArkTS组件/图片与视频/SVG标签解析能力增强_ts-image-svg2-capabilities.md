# SVG标签解析能力增强

> phone | 2in1 | tablet | tv | wearable | lite_wearable

从API version 21开始，当Image组件的[supportSvg2](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-image#supportsvg221)属性设置为true时，将启用SVG标签解析能力增强功能，该增强功能主要包含SVG1.1规范中的以下功能。

* 易用性提升：SVG图源颜色默认解析格式从#ARGB变更为符合SVG标准规范的#RGBA；引用的URL类型进行严格校验；Image组件的[colorFilter](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-image#colorfilter9)属性对整个SVG图源生效；Image组件的[fillColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-image#fillcolor20)属性不对SVG图源中fill = 'none'的元素填充颜色。

* 仿射变换能力扩展：支持变换全局中心点可配置；支持rotate旋转的局部中心点；支持矩阵(matrix)转换方式；支持非法值的校验；裁剪路径内支持仿射变换操作；组合场景支持仿射变换操作。

* 解析能力扩展：[viewBox](#viewbox属性支持对齐和缩放规则可配置)属性支持对齐和缩放规则的自定义配置；支持裁剪路径单元的解析；支持渐变单元的解析；支持遮罩单元和遮罩内容单元的解析；支持图案单元和图案内容单元的解析；支持滤镜单元和原语单元解析。

* 显示效果扩展：分组标签g元素中透明度opacity对整个分组下的多层子元素生效；增强g标签内clip-path裁剪路径规则的处理；pattern增强平铺效果和偏移值处理；线性渐变和径向渐变增强平移和缩放效果；mask和filter的参数异常时默认效果变更。

## SVG标签解析能力增强对SVG图源标签和属性的影响

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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

> phone | 2in1 | tablet | tv | wearable | lite_wearable

SVG图源颜色默认解析格式从#ARGB变更为符合SVG标准规范的#RGBA；引用国际化资源标识（IRI）类型严格校验；调整Image组件的[colorFilter](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-image#colorfilter9)属性生效范围；调整Image组件的[fillColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-image#fillcolor20)属性生效范围。

### 颜色解析格式变更

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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
|系统会把8位的十六进制颜色当#ARGB格式解析并显示。 例如fill="#ff000030"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/AE4-Kky-TKmcc8epd7SLMQ/zh-cn_image_0000002797993820.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FE0361756C2C6B47A4608DF123B07ECCA0BF5D92FDF47704ADB0FCD56BF1BEA)|系统会把8位的十六进制颜色当#RGBA格式解析并显示。 例如fill="#ff000030"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/ZQV3FsqdTtKs7RzdzQ7Y-w/zh-cn_image_0000002826633691.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=CEB03DE9369FF39A4B6E87667EBB82D91D818896F46D75C21EE23D3379468FEF)|

SVG图源属性设置7位十六进制格式的颜色时，示例图源和效果如下：

```xml
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
        <rect x="10" y="10" width="180" height="80" fill="#BB88990" />
</svg>
```

|提升前|提升后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|系统会把7位的十六进制颜色当#ARGB格式解析并显示。 例如fill="#BB88990"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/hF86QjSzQ4eoZVWmexUkdw/zh-cn_image_0000002826513753.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AF2203FD39F304CACD6DD907868E72A41DE26256AEAFDC3CB53976826280CCD)|系统会把7位十六进制颜色解析成默认黑色并显示。 例如fill="#BB88990"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/M0bp946cSTKikNMlhiqt4A/zh-cn_image_0000002798153756.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=9509EDD1048686A1D655201C9DDB99CABAB42833754E01A63BC219F4B03C794B)|

SVG图源属性设置4位十六进制格式的颜色时，示例图源和效果如下：

```xml
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
        <rect x="10" y="10" width="180" height="80" fill="#0000" />
</svg>
```

|提升前|提升后|
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|系统会把4位的十六进制颜色当#ARGB格式解析并显示。 例如fill="#0000"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/gOQizubDRASVrH0df0iseg/zh-cn_image_0000002797993822.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=058146250919E70E39AE7D37C873FB69E60DEE913BAF0976919C0A6DCCE4BF1E)|系统会把4位的十六进制颜色当#RGBA解析并显示。 例如fill="#0000"的矩形显示效果（全透明）。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/l5H_1FdfRnGdKOjEjU83wg/zh-cn_image_0000002826633693.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E38E0FF3F273AE4744B76CFE1EAA8834753A3B0A9EB8C5826BFAC6345C6DD14)|

### 引用国际化资源标识（IRI）类型严格校验

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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

> phone | 2in1 | tablet | tv | wearable | lite_wearable

Image组件的[colorFilter](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-image#colorfilter9)属性从只对stroke边框生效调整为对整个SVG图源生效。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

|原始图源|提升前|提升后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/WLZarYa8Q5mL-6YRF3xzRQ/zh-cn_image_0000002826513755.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=626E5AE57A4CA24C8DC39BF609CE5F568BF92AD19A67EBDF948FF989B16950D8)|Image组件的colorFilter属性只对图源的stroke边框起作用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/3KzJR_udTyCo-bqBjDgFBw/zh-cn_image_0000002798153758.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A9EDF41FF1EE4963226BD1C37CA2755D07A986F0CCFAD51568D34A32C1841E4)|Image组件的colorFilter属性对整个SVG图源起作用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/lI7zYQdVQuSd3FJbMOpkDA/zh-cn_image_0000002797993824.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=1886492FFB2905D92C141404E570C05DA59A8C975603FF44BAB39B5414F09E99)|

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

> phone | 2in1 | tablet | tv | wearable | lite_wearable

当SVG图源中元素的fill属性为none时，Image组件的[fillColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-image#fillcolor20)属性从填充颜色变更为不填充颜色。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

|提升前|提升后|
|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|Image组件的fillColor属性只对SVG图源中fill='none'的元素仍然填充颜色。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/-lOBe2pqTL-szd9X9Gk62g/zh-cn_image_0000002826633695.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCD65E642A943750AB0BCEF600F4B43AA55B1D00274B975AEA4A11EB376065DA)|Image组件的fillColor属性对SVG图源中fill='none'的元素不填充颜色。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/u6qWEyHvQzitVHiuNVs9Dg/zh-cn_image_0000002826513757.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=63977FF6FC1F78838AF75C1956214740195842EF8AA7B9E07F21A121E829E37E)|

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

> phone | 2in1 | tablet | tv | wearable | lite_wearable

对于[transform](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-transformation#transform)属性：支持变换全局中心点可配置；支持rotate旋转的局部中心点；支持矩阵(matrix)转换方式；支持非法值的校验；裁剪路径内支持仿射变换操作；组合场景支持仿射变换操作。

### 支持变换全局中心点配置

> phone | 2in1 | tablet | tv | wearable | lite_wearable

SVG支持解析transform-origin属性来配置全局中心点的能力，前后效果对比如下表格说明：
> 说明
>
> SVG图片最终显示效果受Image组件的[objectFit](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-image#objectfit)参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

|SVG场景|扩展前|扩展后|
|:------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|SVG基本图形配置变换功能和transform-origin属性。|固定按照SVG的ViewPort左上角坐标点(0,0)作为变换中心点进行仿射变换。|按照全局中心点（transform-origin）属性指定的坐标偏移(x,y)作为变换中心点进行仿射变换。|
|transform属性设置rotate旋转功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="rotate(30)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/Nyb9rp-MThu8nsT3x3ZmXg/zh-cn_image_0000002798153760.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF88ACF31A8949BF71F02B0B99B0377D71D8D4D9650FE1D2D286B8F3E2F65766)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/l_VidWugSZGTlkmNdT7CPg/zh-cn_image_0000002797993826.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=06157E1DB97EC705E7AC5528592F530D4D1179805BAB11A7974E483D7E77B423)|
|transform属性设置scale缩放功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="scale(0.77)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/DiLzdMXkRbe0wBQDmUOErA/zh-cn_image_0000002826633697.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE85DE43158CA3E70ABC933A1F7757CC8387AF6AEB0CCFF5E75616E7606B698D)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/yZu8cqxGRYq6qTw5ma7YrA/zh-cn_image_0000002826513759.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CB745D2344F5C2AC36FA3E74190CD03D92E30E364AE2FB9F250416BC19FC149)|
|transform属性设置skewX按x轴倾斜的功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="skewX(30)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/uU_eXQHDS4COVpsg0sxwHg/zh-cn_image_0000002798153762.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=A461C3A0F5067FB620FA71963FF1C4D760E1C21CA609B7128E13FA7811A7FA39)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/YW3OopWJRneaScHVImD5OQ/zh-cn_image_0000002797993828.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA66ADB77CB40F35AE33E755CEE5DEBA7DC163E0256D31E55A984DCE227437B8)|
|transform属性设置skewY按y轴倾斜的功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="skewY(30)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/0WQKu5XdQ6Cr3UwMhn--ig/zh-cn_image_0000002826633699.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=88B6B2561C96A6177DF4952CB191781F0C127B4B7EA5CF541375E8B1DAD5D3A7)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/qimUkc6tSnWIO6-N6i5c1Q/zh-cn_image_0000002826513761.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E88C60804E2394A96DCDF6D6BEBD3036376D3CF5BD84CB5C78D02941D4972E6)|
|transform属性设置translate平移功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="translate(30,30)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/nltNBzmrTZ-UN3EpE8elKw/zh-cn_image_0000002798153764.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2E8A112038A8BCFA4ADF4BC6A2492701C8ADC6865B4ED3A445A1B745BAF22E9)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/9BtY6I-aS5WdvJFzBUftsQ/zh-cn_image_0000002797993830.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCD2103E8D7D3003769C8ACB2F98235B1A7D157DD61E8D2FF1E6F1FBDA842927)|
|transform属性链式调用多个功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="translate(10,10) rotate(10) scale(0.5) skewX(10)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/xqDuhC6sQZKd2A0DsiWU8g/zh-cn_image_0000002826633701.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDA65176E7FDC63BFB493A8B7952C6B912A7D102D9D65A1E843CD336D4194870)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/z-UnOX9uSH26E2P9VHl4HA/zh-cn_image_0000002826513763.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A0F5B3E5C6CFDBC08641ACA21B2359C53B343499A591808157DCE5EB723763A)|

### 支持rotate旋转功能局部中心点配置

> phone | 2in1 | tablet | tv | wearable | lite_wearable

SVG支持解析rotate旋转的局部中心点功能，例如'rotate(30, -10, -10)'的'30'是旋转角度，后2个参数'-10, -10'是旋转的局部中心点坐标。支持rotate局部中心点前后效果对比如下表格说明。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

|SVG场景|扩展前|扩展后|
|:------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|SVG基本图形同时配置两个属性： 局部中心点和transform-origin，如'transform="rotate(30, -10, -10)" transform-origin="150 150"'。|按照局部中心点：rotate功能的最后2个参数指定的坐标偏移(x,y)作为变换中心点进行旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/2rlhCiCqRCK-idT4fGiomQ/zh-cn_image_0000002798153766.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=98A2CE370FCB224E6DD85F593C34D34ED75FAF26463E2D6B5AC785A821272A23)|按照全局中心点transform-origin属性指定的坐标偏移(x,y)加局部中心点坐标偏移的和作为变换中心点进行旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/uDQD8RpKRbygrkp7LsFFJQ/zh-cn_image_0000002797993832.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFEEDBF51C46F5836B5920DD4ED98F04242C73517418E2ABB7DAE7F8941BE22F)|

### 支持矩阵(matrix)转换

> phone | 2in1 | tablet | tv | wearable | lite_wearable

SVG支持解析transform属性的matrix矩阵转换能力。matrix允许对元素进行复杂的线性变换，包括平移、旋转、缩放和倾斜等，例如matrix(a, b, c, d, e, f)。其中各个字段的元素作用如下：a‌控制元素在x方向上的缩放，b‌控制元素在y方向上的倾斜，c‌控制元素在x方向上的倾斜‌，d‌控制元素在y方向上的缩放‌，e控制元素在x方向上的平移‌，f控制元素在y方向上的平移。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

|SVG场景|扩展前|扩展后|
|:-----------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|transform属性设置matrix矩阵变换，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="matrix(0.812,0.278,0.139,0.763,5.000,5.000)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/Vtku_D4gSWiqDi4BZ_vmIA/zh-cn_image_0000002826633703.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=159C6A3671513BBF61CC1CCD334FE1446F4117BF44F08113111797DFF0360084)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/LpZwoojdRnOQDs_Hb3AwVQ/zh-cn_image_0000002826513765.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBBD74DFD9695A251FAD3E49C43A760F318CE3140030C014294404400E8F08DF)|

### 支持非法值校验

> phone | 2in1 | tablet | tv | wearable | lite_wearable

SVG支持校验transform属性非法值的能力。对于transform属性，当设置参数为非法值或者参数个数非法时，按如下表格说明处理：
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

|SVG场景|扩展前|扩展后|
|:----------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|当变形功能参数为非法值，如rotate旋转功能的角度参数为非法值：'transform="rotate(30deg)"'。|按照第一个参数可解析出的数值(30)作为旋转角度进行旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/52LO4BmzTqexkAZlaLV8WA/zh-cn_image_0000002798153768.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE7331C24F8288DE2CF84925C382AB05C6AD86E4E541575C180033021997AB4D)|不做旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/OErXDyWWSdi9Cq84eYjrKQ/zh-cn_image_0000002797993834.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BCDCA1BB3D85CDB3C144DA1CD6E90585BF3FDEDE7419E0AB89B97CF063F6E9A)|
|当变形功能参数为非法值，如rotate旋转功能的局部中心点参数为非法：'transform="rotate(30,abc,abc)"'。|按照SVG的ViewPort左上角坐标点(0,0)作为变换中心点，并根据旋转角度30度进行旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/-GlGCLPITT2kS892wWuwCQ/zh-cn_image_0000002826633705.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=4439E15F689895410744137023AB0E5681D7C79A7D2BC8FA4DBCACA28A18A7B2)|不做旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/w3TxYpSPR4eQ4WWLfmiSAQ/zh-cn_image_0000002826513767.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=75F07457AD71F4E37A017EB32DFDA32EC22B4031D77FADB8E6281A51AAF2E021)|
|当变形功能参数数量为非法时，如scale功能的参数个数为非法：'transform="scale(0.5, 0.5, 0.5)"'。|取前2个合法参数作为x轴和y轴的缩放比例(0.5,0.5)缩放。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/KMwUEuLCTlSjJAqat1BQfQ/zh-cn_image_0000002798153770.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E2EAF2CA72359044315525E209132124D72708CD8764E0EEB390092D484E32F)|不做变形。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/9EARe7PnSDy4yy6AkV72kw/zh-cn_image_0000002797993836.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=B98CF4B48F39306B9324F4E430E335097EDDAA3E9D48B3355BFD47250A035CAB)|
|当链式调用多个变形功能，其中某个功能参数为非法，如'transform="rotate(30) skewX(abc) scale(0.5, 0.5)"'。|不处理非法的变形功能skewX，处理合法的变形功能rotate和scale。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/-QJyzMePS8OAmnTa7dRwLg/zh-cn_image_0000002826633707.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE53FA2758041C8A97C03869718747B73A6AFDB049719C249456668FF7AAD1B9)|所有的变形功能均不处理。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/1j3MkfQfSYiy-4AGicO31A/zh-cn_image_0000002826513769.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E10C8700462A993D4D3E5B99053B7418F71F5047C9CA79BCEB0B91977034BD2)|

### 裁剪路径内支持仿射变换操作

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/oNTU8ignRCO3akgTY7q4IQ/zh-cn_image_0000002798153772.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE6A05BC26EF041EBC3471A70CC6549CACCCE5B8076B14A4FBD59621993CAB69)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/iaWbR7R8S3KJZzTWgIM8RA/zh-cn_image_0000002797993838.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAD23C61198F016964DEE43792EF5EACAD86190052D89142660E395D50E00F3F)|

### 组合场景支持仿射变换操作

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/c0GeimBgR3CDEZAAPCK4XA/zh-cn_image_0000002826633709.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C8B7366B4F1E3E5CE7CD25DF79DCBE82B390AF5ECCFB2007536D2065816B759)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/wDmoiwVmTvWgqx8ZkDrn-g/zh-cn_image_0000002826513771.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=186018931C29FDDD7AC1270129DD47F65EBCCF402D860A7459DCF0436118E408)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/8fULcpQCQG6f-6fyNQ7E5Q/zh-cn_image_0000002798153774.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4F052F65D2FAB556B5812061FBC46E28853F8586F96CF2AA7F37956663465DD)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/WlNMv4JZTUenQ2hJhyM4hg/zh-cn_image_0000002797993840.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C4C5F71F8A61F3FBA51257D00E9658CB12BF3B24C18BF2162E6F2785A0777B8)|

## SVG解析能力扩展

> phone | 2in1 | tablet | tv | wearable | lite_wearable

[viewBox](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-image-svg2-capabilities#viewbox属性支持对齐和缩放规则可配置)属性支持对齐和缩放规则的自定义配置；支持裁剪路径单元的解析；支持渐变单元的解析；支持遮罩单元和遮罩内容单元的解析；支持图案单元和图案内容单元的解析；支持滤镜单元和原语单元解析。

### viewBox属性支持对齐和缩放规则可配置

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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
|none|按宽高比最小值进行统一缩放。 同时将SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， 将SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/id6Cggj6S6upz8bopabcUQ/zh-cn_image_0000002826633711.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F4CE658EAA7D3089D5F87304D26C90BBBDF75EF8487A0480538B5B300D950DF)|缩放元素的图形内容，使元素的边界完全匹配视图矩形。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/DieiBDlfRi6xFOHQhKz5oA/zh-cn_image_0000002826513773.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=1568F966AC3FD77760FE112527E6A64282F10DA6F4BB0C0B598311712ABF7659)|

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
|xMinYMin meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/PjThsLyJRWKc5Yl3qUSKSA/zh-cn_image_0000002798153776.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A88CD3ECE97B9443F941A2EC482853025D857D66B9EAE31F6CF8122738775D5)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/AgyycQ1_QXqstcPG1rpIUw/zh-cn_image_0000002797993842.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D769F6356F5B5749FAF36432823EC4D97C0F1B40F0308F4DD5B6B7CBE302E9D)|
|xMaxYMin meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/xzrteIegStCYVfwzfkosfw/zh-cn_image_0000002826633713.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=D50564C61EF2A5C8817FE813641F25788063031E49D5374BA2E22846242A67BB)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/96vnsluQTgOlf2OC_wvYgw/zh-cn_image_0000002826513775.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5F8D13C84C33508266F97928D82D77ADB7A3FFFC74D13304585574213D4C8C0)|
|xMinYMid meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/MOys6LLTRbi4h20HZhDSTw/zh-cn_image_0000002798153778.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC6D1716A23A086F1B7CFA445616551398A0904DF343312A450FB1F9B6E728C0)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/d3MHt5hyT3OYRVFc7ksXCA/zh-cn_image_0000002797993844.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=E85D790072C460E54A8C470683155486152C5F71E62BB2E42E992536999767B4)|
|xMaxYMid meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/PzLQS_6jThm4yLQ-vBi2TQ/zh-cn_image_0000002826633715.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF4E37BAF85CB76C118C6212E8EC32B4FCD4A8C0158DBAB7CCE88387DA46D108)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/xDFEJYvFQy2sTrApWI8qBg/zh-cn_image_0000002826513777.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DC87468E5B1A580F5B6240EE43D6C8E129D270F2EF30B80DCC7C8A8198D2ACB)|
|xMinYMax meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/VDaEjF3vTEK9Nn_L5DNE-A/zh-cn_image_0000002798153780.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A3169FB30AA111745FD0208E51F3F4C66D9A09C56CB10626CE189DC496DAD76)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/lvF6hu6TTvemcUv54Q7_pQ/zh-cn_image_0000002797993846.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=15CD2A4224A5E33AAADAFF44DB005A749DCDA81E62E0B5AD66A382F4ED2F8D18)|
|xMaxYMax meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/J-J8bUJ1QOCdjDOMuvc8sg/zh-cn_image_0000002826633717.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=23587A63A001B38B65025884FA86726BB5ABCB7CD5CEEB5A6FD9D3DD1857889D)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/hM53CGJeRTeywBbmOOEISA/zh-cn_image_0000002826513779.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CD72E947522AF5C32DF9AE9154CD7D0D45C3CD425F772F237E00A863F45A432)|
|xMinYMin slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/u63_mH14QwSAhVuIhv772w/zh-cn_image_0000002798153782.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=3131B8DFD4B2C7205B9F865B566F0A7BB1A34A334E08038F77C575F9C56BF0F4)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/ylUcnmIsRUyA39pLht-OOA/zh-cn_image_0000002797993848.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=226F92ECC30188FCF6CF51839A3C9F44E15B22330357DCB5518D903B4BB18E29)|
|xMidYMin slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/QAZDaI7bSRC5La5SzWhYJg/zh-cn_image_0000002826633719.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=0460DB80E402884AE5A78CB0727C5E789D9B4627D9921E6059FFD4F256531A75)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/qDjO1vWbRbCyF6CsHaCzvQ/zh-cn_image_0000002826513781.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FA72620163C6F9DA8A5A370B1178A47E2E38948ADA12C6DB0E1F5EE92EEA0A8)|
|xMaxYMin slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/LccttUmeTB-BoHxPeEaqJg/zh-cn_image_0000002798153784.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E6622CFFA39730B37C3B4143AD4BC82FFFDA5691E67B09B6EB6F1B97E2B4ECA)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/4EieukpFQNW0BU8_zbog-w/zh-cn_image_0000002797993850.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A7CCED9EAA3FBE5C53087635C3650577C715770E2B5BF3DFFCDBEA31FEA2254)|
|xMinYMid slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/2IV0t48HT8uEtBagDJUPWA/zh-cn_image_0000002826633721.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=485D8835B53131B8464B4ACA833FD3E4443F80B5E09DD356AB85CE269E6B6DD6)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/PmO9rmIDT9WvU2suzjVziw/zh-cn_image_0000002826513783.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5AFD1BF44F9E35AD73A63AB0EF629230E7DD95552602D5EE3387AAFE793FB3E)|
|xMidYMid slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/TU0r4-N3RaWQzHW22HsnwA/zh-cn_image_0000002798153786.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=3EC3BD33B23E2109F2EBDDA1F61D8ED003C24F8EC8275032A2540CAFA9D13AFC)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/zE40jO14RwarRnvTayPbPQ/zh-cn_image_0000002797993852.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=DECDA38E6CFFEE07513F66E6D9DB9054F7286C9DFCCD3EAA70D7F4AE7458A444)|
|xMaxYMid slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/59_uYMU2RjeiaMWr9GgrqA/zh-cn_image_0000002826633723.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=17D4CC4F0572912BA1D9A58E418CFCAB69082A3C90380FAD17EC451E80C8F412)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/yYH2JU05R4u53LE4akKFTw/zh-cn_image_0000002826513785.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A9AA6A870529C82FFDC487BFB3029237A10FF3D4338F997D0C15615845CC5D3)|
|xMinYMax slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/_W9XAKPETOC9T-XtqecRuw/zh-cn_image_0000002798153788.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B86A180A0D8A825F1C392D22178DCF7E8EA41AC2D2998222FE1F2E42FF65CAD)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/mJ4wTdo2Ra2h68ALrzYR1w/zh-cn_image_0000002797993854.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=71D10FBFEA68257DB24E56FDA15CDACC60CAC42C2D88E78807D3590FCE1AF666)|
|xMidYMax slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/kBLC6wJyQuW0FS4fFuT8bg/zh-cn_image_0000002826633725.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=580F6408FDB710285C1AD2F2971738F41BC1FD7FB3AD3A73905690448193D14B)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/fsX3v0smRXSE87buUjQXlg/zh-cn_image_0000002826513787.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0B5A85A5F9219008D17E2854E0E87B4A06CC35D8A5AE994276C01CE4E1A5408)|
|xMaxYMax slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/w-GKs9d_Sc6gCSuBJAF-UA/zh-cn_image_0000002798153790.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAB8B08107CB54BE2EBB039E4E3655BDFED6F1C054A62EE9AA8350D13F0214A1)|按宽高比最大值进行统一缩放。 将SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/c911uQwUTz-oc0HfEgy2ew/zh-cn_image_0000002797993856.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D701BF150C7962B0CF7F1784F5881A742812FDC7D557F3C5ED146C1E79CD97C)|

### 支持裁剪路径单元的解析

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/UVtVwswFQMSnIAa28W4WRg/zh-cn_image_0000002826633727.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC0FB3BA050BFBFA51584439810078DF10404BACAF43B8BC550A68D51AE01AFB)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/PwcwHrgcQtS2_qlo88C_OA/zh-cn_image_0000002826513789.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B9D0624448F5DD653A63EAA5294B2DAC586683C49F73D06F0EC4AD46AE2FDBF)|

### 支持渐变单元的解析

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/EBOeZAyARS-n0kh-QNZm7w/zh-cn_image_0000002798153792.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5AF62E21BCB22B3BDC914821A14CC180B39C4582DB684241FDFF722F7B51C97)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/eIlj4qAUQtugcGwZ1Duzyg/zh-cn_image_0000002797993858.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=277888080207E144E2D161EC4C3B1EFDBC936C0DA069CAA83EF3118702BA83D8)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/QuRW4ivrT7K3f0A2ES7nVg/zh-cn_image_0000002826633729.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA7600F760119F6FC0B4BB8DBAD907DD06A16C854BF06B546D753358BF10CED0)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/h18lyRjeTkGTQyZzG4iOtA/zh-cn_image_0000002826513791.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=22C032C3253D9F26BC2A48DEEE3E2DE14E78B6A2EE7811A1BEAE29D490D7E1B9)|

### 支持遮罩单元和遮罩内容单元的解析

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/5-pZ3OuAQZm-OITsqJDz1g/zh-cn_image_0000002798153794.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=22369E72E9C5864A26680199FEDE9D72342F60CFAFB5941FB47E5B3DAA67AF26)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/5snwUXBOSGmdRBP0F_umTw/zh-cn_image_0000002797993860.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=E602CD38216B947C1F23F33FA914B57910CC8212C76B545DEE62F77B05398D93)|

### 支持图案单元和图案内容单元的解析

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/BU8-qIeDQz-oKEGgTyaJtg/zh-cn_image_0000002826633731.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=961CD350E11F04BB38A8C8CCC5B477BB0A1ECF7DEF494D0840B0DB43C17079DA)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/KJv6xjevTmGi2V6IfU0zOg/zh-cn_image_0000002826513793.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D9E1009AB47D01605B0A59CE9299B1FB18920A5E8D40F26771814015361699C)|

### 支持滤镜单元和原语单元解析

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/ZArXE2MWTi-7TzdDpuko4g/zh-cn_image_0000002798153796.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6C4B68B108139841CB8B4AD1CD3BE632EF4D80412BEF7A38C24B523EDE9282D)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/XUnz_AjTSeGTsddwirFbyg/zh-cn_image_0000002797993862.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1E85719DD331090C8758840A1ABC50E12DDEB0E95C3F43AFB2F6ACED01E6395)|

## 显示效果扩展

> phone | 2in1 | tablet | tv | wearable | lite_wearable

分组标签g元素中透明度opacity对整个分组下的多层子元素生效；增强g标签内clip-path裁剪路径规则的处理；pattern增强平铺效果和偏移值处理；线性渐变和径向渐变增强平移和缩放效果；mask和filter的参数异常时默认效果变更。

### 分组标签中透明度

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/9hp_spo6QB6y7ua_R7XPxw/zh-cn_image_0000002826633733.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=97E8676B1F51779CD71A60BAFA95E763A1FBD64CF9D3B435F574400840DD75CC)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/hyUflkTYRr-NQUm-PJND6A/zh-cn_image_0000002826513795.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=62DC323E7676573C43551CC5539CF96A74EAE3AF8C2B2E8244AFB6A2378FE412)|

### 分组标签内引用裁剪路径规则

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/pFIfFaP7RiSSAFPrc0PMzA/zh-cn_image_0000002798153798.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB5B29A979F217E79E1B650F875C74A762F9063503760D90C05C3C48CA39B659)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/Ho0F9__WTB2__jH7a7_8CA/zh-cn_image_0000002797993864.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=DABC47A5FF0FC03E5ECA774248B9C1A94849139A0EA33A586B1CB2B201A8E701)|

### pattern支持平铺效果

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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
|图案不支持重复平铺。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/rOOInkiDRKSFQZW0Dku5lQ/zh-cn_image_0000002826633735.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD75FE8C996F1C79CC815CA032F7D41A572F9979165CA8FD5683E7C6683A8449)|图案支持重复平铺 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/eubVgKI2Q2-ZNaxphvYeBw/zh-cn_image_0000002826513797.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=D46D327D5074E5B3040FAA81FDD6204F7C2677E8F3BF9FE2277C0838866440A6)|

### pattern偏移值处理

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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
    <image id="image0_0_37" width="120" height="120" xlink:href="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAHgAAAB4CAYAAAA5ZDbSAAAACXBIWXMAACE4AAAhOAFFljFgAAABZWlDQ1BEaXNwbGF5IFAzAAB4nHWQvUvDUBTFT6tS0DqIDh0cMolD1NIKdnFoKxRFMFQFq1OafgltfCQpUnETVyn4H1jBWXCwiFRwcXAQRAcR3Zw6KbhoeN6XVNoi3sfl/Ticc7lcwBtQGSv2AijplpFMxKS11Lrke4OHnlOqZrKooiwK/v276/PR9d5PiFlNu3YQ2U9cl84ul3aeAlN//V3Vn8maGv3f1EGNGRbgkYmVbYsJ3iUeMWgp4qrgvMvHgtMunzuelWSc+JZY0gpqhrhJLKc79HwHl4plrbWD2N6f1VeXxRzqUcxhEyYYilBRgQQF4X/8044/ji1yV2BQLo8CLMpESRETssTz0KFhEjJxCEHqkLhz634PrfvJbW3vFZhtcM4v2tpCAzidoZPV29p4BBgaAG7qTDVUR+qh9uZywPsJMJgChu8os2HmwiF3e38M6Hvh/GMM8B0CdpXzryPO7RqFn4Er/QfBIQM2AAAHoklEQVR4Ae2dT2wUVRjAv5kFW5RkV1uFxNhuYmIbTbrQgx7AlR7kYihcPGhsXALcbMQEgocm0AQPhoMkcqvETXowkQu2t3oobOGgB2B7oiZqiyER0pLdBKRN2B3fN8uQZXb+bLfzZt/7+v0S2jLbbZv9zfvee99731sDAkjN5lKPE5CzADIGQBos8a9GGph2sGh/NOzPt4STIlTgyupQftHvCYbXxc7ZXNpKwI9C6D5glMcyIG9WYNxLtOm+0DGX+7Jqwk2Wqw+GJaKscNZRyB13P/ac4M653GmownnRrFPA6EZKNMrvXkCHdTwL0dhyUS4w+mPAV2vZ/Pnal1DrczEsc8slQ8mowm7sk+0QXU3AaZZLipQ9SBYY9ojZhL+BIce2KrxsQoJHy1TBHIZpWbALGJKIbjdjio8ZYEgiMpBpsy79yFDDQsEMaVBwGhiqcAumDgsmDgsmDgsmDgsmDgsmDgsmDgsmDgsmDgsmDgsmDgsmDgsmDgsmzhYgRG9nN2S2vwE9Hd2Q2vKifW1pbRmWVpehUFqAzYj2glHkF69/CCM79tqCg5j89xpM3r+2qWQbHVexeFBPxnoPCrn7n7XWZimUbsOxPy7aLZs6WgrGlnrp7VEY2N4DG+Hs0mXx7xegjHYhGuXODJwKDcfNMNZ7yP7sJxl/D0aH4sM7MP3gBkwt3wTdSGw5vOsMaEKUch2yqX77c6Hc2C8vra7AiZ6PxMCtBz5+9T27ny8/+Q/mH/0DuqDVNGnirSORynXAlpxN9jdcL5Rv2/21A/7uib6j8LPoHmT8HTLQRjC2Hqe1yWCi74jnda/wPdw9GHkkkYU2gnHELBOUNbJjT8N1bMUlEZa9vh8HeqqjheBm5rhR/R4vpldueF7HUbzsG2+jaCF4uGs3xAF2ARmPqReOov1oZR4eJ1oIfl9i3+smm+xruDZX9s98OZk0VVFeML6AcbaQgZcaW7BXH1yPX2hXAeUFD4jFgzhJbm28mcJSmjg+UDVM83Khi1SiNVGqTplYcEQkuQUz7YAFE4cFE4cFE4cFE0d5weUnj4FpHeUFh2WRomb+UWPeuZk5bjnmv7NZlBeMWaQ4JXtlrXo7uwKfg39f0IJEO9GiD56r21Uhm6LHdhyv/HQ9uGasKloIvhrTC1jbIN/4uz5IBq9mTS/fAFXRQvD0Sjy7GQs+kSJse26hrO5Gei0E+7WsqJm8f73hGm4ACBpkYbWEyhvotZkHT967DjLxu4m89mnVc/aO2hvntRGM+6JkjqaxysGLA12Dvs9RvfUi2ghGud9IKjNBSV4RIpvq8w3P+BzVWy+iVary+7szMC9hvunXesd6Dnlex5tt//y3WhSvaZeLPrpwMdJQbZeUerRebLl+G+0xkuhSmaidYEwlnvzzJ4gClHTyL++fhWUyXuANgZFEF7RcTZq8d23DZZ8oF8OsVzQIKpOZeqBuUsMLbZcLsd/cyNwYW6533rlb+WqF9aD1evCFFkMlLgxM+aQXL4VUDg6/4j9tUhGtBRdbrNP1G4njokLY7siRnXthVOFKBjdaC251s7nX5nYEB3B9v5+EYwvB53ece/NTabXKUaO14JHX9kArYLF30M2Bg7gw0diSF949Z9cJY0JEVbQ6wqEeDKcT/UehFTrNrbBjazJ0lQpb9IW7v9pHOeCig9dNUasr3mvfNLUzuVZAJbQ7Zcep5ouibNOZKjWbtECROMIOCs12ClOM8GUvjjSLNoKjFOtmvQek6SRaecEyxbrBefXZO5ebFo3JkLGeg4Fnh7RbtLKC4xTrhpJo5QS3U6yb9UpBwbhBIKggPG7RyghWSayb9Upx0p1hoqPIqYfRdsH4YmBm6DPxYqh8mAmyXtHDXYMiKfJJ6J4uPBhVFm0T3MxdrirrEd3M8YsyD0WNXTCeuTEqwrCOYt00KzpMMi5Z9ovMmYw9Z7EJxnQeboHJxngkUlw0IxozbzOZU77d0LGFH6QMvKTnop27d2bga5JyEeeQUsxN+22zraU9ZwJ/hgykCsa79rfBcbJi3Tii/bb7YF477mpJaYLtwzrfGVV+ZCwDXGnC0bMblHsh5v1c0gSH5WqpgwPJjEdVol92rPhITvmpFMHOEtpmZ2Rnc8cTY2p0WtLbBUh5z4ZscnP0uWFg2csJjy2+OOJ2ui58e4ApieWnUgSHVcRvFvy6KBxsxQWfskMcFkwcKYLjnuupigqvgxTB8w/1eV8hmahwdocUwTgVoP6WcWGoUj8sdbEBR5EHunZvumzW0tqK3XpVCNFav/soEw6PoonDgonDgonDgonDgonDgonDgonDgonDgonDgonDgonDgonDgonDgomDgheBocoit2DimGBwCyaLcGsaFiwBQxMLiqZlwC1gSGJU4Za5VoE8MFS5YsJQviRi9RVgSGEYkF8dytdG0UYFDlsAJWBIYLuswDh+bQtG04lq7QKjP6LvHUen+PWzefDjofx5gyVrjyUcrgmXzv8N9zdsm80dr5hwWjyQAkYbMCwbLrmI4fXNnbO5dNWEM+LBz4FRHgMHyWIc5YTl5x4LeiKKFp/2WSbsEj8kY1mQfvpQGph2sIgfjFr2cdGqQHEbQL6EMyEf/ge9rhOytvtnwQAAAABJRU5ErkJggg=="/>
  </defs>
</svg>
```

|扩展前|扩展后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/axwU-bZuRAG8np_Cn7Z8LA/zh-cn_image_0000002798153800.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=31F22A50AA5C2872F44D5AD37F266AF13DA0FA6A9DE2D90373BB365AD43976E4)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/zMtnMBhvSIyw9WY74g-aNQ/zh-cn_image_0000002797993866.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=11359E7AC1572253AD255B49834C258C8B9BF9829E8B6606C61A701B1B26BD64)|

### 线性渐变

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/w9duxX4RSSSsqci2q7olBQ/zh-cn_image_0000002826633737.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=95B58FE8B8E06D4DC4758268CC1717924465C02A6FC521D157D8008DBA1D3A82)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/Xn5KCCXETOuPsKwRhsFIaA/zh-cn_image_0000002826513799.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=33812A2E083AB63539E090D12A6B698C5FB838E03514705EB2811AAA56CFBDF7)|

### 径向渐变

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/K1sBTZofRtKNBP7n3Y-a3A/zh-cn_image_0000002798153802.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDF39460C7EF9618CB3209D822F4581ABF9F136AB00499227EF931F648407D16)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/OiPrLwzJQem5J-LA86e98g/zh-cn_image_0000002797993868.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=46883131E7D461340A2EAC7A6228E47F50020CCAAA7251B56EC5FAAFF8A30E5B)|

### mask参数异常时默认效果变更

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/rDJkyPXgQqu54mfihM9K5w/zh-cn_image_0000002826633739.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=A147ABC02161EC90EACD2048771B447C0BF0B418FB9B4B4DFCE40FD657B46F17)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/pKYfZOKlTZCrOzljMIX05Q/zh-cn_image_0000002826513801.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCA2D2D2F3317C4CA7BC2AB0512609B1702022C9D7970A7843B547F36E185CBB)|

### filter参数异常时默认效果变更

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/e_zwCouKS9SujfkfxBVvjA/zh-cn_image_0000002798153804.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=98F073BE6329B0F49D1B0C4BD171E0704F1A2E075EA5187C0C97969E63771E60)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/GG9kISTERv6bQ_Ix_yMj6Q/zh-cn_image_0000002797993870.png?HW-CC-KV=V1&HW-CC-Date=20261130T072815Z&HW-CC-Expire=31536000000&HW-CC-Sign=15810BBCFEA0AE1543E86BEF7E37E6F9011BA41C7EA8AD076993A82D9004C841)|

