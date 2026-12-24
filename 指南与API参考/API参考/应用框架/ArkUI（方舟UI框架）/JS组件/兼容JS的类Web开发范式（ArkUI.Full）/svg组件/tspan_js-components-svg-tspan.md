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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/MJ2Erw0fQaW1Ow8HXhGS_A/zh-cn_image_0000002840747395.png?HW-CC-KV=V1&HW-CC-Date=20261221T083206Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6100D261318CC74F7DE4D7276AF131DD19619CCFCCC64F86D7EB3487EBB89A4)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/TlLh5-LSTXGq28c0LDI_sw/zh-cn_image_0000002840627407.gif?HW-CC-KV=V1&HW-CC-Date=20261221T083206Z&HW-CC-Expire=31536000000&HW-CC-Sign=6644B0D7A9BECAF30BC6C99BC7AB20D649FEE0FE695CC1D765713B3B575E2B97)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/1siHU9fwTTuoPpvc-y2kIA/zh-cn_image_0000002812587550.gif?HW-CC-KV=V1&HW-CC-Date=20261221T083206Z&HW-CC-Expire=31536000000&HW-CC-Sign=398F8A1798A3CF92C54DFF6BE21934BF8384595BDF46EF820BF50449878E3BDF)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/QyaEPGSYSHiDdYXrp2HC1Q/zh-cn_image_0000002812747554.gif?HW-CC-KV=V1&HW-CC-Date=20261221T083206Z&HW-CC-Expire=31536000000&HW-CC-Sign=37EDD9AA1ACABD635B1986AB3618C92E87AC92BAED00D6C6CA3111777B14AFB0)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/7JAgbFXiTJ2ZXgOWhuDt4A/zh-cn_image_0000002840747397.gif?HW-CC-KV=V1&HW-CC-Date=20261221T083206Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B5C19B52DD375E5AAB23B7F0ED4B706B58C40C144CE46D7C26C56F1ED882996)

