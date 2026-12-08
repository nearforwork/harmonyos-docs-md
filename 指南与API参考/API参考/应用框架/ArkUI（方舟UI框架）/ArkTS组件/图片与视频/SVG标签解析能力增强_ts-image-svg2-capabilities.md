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
|系统会把8位的十六进制颜色当#ARGB格式解析并显示。 例如fill="#ff000030"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/kV7zuHYlQXqQBkBkrDVA5w/zh-cn_image_0000002801149236.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEC413F0F6A313A05F9D077AE3C6E6E85FA1154F5441BE4DD409B170244E842C)|系统会把8位的十六进制颜色当#RGBA格式解析并显示。 例如fill="#ff000030"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/IzPtAIXWS42bMyrBccWkaQ/zh-cn_image_0000002829709091.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F00477372F2F4EF0174A4AE8866775E8B2D67D996619846E8CA7A5E6C14F93B)|

SVG图源属性设置7位十六进制格式的颜色时，示例图源和效果如下：

```xml
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
        <rect x="10" y="10" width="180" height="80" fill="#BB88990" />
</svg>
```

|提升前|提升后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|系统会把7位的十六进制颜色当#ARGB格式解析并显示。 例如fill="#BB88990"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/woyQAzyBS8KKMzGtfwX2gw/zh-cn_image_0000002829749037.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=D36033571876179E16D1076478C5C8AD30A4D89E7BEDD629DAD493AB1DDC431B)|系统会把7位十六进制颜色解析成默认黑色并显示。 例如fill="#BB88990"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/4cZi1-zPRVS6IyR6akXKTg/zh-cn_image_0000002801309182.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=F40BAB7A211D1AD64B0A901D6731EB3119FD871147F5C019E2D9C483FAE159AD)|

SVG图源属性设置4位十六进制格式的颜色时，示例图源和效果如下：

```xml
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
        <rect x="10" y="10" width="180" height="80" fill="#0000" />
</svg>
```

|提升前|提升后|
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|系统会把4位的十六进制颜色当#ARGB格式解析并显示。 例如fill="#0000"的矩形显示效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/ccRtkOhhThu8tFY961EBTg/zh-cn_image_0000002801149238.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=F53E93E378EFEE404AB46F3B5D32D2ADCC877F2264A5ADE885BD2E26322EC12B)|系统会把4位的十六进制颜色当#RGBA解析并显示。 例如fill="#0000"的矩形显示效果（全透明）。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/boPk8fe3TOe48BlpjfXBfQ/zh-cn_image_0000002829709093.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DABEC321295733363A0FC1B59EC9A105EBB23DB84FCB46A00735C7A42AC56B6)|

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
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/31HquOGURCuCv51hbwTbmQ/zh-cn_image_0000002829749039.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA0741A9CE9308D03FC585F5242F579333942E6260995EACB72C96DAD6F718DF)|Image组件的colorFilter属性只对图源的stroke边框起作用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/R-yW63RpS2iFDaZVPFJd7A/zh-cn_image_0000002801309184.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD0680B1730CD751C210F195BD8482AE39CFCDBC4CCBE2E4EA57B2FC131CBD4F)|Image组件的colorFilter属性对整个SVG图源起作用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/BkniqikoStCPAZM3ntN5lw/zh-cn_image_0000002801149240.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=337A025A41C6168C473893CC19F0B66A6D0AE9DC62DBD6562F5680A1561F44B1)|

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
|Image组件的fillColor属性只对SVG图源中fill='none'的元素仍然填充颜色。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/eV6CuxOkRImlBsy_y8CfLg/zh-cn_image_0000002829709095.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=6ACB32D9BA5A7F60F37AE9BB64F81096176C8BDCE4651532008901C5DC7899C4)|Image组件的fillColor属性对SVG图源中fill='none'的元素不填充颜色。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/VPZZMZU0TACg0A10fZFX2Q/zh-cn_image_0000002829749041.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=5933123BE8F09E60E821F88C172A70D5CBED2B14B20A664D9ECEB6A37E474688)|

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
|transform属性设置rotate旋转功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="rotate(30)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/P5PiPwnUT_qPMRVrfQWWUA/zh-cn_image_0000002801309186.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=D255A58456B3C5FB0699F222937E5C3967CBFAF8EBEA15DB8A0F809709D235D9)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/Pk8eh8AoQxyXsz2kv7Di2g/zh-cn_image_0000002801149242.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3CAC26763B2BA5140EB57BB67CE987CA1191014DA76C5AD4598317806D9B03F)|
|transform属性设置scale缩放功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="scale(0.77)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/RAdduMLGRFy32I7QRavZsQ/zh-cn_image_0000002829709097.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3DB47A5D27DCF19CE6B98F1FBE3AC6D5BE19006F1290EBAD3ECFB2DA4BB59FE)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/mHM51hQqR1-pIg1X6ybs7w/zh-cn_image_0000002829749043.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=5202F0918F3A374E0D8B26A4A24A8CDF5B1B7F617C34D2E6D189046563CC8AB7)|
|transform属性设置skewX按x轴倾斜的功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="skewX(30)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/irSU67RaRz2QAL1uDBA3qg/zh-cn_image_0000002801309188.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DBD77A8CC851E07E3EF0126F7BA87A33E75986A717BEF7C7312A9A12141313D)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/95a5Py2QTvu9FmXKdr70lQ/zh-cn_image_0000002801149244.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=C86ED213F45F7A5B908A5137626739576A7B67720A37906EB20B4F098AA64AF1)|
|transform属性设置skewY按y轴倾斜的功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="skewY(30)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/vGEY4I_HTZa6CZ-gtVJJ-A/zh-cn_image_0000002829709099.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=699DD988C82A19097A7779556B9A187F1560A03647B252C9AACEABE4994C35CD)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/0xEFnRoZReO-VTt4ubFpNg/zh-cn_image_0000002829749045.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=5445ED9C5CBEFDC80553ADAF3370DF1C042EF12A34280196A50B5E5B2899024C)|
|transform属性设置translate平移功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="translate(30,30)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/_kiRpQ3PROyxwQz88_NEpg/zh-cn_image_0000002801309190.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D35658F3E4E509BC0FC1F51E17938840213441949D332F78F573A43882D0607)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/CRyXNY2IQ4mWddMw6BpmGg/zh-cn_image_0000002801149246.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=04886F9845E6E981BED564AD7C56A03C334F6D6F97478739046E4D9109D2500C)|
|transform属性链式调用多个功能，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="translate(10,10) rotate(10) scale(0.5) skewX(10)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/_EX3S6e2SvOIGrbPT7f8CQ/zh-cn_image_0000002829709101.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B922B6595BF7A0C69B7EA7800B02BC4D005C66A17E0DC48FF67DA336863B3EF)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/qbQSxIm8TXqCRb_-C1Abaw/zh-cn_image_0000002829749047.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=6360ACA38B8C7AB51EF5F251C0C41780B549EBC2AA5AF234C577E86DD2A9ECAF)|

### 支持rotate旋转功能局部中心点配置

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

SVG支持解析rotate旋转的局部中心点功能，例如'rotate(30, -10, -10)'的'30'是旋转角度，后2个参数'-10, -10'是旋转的局部中心点坐标。支持rotate局部中心点前后效果对比如下表格说明。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

|SVG场景|扩展前|扩展后|
|:------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|SVG基本图形同时配置两个属性： 局部中心点和transform-origin，如'transform="rotate(30, -10, -10)" transform-origin="150 150"'。|按照局部中心点：rotate功能的最后2个参数指定的坐标偏移(x,y)作为变换中心点进行旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/zvdVVBsLQ2i0VjXhQXSSgw/zh-cn_image_0000002801309192.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CCFB1B42B2FE33565C104863D3A80900FB380343FF07A1E85B2D78CC7A482FC)|按照全局中心点transform-origin属性指定的坐标偏移(x,y)加局部中心点坐标偏移的和作为变换中心点进行旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/cdJ2SjmkTi6byEpe9dQdOQ/zh-cn_image_0000002801149248.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=18DA64F9DFB54348B798045CFDDB58F116D4E944D133D48076470217713F5F64)|

### 支持矩阵(matrix)转换

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

SVG支持解析transform属性的matrix矩阵转换能力。matrix允许对元素进行复杂的线性变换，包括平移、旋转、缩放和倾斜等，例如matrix(a, b, c, d, e, f)。其中各个字段的元素作用如下：a‌控制元素在x方向上的缩放，b‌控制元素在y方向上的倾斜，c‌控制元素在x方向上的倾斜‌，d‌控制元素在y方向上的缩放‌，e控制元素在x方向上的平移‌，f控制元素在y方向上的平移。
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

|SVG场景|扩展前|扩展后|
|:-----------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|transform属性设置matrix矩阵变换，同时配置transform-origin属性。 全局中心点值为图形元素右下角，如:'transform="matrix(0.812,0.278,0.139,0.763,5.000,5.000)" transform-origin="150 150"'。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/S7Q1h0h-QzOuIvwjU7GyXg/zh-cn_image_0000002829709103.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=0051314098DCC5AF41352C2A792146233F2194AD5E53E8F5A53CE55B3D4AAF43)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/lP3LlOkwRgeJyxvF9q0AcQ/zh-cn_image_0000002829749049.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA252046E9F9ED00AB5E8967DCC5C6A3542125309582F7E3144027748CE7762D)|

### 支持非法值校验

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

SVG支持校验transform属性非法值的能力。对于transform属性，当设置参数为非法值或者参数个数非法时，按如下表格说明处理：
> 说明
>
> SVG图片最终显示效果受Image组件的objectFit参数值影响，为了确保SVG图形完整且正确的显示，文档中用例图片都配置了objectFit(ImageFit.Contain)，开发者需要根据实际显示效果正确配置objectFit参数。

|SVG场景|扩展前|扩展后|
|:----------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|当变形功能参数为非法值，如rotate旋转功能的角度参数为非法值：'transform="rotate(30deg)"'。|按照第一个参数可解析出的数值(30)作为旋转角度进行旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/AF_-FVARQTKf4-7R2PbU9Q/zh-cn_image_0000002801309194.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=665384F661E5EA5CC666BD2BBEA96531EC237761EE7A8FF65FFD7459A5E3B211)|不做旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/Xg5ZR4DnS7ubs3zoGFOeng/zh-cn_image_0000002801149252.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BD73ADE81205CED91BBD6AA44BB67A8554B165C00B0155690885F40A7603962)|
|当变形功能参数为非法值，如rotate旋转功能的局部中心点参数为非法：'transform="rotate(30,abc,abc)"'。|按照SVG的ViewPort左上角坐标点(0,0)作为变换中心点，并根据旋转角度30度进行旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/31n8_Jl8R7WzcXhtpnj18Q/zh-cn_image_0000002829709105.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D539FA763525928D84F3F1EACC2063FBF64A63B1782F27D2514767456468E8E)|不做旋转。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/B-avMsksSAO-XBSab7je8w/zh-cn_image_0000002829749051.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=C064879112B67BB1051490532ED427DDB6FA7212B694F810E44F68B5AC34C1B7)|
|当变形功能参数数量为非法时，如scale功能的参数个数为非法：'transform="scale(0.5, 0.5, 0.5)"'。|取前2个合法参数作为x轴和y轴的缩放比例(0.5,0.5)缩放。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/_aptuqyTTAqA_4mA6uA49Q/zh-cn_image_0000002801309196.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=91047573534B07A414A34322FC927A044C4E9D47001F0C9896766E6150F50A0B)|不做变形。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/V0EVkAS0TtOjLJs8TvLRwg/zh-cn_image_0000002801149254.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B75E72460C566E774408FDD7AB5F147D05FCED6BD4C7BF7D6291B2261C92714)|
|当链式调用多个变形功能，其中某个功能参数为非法，如'transform="rotate(30) skewX(abc) scale(0.5, 0.5)"'。|不处理非法的变形功能skewX，处理合法的变形功能rotate和scale。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/ds2QqixaTdmiLKoeBJ00og/zh-cn_image_0000002829709107.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C120269D754392CA208BD3921692081D2E019DD005CBB7BA18A80D41DCBE663)|所有的变形功能均不处理。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/im7y6KKiRBqeHH6rOJMSZQ/zh-cn_image_0000002829749053.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=A32E6E03B0951B8B87304FF04EBDEED071FA8D477ADC166A76E6D44665470741)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/uLbNZxQPR5WkCcYfEUYZ0A/zh-cn_image_0000002801309198.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=5164ECED6681D0C47C025E182E1B8A99259FBC6E55A67F45D1F0A2459BC52388)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/Ok3OPTQXQMihvTXfE_96Hw/zh-cn_image_0000002801149256.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=98ABB02DA0C11E165457C215C4F4F7A00B1C64D459DA5F7FE567C48542D5BCCA)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/qxzFKOgCTWOZeBQx9SJd_Q/zh-cn_image_0000002829709109.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=23E0C1A74F368F9AFFAB605E00950582B3686F932B684B0F10A5E5477CA3DE9F)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/DkiV_mUmQDqWn-b7uPp7Sg/zh-cn_image_0000002829749055.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A988B5DAF7FA5B1A116B18CB18C6ABA14B1C8028383BEAAD242AC3DE98BC53B)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/PL7uW78RQJm6iyvEL448qQ/zh-cn_image_0000002801309200.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=F522A9A5181BAA9547EF2C5AD73DC9C69BBAB9615B8081A99C673FA8C4702E80)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/5A74-c7NRWqABwjOYI46MQ/zh-cn_image_0000002801149258.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D8E9B6065969E52A94E781C4C0301D9CC5A3CAE10273580BD7702B440E68190)|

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
|none|按宽高比最小值进行统一缩放。 同时将SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， 将SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/vnPUdA8FR0Wqs6MVKbFk4g/zh-cn_image_0000002829709111.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0F780611D128EE201108427A5C594C2CB83BF3FD46869A4748DEB1CA03F3DD0)|缩放元素的图形内容，使元素的边界完全匹配视图矩形。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/3UbomaL9QjmYtpX2h_rgCQ/zh-cn_image_0000002829749057.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B3F092902C6FBA379761E698F02DE58E07887C6ADBE4D408FC8509522584987)|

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
|xMinYMin meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/bMydliJ7Sna6dT7oMuAPig/zh-cn_image_0000002801309202.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=298B6B88DDAD3AD45B4B6B47E2C6A9E89629DF44FBDFF416F304447429108053)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/HYTibugCQICndlmOtxXk1Q/zh-cn_image_0000002801149260.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=277D4F5EDF9E54E522F39974DB4C0EA1C94B69701557CE083B0AF64866933F29)|
|xMaxYMin meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/-HlBj0EKSO2zVEbu7DDgvQ/zh-cn_image_0000002829709113.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=012F5462AC73E5581E744ECFB0CBE189234E7A2A96674D31EF369F156B56EC82)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/AnPVaVQdTIaIOio0c35lTw/zh-cn_image_0000002829749059.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=58BD1ACFDA429FA9C4938CAE8FAB92A8405C1869962DED32C120F273DD4D0C92)|
|xMinYMid meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/oAFVojyQQuqFASlLe9AStg/zh-cn_image_0000002801309204.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=71D4BA3611F8705D0D3C9671C27BDA9B765150EA69135CA472E7692EA0257D79)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/aQl-cJdKT2KJ1FVWO3vJHQ/zh-cn_image_0000002801149262.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AE1245BFD24B0BA8DF898506DD34917BB0225DCA036D292C19C142338E8536B)|
|xMaxYMid meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/jUar-4giQmu4_2YHK9Ge2w/zh-cn_image_0000002829709115.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBC82472999D4A99A5499C98A3048018CFC9FF3DE340F608AC0B4181DA153E8D)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/F6ETxOaPRDmIucC3AwIS4Q/zh-cn_image_0000002829749061.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E9D43285851260EA7E2B92B0E0C8059EAB86D1672B8DD80BB6D3A5ED12CF0D3)|
|xMinYMax meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/DEwWmIsESDaGxKb3qUxhnQ/zh-cn_image_0000002801309206.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D16AB38D91F00E698F797713E4305B10143723DF931161101CBBCB84937E9BE)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/82CuCOLGTa-cC2RCcOWSXg/zh-cn_image_0000002801149264.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=690EF5658A71E324A159961ED3E43AA3E95E49DE680A584B01E6C1AF72B2C40F)|
|xMaxYMax meet|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/sofAKWrjRkOoZURv_tnmwg/zh-cn_image_0000002829709117.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EEDFD46E2993134FDDBA95A503770FDA870D965E367715C7E1DD897D93B1DE7)|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/wGSHMwNWSbOfe2uiNJ2FrA/zh-cn_image_0000002829749063.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E6780E05AD79366910D9E508974A2B0D66DF9343AFA3B5D7328FF642B9CFA32)|
|xMinYMin slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/riQPLzAJSjWkveJYJ02iCg/zh-cn_image_0000002801309208.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DE768D7FEEDBDF182BFE2CEAF4595629BA0090FE9B58C84FB0301089B39D857)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/-dr7ZKA0Ru6EpucfQtUOFQ/zh-cn_image_0000002801149266.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEE6BAFDBE0795D63A96EA6B20231D32CEF07A8DAE027C7738DD603E3F6E5056)|
|xMidYMin slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/yFlFcZAgS7GGU56c_NuhkQ/zh-cn_image_0000002829709119.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F9ED12E76790C75B710096BBDAC1CEF2BA76A59C181B8736F3F5EFF7980F11A)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/HL-vms3xTCaJi9zQGJDpxQ/zh-cn_image_0000002829749065.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E88BE8A54ECB23C1E51FDB9FB5A6E3209EC5D4E84B3F6828CA021129F811ECE)|
|xMaxYMin slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/VsRaCEmsSVOVl_h_fcoTgQ/zh-cn_image_0000002801309210.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=0411CE0898A298D02C061BDA48C3B0F21D5EDDCEEEE5E68FFA7D033F3C198D99)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的最小值与视图的Y的最小值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/3sDnALuUTjetAlIZkj1TdQ/zh-cn_image_0000002801149268.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=65164F070448031DE36BE055C56F415CD2D3C786439E9AC29B93F7EE904960B1)|
|xMinYMid slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/QudolF14TB6jnaTWmdpyRw/zh-cn_image_0000002829709121.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A352DEC38E9EBB5BAC644BD4759C993F7DCA2D596F44C7324709AD250D843F2)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/WlZ5Gbo7SbCQ5PhTNwVBCQ/zh-cn_image_0000002829749067.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC3FDA64F58657F645268607475FF9CA55730B53CB74E5AD290C64647730D2D5)|
|xMidYMid slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/wWe1dPmSQHaMMKa-R4x4HA/zh-cn_image_0000002801309212.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2499BB290D23DAA3DBBDD4F080A77C1E66801216B69E02A4EF2EEE648AAED1A)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/pMt3-LU8TWeG2yFoWDnRqQ/zh-cn_image_0000002801149270.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=69FA87B8278B96C5082EF3AA6121EDE0812C620C3F9BDAE8B0409AA49D0841C2)|
|xMaxYMid slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/qTnhoSRVTxSQrbgP05pUoQ/zh-cn_image_0000002829709123.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABE92190BE215967EADC9D4BD5300E57E7F361B5B21A3FE07E135B053CDE9E02)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/IA30oWw8RuSBcMrInWB_KA/zh-cn_image_0000002829749069.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=C174B7B732D648C8CC0B354053D5843C345961AF8C4EF8BC0416BC18624873E9)|
|xMinYMax slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/uCtlr8RUTV6Q87dZlJ44-A/zh-cn_image_0000002801309214.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF22853B940ECB19586F085F776DF67E85D13DAF5E6702FBE402631EB50253B7)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的最小值与视图的X的最小值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/jXZUHgVwTAWrb1FcdPYpGQ/zh-cn_image_0000002801149272.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5605DE88B7085086CF9D1C83ECBA4359E84DEF224BC5F1CB4E41FD690ECBE2F)|
|xMidYMax slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/gYyFSUuoTTCDaFMsiIEScg/zh-cn_image_0000002829709125.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=221F5CF965D5136CF3D2B25DE9CCFFAFC160DA500EEC1CE7AD06EB04C05CBBB6)|按宽高比最大值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/mmc4X9GpQR2MYuwuUHmIBA/zh-cn_image_0000002829749071.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=1597D45587BDD7431FB3C0755BFD4881E35B81318B37AC1F82546C2B730925FF)|
|xMaxYMax slice|按宽高比最小值进行统一缩放。 SVG元素的viewBox属性的X的中点值与视图的X的中点值对齐， SVG元素的viewBox属性的Y的中点值与视图的Y的中点值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/LRc-3VKIT-uQY8LvCO9EIA/zh-cn_image_0000002801309216.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=92B25FD8B7A84CE0B636550B347E1A4D643FE2332F1B6E8B2A067793F85CCD65)|按宽高比最大值进行统一缩放。 将SVG元素的viewBox属性的X的最小值+元素的宽度与视图的X的最大值对齐， SVG元素的viewBox属性的Y的最小值+元素的高度与视图的Y的最大值对齐。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/1BL6tz_vR6eUNzFwU299pQ/zh-cn_image_0000002801149274.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=D146D758235DDC1D305610B1DA5810F9BCCFDA4663F93ED34DDF15422132FEF6)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/BHwvQeKETl22ADx979x2CQ/zh-cn_image_0000002829709127.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=0399842C40B1FFA10AD9894AE29B11F2288370D2D8EF12DF621A076FF11F6C5B)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/zONNpUHlQKuJ2ID8EyR-Qw/zh-cn_image_0000002829749073.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DF558DB9C3097537C5264F4D84452E8DF9C25D26E399C8CEC4B81FFA3706895)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/Fn8Ll_92QFyUYuDq1XYb7w/zh-cn_image_0000002801309220.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BE0D736769244D115151A2DED82D61FD55F0EA9D061F370ADB656D9644F2EB8)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/aDy74hWIRluuprCIrV1o2A/zh-cn_image_0000002801149276.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=977866F00CF08CAA37501079D038AB8D9DD0EE13C2FA0572CF68352262F227F9)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/iuLwDjhlTXyBnsAbz4BokA/zh-cn_image_0000002829709129.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=97593B4DBEC907584BDAB49B3885E7A2F19217A8C72E46D83B46F84F6C89DEC6)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/QanI4P2_RwKVhDoVj4eOvQ/zh-cn_image_0000002829749075.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BC2C3B88FBD079C36EC4DCE01E39890CFDC145A013334E2D6A082F2D85FACA7)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/rpNkM55nQd-GsaaRocZFRw/zh-cn_image_0000002801309222.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F482089C945194829577864BEDBB3C6E7D090C81F61CFBCAB7E1541C6214017)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/qDXTREORSm6YaH5JC0Ieag/zh-cn_image_0000002801149278.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CA705F46474A209477285B85B19B2FFF23C113704C3513B8B93571F76879C5E)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/JFOuBIHlQkSzxVFYPWCyTg/zh-cn_image_0000002829709131.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=A45604E7F67A708C322F3EC49A13962EF537350B2BC97DA31101846FC204016C)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/cz6OmIZ4SLaf2W1zjeufGw/zh-cn_image_0000002829749077.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D4F5EE22F8E033E27D0448F11B887B638DE211D6A116F193751045FF15633F6)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/loj6XDzmQdOnZpJJ7hNSqQ/zh-cn_image_0000002801309224.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=D04270F68E5ADE11BE2B267943FDDBC43BE9EE3463BF6788FBC4186D27F874A0)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/cvJi9Aq5RdCI97PzhB_w7A/zh-cn_image_0000002801149280.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=1AA36541D064D3FE788299FB2F03D40CC0D45746930D48897C30AFE76F4AC958)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/P_dEvvZaTjuHw1WRrKOiyA/zh-cn_image_0000002829709133.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=60C0FEC064B7C840853A15BA003F147631DC86EDE98EE280D1B7AFD6C1AF8F89)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/n1t5VkpmRnKck8LXee5AiA/zh-cn_image_0000002829749079.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B2B44E1AC0E53E8619A38A13A16540593F2E6A2350F293F01258A1CF39D0000)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/-HSK0K-pTPyO9vhMAnLPYA/zh-cn_image_0000002801309226.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=28A5AF5AD8F181234756672592B8B05948A271557498B6BFC0E93188EF0BFE2C)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/Zj5xr_L6TjKvbaktlfgIbg/zh-cn_image_0000002801149282.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=57320681979213C285C1C0E6794DA23CDE05042414B3973190F5133C76693915)|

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
|图案不支持重复平铺。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/BD4Ua7RpRTCrushgGycEHg/zh-cn_image_0000002829709135.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=0474B7990E7F2F63B8CDA4DAC956F8E4F94EC0341489980C1BD4C0886F347704)|图案支持重复平铺 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/UoFGthnARImdkPOSo_teHA/zh-cn_image_0000002829749081.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=E70214FA6DAEC1EE2519D5B3FB6E344BC6FE92124B46E62C56E23CDA70C14902)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/ZzEvA6xrSOqQp_CB_2u7aA/zh-cn_image_0000002801309228.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AC457855414FA704A53D592F5E58BAA946AA0D45BE6FDFFADCA87D7AC908F09)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/yhBltM_oRV-w2quhHJ9TcA/zh-cn_image_0000002801149284.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=34FCCA7BDC967B50467841C098F583D0FBF336D6483D4B6B7465BEE39DAC08E4)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/mvLrG7ypRDiZx2mqIN6y2A/zh-cn_image_0000002829709137.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=D74C52D80A6B8BA9A42B55E8C7499A614D587BD9894B9ECAB954999400664C93)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/JfkRv9CMTPubjBRDp73lMA/zh-cn_image_0000002829749083.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=D93B5DD2EE174AF8E69FEC897CAC5A565A79B83E415B2579DCAB8F2665F29233)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/eEfdMhgBRoiqOxgILdgU-w/zh-cn_image_0000002801309230.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=66401B2D9361F145CEE37DC382C1A2B04060516FF6C36104DF449522F7447332)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/4BAmiUPST8au2P7sEavyWg/zh-cn_image_0000002801149286.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C4F7E710CC8AEB7648A44C6BE86DD0E99DBE1B91C4C88E50C49B5E30D18A63D)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/shxgPOiuSyytU_Slnf4RDg/zh-cn_image_0000002829709139.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A0578AEBF6B5FD57F15E062342D9AA43A8BD05D2668F8A2FDC09EDF29C6C76C)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/ZLk3v-10SEC-KiHzr97RVQ/zh-cn_image_0000002829749085.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=3318372E5658B76F28B07E3EFA3B104D5FE7E1316912D461528895DD0E8593AC)|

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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/EF_ovHEDTqu9eLxpssrceQ/zh-cn_image_0000002801309232.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=EEB05CF849259FB7FDD69977D6CA4805E7D934E402192D22CE8D7A591CCA531F)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/GYb-zswWQimMxtxHrZ5dPQ/zh-cn_image_0000002801149288.png?HW-CC-KV=V1&HW-CC-Date=20261208T060832Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D5E2797DEDC3EBECE0681381AA7CA802601FD96DC96524BA015FCD64EE9039E)|

