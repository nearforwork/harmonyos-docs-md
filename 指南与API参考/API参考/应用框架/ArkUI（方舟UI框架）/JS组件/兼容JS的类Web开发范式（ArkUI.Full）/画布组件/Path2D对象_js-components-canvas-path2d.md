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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/yPEUPMxiQqK9K3Jaf9WSHg/zh-cn_image_0000002812747538.png?HW-CC-KV=V1&HW-CC-Date=20261221T083204Z&HW-CC-Expire=31536000000&HW-CC-Sign=1723F60DFA2223CB2446FBCCB4480FA7867033CA1A5D9B18C4F6AA3912EDE672)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/CAhZW-n7Ql607IL5GEjTVQ/zh-cn_image_0000002840747381.png?HW-CC-KV=V1&HW-CC-Date=20261221T083204Z&HW-CC-Expire=31536000000&HW-CC-Sign=60962D4820875439D24DC8EE665F7F790E3A4266E619AC60C994E23ED104D7F6)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/qFlW-Ck9TH6n9x5UrRhh8g/zh-cn_image_0000002840627393.png?HW-CC-KV=V1&HW-CC-Date=20261221T083204Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EC19321241153136153B4644AE65491AD4887FF18567B5879B7C98661F5A4E5)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/-2BgHx9IRhaQU93W6sUfgw/zh-cn_image_0000002812587536.png?HW-CC-KV=V1&HW-CC-Date=20261221T083204Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AB03EF3A4858155E619402D2FCFE9484882853B91B483064014A0F9C94BC916)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/5nCEoWajQFa83BTq7-EIIA/zh-cn_image_0000002812747540.png?HW-CC-KV=V1&HW-CC-Date=20261221T083204Z&HW-CC-Expire=31536000000&HW-CC-Sign=53C32F55FC792A7377D5C3BEAF2C86F50D7F6AEA843731340B2643BCF8E40CD5)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/7dZTfydERKipm__svS7mKg/zh-cn_image_0000002840747383.png?HW-CC-KV=V1&HW-CC-Date=20261221T083204Z&HW-CC-Expire=31536000000&HW-CC-Sign=09A9909FBBE6CF3E0017BEDD28C7F571F1117EB5020EE50F78C8106DB4F3B2DA)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/Em-qGARjSiWnNKEPKad_IQ/zh-cn_image_0000002840627395.png?HW-CC-KV=V1&HW-CC-Date=20261221T083204Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2EC0E21616444D75F682D41102846F8BA211C19EB4188EF2F017D7BAC2F6728)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/VSwM9gvMRribzauLMyNs3w/zh-cn_image_0000002812587538.png?HW-CC-KV=V1&HW-CC-Date=20261221T083204Z&HW-CC-Expire=31536000000&HW-CC-Sign=75F7A22661631E98F65B61B072288BF5D34211BC05F24B314FB4F573AF802BA0)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/bUWAlb8nTECNCVADl5tUzg/zh-cn_image_0000002812747542.png?HW-CC-KV=V1&HW-CC-Date=20261221T083204Z&HW-CC-Expire=31536000000&HW-CC-Sign=05D731A9C88BC875932EEB9971C4D2F9F3DB2CAD91080E29E855E8EFB3EB21D1)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/Y4AAmNWyQ8SLIRVpOnA-hw/zh-cn_image_0000002840747385.png?HW-CC-KV=V1&HW-CC-Date=20261221T083204Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D9EBD7F411550297AD8D3D3CDAB10CFE441FA7AA8CA994D707FA5D6B7EF4166)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/dpxm6H1sRHm3y3t7AFMoqg/zh-cn_image_0000002840627397.png?HW-CC-KV=V1&HW-CC-Date=20261221T083204Z&HW-CC-Expire=31536000000&HW-CC-Sign=7399DAAD3965D9FA87A53453D503DC041639D643F8312D9F55A641533D96CD4F)

