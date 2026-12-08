# path

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

> 说明
>
> 该组件从API version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

绘制路径。

## 权限列表

> phone | 2in1 | tablet | tv | car | wearable

无

## 子组件

> phone | 2in1 | tablet | tv | car | wearable

支持[animate](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-svg-animate)、[animateMotion](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-svg-animatemotion)、[animateTransform](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-svg-animatetransform)。

## 属性

> phone | 2in1 | tablet | tv | car | wearable

支持Svg组件[通用属性](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-svg-common-attributes)和以下属性，设置的通用属性会传递给子组件。

|名称|类型|默认值|必填|描述|
|:-|:-----|:--|:-|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|id|string|-|否|组件的唯一标识。|
|d|string|-|否|设置路径的形状。包含一组字母指令，大写字母为绝对路径，小写字母为相对路径。 字母指令表示的意义如下： - M/m = moveto - L/l = lineto - H/h = horizontal lineto - V/v = vertical lineto - C/c = curveto - S/s = smooth curveto - Q/q = quadratic Bezier curve - T/t = smooth quadratic Bezier curveto - A/a = elliptical Arc - Z/z = closepath|

## 示例

> phone | 2in1 | tablet | tv | car | wearable

```html
<!-- xxx.hml -->
<div class="container">
    <svg width="400" height="400">
        <path d="M 10,30 A 20,20 0,0,1 50,30 A 20,20 0,0,1 90,30 Q 90,60 50,90 Q 10,60 10,30 z"
          stroke="blue" stroke-width="3" fill="red">
        </path>
    </svg>
</div>
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/BZLNN7D7QN6KRQ1V55g-dQ/zh-cn_image_0000002801149648.png?HW-CC-KV=V1&HW-CC-Date=20261208T060840Z&HW-CC-Expire=31536000000&HW-CC-Sign=4548D09A4593C23A94C0254B812DE50C7A2C3259D1EF529E764ABED32EFC4F56)

