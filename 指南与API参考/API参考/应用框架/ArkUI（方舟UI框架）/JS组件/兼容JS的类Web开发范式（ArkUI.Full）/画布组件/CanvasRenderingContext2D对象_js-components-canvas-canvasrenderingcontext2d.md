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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/F861nQo2TuOkbfAXsMBdrA/zh-cn_image_0000002810366348.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=A92330C1E82698052DC47492EE9D6E3DFE23EC5A6FE62C86F51F502449925C1C)
* 示意图（开启抗锯齿）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/JYNJukAXSwiYkTk9GMOc3g/zh-cn_image_0000002838526247.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=470BADF4942AD12565A646693A5EA9ACFE3C7F7165EBFD6BA2C25EA9AC257DFC)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/Fyn2kbkdS7O7kuLz5q4xZg/zh-cn_image_0000002810526344.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=939AB261D354434E0892218B3A2DF8653C15CCE7D6663E8804E4F4E844403E7C)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/lW5uYqWPSxOLvHWbwQ0muQ/zh-cn_image_0000002838486277.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=5421BCD740E127BBB79B9F4D2799D891A44C7455BC8DC5570B84718FB52E50FD)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/4KU2QXZOTYyaOER02DjOww/zh-cn_image_0000002810366350.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E04A1B99FB1EB670225DD28BADCAE158CDD37F26B84FA94CAE3D3783010EF14)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/ZFEBVz2DSbWjpIaHlE4Kpw/zh-cn_image_0000002838526249.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DCD2AEB9EBBAEFDE34462D1F3469D9C7D3420386BB1C982D083ACE2D7E575C9)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/mZjLUD4ZTdmgxEY3NjEHKw/zh-cn_image_0000002810526346.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE6A47801C63FAD15B7467C689E4C4276119905A0D76355ABF2C1FB0570E71E5)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/gTbFu2awSaWeWPv9aIm_7g/zh-cn_image_0000002838486279.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=81144E2715D262FFCBC801AD861AE9DFD84F14347FBBEE5DD703D3E81C881421)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/0xr6ZBWATtKi6m4BToTBSQ/zh-cn_image_0000002810366352.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=83593ACC89E2613FA97C22C5673D72F39F756FB4047D588674557F581333319D)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/tp7l8QSNSeaa_8exo55gYQ/zh-cn_image_0000002838526251.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=98F292399361355D0785D844C310B37FBE6CC935993432CAF1D011064AD4F570)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/sJ4a1aylSoOBdz3sjC_uEA/zh-cn_image_0000002810526348.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=880768423F6F1EE2CBC608E8868715A83ED2901E6A05ADD4262088BEE93B3C3D)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/h1GjRP_dTlKJyuRxkOHF-A/zh-cn_image_0000002838486281.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=27F25037BC8A9647EEB9892A3BFE8A7CEE6CF0EFF5C3EDCF76A7435AE1729BAE)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/Tcboqyx5RO2EC3REgj46Gg/zh-cn_image_0000002810366354.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA8A5735BC765F572A1EDBD67E0D8D03BA837EF156BDB609093B2EA42E4290BF)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/Bmnfaaa_SrWlwEc-JUxZIw/zh-cn_image_0000002838526253.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=35C5E93BAA2C64127D2719612F911AD4B740DBF93C4619A557EA47C539336768)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/0x-F_3SyTMadXT87dbmgPA/zh-cn_image_0000002810526350.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DCE67DFCD78513DC4741EBAF4CEF5D78ACDA7DC7B2B499FD590E281C0872D46)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/tbV6d_auS7yDeKG8e9lEvg/zh-cn_image_0000002838486283.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3044E83937C7FF44F7FBF433C24C6E9AC0E1A60885D652A29789937793A4C5B)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/zkeJS68BTRen1KFH0iP1pQ/zh-cn_image_0000002810366356.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDEA15438B87C8ADD47281FD9B744169F2787A4E381C9388406A7CB35CF16409)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/3aJN7L0cSU6mSvY0VbHvqg/zh-cn_image_0000002838526255.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=08035F0A01BC59807A665EC462F057D7001B0AEF10A16C642A026A8918ED31F0)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/__XYH1mtS4S1vKb3d21JCQ/zh-cn_image_0000002810526352.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=C03869E5999863793A1450C155FA452C5443ED4F2A151D32C8B3C5B888525E4F)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/4O0wndJjSnO1aorTOJGtXA/zh-cn_image_0000002838486285.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DB1D049A69321C82BA3F7200E56B1635798968EF32DBA041310FF24B33EB013)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/7Uv0Pyl8THGPsidY1PYzkg/zh-cn_image_0000002810366358.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=B146916BDA4A59BAE2FEF8E8BABAF02D2EA261BAAC3188091558D5F5DCCBC2BA)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/P3GzEdqHT0y1_dHQVqbWFg/zh-cn_image_0000002838526257.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=516B5D77FB9F12CC60110B532C04F94B1BD7105E122E17892529B5345D43212B)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/YjWskvgTSICXjkB6GKyRuw/zh-cn_image_0000002810526354.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=27EC5B3B451DFD731E4F31D2A87B84D59B754239EFEC94276D50EED8FE5BF79E)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/86_nx9QYQ-2qR_hNNwY1QA/zh-cn_image_0000002838486287.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E93BCCF860F722A00059A5B6E1F54AD1778DD932CEE630B354525265DCFD225)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/KiMRtaaBQuu2GXWCQ1Jrmg/zh-cn_image_0000002810366360.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=405C4B61199C5B8B9096B73E5562F10D2F99983520837BB1F6CD2744BC185491)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/6AGTQn62R3igGzaSIWqpzA/zh-cn_image_0000002838526259.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=0721C504FBCCA96B0C142CCFEB07C56E69001C9514613DCF7000E7998CC46815)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/i6AKhZV9QdeboDYWeVVghQ/zh-cn_image_0000002810526356.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCD04AD7169BE1C006D351320DF2EE172B8B28CDA8EA35E4FF1092C3A9BBB4A4)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/c2nWu6A4QXm2JRjJdXbF5w/zh-cn_image_0000002838486289.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8D4FAFAD8CDFED687FDFB919D54B778EB303192DE07193E32E600ABBD021535)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/dfW6JEthRjGbLRZ33RbZpA/zh-cn_image_0000002810366362.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D6F5D97B37CC268CFDC2C5834ED5874686E581A470D9FB92B8ED36068B197CE)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/tp1qpBPFSwWi7eWpR1S4tQ/zh-cn_image_0000002838526261.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=C014932F5F8DF434AA1DF76146A32DAFCA67282B7DDE680897B3AF0C9B6CF83D)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/IaOC8QDQQRKjQEwcv7IJFg/zh-cn_image_0000002810526358.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=163A5FF77E06134F692A07E108E464A14503E25116E9402026390B8764BDAE63)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/YkOrROabTwe8LvVYZLDpYw/zh-cn_image_0000002838486291.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD858F0733A6817B71F65423F9027018BCF2454581ABC38D1B7FBF057B9E388A)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/lwW1tIwSQv-A-ez6vVIqSA/zh-cn_image_0000002810366364.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=2232F61FD74C8A802A476E5647BB957049971EEE22FAB579E54596B3A2710BD2)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/M_EyMkHmSvCGBQoEnP-xFg/zh-cn_image_0000002838526263.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B35A6E9BF79F191D0353886057CF793A77600BAC1FEEDDEF22729519DEF9880)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/SppiiDTtScySTt0YoPFX_w/zh-cn_image_0000002810526360.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD71C7AF88696E729428B4F2BF43BE1BF5A5DEC61BE90BC2FAADAF705B2F77E8)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/8uYJHq9PTK6na0cqrSi4ew/zh-cn_image_0000002838486293.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=F39B2FEBC5ACB532BE497F57A760E9DD1F4C203A0CEF948110F879D9D1152B36)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/dETXxKl_R0ilJpdeIrNzxw/zh-cn_image_0000002810366366.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=44E0F248D14023E54F2C887F98AAB0C4B3AA455FECC34295B05B050610509EC6)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/68KVvk3cSmO8MZOznQZmdA/zh-cn_image_0000002838526265.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=43BA0A97B6F87282E4C6D3A7B973A5BCD3F4C8AAB2A08C60EC0A69D9EDFD4B3A)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/fN692XUkRP2Rvn6E0Fg14w/zh-cn_image_0000002810526362.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A29A821DC3D945AD2440DEACC855FEB1EBD05E3D87F82A1EE0AE51D88989A4C)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/HV9SiuIoSo2EM0d7WGi1BQ/zh-cn_image_0000002838486295.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=52E5F3F604465D16FFE212FB66AA0A2D6BB167D7AAD5AB6B5AEFC1F1981543AE)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/ZwpgQPMOTvCH4ZMlvSAjTA/zh-cn_image_0000002810366368.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C95D5549943F111802C814FBA246A959D5C9404938917F0E7F8D6B02CFE1D75)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/qDtyiywESh-osNHjHOoPNg/zh-cn_image_0000002838526267.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AE33C3E084DD67DC6CF07AC9907D32C838182C3E8B8FF0954F6591614BC7865)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/PobYOyKdTHCvXHlSJnic4g/zh-cn_image_0000002810526364.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4C4ABEF066306179D86E028F7B17FBA44AD3803A84CCB5DBD5D78AF9440672D)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/q178pU9MShyg3VXcRM8QIA/zh-cn_image_0000002838486297.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DA7DEA3DAAD1AA45A728EBC16B902B80B570C445D51DE78E430656A5FA7BC17)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/DfuWSIOWRXaMuvYSY7kw_w/zh-cn_image_0000002810366370.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D0E17F75B104DBBA25532046A537884AE622DAC4CE30202969BE2931C640589)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/GcyxbWOhR2ujaY6tl-cF2g/zh-cn_image_0000002838526269.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE0D23294D7B5020452A91732D7BB8876CFCD5F7D5CEB7FF929F9C19D5AA4AC1)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/VogdCOnRQaqX6rQOC-RXbw/zh-cn_image_0000002810526366.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=18BEF654B5B3C03A3D2FFA58B6869E0066007F1B84594F38F16F7D96E943B14A)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/aSXJR9lrQoKUN-VlbT85ng/zh-cn_image_0000002838486299.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E98905AEA36B8503151F79B6F7E7B6DE850598F34981CA8E3E683AF21A0EE47)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/SSIQBdNBSpCoBXu5HKFEzA/zh-cn_image_0000002810366372.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=A925D78E48843DC17FCFCBE2CC9932C59BD3ED80E1E8C97CBF1D58A51F1EFA2A)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/fztaPBVOT8y1NZivulrDzQ/zh-cn_image_0000002838526271.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FB190C511773D43DF4B9C5E23BB7548C7E38DA85D57607D83A315EC20784174)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/Y0XdvavxRqG4IA7vN0jX4A/zh-cn_image_0000002810526368.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6A12DDA96CFA0E4C534B4C70E9569C1542B309E731D950FE0588E95B46C93DA)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/cF0SwNOyRHuWrRx1ccFtsQ/zh-cn_image_0000002838486301.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5E7336AB5C5B37475D9E4615399806CF3BB48B73C1A200819E13282BFBA0462)

