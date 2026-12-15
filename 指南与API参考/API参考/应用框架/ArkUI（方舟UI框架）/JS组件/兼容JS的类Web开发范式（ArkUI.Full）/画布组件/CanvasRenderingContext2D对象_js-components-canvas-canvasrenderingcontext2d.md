# CanvasRenderingContext2D对象

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

> 说明
>
> 从API version 4开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

使用CanvasRenderingContext2D在[canvas组件](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-canvas-canvas)上进行绘制，绘制对象可以是矩形、文本、图片等。

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas1" style="width: 200px; height: 150px; background-color: #ffff00;"></canvas>
  <input type="button" style="width: 180px; height: 60px;" value="handleClick" onclick="handleClick" />
  <input type="button" style="width: 180px; height: 60px;" value="antialias" onclick="antialias" />
</div>
```

```js
// xxx.js
export default {
  handleClick() {
    const el = this.$refs.canvas1;
    const ctx = el.getContext('2d');
    ctx.beginPath();
    ctx.arc(100, 75, 50, 0, 6.28);
    ctx.stroke();
  },
  antialias() {
    const el = this.$refs.canvas1;
    const ctx = el.getContext('2d', { antialias: true });
    ctx.beginPath();
    ctx.arc(100, 75, 50, 0, 6.28);
    ctx.stroke();
  }
}
```

* 示意图（关闭抗锯齿）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/7p1d7vY-T5SAeHwilN8SrQ/zh-cn_image_0000002834387575.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=959E2D62FE2F759E980269F38BBEA617AD69766068CECD9E40668AE909026D82)
* 示意图（开启抗锯齿）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/5A_-p7_bTD2dA_YcAI_dTg/zh-cn_image_0000002805987886.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DEB47DD05E506A4FEBBF429F9549B68033D269B7309B1CDA1F8FAEE4D39B37D)

## 属性

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

|名称|类型|描述|
|:----------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|[fillStyle](#fillstyle)|<color> | [CanvasGradient](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-canvas-canvasgradient) | [CanvasPattern](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-components-canvas-canvaspattern)|指定绘制的填充色。 - 类型为<color>时，表示设置填充区域的颜色。 - 类型为CanvasGradient时，表示渐变对象，使用 createLinearGradient()方法创建。 - 类型为CanvasPattern时，使用 createPattern()方法创建。 超出取值范围填充为黑色。|
|[lineWidth](#linewidth)|number|设置绘制线条的宽度。|
|[strokeStyle](#strokestyle)|<color> | [CanvasGradient](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-canvas-canvasgradient) | [CanvasPattern](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-components-canvas-canvaspattern)|设置描边的颜色。 - 类型为<color>时，表示设置描边使用的颜色。 - 类型为CanvasGradient时，表示渐变对象，使用 createLinearGradient()方法创建。 - 类型为CanvasPattern时，使用 createPattern()方法创建。|
|[lineCap](#linecap)|string|指定线端点的样式，可选值为： - butt：线端点以方形结束。 - round：线端点以圆形结束。 - square：线端点以方形结束，该样式下会增加一个长度和线段厚度相同，宽度是线段厚度一半的矩形。 默认值：butt|
|[lineJoin](#linejoin)|string|指定线段间相交的交点样式，可选值为： - round：在线段相连处绘制一个扇形，扇形的圆角半径是线段的宽度。 - bevel：在线段相连处使用三角形为底填充， 每个部分矩形拐角独立。 - miter：在相连部分的外边缘处进行延伸，使其相交于一点，形成一个菱形区域，该属性可以通过设置miterLimit属性展现效果。 默认值：miter|
|[miterLimit](#miterlimit)|number|设置斜接面限制值，该值指定了线条相交处内角和外角的距离。 默认值：10|
|[font](#font)|string|设置文本绘制中的字体样式。 语法：ctx.font="font-style font-weight font-size font-family"^5+^ - font-style(可选)，用于指定字体样式，支持如下几种样式：normal, italic。 - font-weight(可选)，用于指定字体的粗细，支持如下几种类型：normal, bold, bolder, lighter, 100, 200, 300, 400, 500, 600, 700, 800, 900。 - font-size(可选)，指定字号和行高，单位只支持px。 - font-family(可选)，指定字体系列，支持如下几种类型：sans-serif, serif, monospace。 默认值："normal normal 14px sans-serif"|
|[textAlign](#textalign)|string|设置文本绘制中的文本对齐方式，可选值为： - left：文本左对齐。 - right：文本右对齐。 - center：文本居中对齐。 - start：文本对齐界线开始的地方。 - end：文本对齐界线结束的地方。 ltr布局模式下start和left一致，rtl布局模式下start和right一致。 默认值：left|
|[textBaseline](#textbaseline)|string|设置文本绘制中的基线对齐方式，可选值为： - alphabetic：文本基线是标准的字母基线。 - top：文本基线在文本块的顶部。 - hanging：文本基线是悬挂基线。 - middle：文本基线在文本块的中间。 - ideographic：文字基线是表意字基线；如果字符本身超出了alphabetic 基线，那么ideographic基线位置在字符本身的底部。 - bottom：文本基线在文本块的底部。 与 ideographic 基线的区别在于 ideographic 基线不需要考虑下行字母。 默认值： alphabetic|
|[globalAlpha](#globalalpha)|number|设置透明度。 范围为[0.0, 1.0]，0.0为完全透明，1.0为完全不透明。若给定值小于0.0，则取值0.0；若给定值大于1.0，则取值1.0。|
|[lineDashOffset](#linedashoffset)|number|设置画布的虚线偏移量，精度为float。 默认值：0.0|
|[globalCompositeOperation](#globalcompositeoperation)|string|设置合成操作的方式。类型字段可选值有source-over，source-atop，source-in，source-out，destination-over，destination-atop，destination-in，destination-out，lighter，copy，xor。具体请参考[类型字段说明](#globalcompositeoperation)。 默认值：source-over|
|[shadowBlur](#shadowblur)|number|设置绘制阴影时的模糊级别，值越大越模糊，精度为float。 默认值：0.0|
|[shadowColor](#shadowcolor)|<color>|设置绘制阴影时的阴影颜色。|
|[shadowOffsetX](#shadowoffsetx)|number|设置绘制阴影时和原有对象的水平偏移值。|
|[shadowOffsetY](#shadowoffsety)|number|设置绘制阴影时和原有对象的垂直偏移值。|
|[imageSmoothingEnabled](#imagesmoothingenabled)|boolean|用于设置绘制图片时是否进行图像平滑度调整，true为启用，false为不启用。 默认值：true|

### fillStyle

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.fillStyle = '#0000ff';
    ctx.fillRect(20, 20, 150, 100);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/AusTfaNHQd27uIEC66k7zg/zh-cn_image_0000002834467575.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=115BD412CF597486BBEEA541EC6FE77E8FACF9F65DD92E70FECE142061313540)

### lineWidth

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.lineWidth = 5;
    ctx.strokeRect(25, 25, 85, 105);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/JfubrQEARrWBfcyh2a6vHg/zh-cn_image_0000002806147822.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=322E5CBA168FC422445BD82643904F9C175CEF8986B855A8F45BA83DBC9BE682)

### strokeStyle

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.lineWidth = 10;
    ctx.strokeStyle = '#0000ff';
    ctx.strokeRect(25, 25, 155, 105);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/K-GJMjRlR3u5H7Ug8ghuMQ/zh-cn_image_0000002834387577.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=453599C866684DF55A09CB8E00FCFA7340BBE5E5CABB35EF4188D14F7012748F)

### lineCap

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.lineWidth = 8;
    ctx.beginPath();
    ctx.lineCap = 'round';
    ctx.moveTo(30, 50);
    ctx.lineTo(220, 50);
    ctx.stroke();
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/99EaL99FTxeWeubvU-nmGw/zh-cn_image_0000002805987888.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C100AFCA912472D63D7D695525EE22CD8822514E0F5A5099D19F5823E93619B)

### lineJoin

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.beginPath();
    ctx.lineWidth = 8;
    ctx.lineJoin = 'miter';
    ctx.moveTo(30, 30);
    ctx.lineTo(120, 60);
    ctx.lineTo(30, 110);
    ctx.stroke();
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/ZTBDr0zQSVaMrtwI92fvHg/zh-cn_image_0000002834467577.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=6045BC97F0579677F6B14CBD6324608689496BEEEB23983D0010289CB37A5660)

### miterLimit

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 500px; height: 500px; "></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.lineWidth = 14;
    ctx.lineJoin = 'miter';
    ctx.miterLimit = 3;
    ctx.moveTo(30, 30);
    ctx.lineTo(120, 60);
    ctx.lineTo(30, 70);
    ctx.stroke();
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/lrbl_AU-SZauABGT6S-x6g/zh-cn_image_0000002806147824.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8D770361E6FC3A63CBD97C3CB51CAB513D172FEE5B016FD230239EC9EEC2A1C)

### font

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.font = '30px sans-serif';
    ctx.fillText("Hello World", 20, 60);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/KwwVtTNNSTqNxv2tdMzUEQ/zh-cn_image_0000002834387579.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=C08CF4E886267ACD176F554BA82E679185FBB0AF3E59CBF69AF576E33705F59E)

### textAlign

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.strokeStyle = '#0000ff';
    ctx.moveTo(140, 10);
    ctx.lineTo(140, 160);
    ctx.stroke();
    ctx.font = '18px sans-serif';
    // Show the different textAlign values
    ctx.textAlign = 'start';
    ctx.fillText('textAlign=start', 140, 60);
    ctx.textAlign = 'end';
    ctx.fillText('textAlign=end', 140, 80);
    ctx.textAlign = 'left';
    ctx.fillText('textAlign=left', 140, 100);
    ctx.textAlign = 'center';
    ctx.fillText('textAlign=center',140, 120);
    ctx.textAlign = 'right';
    ctx.fillText('textAlign=right',140, 140);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/BXGPwsvLQiax-o2AKSXA5Q/zh-cn_image_0000002805987890.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=93ECDF19813F68D3D3F21489B595EDBD7FBE7EA54A4FFF701E0A4E9CA89A1D1F)

### textBaseline

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 500px; height: 500px; "></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.strokeStyle = '#0000ff';
    ctx.moveTo(0, 120);
    ctx.lineTo(400, 120);
    ctx.stroke();
    ctx.font = '20px sans-serif';
    ctx.textBaseline = 'top';
    ctx.fillText('Top', 10, 120);
    ctx.textBaseline = 'bottom';
    ctx.fillText('Bottom', 55, 120);
    ctx.textBaseline = 'middle';
    ctx.fillText('Middle', 125, 120);
    ctx.textBaseline = 'alphabetic';
    ctx.fillText('Alphabetic', 195, 120);
    ctx.textBaseline = 'hanging';
    ctx.fillText('Hanging', 295, 120);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/86J-eROlQ221MFOEqN9UGA/zh-cn_image_0000002834467579.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B33033063D1D4A6A603C6E7BBE2CAA0CB5458E3CD3A6EEFD46ACA8ACE2D71CE)

### globalAlpha

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.fillStyle = 'rgb(255,0,0)';
    ctx.fillRect(0, 0, 50, 50);
    ctx.globalAlpha = 0.4;
    ctx.fillStyle = 'rgb(0,0,255)';
    ctx.fillRect(50, 50, 50, 50);

  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/iN3AcOETTfO91kIHDCKnDw/zh-cn_image_0000002806147826.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=41FD334046857673BC3864F349E01886B8B31226D828E3CFF89D24AE084B9E65)

### lineDashOffset

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px; background-color: #ffff00;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.arc(100, 75, 50, 0, 6.28);
    ctx.setLineDash([10, 20]);
    ctx.lineDashOffset = 10.0;
    ctx.stroke();
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/8bv6w9cSTCyTfGCzwhdfNA/zh-cn_image_0000002834387581.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=70AA5781FDF0D5D99E00CB0DA6104553E349F6ECB1B80DF5DA9CE54A5B5F1470)

### globalCompositeOperation

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

类型字段说明。

|值|描述|
|:---------------|:-----------------------|
|source-over|在现有绘制内容上显示新绘制内容，属于默认值。|
|source-atop|在现有绘制内容顶部显示新绘制内容。|
|source-in|在现有绘制内容中显示新绘制内容。|
|source-out|在现有绘制内容之外显示新绘制内容。|
|destination-over|在新绘制内容上方显示现有绘制内容。|
|destination-atop|在新绘制内容顶部显示现有绘制内容。|
|destination-in|在新绘制内容中显示现有绘制内容。|
|destination-out|在新绘制内容外显示现有绘制内容。|
|lighter|显示新绘制内容和现有绘制内容。|
|copy|显示新绘制内容而忽略现有绘制内容。|
|xor|使用异或操作对新绘制内容与现有绘制内容进行融合。|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.fillStyle = 'rgb(255,0,0)';
    ctx.fillRect(20, 20, 50, 50);
    ctx.globalCompositeOperation = 'source-over';
    ctx.fillStyle = 'rgb(0,0,255)';
    ctx.fillRect(50, 50, 50, 50);
    // Start drawing second example
    ctx.fillStyle = 'rgb(255,0,0)';
    ctx.fillRect(120, 20, 50, 50);
    ctx.globalCompositeOperation = 'destination-over';
    ctx.fillStyle = 'rgb(0,0,255)';
    ctx.fillRect(150, 50, 50, 50);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/RKSD0PnkQA65utsRmqF8hw/zh-cn_image_0000002805987892.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=B43BDC3C2265810E72A3B153F60828818D54090B812B8591668F0F0589545B5C)

示例中，新绘制内容是蓝色矩形，现有绘制内容是红色矩形。

### shadowBlur

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.shadowBlur = 30;
    ctx.shadowColor = 'rgb(0,0,0)';
    ctx.fillStyle = 'rgb(255,0,0)';
    ctx.fillRect(20, 20, 100, 80);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/NAfhfdSWRDO5MPoE5RM20Q/zh-cn_image_0000002834467581.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE4C3899829D6981ED7D5796BBE9EE3D36FC95E38C8B22ED98637CBEA42520E5)

### shadowColor

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.shadowBlur = 30;
    ctx.shadowColor = 'rgb(0,0,255)';
    ctx.fillStyle = 'rgb(255,0,0)';
    ctx.fillRect(30, 30, 100, 100);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/uAXMsslxRwu_kQcpZvF5QA/zh-cn_image_0000002806147828.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=21B86AC8D46DE7981C2A8F65D372F52C7451A400B315691C3663281B35077805)

### shadowOffsetX

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.shadowBlur = 10;
    ctx.shadowOffsetX = 20;
    ctx.shadowColor = 'rgb(0,0,0)';
    ctx.fillStyle = 'rgb(255,0,0)';
    ctx.fillRect(20, 20, 100, 80);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/s4k2F8sMRn-8uJWfrn9g1A/zh-cn_image_0000002834387583.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=F79A5A06C81F38C00DDEE987751A165658C1803101BC5EFC06CD542C43DAB7DC)

### shadowOffsetY

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.shadowBlur = 10;
    ctx.shadowOffsetY = 20;
    ctx.shadowColor = 'rgb(0,0,0)';
    ctx.fillStyle = 'rgb(255,0,0)';
    ctx.fillRect(30, 30, 100, 100);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/skewq8s9RKSebT-d7GqCSQ/zh-cn_image_0000002805987894.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DC4C11EA0E866DCFCF7FC60611FB33AD64B57D7384A7A89686FB802FED02DD0)

### imageSmoothingEnabled

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    var img = new Image();
    // 'common/image/example.jpg'需要替换为开发者所需的图像资源文件
    img.src = 'common/image/example.jpg';
    img.onload = function() {
      ctx.imageSmoothingEnabled = false;
      ctx.drawImage(img, 0, 0, 400, 200);
    };
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/yzXF7mcARQGfJqKZmLWuYQ/zh-cn_image_0000002834467583.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D167F1E506096739A76E6655CF79CD30C66DDF6F078D084D2BEEA3511BDD119)

## 方法

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

### fillRect

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

fillRect(x: number, y: number, width:number, height: number): void

填充一个矩形。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:-----|:-----|:-|:------------------|
|x|number|是|指定矩形左上角点的x坐标。 单位：vp|
|y|number|是|指定矩形左上角点的y坐标。 单位：vp|
|width|number|是|指定矩形的宽度。 单位：vp|
|height|number|是|指定矩形的高度。 单位：vp|

**示例：**

```html
  <!-- xxx.hml -->
  <div>
    <canvas ref="canvas" style="width: 500px; height: 500px; background-color: #ffff00;"></canvas>
  </div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.fillRect(20, 20, 200, 150);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/zhsMh5p5QZGbo7TnNOB8Cg/zh-cn_image_0000002806147830.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2E9F8320A8C2048345BAD973CEE010684194BBFC8308AA7790860AB3E94121F)

### clearRect

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

clearRect(x: number, y: number, width:number, height: number): void

删除指定区域内的绘制内容。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:-----|:-----|:-|:------------------|
|x|number|是|指定矩形上的左上角x坐标。 单位：vp|
|y|number|是|指定矩形上的左上角y坐标。 单位：vp|
|width|number|是|指定矩形的宽度。 单位：vp|
|height|number|是|指定矩形的高度。 单位：vp|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 500px; height: 500px; background-color: #ffff00;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.fillStyle = 'rgb(0,0,255)';
    ctx.fillRect(100, 100, 200, 200);
    ctx.clearRect(110, 110, 80, 50);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/87zuqj37SHSydx_fVMTkCA/zh-cn_image_0000002834387585.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=B18BAF7C0C0976E61DD0BA20A73BBC2B7F82DE177CED04C4A52933232DD5BB69)

### strokeRect

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

strokeRect(x: number, y: number, width:number, height: number): void

绘制具有边框的矩形，矩形内部不填充。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:-----|:-----|:-|:-----------------|
|x|number|是|指定矩形的左上角x坐标。 单位：vp|
|y|number|是|指定矩形的左上角y坐标。 单位：vp|
|width|number|是|指定矩形的宽度。 单位：vp|
|height|number|是|指定矩形的高度。 单位：vp|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 500px; height: 500px; "></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.strokeRect(100, 100, 200, 150);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/o-1ERhBIQ5uW4BuiiGiEMA/zh-cn_image_0000002805987896.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=52A75400BA30B42C40DA93549EFCE8D8DF39C9257E9878FBB4CA470658C9F82B)

### fillText

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

fillText(text: string, x: number, y: number): void

绘制填充类文本。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:---|:-----|:-|:--------------------|
|text|string|是|需要绘制的文本内容。|
|x|number|是|需要绘制的文本的左下角x坐标。 单位：vp|
|y|number|是|需要绘制的文本的左下角y坐标。 单位：vp|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.font = '35px sans-serif';
    ctx.fillText("Hello World!", 10, 60);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/F9PWqQI8RwKQonJ0YtgTgA/zh-cn_image_0000002834467585.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9A47C3DA5C35CF10D1B6A6D2FCFE5DAE25A51D892A517CA45F1C3AD72BE7459)

### strokeText

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

strokeText(text: string, x: number, y: number): void

绘制描边类文本。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:---|:-----|:-|:--------------------|
|text|string|是|需要绘制的文本内容。|
|x|number|是|需要绘制的文本的左下角x坐标。 单位：vp|
|y|number|是|需要绘制的文本的左下角y坐标。 单位：vp|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.font = '25px sans-serif';
    ctx.strokeText("Hello World!", 10, 60);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/HKlgTB7vRsO7RuWL5rr9gw/zh-cn_image_0000002806147832.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CA7D149B86786A33870F99701D08093037FC42D727A1FF946054FB14E8FC74F)

### measureText

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

measureText(text: string): TextMetrics

该方法返回一个文本测算的对象，通过该对象可以获取指定文本的宽度值。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:---|:-----|:-|:---------|
|text|string|是|需要进行测量的文本。|

**返回值：**

|类型|说明|
|:----------|:-------------------------------------|
|TextMetrics|包含指定字体的宽度，该宽度可以通过TextMetrics.width来获取。|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.font = '20px sans-serif';
    var txt = 'Hello World';
    ctx.fillText("width:" + ctx.measureText(txt).width, 20, 60);
    ctx.fillText(txt, 20, 110);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/FGlo0Ui1Rzyj5HfFhkF1Rg/zh-cn_image_0000002834387587.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=38046CD75AFAF314BBE7FEEAD8AE6374703EEA406967ED427E8569594C2E293A)

### stroke

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

stroke(): void

进行边框绘制操作。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.moveTo(25, 25);
    ctx.lineTo(25, 250);
    ctx.lineWidth = 6;
    ctx.strokeStyle = 'rgb(0,0,255)';
    ctx.stroke();
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/GG0o6_2YTJKgbFYLdNvaCg/zh-cn_image_0000002805987898.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BDFD71C4CCE3CB7893901343A37BEEA0DBC0FCD62360CBDF0D014E6E155253C)

### beginPath

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

beginPath(): void

创建一个新的绘制路径。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 500px; height: 500px; "></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.beginPath();
    ctx.lineWidth = 6;
    ctx.strokeStyle = '#0000ff';
    ctx.moveTo(15, 80);
    ctx.lineTo(280, 80);
    ctx.stroke();
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/vA_EsDbOQ2ycviyKKiMSyQ/zh-cn_image_0000002834467587.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4529B114087AF738432569D61555C8D87506230F54E4F1F3728234A1E4F50BC)

### moveTo

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

moveTo(x: number, y: number): void

路径从当前点移动到指定点。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:--|:-----|:-|:--------------|
|x|number|是|指定位置的x坐标。 单位：vp|
|y|number|是|指定位置的y坐标。 单位：vp|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.beginPath();
    ctx.moveTo(10, 10);
    ctx.lineTo(280, 160);
    ctx.stroke();
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/o65mtPisQU2RP4B9Wpw2rg/zh-cn_image_0000002806147834.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E1A76BBA9957CDF03FAF4763B0A34BE89A4EF1575271DC5F7F9A85C8781E83B)

### lineTo

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

lineTo(x: number, y: number): void

从当前点到指定点进行路径连接。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:--|:-----|:-|:--------------|
|x|number|是|指定位置的x坐标。 单位：vp|
|y|number|是|指定位置的y坐标。 单位：vp|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.beginPath();
    ctx.moveTo(10, 10);
    ctx.lineTo(280, 160);
    ctx.stroke();
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/rkTma7hkSi2S_LaNq-sJyA/zh-cn_image_0000002834387589.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B1A3E5B3AC2FF8BB000E130FD97D2F4F30EE1CD5FFED5416F963C73CC577720)

### closePath

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

closePath(): void

结束当前路径形成一个封闭路径。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.beginPath();
    ctx.moveTo(30, 30);
    ctx.lineTo(110, 30);
    ctx.lineTo(70, 90);
    ctx.closePath();
    ctx.stroke();
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/7HgkCwdUQXeSFkCAhZDQeg/zh-cn_image_0000002805987900.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=F07CBBC7CEB289BB8C9333F281F00E5D723BFDB5102A5B47F3B038CF5C475126)

### createPattern

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

createPattern(image: Image, repetition: string): Object

通过指定图像和重复方式创建图片填充的模板。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:---------|:-----|:-|:----------------------------------------------------------------------------------------------------------------|
|image|Image|是|图源对象，具体参考[Image对象](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-canvas-image)。|
|repetition|string|是|设置图像重复的方式，取值为：'repeat'、'repeat-x'、 'repeat-y'、'no-repeat'。|

**返回值：**

|类型|说明|
|:-----|:----------------|
|Object|指定图像填充的Pattern对象。|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 1000px; height: 1000px;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    var img = new Image();
    // 'common/images/example.jpg'需要替换为开发者所需的图像资源文件
    img.src = 'common/images/example.jpg';
    var pat = ctx.createPattern(img, 'repeat');
    ctx.fillStyle = pat;
    ctx.fillRect(0, 0, 500, 500);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/rP72wUVpS9KG1pRflpe_lQ/zh-cn_image_0000002834467589.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACD17B0BD8D46FDF0C820C4FCD77597D4E5AED84DB32FACB6BF521BD4D0A5E49)

### bezierCurveTo

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

bezierCurveTo(cp1x: number, cp1y: number, cp2x: number, cp2y: number, x: number, y: number): void

创建三次贝塞尔曲线的路径。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:---|:-----|:-|:-------------------|
|cp1x|number|是|第一个贝塞尔参数的x坐标值。 单位：vp|
|cp1y|number|是|第一个贝塞尔参数的y坐标值。 单位：vp|
|cp2x|number|是|第二个贝塞尔参数的x坐标值。 单位：vp|
|cp2y|number|是|第二个贝塞尔参数的y坐标值。 单位：vp|
|x|number|是|路径结束时的x坐标值。 单位：vp|
|y|number|是|路径结束时的y坐标值。 单位：vp|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.beginPath();
    ctx.moveTo(10, 10);
    ctx.bezierCurveTo(20, 100, 200, 100, 200, 20);
    ctx.stroke();
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/7H3oMtJERhG1rrwVUpLLhA/zh-cn_image_0000002806147836.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=6685D8386B610A87C59072A7087E3D577079574F8020AB09083619634E8CD4FE)

### quadraticCurveTo

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

quadraticCurveTo(cpx: number, cpy: number, x: number, y: number): void

创建二次贝塞尔曲线的路径。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:--|:-----|:-|:----------------|
|cpx|number|是|贝塞尔参数的x坐标值。 单位：vp|
|cpy|number|是|贝塞尔参数的y坐标值。 单位：vp|
|x|number|是|路径结束时的x坐标值。 单位：vp|
|y|number|是|路径结束时的y坐标值。 单位：vp|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.beginPath();
    ctx.moveTo(20, 20);
    ctx.quadraticCurveTo(100, 100, 200, 20);
    ctx.stroke();
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/UuMtDCbRSyKk7jump76Y6Q/zh-cn_image_0000002834387591.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=3610C2DA691E4171A3728035F614802503C76FC4190F7C869AC16B7203FF1E23)

### arc

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

arc(x: number, y: number, radius: number, startAngle: number, endAngle: number, counterclockwise?: boolean): void

绘制弧线路径。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:---------------|:------|:-|:--------------------------------------|
|x|number|是|弧线圆心的x坐标值。 单位：vp|
|y|number|是|弧线圆心的y坐标值。 单位：vp|
|radius|number|是|弧线的圆半径。 单位：vp|
|startAngle|number|是|弧线的起始弧度。 单位：弧度|
|endAngle|number|是|弧线的终止弧度。 单位：弧度|
|counterclockwise|boolean|否|是否逆时针绘制圆弧，true为逆时针，false为顺时针。 默认值：false|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.beginPath();
    ctx.arc(100, 75, 50, 0, 6.28);
    ctx.stroke();
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/BYrpIK1IQy6_43Kzj_pndw/zh-cn_image_0000002805987902.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=491A5E1BBC4394CEE7BC46FCA8BAA73CA7C9AAE9F65F96153594974EF7EF4532)

### arcTo

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

arcTo(x1: number, y1: number, x2: number, y2: number, radius: number): void

依据圆弧经过的点和圆弧半径创建圆弧路径。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:-----|:-----|:-|:--------------------|
|x1|number|是|圆弧经过的第一个点的x坐标值。 单位：vp|
|y1|number|是|圆弧经过的第一个点的y坐标值。 单位：vp|
|x2|number|是|圆弧经过的第二个点的x坐标值。 单位：vp|
|y2|number|是|圆弧经过的第二个点的y坐标值。 单位：vp|
|radius|number|是|圆弧的圆半径值。 单位：vp|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.moveTo(100, 20);
    ctx.arcTo(150, 20, 150, 70, 50); // Create an arc
    ctx.stroke();
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/MbOhCCflSIKkfxgb2SdvEg/zh-cn_image_0000002834467591.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AC6B53C11F54A5AE70ADB16DC63788F35F37FB79AAC8BE0219BBF576E83EB5D)

### ellipse

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

ellipse(x: number, y: number, radiusX: number, radiusY: number, rotation: number, startAngle: number, endAngle: number, counterclockwise?: number): void

在规定的矩形区域绘制一个椭圆。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:---------------|:-----|:-|:------------------------------------------|
|x|number|是|椭圆圆心的x轴坐标。 单位：vp|
|y|number|是|椭圆圆心的y轴坐标。 单位：vp|
|radiusX|number|是|椭圆x轴的半径长度。 单位：vp|
|radiusY|number|是|椭圆y轴的半径长度。 单位：vp|
|rotation|number|是|椭圆的旋转角度。 单位：弧度|
|startAngle|number|是|椭圆绘制的起始点角度。 单位：弧度|
|endAngle|number|是|椭圆绘制的结束点角度。 单位：弧度|
|counterclockwise|number|否|是否以逆时针方向绘制椭圆，0为顺时针，1为逆时针。其它数值均按默认值处理。 默认值：0|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 500px; height: 500px; background-color: #ffff00;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.beginPath();
    ctx.ellipse(200, 200, 50, 100, Math.PI * 0.25, Math.PI * 0.5, Math.PI, 1);
    ctx.stroke();
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/UWabDHh_Rtm5VHfuVG7iBQ/zh-cn_image_0000002806147838.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=58A30487397D9E4CDC9F849CAC109B4B5E48027AA45A9E907E712F1253A48307)

### rect

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

rect(x: number, y: number, width: number, height: number): void

创建矩形路径。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:-----|:-----|:-|:------------------|
|x|number|是|指定矩形的左上角x坐标值。 单位：vp|
|y|number|是|指定矩形的左上角y坐标值。 单位：vp|
|width|number|是|指定矩形的宽度。 单位：vp|
|height|number|是|指定矩形的高度。 单位：vp|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.rect(20, 20, 100, 100); // Create a 100*100 rectangle at (20, 20)
    ctx.stroke(); // Draw it
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/ZptuNRngTYG0Yg-F0HEmzg/zh-cn_image_0000002834387593.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7CE874F4049A8AB174549E8B74AE1419D2F4A63788144B63973798B7412EB1A)

### fill

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

fill(): void

对封闭路径进行填充。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.rect(20, 20, 100, 100); // Create a 100*100 rectangle at (20, 20)
    ctx.fill(); // Draw it in default setting
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/aP6wNqWNTyuAU30y1WdxzQ/zh-cn_image_0000002805987904.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3C66F6B6C623954D94231491923E64FBDFE7DDCBA8479FB3DE9404FE97C0193)

### clip

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

clip(): void

设置当前路径为剪切路径。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 500px; height: 500px;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.rect(100, 100, 200, 200);
    ctx.stroke();
    ctx.clip();
    // Draw red rectangle after clip
    ctx.fillStyle = "rgb(255,0,0)";
    ctx.fillRect(100, 100, 150, 150);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/Oq8oI9T5TTyQxsDI92uM1Q/zh-cn_image_0000002834467593.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=541292D4DACE63DCD78DDCC3067E54EA763B845EEA3EEDEBD30405291CF68755)

### rotate

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

rotate(rotate: number): void

针对当前坐标轴进行顺时针旋转。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:-----|:-----|:-|:--------------------------------------------|
|rotate|number|是|设置顺时针旋转的弧度值，可以通过Math.PI / 180将角度转换为弧度值。 单位：弧度|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.rotate(45 * Math.PI / 180); // Rotate the rectangle 45 degrees
    ctx.fillRect(70, 20, 50, 50);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/5M8HiHTkTDiVOYnKXH-NGA/zh-cn_image_0000002806147840.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D922B85672E37D6D3EA4AB5130680EFB436E30840478B2E1EF8AD52D48532F2)

### scale

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

scale(x: number, y: number): void

设置canvas画布的缩放变换属性，后续的绘制操作将按照缩放比例进行缩放。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:--|:-----|:-|:----------|
|x|number|是|设置水平方向的缩放值。|
|y|number|是|设置垂直方向的缩放值。|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.strokeRect(10, 10, 25, 25);
    ctx.scale(2, 2);// Scale to 200%
    ctx.strokeRect(10, 10, 25, 25);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/rFA1Xw_kT_2p2MrhpbqYZg/zh-cn_image_0000002834387595.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=B24C4976409F3DBED39E023A311A8CC6E461C659375D6DA41214FBE0E56FCC91)

### transform

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

transform(scaleX: number, skewX: number, skewY: number, scaleY: number, translateX: number, translateY: number): void

transform方法对应一个变换矩阵，当需要对一个图形进行变换的时候，只要设置此变换矩阵相应的参数，对图形的各个顶点的坐标分别乘以这个矩阵，就能得到新的顶点的坐标。矩阵变换效果可叠加。
> 说明
>
> 变换后的坐标计算方式（x和y为变换前坐标，x'和y'为变换后坐标）：
>
> * x' = scaleX * x + skewY * y + translateX
>
> * y' = skewX * x + scaleY * y + translateY

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:---------|:-----|:-|:-------------|
|scaleX|number|是|指定水平缩放值。|
|skewX|number|是|指定水平倾斜值。|
|skewY|number|是|指定垂直倾斜值。|
|scaleY|number|是|指定垂直缩放值。|
|translateX|number|是|指定水平移动值。 单位：vp|
|translateY|number|是|指定垂直移动值。 单位：vp|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.fillStyle = 'rgb(0,0,0)';
    ctx.fillRect(0, 0, 100, 100);
    ctx.transform(1, 0.5, -0.5, 1, 10, 10);
    ctx.fillStyle = 'rgb(255,0,0)';
    ctx.fillRect(0, 0, 100, 100);
    ctx.transform(1, 0.5, -0.5, 1, 10, 10);
    ctx.fillStyle = 'rgb(0,0,255)';
    ctx.fillRect(0, 0, 100, 100);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/jrowX1V-QMuLimHcVHnSvQ/zh-cn_image_0000002805987906.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F977DA49C4B0F37F14EB98227B7A671C3652F64256AF90F3D5D03D42A777348)

### setTransform

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

setTransform(scaleX: number, skewX: number, skewY: number, scaleY: number, translateX: number, translateY: number): void

setTransform方法使用的参数和transform()方法相同，但setTransform()方法会重置现有的变换矩阵并创建新的变换矩阵。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:---------|:-----|:-|:-------------|
|scaleX|number|是|指定水平缩放值。|
|skewX|number|是|指定水平倾斜值。|
|skewY|number|是|指定垂直倾斜值。|
|scaleY|number|是|指定垂直缩放值。|
|translateX|number|是|指定水平移动值。 单位：vp|
|translateY|number|是|指定垂直移动值。 单位：vp|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.fillStyle = 'rgb(255,0,0)';
    ctx.fillRect(0, 0, 100, 100);
    ctx.setTransform(1,0.5, -0.5, 1, 10, 10);
    ctx.fillStyle = 'rgb(0,0,255)';
    ctx.fillRect(0, 0, 100, 100);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/d06pZ8kmSr60RXIBtF4Gjw/zh-cn_image_0000002834467595.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=E42DFC2B1B4B038788C090B5892FC960FD7FE82355585A5BAEDCF7F7A10B44A6)

### translate

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

translate(x: number, y: number): void

移动当前坐标系的原点。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:--|:-----|:-|:-------------|
|x|number|是|设置水平平移量。 单位：vp|
|y|number|是|设置竖直平移量。 单位：vp|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.fillRect(10, 10, 50, 50);
    ctx.translate(70, 70);
    ctx.fillRect(10, 10, 50, 50);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/mc7egA4LTU64PEwoY3KT5g/zh-cn_image_0000002806147842.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5B0C38C70441C0098DE5D2C1D418418E94275E7D6D0F80E9DA9D2F983D6C65C)

### createPath2D

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

createPath2D(path?: Path2D): Path2D

创建一个Path2D对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:---|:-----|:-|:------------------------|
|path|Path2D|否|Path2D对象。 默认值：空的Path2D对象。|

**返回值：**

|类型|说明|
|:-----|:--------------------------------------------------------------------------------------------------------------|
|Path2D|返回创建的[Path2D对象](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-canvas-path2d)。|

### createPath2D

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

createPath2D(cmds?: string): Path2D

创建一个Path2D对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:---|:-----|:-|:---------------------|
|cmds|string|否|SVG的Path描述字符串。 默认值：""。|

**返回值：**

|类型|说明|
|:-----|:--------------------------------------------------------------------------------------------------------------|
|Path2D|返回创建的[Path2D对象](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-canvas-path2d)。|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 500px; height: 500px; background-color: #ffff00;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    var path1 = ctx.createPath2D();
    path1.moveTo(100, 100);
    path1.lineTo(200, 100);
    path1.lineTo(100, 200);
    path1.closePath();
    ctx.stroke(path1);
    var path2 = ctx.createPath2D("M150 150 L50 250 L250 250 Z");
    ctx.stroke(path2);
    var path3 = ctx.createPath2D(path2);
    ctx.stroke(path3);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/M_WN7R3JQwqhQbOFmWhnpg/zh-cn_image_0000002834387597.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE833572DD741148FE0E7D82743C0AAD9A75A2EB69B5FF5472771131A1874508)

### drawImage

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

drawImage(image: Image | PixelMap, sx: number, sy: number, sWidth: number, sHeight: number, dx: number, dy: number, dWidth: number, dHeight: number):void

进行图像绘制。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:------|:-------------------|:-|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|image|Image | PixelMap^9+^|是|图片资源，请参考[Image对象](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-canvas-image) 或[PixelMap](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-image-pixelmap)对象。|
|sx|number|是|裁切源图像时距离源图像左上角的x坐标值。 单位：vp|
|sy|number|是|裁切源图像时距离源图像左上角的y坐标值。 单位：vp|
|sWidth|number|是|裁切源图像时需要裁切的宽度。 单位：vp|
|sHeight|number|是|裁切源图像时需要裁切的高度。 单位：vp|
|dx|number|是|绘制区域左上角在x轴的位置。 单位：vp|
|dy|number|是|绘制区域左上角在y 轴的位置。 单位：vp|
|dWidth|number|是|绘制区域的宽度。 单位：vp|
|dHeight|number|是|绘制区域的高度。 单位：vp|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 500px; height: 500px; background-color: #ffff00;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    var test = this.$refs.canvas;
    var ctx = test.getContext('2d');
    var img = new Image();
    // 'common/image/test.jpg'需要替换为开发者所需的图像资源文件
    img.src = 'common/image/test.jpg';
    ctx.drawImage(img, 0, 0, 200, 200, 10, 10, 200, 200);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/MpMWuN-OQ4SoA85qcDOkPA/zh-cn_image_0000002805987908.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF7C30EE88460906817954831EA83E952E20C6B3A4ABF1AC0AD7D55D7D8D72AC)

### restore

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

restore(): void

对保存的绘图上下文进行恢复。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px; background-color: #ffff00;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.restore();
  }
}
```

### save

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

save(): void

对当前的绘图上下文进行保存。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px; background-color: #ffff00;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.save();
  }
}
```

### createLinearGradient^6+^

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

createLinearGradient(x0: number, y0: number, x1: number, y1: number): CanvasGradient

创建一个线性渐变色，返回[CanvasGradient对象](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-canvas-canvasgradient)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:--|:-----|:-|:-------------|
|x0|number|是|起点的x轴坐标。 单位：vp|
|y0|number|是|起点的y轴坐标。 单位：vp|
|x1|number|是|终点的x轴坐标。 单位：vp|
|y1|number|是|终点的y轴坐标。 单位：vp|

**返回值：**

|类型|说明|
|:-------------|:---------------------|
|CanvasGradient|返回创建的CanvasGradient对象。|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 500px; height: 500px; background-color: #ffff00;"></canvas>
  <input type="button" style="width: 180px; height: 60px;" value="fillStyle" onclick="handleClick" />
</div>
```

```js
// xxx.js
export default {
  handleClick() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    // Linear gradient: start(50,0) end(300,100)
    var gradient = ctx.createLinearGradient(50,0, 300,100);
    // Add three color stops
    gradient.addColorStop(0.0, '#ff0000');
    gradient.addColorStop(0.5, '#ffffff');
    gradient.addColorStop(1.0, '#00ff00');
    // Set the fill style and draw a rectangle
    ctx.fillStyle = gradient;
    ctx.fillRect(0, 0, 500, 500);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/EARkhox9T8KRHs8XoLATxg/zh-cn_image_0000002834467597.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=0606D380D13F143C795325F1C0E597894B2EC0A871BC388DF885EFC0C90B10A4)

### createRadialGradient^6+^

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

createRadialGradient(x0: number, y0: number, r0: number, x1: number, y1: number, r1: number): CanvasGradient

创建一个径向渐变色，返回[CanvasGradient对象](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-canvas-canvasgradient)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:--|:-----|:-|:----------------------|
|x0|number|是|起始圆的x轴坐标。 单位：vp|
|y0|number|是|起始圆的y轴坐标。 单位：vp|
|r0|number|是|起始圆的半径。必须是非负且有限的。 单位：vp|
|x1|number|是|终点圆的x轴坐标。 单位：vp|
|y1|number|是|终点圆的y轴坐标。 单位：vp|
|r1|number|是|终点圆的半径。必须为非负且有限的。 单位：vp|

**返回值：**

|类型|说明|
|:-------------|:---------------------|
|CanvasGradient|返回创建的CanvasGradient对象。|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 500px; height: 500px; background-color: #ffff00;"></canvas>
  <input type="button" style="width: 180px; height: 60px;" value="fillStyle" onclick="handleClick" />
</div>
```

```js
// xxx.js
export default {
  handleClick() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    // Radial gradient: inner circle(200,200,r:50) outer circle(200,200,r:200)
    var gradient = ctx.createRadialGradient(200,200,50, 200,200,200);
    // Add three color stops
    gradient.addColorStop(0.0, '#ff0000');
    gradient.addColorStop(0.5, '#ffffff');
    gradient.addColorStop(1.0, '#00ff00');
    // Set the fill style and draw a rectangle
    ctx.fillStyle = gradient;
    ctx.fillRect(0, 0, 500, 500);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/CTHE_bQtSCqDi7Ib49jVtw/zh-cn_image_0000002806147844.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=00AC4B56825B1523DF8611C3EABF89B592F6F8792E4A66DEEB249685F3A32A75)

### createImageData

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

createImageData(width: number, height: number): ImageData

创建新的、空白的、指定大小的ImageData对象，请参考[ImageData对象](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-canvas-imagedata)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:-----|:-----|:-|:------------------|
|width|number|是|ImageData的宽度。 单位：vp|
|height|number|是|ImageData的高度。 单位：vp|

**返回值：**

|类型|说明|
|:------------------------------------------------------------------------------------------------------------|:----------------|
|[ImageData](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-canvas-imagedata)|返回创建的ImageData对象。|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px; background-color: #ffff00;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    var imageData = ctx.createImageData(50, 100);  // Create ImageData with 50px width and 100px height
  }
}
```

### createImageData

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

createImageData(imageData: ImageData): ImageData

根据一个现有的ImageData对象，重新创建一个宽、高相同但不会复制图像数据的ImageData对象，请参考[ImageData对象](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-canvas-imagedata)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:--------|:------------------------------------------------------------------------------------------------------------|:-|:----------------|
|imageData|[ImageData](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-canvas-imagedata)|是|复制现有的ImageData对象。|

**返回值：**

|类型|说明|
|:------------------------------------------------------------------------------------------------------------|:----------------|
|[ImageData](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-canvas-imagedata)|返回创建的ImageData对象。|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px; background-color: #ffff00;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    var imageData = ctx.createImageData(50, 100);  // Create ImageData with 50px width and 100px height
    var newImageData = ctx.createImageData(imageData);  // Create ImageData using the input imageData
  }
}
```

### getImageData

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

getImageData(sx: number, sy: number, sw: number, sh: number): ImageData

以当前canvas指定区域内的像素创建[ImageData对象](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-canvas-imagedata)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:--|:-----|:-|:--------------------|
|sx|number|是|需要输出的区域的左上角x坐标。 单位：vp|
|sy|number|是|需要输出的区域的左上角y坐标。 单位：vp|
|sw|number|是|需要输出的区域的宽度。 单位：vp|
|sh|number|是|需要输出的区域的高度。 单位：vp|

**返回值：**

|类型|说明|
|:------------------------------------------------------------------------------------------------------------|:----------------------|
|[ImageData](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-canvas-imagedata)|返回包含指定区域像素的ImageData对象。|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas id="getImageData" style="width: 200px; height: 150px; background-color: #ffff00;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const test = this.$element('getImageData')
    const ctx = test.getContext('2d');
    var imageData = ctx.getImageData(0, 0, 280, 300);
  }
}
```

### putImageData

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

putImageData(imageData: ImageData, dx: number, dy: number, dirtyX: number, dirtyY: number, dirtyWidth: number, dirtyHeight: number): void

使用ImageData数据裁剪后填充至新的矩形区域。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:----------|:------------------------------------------------------------------------------------------------------------|:-|:----------------------------------|
|imageData|[ImageData](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-canvas-imagedata)|是|包含像素值的ImageData对象。|
|dx|number|是|填充区域在x轴方向的偏移量。 单位：vp|
|dy|number|是|填充区域在y轴方向的偏移量。 单位：vp|
|dirtyX|number|是|源图像数据矩形裁切范围左上角距离源图像左上角的x轴偏移量。 单位：vp|
|dirtyY|number|是|源图像数据矩形裁切范围左上角距离源图像左上角的y轴偏移量。 单位：vp|
|dirtyWidth|number|是|源图像数据矩形裁切范围的宽度。 单位：vp|
|dirtyHeight|number|是|源图像数据矩形裁切范围的高度。 单位：vp|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas id="putImageData" style="width: 200px; height: 150px; background-color: #D5D5D5;"></canvas>
</div>
```

```js
// xxx.js
export default {
    onShow() {
        const test = this.$element('putImageData')
        const ctx = test.getContext('2d');
        var imgData = ctx.createImageData(100, 100);
        for (var i = 0; i < imgData.data.length; i += 4) {
            imgData.data[i + 0] = 39;
            imgData.data[i + 1] = 135;
            imgData.data[i + 2] = 217;
            imgData.data[i + 3] = 255;
        }
        ctx.putImageData(imgData, 10, 10, 0, 0, 100, 50);
    }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/U9JR8pdxRhqq4X4x28hXww/zh-cn_image_0000002834387599.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=756F47EB8C6BCFE38C9DE81D2311C176B8DA585BC288FD65ACBE1EF2B20E77BD)

### putImageData

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

putImageData(imageData: ImageData, dx: number, dy: number): void

使用ImageData数据填充新的矩形区域。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:--------|:------------------------------------------------------------------------------------------------------------|:-|:-------------------|
|imageData|[ImageData](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-canvas-imagedata)|是|包含像素值的ImageData对象。|
|dx|number|是|填充区域在x轴方向的偏移量。 单位：vp|
|dy|number|是|填充区域在y轴方向的偏移量。 单位：vp|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas id="putImageData" style="width: 200px; height: 150px; background-color: #ffff00;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const test = this.$element('putImageData')
    const ctx = test.getContext('2d');
    var imgData = ctx.createImageData(100, 100);
    for (var i = 0; i < imgData.data.length; i += 4) {
      imgData.data[i + 0] = 255;
      imgData.data[i + 1] = 0;
      imgData.data[i + 2] = 0;
      imgData.data[i + 3] = 255;
  }
  ctx.putImageData(imgData, 10, 10);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/PshjKm8LRxmXbNQQrIxGVQ/zh-cn_image_0000002805987910.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=2845F754234ED9E845870F9AD85D721888381BD494ADEC0997A282B36536DBA2)

### getPixelMap^9+^

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

getPixelMap(sx: number, sy: number, sw: number, sh: number): PixelMap

获取用当前canvas指定区域内的像素创建的PixelMap对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:--|:-----|:-|:-----------------|
|sx|number|是|指定区域的左上角x坐标。 单位：vp|
|sy|number|是|指定区域的左上角y坐标。 单位：vp|
|sw|number|是|指定区域的宽度。 单位：vp|
|sh|number|是|指定区域的高度。 单位：vp|

**返回值：**

|类型|说明|
|:------------------------------------------------------------------------------------------------------|:---------------------|
|[PixelMap](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-image-pixelmap)|返回包含指定区域像素的PixelMap对象。|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas id="canvasId" style="width: 200px; height: 150px; background-color: #ffff00;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const test = this.$element('canvasId')
    const ctx = test.getContext('2d');
    var pixelMap = ctx.getPixelMap(0, 0, 280, 300);
  }
}
```

### setLineDash

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

setLineDash(segments: Array<number>): void

设置画布的虚线样式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:-------|:------------|:-|:-------------------|
|segments|Array<number>|是|作为数组用来描述线段如何交替和间距长度。|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px; background-color: #ffff00;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    ctx.arc(100, 75, 50, 0, 6.28);
    ctx.setLineDash([10, 20]);
    ctx.stroke();
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/wplVYpaHTYGm0-aDBfcUmg/zh-cn_image_0000002834467599.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0D5118065AAE374B9A060A09B7E52B9C4AA8F01E799E8726B2CA72686783CE1)

### getLineDash

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

getLineDash(): Array<number>

获得当前画布的虚线样式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

|类型|说明|
|:------------|:-----------------------|
|Array<number>|返回数组，该数组用来描述线段如何交替和间距长度。|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    var info = ctx.getLineDash();
  }
}
```

### transferFromImageBitmap^7+^

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

transferFromImageBitmap(bitmap: ImageBitmap): void

显示给定的[ImageBitmap对象](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-canvas-imagebitmap)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:-----|:----------------------------------------------------------------------------------------------------------------|:-|:-----------------|
|bitmap|[ImageBitmap](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-canvas-imagebitmap)|是|待显示的ImageBitmap对象。|

**示例：**

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 500px; height: 500px; background-color: #ffff00;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    var canvas = this.$refs.canvas.getContext('2d');
    var offscreen = new OffscreenCanvas(500, 500);
    var offscreenCanvasCtx = offscreen.getContext("2d");
    offscreenCanvasCtx.fillRect(0, 0, 200, 200);

    var bitmap = offscreen.transferToImageBitmap();
    canvas.transferFromImageBitmap(bitmap);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/f6hyjxETRee3dfWOEAGF9g/zh-cn_image_0000002806147846.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAC448C88FE8FE9818A086DA99C24E93AAAA1700C600396C8AED8DBE34400E17)

