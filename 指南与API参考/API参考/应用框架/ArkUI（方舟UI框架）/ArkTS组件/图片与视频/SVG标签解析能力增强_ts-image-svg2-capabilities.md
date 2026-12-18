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
|系统会把8位的十六进制颜色当#ARGB格式解析并显示。 例如fill="#ff000030"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/_fHGWtDmQV2BQsoxIGh2ag/zh-cn_image_0000002838485903.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEA6AD234FB3C34D45E76E755E9A6060A6920A3486B5239AEBF63FAA0F50E9D5)|系统会把8位的十六进制颜色当#RGBA格式解析并显示。 例如fill="#ff000030"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/P89XqlX8TtqIpwfwyHRFUA/zh-cn_image_0000002810365976.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=32511A38FF3B228DC7AD358682EC5047E0B513F8BD22CE905577CE65D8466BB6)|

SVG图源属性设置7位十六进制格式的颜色时，示例图源和效果如下：

```xml
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
        <rect x="10" y="10" width="180" height="80" fill="#BB88990" />
</svg>
```

|提升前|提升后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|系统会把7位的十六进制颜色当#ARGB格式解析并显示。 例如fill="#BB88990"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/E8cKajsPTjqspNKE-r7IbA/zh-cn_image_0000002838525875.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0996813E335F980EB587E7914FE48B2E55E1C9F8170F8F1B42F21EE7B5666FF)|系统会把7位十六进制颜色解析成默认黑色并显示。 例如fill="#BB88990"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/HgmNuYgiTZOdw9O43y0reg/zh-cn_image_0000002810525972.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=6346BBB8C50E154A2814EE973B0FEA8BBFF945DD0E7ED508DA7A71575D0B6961)|

SVG图源属性设置4位十六进制格式的颜色时，示例图源和效果如下：

```xml
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
        <rect x="10" y="10" width="180" height="80" fill="#0000" />
</svg>
```

|提升前|提升后|
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|系统会把4位的十六进制颜色当#ARGB格式解析并显示。 例如fill="#0000"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/4dhxgbfIQEKb92t_i0KAvg/zh-cn_image_0000002838485905.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=20E84A15C9606E6AD454FC6D5456F36354F180B6489D3D4CC8625BA95DE6B99D)|系统会把4位的十六进制颜色当#RGBA解析并显示。 例如fill="#0000"的矩形显示效果（全透明）。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/hRVOvBWkQ5Os-mMPLrDv0g/zh-cn_image_0000002810365978.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=077F1425E017A95674C747003B3465FFF059891BA4284A8DB329F21553949BFF)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/iTe7CMPHRJeB34HSEN3IRw/zh-cn_image_0000002838525877.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA9CEB2D4D183A4516442304CFDCBE9CE7713C70E9136B037444B70F8A478754)|Image组件的colorFilter属性只对图源的stroke边框起作用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/_-1Yj__vRrikG1yOolnZgA/zh-cn_image_0000002810525974.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=68F0827E74F7E185BF0A74DBB11CAFF7427382EC2E5915BBC20BF652662E1DEF)|Image组件的colorFilter属性对整个SVG图源起作用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/qPXjHKWfQwyRLqS5lslhFg/zh-cn_image_0000002838485907.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=E20843FDBB164FA32835E2B8F7CFC4B0B3707C748DF8F62A1E6B349B67580BC8)|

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
|Image组件的fillColor属性只对SVG图源中fill='none'的元素仍然填充颜色。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/8EiTz5NxQEKb2bX3z3W12w/zh-cn_image_0000002810365980.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4543AE6A9A19E6E0FA4D6DAB98C873FDB840C10B2D07F7E8CC9FA92D9E5BAC3)|Image组件的fillColor属性对SVG图源中fill='none'的元素不填充颜色。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/SiWkZ8duQmOgc93fcCbQVQ/zh-cn_image_0000002838525879.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB029952429495F269CEB8DEBB9E4EB23B89FD7DAECC8CCB59269CEDF70253D0)|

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
|transform属性设置rotate旋转功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="rotate(30)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/oZ1q8PMTShqhEXxLIWnJbg/zh-cn_image_0000002810525976.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=5492FAD2487FF50E803718A33559380246640A588D31084B2B8B18D1BF911A33)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/ENJl8g8_TT6-rXuQP71l9Q/zh-cn_image_0000002838485909.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=D67E981409C2A66EA6EEE519367DD874B62B6FFC20D4A9D843631BFDF79F7304)|
|transform属性设置scale缩放功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="scale(0.77)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/HtCGQd6_T0KEqAREhOUwxA/zh-cn_image_0000002810365982.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C31AC1EC9E94E746566BFE58D0CC091B46E004B04419DC472ADD0218FF6D555)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/ZL-H6DvLRs-MPTkHn3JFIQ/zh-cn_image_0000002838525881.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B25CD82E2E796439055EF6409BFC7A45115FA6D6FA58FFF5A4EE2B4FC9FF5A5)|
|transform属性设置skewX按x轴倾斜的功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="skewX(30)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/I2HiNuJfRKeK2E_Dr3IOyg/zh-cn_image_0000002810525978.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=53B7D4CF951CE06E15DA8B3D96476F6A0D38947EEC060E75D0BE2F75D3D0EE25)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/5hlN94niTDG-17UZ4I27OQ/zh-cn_image_0000002838485911.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=001B6558C2AF4A2C50403B6E2CB44575010AE36B4A27CD765B70AE7039882BEF)|
|transform属性设置skewY按y轴倾斜的功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="skewY(30)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/faDegIs2SoWzur3_laVv5A/zh-cn_image_0000002810365984.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=253D01567EF1019295089D860F4B96D7DA771E58ADA219C52E5284595A77D2EA)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/4dFXUpafSLStFdFnXznRjQ/zh-cn_image_0000002838525883.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CCD967D8B6A6F28173C3EB3386DE66FC6428718375F037E4490D1879292A509)|
|transform属性设置translate平移功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="translate(30,30)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/0QWjSAzhRteOth9RFHtjww/zh-cn_image_0000002810525980.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=A49A55556AFFB84847A6410A2EFB8E9AE2C9DC6174DF210CEC420AFBE4519320)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/Kf0EvmKkQ_i_GHniXSKOwQ/zh-cn_image_0000002838485913.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=C54DE13550FF876808BB36387162E7C50A626B582E0A99C6A0F2CD59E4BEB97F)|
|transform属性链式调用多个功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="translate(10,10) rotate(10) scale(0.5) skewX(10)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/HFaZzvYCTD-az3Iw-EcbzA/zh-cn_image_0000002810365986.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=E732756B84CC5100233349CDF39FBDF9AD84E25700066504A1926C8B54F98A1C)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/e2AK84xeTEeaR1TjuR9dSg/zh-cn_image_0000002838525885.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C54DE4199A3D6CADE21097F4A9D9783483E56539A475759B55587FA64AD7F5C)|

### 支持rotate旋转功能局部中心点配置

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

SVG支持解析rotate旋转的局部中心点功能，例如'rotate(30, -10, -10)'的'30'是旋转角度，后2个参数'-10, -10'是旋转的局部中心点坐标。支持rotate局部中心点前后效果对比如下表格说明。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

|SVG场景|扩展前|扩展后|
|:------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|SVG基本图形同时配置两个属性： 局部中心点和transform-origin，如'transform="rotate(30, -10, -10)" transform-origin="150 150"'。|按照局部中心点：rotate功能的最后2个参数指定的坐标偏移(x,y)作为变换中心点进行旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/LEHk-v8pQt-ywaLMc7RiWQ/zh-cn_image_0000002810525982.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AF446CA4D61576A8B905549CB46F99A567AE9536B59517A6791ADA385FBD292)|按照全局中心点transform-origin属性指定的坐标偏移(x,y)加局部中心点坐标偏移的和作为变换中心点进行旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/7IMKFGo-SXmUr6itF2TXvg/zh-cn_image_0000002838485915.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=03648CDB73C22679CF7C8E43B4C602456AEDB96FA55ADC6577D09E1C84AE0438)|

### 支持矩阵(matrix)转换

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

SVG支持解析transform属性的matrix矩阵转换能力。matrix允许对元素进行复杂的线性变换，包括平移、旋转、缩放和倾斜等，例如matrix(a, b, c, d, e, f)。其中各个字段的元素作用如下：a‌控制元素在x方向上的缩放，b‌控制元素在y方向上的倾斜，c‌控制元素在x方向上的倾斜‌，d‌控制元素在y方向上的缩放‌，e控制元素在x方向上的平移‌，f控制元素在y方向上的平移。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

|SVG场景|扩展前|扩展后|
|:-----------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|transform属性设置matrix矩阵变换，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="matrix(0.812,0.278,0.139,0.763,5.000,5.000)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/oT1eo8vMTx-adNNgkVIxYg/zh-cn_image_0000002810365988.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=573D011DB82E1238760BA0E3140F4C2B7AE742CE845D0801D623C3A321C1ACB6)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/RArlsOudSouuaNpPwMG3xA/zh-cn_image_0000002838525887.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C0CDA67B9920690ABBC9CEA8AE142682A2489397CB697F7E294F037EA6FECB6)|

### 支持非法值校验

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

SVG支持校验transform属性非法值的能力。对于transform属性，当设置参数为非法值或者参数个数非法时，按如下表格说明处理：
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

|SVG场景|扩展前|扩展后|
|:----------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|当变形功能参数为非法值，如rotate旋转功能的角度参数为非法值：'transform="rotate(30deg)"'。|按照第一个参数可解析出的数值(30)作为旋转角度进行旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/7yw0-tQ6TiCpvXt5BsUiMA/zh-cn_image_0000002810525984.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EB663A7979194253A778CDF1787886F38CB9FBF2988B7C7FDC761A399347947)|不做旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/Iz3sm9xQSDKOxibl-V3dSw/zh-cn_image_0000002838485917.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=97327F386068AAE00DDCC8CBC63D8357092CBDDC1EB7C0CC6B55D54DF9A118EF)|
|当变形功能参数为非法值，如rotate旋转功能的局部中心点参数为非法：'transform="rotate(30,abc,abc)"'。|按照SVG的ViewPort左上角坐标点(0,0)作为变换中心点，并根据旋转角度30度进行旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/x2Yqhk_KReOGiTFWolOB5g/zh-cn_image_0000002810365990.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFF6BE1DA1E47DE568D0585D73E912E8FA55ADA89CB9CB1666E15CA93D63D557)|不做旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/9v2bT2cVQpavUFnSPA0QBg/zh-cn_image_0000002838525889.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4296CD6BFFAC0A56CE3341620F0F2BA6C7741023CABC03DFA64E663D4336104)|
|当变形功能参数数量为非法时，如scale功能的参数个数为非法：'transform="scale(0.5, 0.5, 0.5)"'。|取前2个合法参数作为x轴和y轴的缩放比例(0.5,0.5)缩放。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/5UFE3_v3T_28oTX7NpVV6g/zh-cn_image_0000002810525986.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC136126C0FC5C8D77948953A4F53F906E52C98EEBC700E64394D04B13CD50F1)|不做变形。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/XGq7-hezTOWW-fpZQ3uU1w/zh-cn_image_0000002838485919.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=F740B601B5C1AC2C8D2505B6D76F1E6ED7E2DAB273389088B8641E70E1CAA777)|
|当链式调用多个变形功能，其中某个功能参数为非法，如'transform="rotate(30) skewX(abc) scale(0.5, 0.5)"'。|不处理非法的变形功能skewX，处理合法的变形功能rotate和scale。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/hlwsIp0TSz233H_99pIXSw/zh-cn_image_0000002810365992.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=C33E7E6462A51DD9CD7138CD13A179188330203240F271600CC05F94CBB804AE)|所有的变形功能均不处理。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/9hOvMb8ATnqeCT1iYtGrzQ/zh-cn_image_0000002838525891.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=587DA181DD86040C40DB5753AB55666D419FCFD553E531DE8E90D03EDF7189EC)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/ejyCQ8HSQLy3DACv6MAXHQ/zh-cn_image_0000002810525988.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F7E6E606AEF7BE366BE007F5C18D10D26A01D44C7D87D584E24429CDF006AAE)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/9uQ4uN8TTiez8qF9H9Fa3w/zh-cn_image_0000002838485921.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECD49B94BC65C3A509865A316252477B82DCC8DA47DCC72C60D029530FA5A2D9)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/8g390qXXRtCtDShLkgfqvA/zh-cn_image_0000002810365994.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F98F106EA74BA27CE626E436DB0C58152C4C2532686518A1C83CA0BD6A22858)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/c93TzvmUSNCoEb6rCKh_VQ/zh-cn_image_0000002838525893.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF6A8D8EC946C2C24AB14F0EC288E28423058FB0BA07A1D38461C822E5A37D89)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/UI2vCLjRR9GAK4sXKXxRIg/zh-cn_image_0000002810525990.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=83CBF42D3A6E213DEBFACA7AE161359F431B7821FE404871C549AFF2D5011BAE)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/xnV0dl3ySFG2CgByzihtYw/zh-cn_image_0000002838485923.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5C114374CC934E2F6D23D4467AC12BE863C20E62EEDE25BFC01E333B256B17C)|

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
|none|按宽高比最小值进行统一缩放。 同时将SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， 将SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/bfkVLLfpRDaly0MMHEl-YQ/zh-cn_image_0000002810365996.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6C03778534C55AADE936ECF67CEC4E8DEBB8A2AA360A759C1D4FC56C50A9CAE)|缩放元素的图形内容，使元素的边界完全匹配视图矩形。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/vwyPkAy1QlGmMlnDl1NiSQ/zh-cn_image_0000002838525895.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=141DB90894FE30E5D86FE512C2357113D19929645519C4D1D523C3EFDD2D5236)|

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
|xMinYMin meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/zhzHdMV_RDyaVmULGE_J7Q/zh-cn_image_0000002810525992.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA1B6E9257D6B35F0CAD8767AE6433D99526B1B639183AB9F595E7165E6D808C)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/INoLXDsfQiGCnypYEUPeFQ/zh-cn_image_0000002838485925.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=A516748B81F2C05F65865F2FDDE1DD1F3D8E1E40E1FCEFF9F5F15C368445279B)|
|xMaxYMin meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/DKAAbTzHRsCFN7i8z_AKDA/zh-cn_image_0000002810365998.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F375CD4EB3A5DA114532D5C916EB3D8965A1B498D40D6121C368557BF9AA637)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/0nCIdohuSneH7dEeaGYzLg/zh-cn_image_0000002838525897.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5B011ACF39AC561D01A3A84CD2F96216C4C5EDA859F7CB6B5F16EAB0B61A57B)|
|xMinYMid meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/3IXYiK4HQmyJw6fMe8dwSw/zh-cn_image_0000002810525994.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5A0E9CF5448ED6C9A9F8A3B25AE3EA1352D63EB473E1D479B4EFC83C6FC1F99)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/3ytdkth-T9yxsYBEW1PQ5g/zh-cn_image_0000002838485927.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=CEFB69622A23E1124FF545A17536644493B1D2238DA2A57833676B0095230B91)|
|xMaxYMid meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/-xu5oKYKRlWi35EFtqBwcw/zh-cn_image_0000002810366000.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=099FC4E4E6F0848020CBB8C97483944D861D96C85C614CED4FBA45841054FEF3)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/f5OC1dTiS9OUwRKEalMWiQ/zh-cn_image_0000002838525899.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BAA8EA8E9D428AAD7A6EB9416CC601C04C538C225AF347F2CB2389B49AB3C4B)|
|xMinYMax meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/Wz4iVKsDQ6u_XVYfqAnzLg/zh-cn_image_0000002810525996.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=A57804B64B02E4FF41E69D85669732912AB5882606BE13DFB321A126A4F710C1)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/cfeDk_QcQdiR2JctkJJ90w/zh-cn_image_0000002838485929.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=95CD3BD0E51325A33175B0E4156C380BF27DD74E59DDFD72C45DFD9A4292F55B)|
|xMaxYMax meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/-1NWgdsmR-qfD_CSVFkRsA/zh-cn_image_0000002810366002.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=79273415AF303BF1ABCEC77E22BB63DEFD964EB046CC9CD54A9FF2A14709D4C8)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/i8WiFIwyR3GZjW-kMxQlrg/zh-cn_image_0000002838525901.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=54E2B40872278F90467D1FB1DFB4F16103CABF5B303776CC48336EEFD93022BA)|
|xMinYMin slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/_hI-bhTiS5Wtd7LotYbRcg/zh-cn_image_0000002810525998.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A7EDD26E70CA081692233C4B202DB2565CED3809C4C7B2AB17F08172324C9F3)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/-fvp7DDiRzC9Rz72bh1LXg/zh-cn_image_0000002838485931.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=75C863937CDE0CC6EFB68BAEF6BEB15BA40DFDF442724C646A0BFE2FD193A1E0)|
|xMidYMin slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/mlpx4bJHS9avjeiIFXgGEQ/zh-cn_image_0000002810366004.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD51B9B4CED314D7438F2EFCCFED8BBE003B01C31980FEB6C5070D96E36DF7FB)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/kRQ9PWTmQUGQTQCgzTxSgw/zh-cn_image_0000002838525903.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB7605E89DCC4FC80EAEAB5CD4E4E485965FBE64F5B0E23A33AC9B4513D0F527)|
|xMaxYMin slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/h1vqfSrQSJGnXFxYP7ux6Q/zh-cn_image_0000002810526000.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B349154C10E4DE9421073744E95318F6492E032B8013192513746DA178EC2A6)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/p7bn-QE8QgKXsV4a9h0BFg/zh-cn_image_0000002838485933.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1777C97D2E6ECD365AA133B7F5B62415BE7FAFD04D021A82C1CFAB58E76B6B7)|
|xMinYMid slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/bo0i1fnDQs-b05IHHv1LrQ/zh-cn_image_0000002810366006.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A58A44C81843D45F37472F37AB82ED6BE7888EC1A4976CCC41EEF42A2EC6FA6)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/kH7kIAv0Qg6ewmTavoflNg/zh-cn_image_0000002838525905.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=436779A7613D9F1F88A0D5BCFA158E579B4C86C8EC46F5EA35A0A3A57E4DBB23)|
|xMidYMid slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/QA3QW3r7Q_WFf7tBx-jPeQ/zh-cn_image_0000002810526002.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC5B82D71BCDC0BD676B02D8EE80A248ED8CF66A149A90ED34D344725D2647AF)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/RkgNv6RJQ5eoImrp0u09MA/zh-cn_image_0000002838485935.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA6DF2B1FDEFF06105E67FB334A4D0335AAABC53C030E8CA53188C2144B411BC)|
|xMaxYMid slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/IyizUxC7SmmG8wsymH-gRQ/zh-cn_image_0000002810366008.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=60200F5FB3332E7F14C95D97CB6273003CE2F8736DA3ED2A81B27DF82277C5BE)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/yTky5-WlRjujRigfPACEmg/zh-cn_image_0000002838525907.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EAAC2C429F08147D03630869E4211A7F5BF83AB03B913D7C810E7A8368D581F)|
|xMinYMax slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/BpwWsDcCQimZsSXOXEBT6w/zh-cn_image_0000002810526004.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7E60D266756A0E3E046520B2941E1931A63E88A84F62AB6D92E6558B3135E22)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/ouJ0MjbZRHGqg4j0pAXMAg/zh-cn_image_0000002838485937.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=8183379E0F91F5D22C8442ED5A3F45628DF14A5D70972AD0959FCCBA6146A829)|
|xMidYMax slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/UHfY08vRRlqV9DPJic1kJg/zh-cn_image_0000002810366010.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B2285684BF3C9F65B9FD415239C8293E195EBADE3FB0FB941E1903B3E6ABF2C)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/EiDng4J2TaWXVxyQLqi2WQ/zh-cn_image_0000002838525909.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=56C4C470C555BC0A884366D61AC68FDF88668A095DBAB098CDEC0F1E156CA27A)|
|xMaxYMax slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/9lVlEsW-RfuxP4PqlrsKDQ/zh-cn_image_0000002810526006.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E84FEA9B3075F91BC0209A0F67725C6F501E0A32C9B872DB8641A8B5B2AAC63)|按宽高比最大值进行统一缩放。 将SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/BVWKjVNdQrO6X5b0UDB0KA/zh-cn_image_0000002838485939.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=738292BC0B248434EC3B90E7597C1E9F76A6DACD20EFA892649FFEBD7ED7B17F)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/y403v_92TsWU2lHNZQ2Xew/zh-cn_image_0000002810366012.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D9DF60EAC8AF54D891422775EEAA901D3B4C07757C11DB9E86BD74E3D3EF097)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/SyreqmAQQ5CCy82wPH9A0g/zh-cn_image_0000002838525911.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B8726D1008681D49AE2BE43C8741E0F4B4F3B87AC48786C038A3D389F9C8D84)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/dJ8tzIl2TaShn9oFITQh_w/zh-cn_image_0000002810526008.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=E085D2057E02EC6C954CAC51A36446AC6D48A20681E14782353C26573ED9D64D)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/PsAxs-F4QWGymRsz3v1GEw/zh-cn_image_0000002838485941.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=C86F40CC7C4BCE2ACC844DAA63CEA2A43C6A392033B16CB4AE9A3E0CB8D2D561)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/TLiOrqbJRH6sw6lxlS0g2w/zh-cn_image_0000002810366014.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=D01AD711783F5F323F403A41AFCDEF4A17C8761A0FEF8812546D362E85A34348)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/UIvWxRoIT7-Xxrmuo7bI9A/zh-cn_image_0000002838525913.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D8067EEF4E34C91D0516E7179570B97021D22591D8E4CAF07607C31846CD867)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/rZ8rGBTjRreS6hc41crw9A/zh-cn_image_0000002810526010.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EFC606FC8A13D828F84A0259B7CD497430460F7E98CEA6E97384DCA7D852ECC)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/-kBW4MMdSVqKd9HQWS4Csg/zh-cn_image_0000002838485943.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=3755F350199B566D7A9A796C5962021C44DC9607934E0BE1EAC423704E8D7AC2)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/auCMaQaeQR-PQIkNGZiBeg/zh-cn_image_0000002810366016.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2948D54746C35C88496080BFC162EF3B86AA0181511C6D036101345F8632725)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/Iphxitu2RiGSyj-g2LnKtA/zh-cn_image_0000002838525915.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DE9A353F36892AC04EB6EC4C1DCD166F6E1DD1B0DBD9AB0B2E537C9846C104C)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/EK3MSp4JQP2tgPuLJ5njmw/zh-cn_image_0000002810526012.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FE0D99B2FBF4C46DEF678B5317F97D9D4E8A26FA070F3F2B1AFB74C7F653524)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/fGN733JUSaSVTAYrUrVVRA/zh-cn_image_0000002838485945.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D15090B982801651549675755EBADF3DFA0EA404802CFFF0FC3408476FBB1D9)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/7vgQUHBtSEeA2nEbau9Czg/zh-cn_image_0000002810366018.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F61353D40FEACEDBF28BC2B0C1F93545EA38DAF3AADB233C1DB62CEB91382EA)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/VSaummwbQeKLFRR2KkWIIg/zh-cn_image_0000002838525917.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCACFB0B0F9151E14629828A9537A64160D482417E082B7910FC4707F3DD2A9E)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/XUmqZAL0QlqEqRvnAev_zA/zh-cn_image_0000002810526014.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=25EE6725467971A96A228AE2B646368D018998A2434BC34E1BEECCA7BF555AC1)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/6wFvMiH1QKKLjXW2DcfGGg/zh-cn_image_0000002838485947.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=A625402BE50EF1B32AD0BCF3CDB193E12C426CD5813809E2F0C055430F6A4869)|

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
|图案不支持重复平铺。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/azrvF2u2SMC45B-i03xuLg/zh-cn_image_0000002810366020.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CACAB6B1EA9C4496ED419EA3913A7F1459782CC0D6D178FAD4C3AD0366083F7)|图案支持重复平铺 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/LRWG3v51RAiltf4Q_vADtw/zh-cn_image_0000002838525919.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8EA5C484970B9F15520057BEA54F7E426740852B04E09F4BDF77EE245096D35)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/o9n0J9BJQ7GaK_BNXcUF5A/zh-cn_image_0000002810526016.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FE8401F0BE000ABDA3B55AA383F645E96957138819D38C485E84CD16B047022)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/mnGesJnkSXuQZRkhw_2ZDA/zh-cn_image_0000002838485949.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BAE2ABCA771F24B03B33FBC1EFB5E2B0133A75C065C23ACE65A348D7E20C77D)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/jKCCyzNgQSaBVEWwmOZirQ/zh-cn_image_0000002810366022.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DF0906647C10003260C5A97E9F5F6DF7DDEB1503B01800FE28FD0F7FC39ABC8)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/kBcfn_qfTUqMoO-kmaDm6Q/zh-cn_image_0000002838525921.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8C76516FB568F418E2BAC3A2AB5A31C6EDBE47407C9223BEA775C1FB5891509)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/q0_5PfzBQv6rzIS2qiPQWA/zh-cn_image_0000002810526018.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=93940ECFC772D5DB4A089ED595B8E27EDC5721C6CBB079BBCF11C8EF688831B5)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/xFopn5gCTLCu-qOgPeBB1A/zh-cn_image_0000002838485951.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFB41B115C2080C1136EF07A720FBD48B2BD5ABBCEB0C3E9397AB82F4BAC2920)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/BLaPNE5nRzCJgXaLX5zmCQ/zh-cn_image_0000002810366024.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1E7D72FB00A8E3F0D642C24037AA4221514F79C0F5DA1A8BA2403A9CE3ABEF7)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/TP1hidc3TciSf_MPwJ3ExQ/zh-cn_image_0000002838525923.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EDD16F8D0D9EBCAB611035038E1A89F249F575CDC5A8642423FBAEB593A8587)|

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
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/33oKaWMCQGKtMfWP_JRQ9g/zh-cn_image_0000002810526020.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB39AA0590D117F841CFE3DA0AB7E2513B6C0D26DF56536A686F4FBBD0D8F907)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/4N8cmSmmRuK-cT2y6rYKyg/zh-cn_image_0000002838485953.png?HW-CC-KV=V1&HW-CC-Date=20261217T121224Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C9150592301B64A76F24138A2472FD064A9D3C10145E890E2558CC6792CF8B2)|

