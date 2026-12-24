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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/VSXd-3QVRCq_r6fftXdtOw/zh-cn_image_0000002840627365.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFE96875BBE92A3F03BB288AFB3C34E8AB0D8329FE6DE177502284DAE3995D21)
* 示意图（开启抗锯齿）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/DZKV28okSLCIAoJzUIsaqg/zh-cn_image_0000002812587508.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AA0BA5F34A3CD91051AE69951494E898EEA35AEFF93465331E6B5601AAC6170)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/zkZR4LV1REi8lHrb5VY4Eg/zh-cn_image_0000002812747512.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=8634A38BB7A0FF58B24BFC52F8DCA3CDCF9BA2FCA3A7E682AB00064673B96FBB)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/zx2EpBcfRDmycNNNd0lRDw/zh-cn_image_0000002840747355.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6369D032EFAFCEAA1F831DBA34E25ADAE26A72FEABD810595144767912B8162)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/skQTSaOJTKWOhS0pvzncmg/zh-cn_image_0000002840627367.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=D596455810F91432DA1B2C8C9D368617F4291393A4BCD99F495B142B2F71F48B)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/0-fnj1HLSSGuY6MQlysKvA/zh-cn_image_0000002812587510.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=3111574AE59410E06EDB7703B1AEB086085BF0EC2862B6F1DEDCF74290CF9D93)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/yuIZ2T47Q5yRdxAghFd3xg/zh-cn_image_0000002812747514.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B3483400C165818D8296AF67F434CF15E9E3AC4EDF2389C16B082556BF084A5)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/FZI5hRi9TXqDdmquqC7K5g/zh-cn_image_0000002840747357.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A6ABE41F74BC780FE2C78D6A94DED3A6CBF9CE56C94ED2900C0DCB95C4BEC0B)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/ZMF_lkXGRMeaWL1d5sjGcQ/zh-cn_image_0000002840627369.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A19789C510E19BC1004D64E5ABDA7D97822CB4A3297A4962FDBF34434CB2907)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/mkbLl0jSQRKdzld6opw1wQ/zh-cn_image_0000002812587512.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=4692D5DBD3F4951EC94F892315C78DF11FE5316515E128268CA77E6819B54EDA)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/HVuK2V6nRUGU5Q59HdMWog/zh-cn_image_0000002812747516.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F84D2F94D4DB16B331485D0A3F36A273A4C0A843CA008CFB1B4088734653A7B)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/J5F1HX3aTAuKFCHaDI6kfg/zh-cn_image_0000002840747359.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=67BB0B4B7EFBB08F917283CF432F708ACDE457F2AE9B4704237B531B17513EB9)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/MMxo2YRGTUWMZflFhL6fFg/zh-cn_image_0000002840627371.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA34D61424A85FA8FF903AE4A5B56864AD02FE4A011B881EB182A3EC6C369D4C)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/hE3l29VaRfuKWVeufY8sdg/zh-cn_image_0000002812587514.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=7653F1234E824C703F8AD60F5A4BB2FFD8D0581B36C497AFEECE3409F7F5B5AF)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/TtbBPb3lSHyvD52LUlXd6g/zh-cn_image_0000002812747518.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAF2AE42163A2F43A717AA71AF44F296F633D9D4CD8B614EE6BDD4D9442A24D1)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/r4-kZGQMToihJcwtG2KkrA/zh-cn_image_0000002840747361.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=79297A6622D6D8AA0C98ADAF28FBA7904482899D63B5B3E4140A32E65E68F6EB)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/SKGAliWoStK0zaqZdyscvA/zh-cn_image_0000002840627373.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=A90559FA691C2EE205F69F1BFAA45C3657F56F670D2B93E579286F74E356DBA1)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/Zedu1OUZRoSQ_bmPtCo7Jg/zh-cn_image_0000002812587516.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E517FC0D408847DC7C6E584C0CC48D99532ECE13A7176E24EC193E61B52C1D6)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/4zDqxV-3RY-BVzSoHNlv3w/zh-cn_image_0000002812747520.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE68D67804FB9BE775079B41FD429CFE676D3628B1F226020F2D102F6C776B08)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/9R2Jm0EcRyuuLZAJ-8AHRQ/zh-cn_image_0000002840747363.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B60D4E7EF832C1702D1DFD3798DA5B27DD77AF69C81421D6BB828DD1B7D5CA3)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/w2cXVFXTS-exKB_kmRkWBA/zh-cn_image_0000002840627375.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=50E40020B6825A33BAD4A1E659E4BDB99BE5CD8A166AA5D3F6568CFF76811F81)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/pYYQM7bMTHic-9d7RQs4Vg/zh-cn_image_0000002812587518.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=E38D8983C5FCC38C6E1786077FF2887DBF236E4CA4C7FCCD133EFDE654A399E1)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/XjCmFruUQFGeIXoRNgZ_Mw/zh-cn_image_0000002812747522.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E0DDAF57B29A901BDE3402D10DC89522562B21238478C792A4DA7382C13D2E1)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/h0bOpEnfSEOd8tJNrydqdg/zh-cn_image_0000002840747365.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AD49D371DBF0FCC13794DD29992E85357EDFDB793181941D077EA730EB6B63C)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/l4eVkPK2QbGJtOw62huAHA/zh-cn_image_0000002840627377.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=8695A3F1E834B4BC111A864649A6C978F98EF1D867A3331779604ADDD5E5E7F6)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/9QyPYse4SaeJTIgJIAM7mw/zh-cn_image_0000002812587520.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=14414B8785A6111C6F6C23C2853E167E36069C28AD23A2B40464D261F90DF018)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/tomc5GI0R4ic5lCAcRg8WQ/zh-cn_image_0000002812747524.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8AC5CFA745462A7FE590AAAD7268AF8E8070BBC33D98F9B3A627855CDDA8B3A)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/9WU-vbL5SvyZo8ywHZhhCA/zh-cn_image_0000002840747367.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=438173FF064DBD5C829C48646347DFD908C4C7A205A8046BC4789BBB7F98BE19)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/H2DRDev6Td2D1fVh4ZGpUA/zh-cn_image_0000002840627379.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=80C51ED60B08ADA9894180BE8108FE10187AD88E6E29972627336E3CCE5057AA)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/c3l0BV5FS3KCX7yywUzAZw/zh-cn_image_0000002812587522.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=E23860DE139C82DCD5580063FC196BD8A1E6039A84E68156AD2ACD61F6A957E7)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/0ouOQRh9Q8qCSJfDqk47AQ/zh-cn_image_0000002812747526.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A476C9D22A3FB18AA01A12BD0B9B10227BE5E4843E2F4EEF33EADADEF1532E6)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/Gtu4JOiNROmZyFalRX79Kg/zh-cn_image_0000002840747369.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=1406301009F5FBC67F8DB54337C114A6CF53DAF2A7B0B8883D0E9408A032823D)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/63JfhWjCQ4-Ap3-JOTyC6A/zh-cn_image_0000002840627381.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=741FE93CE49039FAE940645376A6CBD3E5C40C2F24434F7589D125DB795038FB)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/enuO5bDpSniItc64aj7ZaA/zh-cn_image_0000002812587524.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=7500DE2D00C398D82283102B86460B23499F8F21EDAA7C5BB8A2094D8D7773B6)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/MBgUDwwrSPeGQlUiPUUVRw/zh-cn_image_0000002812747528.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=680D0A5D57F1D161FB99D2BAA989C986E59F697144E16C0F395A5560AE161208)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/ChJkIiX1SFm6DZiy3pZGCQ/zh-cn_image_0000002840747371.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=87FE673EEAC33DFA3702D5EE903A8ECED40ABADAA806E34069E6E262D8DE37F0)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/-ADQBsVFTJCnWWfR0k-7ow/zh-cn_image_0000002840627383.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C6ED3C0B5E289CFE681C1CA0E8CCEF53BA337609E7FA2A531036F9F1BC838DF)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/3rF3biGrTGK1kmrpIDWrqQ/zh-cn_image_0000002812587526.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0FCAFBF45015B51466B5E93A3415D04D001B05A2880881C1A8BFDC1438CDCDB)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/HSWFx5QvTvOqEV9PX-AFRQ/zh-cn_image_0000002812747530.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D39E6A117BD970D56826CAD463B253C909EDE76D550FD89ABB306CAA7218E88)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/pJPuuR7TQZmm2Kaol91A_g/zh-cn_image_0000002840747373.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3DD668A4C5BF48BDDD12425CC8A8FEC41196DCA8F3C19C8B529DDD5DE45720E)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/-ns68VAbQ6uk4pSJhNVS9w/zh-cn_image_0000002840627385.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF79E62A11048975D689F7482F1ADA2DF3B93FCEF732CEDBDB80130142EB5C10)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/JcXFk8JzSUazpwFWUjtIjQ/zh-cn_image_0000002812587528.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=B921C963208069705C15012D1F1D63DB13ABA27D81006999A5325A4C381B89D5)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/5ne163KLQ0-XMQ_X9Y7WQg/zh-cn_image_0000002812747532.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F86A3FD02505F0A933BB64D9D8887312F703814D520A57548827FA549C00213)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/q7tIG8bsRSO4pAGWxMeJmg/zh-cn_image_0000002840747375.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=05C10381116EE85643A0F56F6CF7455BBAC5C2C5D66306B02415A311A364F3E4)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/9csIDuB6RPyecs1IFe0dwQ/zh-cn_image_0000002840627387.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=C195C64A4B211D23183E912F0BB2413E6D860D7718529512D591BBFF680E5AF0)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/XD6l4wCNRZKVIxBmdbCoJQ/zh-cn_image_0000002812587530.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C8EC0DC9A68A9781383B07956A6B11B0AA50982144D4BE05646B0750DD5827C)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/eqvIXW0dQHyLBcbm97Vv8Q/zh-cn_image_0000002812747534.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEFA321133BE53D1F0209353B9A59FF8C0DA72FC79DC12FA7CF281F8C8149B98)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/QDx2D-62RJeDUEODx9xsUA/zh-cn_image_0000002840747377.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AFF84C6382F88D0261E9E30AFCC7C3C0B26BD4EC774CD8AE776F8626E8EF362)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/mAWQ7bDET8OROOsjaD2gVg/zh-cn_image_0000002840627389.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=B22D20EB0CCF5B197F14A8D16B24630D522699B02838DBB4C4239AE91132A6C6)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/wONLE6NgS1G0M0NzY-GnMg/zh-cn_image_0000002812587532.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=377B3FD752A8575A586B7510CDA4C78AE1B7CF7A044773E79BDF52F11D5FCA45)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/ZE1Z964NRdSkhtz85mWvZQ/zh-cn_image_0000002812747536.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5F7E0C2E53A370465192AE97BAA7F38B1617F827D863FE1045DD42F3EDD4F8D)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/h2VxCa_ATyWbe0vzSkPOIQ/zh-cn_image_0000002840747379.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CFDB64299E73A6E7EB1525914B21A6EB91A1A5CCA5B38907C34F2B422D1DC9A)

