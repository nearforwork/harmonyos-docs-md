# text

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

文本，用于呈现一段信息。
> 说明
>
> * 该组件从API version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
>
> * 文本的展示内容需要写在元素标签内，可嵌套tspan子元素标签分段，可嵌套textPath子元素标签按指定路径绘制。
>
> * 只支持被父元素标签svg嵌套。
>
> * 只支持默认字体sans-serif。

## 权限列表

> phone | 2in1 | tablet | tv | car | wearable

无

## 子组件

> phone | 2in1 | tablet | tv | car | wearable

支持[tspan](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-svg-tspan)、[textPath](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-svg-textpath)、[animate](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-svg-animate)、[animateTransform](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-svg-animatetransform)。

## 属性

> phone | 2in1 | tablet | tv | car | wearable

支持以下表格中的属性。

|名称|类型|默认值|必填|描述|
|:-------------|:--------------------|:----|:-|:---------------------------------------|
|id|string|-|否|组件的唯一标识。|
|x|<length>|<percentage>|0|否|设置组件左上角x轴坐标。|
|y|<length>|<percentage>|0|否|设置组件左上角y轴坐标。|
|dx|<length>|<percentage>|0|否|设置文本x轴偏移。|
|dy|<length>|<percentage>|0|否|设置文本y轴偏移。|
|rotate|number|0|否|文本以左下角为圆心旋转角度，正数顺时针，负数逆时针。|
|font-size|<length>|30px|否|设置文本的尺寸。|
|fill|<color>|black|否|文本填充颜色。|
|fill-opacity|number|1.0|否|文本填充透明度。|
|opacity|number|1|否|元素的透明度，取值范围为0到1，1表示为不透明，0表示为完全透明。支持属性动画。|
|stroke|<color>|black|否|绘制文本描边并指定颜色。|
|stroke-width|number|1|否|文本描边宽度。 默认单位：px|
|stroke-opacity|number|1.0|否|文本描边透明度。|

## 示例

> phone | 2in1 | tablet | tv | car | wearable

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

```html
<!-- xxx.hml -->
<div class="container">
  <svg>
    <text x="20px" y="0px" font-size="30" fill="blue">test x|y</text>
    <text x="150" y="15" font-size="30" fill="blue">test x|y</text>
    <text x="300" y="30" font-size="30" fill="blue" opacity="0.1">test opacity</text>
    <text dx="20" y="30" dy="50" fill="blue" font-size="30">test dx|dy|fill|font-size</text>
    <text x="20" y="150" fill="blue" font-size="30" fill-opacity="0.2">test fill-opacity</text>
    <text x="20" y="200" fill="red" font-size="40">test 0123456789</text>
    <text x="20" y="250" fill="red" font-size="40" fill-opacity="0.2">test 中文</text>
    <text x="20" y="300" rotate="30" fill="red" font-size="40">test rotate</text>
    <text x="20" y="350" fill="blue" font-size="40" stroke="red" stroke-width="2">test stroke</text>
    <text x="20" y="400" fill="white" font-size="40" stroke="red" stroke-width="2" stroke-opacity="0.5">test stroke-opacity</text>
  </svg>
</div>
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/4E0H0iqtTTSnYkniw2UNqA/zh-cn_image_0000002840747393.png?HW-CC-KV=V1&HW-CC-Date=20261221T083205Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3FF8DB40DBD078A8B5B1AE0B78A737209F5DEFAD0280F2CBB9DA49DE167D69A)

属性动画示例

```css
/* xxx.css  */
.container {
    flex-direction: row;
    justify-content: flex-start;
    align-items: flex-start;
    height: 3000px;
    width: 1080px;
}
```

```html
<!-- xxx.hml -->
<div class="container">
  <svg>
    <text y="50" font-size="30" fill="blue">
        text attribute x|opacity|rotate
      <animate attributeName="x" from="100" by="400" dur="3s" repeatCount="indefinite"></animate>
      <animate attributeName="opacity" from="0.01" to="0.99" dur="3s" repeatCount="indefinite"></animate>
      <animate attributeName="rotate" from="0" to="360" dur="3s" repeatCount="indefinite"></animate>
    </text>
  </svg>
</div>
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/x33gw6jhQgyfSmorosrNKA/zh-cn_image_0000002840627405.gif?HW-CC-KV=V1&HW-CC-Date=20261221T083205Z&HW-CC-Expire=31536000000&HW-CC-Sign=824D3F36C89A6CBE290FAC5C7DCD0EC1415FD3EA8F196275DA47CD1F6565B5B2)

```html
<!-- xxx.hml -->
<div class="container">
  <svg>
    <text x="20" y="200" fill="blue">
      text attribute font-size
      <animate attributeName="font-size" from="10" to="50" dur="3s" repeatCount="indefinite">
      </animate>
    </text>
  </svg>
</div>
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/kbPDhc51SBaytsJp82jO_g/zh-cn_image_0000002812587548.gif?HW-CC-KV=V1&HW-CC-Date=20261221T083205Z&HW-CC-Expire=31536000000&HW-CC-Sign=7950826E1FCEF2C72D6A36AEDF6AD758B260BF5CD9CEE715397C8D5181F607B2)

```html
<!-- xxx.hml -->
<div class="container">
  <svg>
    <text x="20" y="250" font-size="25" fill="blue" stroke="red">
      text attribute stroke
      <animate attributeName="stroke" from="red" to="#00FF00" dur="3s" repeatCount="indefinite"></animate>
    </text>
    <text x="300" y="250" font-size="25" fill="white" stroke="red">
      text attribute stroke-width-opacity
      <animate attributeName="stroke-width" from="1" to="5" dur="3s" repeatCount="indefinite"></animate>
      <animate attributeName="stroke-opacity" from="0.01" to="0.99" dur="3s" repeatCount="indefinite"></animate>
    </text>
  </svg>
</div>
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/QEzA4Az-RYuJ45m1M6GGSQ/zh-cn_image_0000002812747552.gif?HW-CC-KV=V1&HW-CC-Date=20261221T083205Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB3C0BFBB7D122D61278CAB6F2173FCD9C2A284B97D38D8EC8EE8593F9E6B9CC)

