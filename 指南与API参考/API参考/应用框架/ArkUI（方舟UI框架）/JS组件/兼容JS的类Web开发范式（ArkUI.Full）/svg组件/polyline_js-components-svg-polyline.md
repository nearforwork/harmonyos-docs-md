# polyline

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

> 说明
>
> 该组件从API version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

绘制折线。

## 权限列表

> phone | 2in1 | tablet | tv | wearable

无

## 子组件

> phone | 2in1 | tablet | tv | wearable

支持[animate](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-svg-animate)、[animateMotion](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-svg-animatemotion)、[animateTransform](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-svg-animatetransform)。

## 属性

> phone | 2in1 | tablet | tv | wearable

支持Svg组件[通用属性](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-svg-common-attributes)和以下属性。

|名称|类型|默认值|必填|描述|
|:-----|:-----|:--|:-|:----------------------------------------------------------------------------------|
|id|string|-|否|组件的唯一标识。|
|points|string|-|否|设置折线的多个坐标点。 格式为[x1,y1 x2,y2 x3,y3]。 支持属性动画，如果属性动画里设置的动效变化值的坐标个数与原始points的格式不一样，则无效。|

## 示例

> phone | 2in1 | tablet | tv | wearable

```html
<!-- xxx.hml -->
<div class="container">
  <svg fill="white" stroke="blue" width="400" height="400">
    <polyline points="10,110 60,35 60,85 110,10" fill="red"></polyline>
    <polyline points="10,200 60,125 60,175 110,100" stroke-dasharray="10 5" stroke-dashoffset="3"></polyline>
  </svg>
</div>
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/0BaoZASDR8mn9ffTz0CSxw/zh-cn_image_0000002826514171.png?HW-CC-KV=V1&HW-CC-Date=20261130T072821Z&HW-CC-Expire=31536000000&HW-CC-Sign=E57BC451DB5C908E5B4D7E06155C843F83FDEF6A21B67167F70052518D11F9A6)

