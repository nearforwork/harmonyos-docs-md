# Path2D对象

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

路径对象，支持通过对象的接口进行路径的描述，并通过Canvas的[stroke](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-canvas-canvasrenderingcontext2d#stroke)接口进行绘制。
> 说明
>
> 本模块首批接口从API version 4开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## addPath

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

addPath(path: Path2D): void

将另一个路径添加到当前的路径对象中。

**参数：**

|参数|类型|描述|
|:---|:-----|:--------------|
|path|Path2D|需要添加到当前路径的路径对象。|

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
    var path1 = ctx.createPath2D("M250 150 L150 350 L350 350 Z");
    var path2 = ctx.createPath2D();
    path2.addPath(path1);
    ctx.stroke(path2);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/Q3rgCSAcS1KHLaRWqfCfUA/zh-cn_image_0000002834467601.png?HW-CC-KV=V1&HW-CC-Date=20261215T061806Z&HW-CC-Expire=31536000000&HW-CC-Sign=828BF71C59E7BCAF2AB219881966F63CC0968C88910F9B8BB26AEF0829D1D5A2)

## setTransform

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

setTransform(scaleX: number, skewX: number, skewY: number, scaleY: number, translateX: number, translateY: number): void

设置路径变换矩阵。

**参数：**

|参数|类型|描述|
|:---------|:-----|:-------|
|scaleX|number|x轴的缩放比例。|
|skewX|number|x轴的倾斜角度。|
|skewY|number|y轴的倾斜角度。|
|scaleY|number|y轴的缩放比例。|
|translateX|number|x轴的平移距离。|
|translateY|number|y轴的平移距离。|

**示例：**

```html
<!-- xxx.hml -->
<div>
    <canvas ref="canvas" style="width: 300px; height: 250px; background-color: #ffff00;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    var path = ctx.createPath2D("M250 150 L150 350 L350 350 Z");
    path.setTransform(0.8, 0, 0, 0.4, 0, 0);
    ctx.stroke(path);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/mMWKPRmWSWCn9soxnbC3yQ/zh-cn_image_0000002806147850.png?HW-CC-KV=V1&HW-CC-Date=20261215T061806Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D81BFCC86AB1935F3CF5F2D8F86D3268607B06A0A54A00286AA5C6AFC8CA96D)

## closePath

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

closePath(): void

将路径的当前点移回到路径的起点，当前点到起点间画一条直线。如果形状已经闭合或只有一个点，则此功能不执行任何操作。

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
    var path = ctx.createPath2D();
    path.moveTo(200, 100);
    path.lineTo(300, 100);
    path.lineTo(200, 200);
    path.closePath();
    ctx.stroke(path);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/55ihlckLTciMeq-onyZxeA/zh-cn_image_0000002834387603.png?HW-CC-KV=V1&HW-CC-Date=20261215T061806Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9EBFC2EED6266EFE4ECACBD61F2F46B49AC7F3DE590850C50A78924396E2F0C)

## moveTo

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

moveTo(x: number, y: number): void

将路径的当前坐标点移动到目标点，移动过程中不绘制线条。

**参数：**

|参数|类型|描述|
|:-|:-----|:-------|
|x|number|目标点X轴坐标。|
|y|number|目标点Y轴坐标。|

**示例：**

```html
<!-- xxx.hml -->
<div>
    <canvas ref="canvas" style="width: 300px; height: 250px; background-color: #ffff00;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    var path = ctx.createPath2D();
    path.moveTo(50, 100);
    path.lineTo(250, 100);
    path.lineTo(150, 200);
    path.closePath();
    ctx.stroke(path);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/HlShwV6SSneY8EaGqB7AiQ/zh-cn_image_0000002805987914.png?HW-CC-KV=V1&HW-CC-Date=20261215T061806Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AA3EEC959106DF88A49150B6A20596187B82BA3783F7D6D24CAA8E855CA24E7)

## lineTo

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

lineTo(x: number, y: number): void

从当前点绘制一条直线到目标点。

**参数：**

|参数|类型|描述|
|:-|:-----|:-------|
|x|number|目标点X轴坐标。|
|y|number|目标点Y轴坐标。|

**示例：**

```html
<!-- xxx.hml -->
<div>
    <canvas ref="canvas" style="width: 400px; height: 450px; background-color: #ffff00;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    var path = ctx.createPath2D();
    path.moveTo(100, 100);
    path.lineTo(100, 200);
    path.lineTo(200, 200);
    path.lineTo(200, 100);
    path.closePath();
    ctx.stroke(path);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/YohYSSHqTSGxAv0dHRRVTg/zh-cn_image_0000002834467603.png?HW-CC-KV=V1&HW-CC-Date=20261215T061806Z&HW-CC-Expire=31536000000&HW-CC-Sign=F23E51E5AA5AE63FC53EADAA82DE871F318DBE3AD065C011B256AF2C51C60D80)

## bezierCurveTo

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

bezierCurveTo(cp1x: number, cp1y: number, cp2x: number, cp2y: number, x: number, y: number): void

创建三次贝塞尔曲线的路径。

**参数：**

|参数|类型|描述|
|:---|:-----|:-------------|
|cp1x|number|第一个贝塞尔参数的x坐标值。|
|cp1y|number|第一个贝塞尔参数的y坐标值。|
|cp2x|number|第二个贝塞尔参数的x坐标值。|
|cp2y|number|第二个贝塞尔参数的y坐标值。|
|x|number|路径结束时的x坐标值。|
|y|number|路径结束时的y坐标值。|

**示例：**

```html
<!-- xxx.hml -->
<div>
    <canvas ref="canvas" style="width: 300px; height: 250px; background-color: #ffff00;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    var path = ctx.createPath2D();
    path.moveTo(10, 10);
    path.bezierCurveTo(20, 100, 200, 100, 200, 20);
    ctx.stroke(path);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/zTTE3O0GTauSe6yuXvGWeA/zh-cn_image_0000002806147852.png?HW-CC-KV=V1&HW-CC-Date=20261215T061806Z&HW-CC-Expire=31536000000&HW-CC-Sign=717A4547F5BE9745FF450CDA1C2F4AB07FF1C666A4142DE1D39271009DFB8E8A)

## quadraticCurveTo

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

quadraticCurveTo(cpx: number, cpy: number, x: number, y: number): void

创建二次贝塞尔曲线的路径。

**参数：**

|参数|类型|描述|
|:--|:-----|:----------|
|cpx|number|贝塞尔参数的x坐标值。|
|cpy|number|贝塞尔参数的y坐标值。|
|x|number|路径结束时的x坐标值。|
|y|number|路径结束时的y坐标值。|

**示例：**

```html
<!-- xxx.hml -->
<div>
    <canvas ref="canvas" style="width: 300px; height: 250px; background-color: #ffff00;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    var path = ctx.createPath2D();
    path.moveTo(10, 10);
    path.quadraticCurveTo(100, 100, 200, 20);
    ctx.stroke(path);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/Pozz7bqHQY6YpFAPpkNY6g/zh-cn_image_0000002834387605.png?HW-CC-KV=V1&HW-CC-Date=20261215T061806Z&HW-CC-Expire=31536000000&HW-CC-Sign=29B6B3D7A9A3A17FE631EFC90440C3394C3832B79DE4088B92D3342C7F29EAB1)

## arc

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

arc(x: number, y: number, radius: number, startAngle: number, endAngle: number, counterclockwise?: boolean): void

绘制弧线路径。

**参数：**

|参数名|类型|必填|说明|
|:---------------|:------|:-|:--------------------------------------|
|x|number|是|弧线圆心的x坐标值。|
|y|number|是|弧线圆心的y坐标值。|
|radius|number|是|弧线的圆半径。|
|startAngle|number|是|弧线的起始弧度。|
|endAngle|number|是|弧线的终止弧度。|
|counterclockwise|boolean|否|是否逆时针绘制圆弧，true为逆时针，false为顺时针。 默认值：false|

**示例：**

```html
<!-- xxx.hml -->
<div>
    <canvas ref="canvas" style="width: 300px; height: 250px; background-color: #ffff00;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    var path = ctx.createPath2D();
    path.arc(100, 75, 50, 0, 6.28);
    ctx.stroke(path);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/Attnr2QORZOR8Y3VerZxoQ/zh-cn_image_0000002805987916.png?HW-CC-KV=V1&HW-CC-Date=20261215T061806Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C7F5552DEF0F09462161BE4D463B1DF48D9E47688DD1E64BABA35A16D3E4096)

## arcTo

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

arcTo(x1: number, y1: number, x2: number, y2: number, radius: number): void

依据圆弧控制的点和圆弧半径创建圆弧路径。

**参数：**

|参数|类型|描述|
|:-----|:-----|:--------------|
|x1|number|圆弧控制的第一个点的x坐标值。|
|y1|number|圆弧控制的第一个点的y坐标值。|
|x2|number|圆弧控制的第二个点的x坐标值。|
|y2|number|圆弧控制的第二个点的y坐标值。|
|radius|number|圆弧的圆半径值。|

**示例：**

```html
<!-- xxx.hml -->
<div>
    <canvas ref="canvas" style="width: 300px; height: 250px; background-color: #ffff00;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    var path = ctx.createPath2D();
    path.arcTo(150, 20, 150, 70, 50);
    ctx.stroke(path);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/hi61L9kXTcGi1D3PZA11gw/zh-cn_image_0000002834467605.png?HW-CC-KV=V1&HW-CC-Date=20261215T061806Z&HW-CC-Expire=31536000000&HW-CC-Sign=D80BCD7ADA17BC341CD6AA64C063D1C79DE6445ED11E74A28A7CF81EECAF46A3)

## ellipse

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

ellipse(x: number, y: number, radiusX: number, radiusY: number, rotation: number, startAngle: number, endAngle: number, counterclockwise?: number): void

在规定的区域绘制一个椭圆。

**参数：**

|参数名|类型|必填|说明|
|:---------------|:-----|:-|:------------------------------------------|
|x|number|是|椭圆圆心的x轴坐标。|
|y|number|是|椭圆圆心的y轴坐标。|
|radiusX|number|是|椭圆x轴的半径长度。|
|radiusY|number|是|椭圆y轴的半径长度。|
|rotation|number|是|椭圆的旋转角度，单位为弧度。|
|startAngle|number|是|椭圆绘制的起始点角度，以弧度表示。|
|endAngle|number|是|椭圆绘制的结束点角度，以弧度表示。|
|counterclockwise|number|否|是否以逆时针方向绘制椭圆，0为顺时针，1为逆时针。其它数值均按默认值处理。 默认值：0|

**示例：**

```html
<!-- xxx.hml -->
<div>
    <canvas ref="canvas" style="width: 500px; height: 450px; background-color: #ffff00;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    var path = ctx.createPath2D();
    path.ellipse(200, 200, 50, 100, Math.PI * 0.25, Math.PI * 0.5, Math.PI, 1);
    ctx.stroke(path);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/yPcG3hsMR9GkB0KnfzRo1w/zh-cn_image_0000002806147854.png?HW-CC-KV=V1&HW-CC-Date=20261215T061806Z&HW-CC-Expire=31536000000&HW-CC-Sign=96CE21A57E0DCEB315CB4A7676C4C585E424C3BE425B856C542B70B8906F98D0)

## rect

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

rect(x: number, y: number, width: number, height: number): void

创建矩形路径。

**参数：**

|参数|类型|描述|
|:-----|:-----|:------------|
|x|number|指定矩形的左上角x坐标值。|
|y|number|指定矩形的左上角y坐标值。|
|width|number|指定矩形的宽度。|
|height|number|指定矩形的高度。|

**示例：**

```html
<!-- xxx.hml -->
<div>
    <canvas ref="canvas" style="width: 500px; height: 450px; background-color: #ffff00;"></canvas>
</div>
```

```js
// xxx.js
export default {
  onShow() {
    const el = this.$refs.canvas;
    const ctx = el.getContext('2d');
    var path = ctx.createPath2D();
    path.rect(20, 20, 100, 100);
    ctx.stroke(path);
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/JdUMkdWHRN2QF9UsclLuDw/zh-cn_image_0000002834387607.png?HW-CC-KV=V1&HW-CC-Date=20261215T061806Z&HW-CC-Expire=31536000000&HW-CC-Sign=20BFDAF80F1C1B2281D345FEC1CFC2DECB9A63B5638958218534E017B10B89F1)

