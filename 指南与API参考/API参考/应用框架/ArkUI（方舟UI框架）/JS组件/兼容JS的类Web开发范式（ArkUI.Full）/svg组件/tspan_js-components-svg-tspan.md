# tspan

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

添加文本样式。
> 说明
>
> * 该组件从API version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
>
> * 文本的展示内容需要写在元素标签内，可嵌套子元素标签tspan分段。
>
> * 文本分段，只支持被父元素标签text嵌套。

## 权限列表

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

无

## 子组件

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

支持[tspan](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-svg-tspan)。

## 属性

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

支持以下表格中的属性。

|名称|类型|默认值|必填|描述|
|:-------------|:--------------------|:----|:-|:---------------------------------------|
|id|string|-|否|组件的唯一标识。|
|x|<length>|<percentage>|0|否|设置组件左上角x轴坐标。|
|y|<length>|<percentage>|0|否|设置组件左上角y轴坐标。作为textpath子组件时失效。|
|dx|<length>|<percentage>|0|否|设置文本x轴偏移。|
|dy|<length>|<percentage>|0|否|设置文本y轴偏移。作为textpath子组件时失效。|
|rotate|number|0|否|字体以左下角为圆心旋转角度，正数顺时针，负数逆时针。|
|font-size|<length>|30px|否|设置文本的尺寸。|
|fill|<color>|black|否|字体填充颜色。|
|opacity|number|1|否|元素的透明度，取值范围为0到1，1表示为不透明，0表示为完全透明。支持属性动画。|
|fill-opacity|number|1.0|否|字体填充透明度。|
|stroke|<color>|black|否|绘制字体边框并指定颜色。|
|stroke-width|number|1|否|字体边框宽度。 默认单位：px|
|stroke-opacity|number|1.0|否|字体边框透明度。|

## 示例

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

```html
<!-- xxx.hml -->
<div class="container">
  <svg >
    <text x="20" y="500" fill="#D2691E" font-size="20">
      zero text.
      <tspan>first span.</tspan>
      <tspan fill="red" font-size="35">second span.</tspan>
      <tspan fill="#D2691E" font-size="40" rotate="10">third span.</tspan>
    </text>
    <text x="20" y="550" fill="#D2691E" font-size="20">
      <tspan dx="-5" fill-opacity="0.2">first span.</tspan>
      <tspan dx="5" fill="red" font-size="25" fill-opacity="0.4">second span.</tspan>
      <tspan dy="-5" fill="#D2691E" font-size="35" rotate="-10" fill-opacity="0.6">third span.</tspan>
      <tspan fill="blue" font-size="40" rotate="10" fill-opacity="0.8" stroke="#00FF00" stroke-width="1px">fourth span.</tspan>
    </text>
  </svg>
</div>
```

```css
/* xxx.css */
.container {
    flex-direction: row;
    justify-content: flex-start;
    align-items: flex-start;
    height: 1000px;
    width: 1080px;
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/tHg1rVz7TwiCrxKxsO9LQQ/zh-cn_image_0000002838486317.png?HW-CC-KV=V1&HW-CC-Date=20261217T121225Z&HW-CC-Expire=31536000000&HW-CC-Sign=57B4FED08D491744EE0CA2E195ED3882A308EA43A0E9139B1AD7EE25DEF17585)

属性动画示例

```html
<!-- xxx.hml -->
<div class="container">
  <svg>
    <text y="300" font-size="30" fill="blue">
      <tspan>
        tspan attribute x|opacity|rotate
        <animate attributeName="x" from="-100" to="400" dur="3s" repeatCount="indefinite"></animate>
        <animate attributeName="opacity" from="0.01" to="0.99" dur="3s" repeatCount="indefinite"></animate>
        <animate attributeName="rotate" from="0" to="360" dur="3s" repeatCount="indefinite"></animate>
      </tspan>
    </text>

    <text y="350" font-size="30" fill="blue">
      <tspan>
        tspan attribute dx
        <animate attributeName="dx" from="-100" to="400" dur="3s" repeatCount="indefinite"></animate>
      </tspan>
    </text>
  </svg>
</div>
```

```css
/* xxx.css */
.container {
    flex-direction: row;
    justify-content: flex-start;
    align-items: flex-start;
    height: 3000px;
    width: 1080px;
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/Sq7MWSDVQxet-nQv4S08UQ/zh-cn_image_0000002810366390.gif?HW-CC-KV=V1&HW-CC-Date=20261217T121225Z&HW-CC-Expire=31536000000&HW-CC-Sign=A18748C5FEBDB6A8397BB255D759124872D5310C362C9CA1A66C3BDC912F8AD8)

```html
<!-- xxx.hml -->
<div class="container">
  <svg>
    <text>
      <tspan x="0" y="550" font-size="30">
        tspan attribute fill|fill-opacity
        <animate attributeName="fill" from="blue" to="red" dur="3s" repeatCount="indefinite"></animate>
        <animate attributeName="fill-opacity" from="0.01" to="0.99" dur="3s" repeatCount="indefinite"></animate>
      </tspan>
    </text>
  </svg>
</div>
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/ly0m6WigSqamrwU0FLiL_Q/zh-cn_image_0000002838526289.gif?HW-CC-KV=V1&HW-CC-Date=20261217T121225Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BF50E09FBCAB247607E6DB6FAFCA3A45E1A983C14EB3C11C430277D446B4E55)

```html
<!-- xxx.hml -->
<div class="container">
  <svg>
     <text>
       <tspan x="20" y="600" fill="red">
         tspan attribute font-size
         <animate attributeName="font-size" from="10" to="50" dur="3s" repeatCount="indefinite"></animate>
       </tspan>
    </text>
  </svg>
</div>
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/VZYT2QwgSrCZy6_8kjlmMA/zh-cn_image_0000002810526386.gif?HW-CC-KV=V1&HW-CC-Date=20261217T121225Z&HW-CC-Expire=31536000000&HW-CC-Sign=570FAD6A6A420481D942641FFA7D671A9197D2EA4D008BD0CA77A04567A78708)

```html
<!-- xxx.hml -->
<div class="container">
  <svg>
    <text>
      <tspan x="20" y="650" font-size="25" fill="blue" stroke="red">
        tspan attribute stroke
        <animate attributeName="stroke" from="red" to="#00FF00" dur="3s" repeatCount="indefinite"></animate>
      </tspan>
    </text>
    <text>
      <tspan x="300" y="650" font-size="25" fill="white" stroke="red">
        tspan attribute stroke-width-opacity
        <animate attributeName="stroke-width" from="1" to="5" dur="3s" repeatCount="indefinite"></animate>
        <animate attributeName="stroke-opacity" from="0.01" to="0.99" dur="3s" repeatCount="indefinite"></animate>
      </tspan>
    </text>
  </svg>
</div>
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/hOSEGTaDRQmTwFryw7anOQ/zh-cn_image_0000002838486319.gif?HW-CC-KV=V1&HW-CC-Date=20261217T121225Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5D0F715E45694E50CDEE46CCB4196736408FD9A8F6DDD6746ADEC14655E15BD)

