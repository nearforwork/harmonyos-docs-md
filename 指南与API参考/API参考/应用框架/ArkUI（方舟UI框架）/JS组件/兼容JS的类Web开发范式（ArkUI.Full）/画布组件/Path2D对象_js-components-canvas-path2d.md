# Path2D对象

> phone | 2in1 | tablet | tv | wearable | lite_wearable

路径对象，支持通过对象的接口进行路径的描述，并通过Canvas的[stroke](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-canvas-canvasrenderingcontext2d#stroke)接口进行绘制。
> 说明
>
> 本模块首批接口从API version 4开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## addPath

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/or9yjeqESUKoImoNzPVIrg/zh-cn_image_0000002798154156.png?HW-CC-KV=V1&HW-CC-Date=20261130T072821Z&HW-CC-Expire=31536000000&HW-CC-Sign=633EA897C6034599ECCA054CA0FA0EF27E8CF4E2A0E5519FACC84817D5569111)

## setTransform

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/go3axb3CQlSk8P_EmS_uQQ/zh-cn_image_0000002797994228.png?HW-CC-KV=V1&HW-CC-Date=20261130T072821Z&HW-CC-Expire=31536000000&HW-CC-Sign=4ACDDA9ACA8598C10FC38506F67CBC877CCC167DEAEC7C1E08194EDC0AAFC808)

## closePath

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/pAtohYMORNWnyZRayWVKhQ/zh-cn_image_0000002826634095.png?HW-CC-KV=V1&HW-CC-Date=20261130T072821Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CCDFE1D66BE4C679548BCAB96FE303341D27BD5BF873D40CA4845E304CBE3C3)

## moveTo

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/MbX8PLpcTkqeozeCi3P2CA/zh-cn_image_0000002826514159.png?HW-CC-KV=V1&HW-CC-Date=20261130T072821Z&HW-CC-Expire=31536000000&HW-CC-Sign=87377C03D9C20F12C788E8867C3D6821EFE4004D0C56311A06496F475EC0BCED)

## lineTo

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/-RQrG6iMTASnMVOBX78f3w/zh-cn_image_0000002798154158.png?HW-CC-KV=V1&HW-CC-Date=20261130T072821Z&HW-CC-Expire=31536000000&HW-CC-Sign=66F5264C6BE1F8F12564D9E3872BBAA852C48800068515738C9DD39E2E318122)

## bezierCurveTo

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/uAXdf2aKT7qHKC5MYz0Sxg/zh-cn_image_0000002797994230.png?HW-CC-KV=V1&HW-CC-Date=20261130T072821Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FB46111C05171541C5677D2746131A33724360AEF3C2919C6E46B20AC937705)

## quadraticCurveTo

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/cZZfUWLtRkyY3fTIUVHaIA/zh-cn_image_0000002826634097.png?HW-CC-KV=V1&HW-CC-Date=20261130T072821Z&HW-CC-Expire=31536000000&HW-CC-Sign=9504D3B500A9FD7684A2A5DD52EEBFF8B20B9FD9831C6D528A3C7AB9DF92B246)

## arc

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/XPP_vXziT92ua-gyU5D-_A/zh-cn_image_0000002826514161.png?HW-CC-KV=V1&HW-CC-Date=20261130T072821Z&HW-CC-Expire=31536000000&HW-CC-Sign=8040183C55E8084819129B2230BBF5450DF8EE2B43648B76DD4CDAE1BF6C2054)

## arcTo

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/NzKjLpFORUWnl70IyfsHwg/zh-cn_image_0000002798154160.png?HW-CC-KV=V1&HW-CC-Date=20261130T072821Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA75D97BC2AD70F6CABFF885ADEA7F3424F334B67DF263133C6498F618C2746E)

## ellipse

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/9u3pCy6TSZaLdCjVcnJR-w/zh-cn_image_0000002797994232.png?HW-CC-KV=V1&HW-CC-Date=20261130T072821Z&HW-CC-Expire=31536000000&HW-CC-Sign=366EAC17033A1A64C77217284E046A38C9874421605C7B608FA995188722F09D)

## rect

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/Zwp0kkwCQjWaqTDdklGvQg/zh-cn_image_0000002826634099.png?HW-CC-KV=V1&HW-CC-Date=20261130T072821Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E1499212FBB69D9441BE34F8B12454C80C2A5B1400EE31494228314CA0ADEA9)

