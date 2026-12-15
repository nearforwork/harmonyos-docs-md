# CanvasRenderingContext2D对象

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

使用CanvasRenderingContext2D在canvas画布组件上进行绘制，绘制对象可以是矩形、文本。
> 说明
>
> * 从API版本23开始，预览器已取消JS文件48KB的大小限制。对于API版本22及之前，JS文件大小不能超过48KB。
>
> * 由于轻量级设备的资源受限，canvas能力不适用于需要进行重复绘制图形的场景（如不断旋转的指针、不断变幻位置的图形），大量的绘制指令会导致内存不足问题，不建议使用。如需实现组件的旋转或平移效果，可使用CSS动画，具体请参见[动画样式](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-lite-components-common-animation)。

**示例：**

```html
<!-- xxx.hml -->
<div>
    <canvas ref="canvas1" style="width: 200px; height: 150px; background-color: #ffff00;"></canvas>
    <input type="button" style="width: 180px; height: 60px;" value="fillStyle" onclick="handleClick" />
</div>
```

```javascript
// xxx.js
export default {
  handleClick() {
    const el = this.$refs.canvas1;
    const ctx = el.getContext('2d');
    ctx.beginPath();
    ctx.arc(100, 75, 50, 0, 6.28);
    ctx.stroke();
  },
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/mxejUce9RYOc8FYTujIj_Q/zh-cn_image_0000002834467785.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F36D171EBC54DE681E010B21A4A6DB39914F9A568BAD0A25587788BAA4EC502)

## fillRect()

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

填充一个矩形。

**参数：**

|参数|类型|描述|
|:-----|:-----|:------------|
|x|number|指定矩形左上角点的x坐标。|
|y|number|指定矩形左上角点的y坐标。|
|width|number|指定矩形的宽度。|
|height|number|指定矩形的高度。|

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/mwXLmXTVQf2ZSnbCbJ7ZlA/zh-cn_image_0000002806148032.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BA515499102827CC0CECBDD6E14C00019B90BFB00C63C6384735F8C1F9D5296)

```javascript
ctx.fillRect(20, 20, 200, 150);
```

## fillStyle

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

指定绘制的填充色。

**参数：**

|参数|类型|描述|
|:----|:------|:---------|
|color|<color>|设置填充区域的颜色。|

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/3HXNqpNKQIeG8yv-_BZLAw/zh-cn_image_0000002834387787.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFABF893CD39CEA48F23C36578AF0563F8E5854C8895EBFF6BCC21052BE82EB6)

```javascript
ctx.fillStyle = '#0000ff';
ctx.fillRect(20, 20, 150, 100);
```

## strokeRect()

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

绘制具有边框的矩形，矩形内部不填充。

**参数：**

|参数|类型|描述|
|:-----|:-----|:-----------|
|x|number|指定矩形的左上角x坐标。|
|y|number|指定矩形的左上角y坐标。|
|width|number|指定矩形的宽度。|
|height|number|指定矩形的高度。|

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/xHVJn1_5SSKTjn47wJJ-CA/zh-cn_image_0000002805988096.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8C53F1802BA7D1D91718E331348BF6C211C2DB04C89DD0E5064381819A7348E)

```javascript
ctx.strokeRect(30, 30, 200, 150);
```

## fillText()

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

绘制填充类文本。

**参数：**

|参数|类型|描述|
|:---|:-----|:--------------|
|text|string|需要绘制的文本内容。|
|x|number|需要绘制的文本的左下角x坐标。|
|y|number|需要绘制的文本的左下角y坐标。|

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/hsxOUFxZRR-eKFth1vnv0g/zh-cn_image_0000002834467787.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=D01FD743319820D036D08592BA1DB61C9BFCE568213CB7574415B985E3895F2B)

```javascript
ctx.font = '35px sans-serif';
ctx.fillText("Hello World!", 20, 60);
```

## lineWidth

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

指定绘制线条的宽度值。

**参数：**

|参数|类型|描述|
|:--------|:-----|:---------|
|lineWidth|number|设置绘制线条的宽度。|

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/lsqgufQOS_SNeSmE6zmoAQ/zh-cn_image_0000002806148034.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FC1CBB13F733748EDBC7FC1622BA9C592CC8761BC58EEC252BF2C74397AB1DE)

```javascript
ctx.lineWidth = 5;
ctx.strokeRect(25, 25, 85, 105);
```

## strokeStyle

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

设置描边的颜色。

**参数：**

|参数|类型|描述|
|:----|:------|:--------|
|color|<color>|指定描边使用的颜色|

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/gmMSt6hOR926OcD8v7PYXQ/zh-cn_image_0000002834387789.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=96651E7D15ABA49638C68C3BC72C1DAC9C324C0F7A2E4B1440630B830A702ED7)

```javascript
ctx.lineWidth = 10;
ctx.strokeStyle = '#0000ff';
ctx.strokeRect(25, 25, 155, 105);
```

### stroke()^5+^

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

进行边框绘制操作。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/e1nZTXVbS0ioSzb5QAYLhw/zh-cn_image_0000002805988098.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF6B46C1AC96203FF025B4AF8E3C4D4A6D0035C48323A34CEA8251D8E04250E3)

```javascript
ctx.moveTo(25, 25);
ctx.lineTo(25, 105);
ctx.strokeStyle = 'rgb(0,0,255)';
ctx.stroke();
```

### beginPath()^5+^

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

创建一个新的绘制路径。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/Gt24cBnyQj2kZzwrZ37M2g/zh-cn_image_0000002834467789.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5BB79DF435825CC271CC469D522EB1C786574EE471F38B5C31438E6B6EDD485)

```javascript
ctx.beginPath();
ctx.lineWidth = 6;
ctx.strokeStyle = '#0000ff';
ctx.moveTo(15, 80);
ctx.lineTo(280, 80);
ctx.stroke();
```

### moveTo()^5+^

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

路径从当前点移动到指定点。

**参数：**

|参数|类型|描述|
|:-|:-----|:--------|
|x|number|指定位置的x坐标。|
|y|number|指定位置的y坐标。|

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/jgIAsAc8QTeeTVr1bCG7fA/zh-cn_image_0000002806148036.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=656B3B07ECCE85D49409BAE4289512627AEAD7F45D25F28350D3BEF714E3EC0C)

```javascript
ctx.beginPath();
ctx.moveTo(10, 10);
ctx.lineTo(280, 160);
ctx.stroke();
```

### lineTo()^5+^

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

从当前点到指定点进行路径连接。

**参数：**

|参数|类型|描述|
|:-|:-----|:--------|
|x|number|指定位置的x坐标。|
|y|number|指定位置的y坐标。|

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/aPpVj5wVRC63Yq2MVHftRQ/zh-cn_image_0000002834387791.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=36AD54AC2DD28C45C3AB9255EBA0FA218CA9A457E3CF387F21FBA9347DCA39AE)

```javascript
ctx.beginPath();
ctx.moveTo(10, 10);
ctx.lineTo(280, 160);
ctx.stroke();
```

### closePath()^5+^

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

结束当前路径形成一个封闭路径。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/WzV9NHXTSPStsqHLtpl0QQ/zh-cn_image_0000002805988100.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A600A3C910F4699589A1F0716A5FCB1FC0D56B9AADCCE2FA07B7566DAD5389C)

```javascript
ctx.beginPath();
ctx.moveTo(30, 30);
ctx.lineTo(110, 30);
ctx.lineTo(70, 90);
ctx.closePath();
ctx.stroke();
```

## font

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

设置文本绘制中的字体样式。

**参数：**

|参数|类型|描述|
|:----|:-----|:-----------------------------------------------------------|
|value|string|字体样式支持：sans-serif, serif, monospace，该属性默认值为30px HYQiHei-65S。|

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/QsPf5qAiRJ6QGM0PQCvgdw/zh-cn_image_0000002834467791.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2BF96F690575FF3F5D26E1F1687443461C140082989D9B01128D93B833C1397)

```javascript
ctx.font = '30px sans-serif';
ctx.fillText("Hello World", 20, 60);
```

## textAlign

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

设置文本绘制中的文本对齐方式。

**参数：**

|参数|类型|描述|
|:----|:-----|:------------------------------------------------------|
|align|string|可选值为： - left（默认）：文本左对齐； - right：文本右对齐； - center：文本居中对齐；|

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/cJeSbNZ-Rv-RZFIK7TPy0Q/zh-cn_image_0000002806148038.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFF196F91EFE969C928256115A9D22A2F22863E97A0FED328074DFFCB1EE6C8D)

```javascript
ctx.strokeStyle = '#0000ff';
ctx.moveTo(140, 10);
ctx.lineTo(140, 160);
ctx.stroke();

ctx.font = '18px sans-serif';

// Show the different textAlign values
ctx.textAlign = 'left';
ctx.fillText('textAlign=left', 140, 100);
ctx.textAlign = 'center';
ctx.fillText('textAlign=center',140, 120);
ctx.textAlign = 'right';
ctx.fillText('textAlign=right',140, 140);
```

## arc()^5+^

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

绘制弧线路径。

**参数：**

|参数|类型|必填|描述|
|:------------|:------|:-|:-----------------------------------------------------|
|x|number|是|弧线圆心的x坐标值，单位：vp。|
|y|number|是|弧线圆心的y坐标值，单位：vp。|
|radius|number|是|弧线的圆半径，单位：vp。|
|startAngle|number|是|弧线的起始弧度，单位：弧度。|
|endAngle|number|是|弧线的终止弧度，单位：弧度。|
|anticlockwise|boolean|否|是否逆时针绘制圆弧。 true：逆时针方向绘制弧线。 false：顺时针方向绘制弧线。 默认值：false。|

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/xtvs01OTSCSEVIRMRLDPYA/zh-cn_image_0000002834387793.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFA2238AC91097EDD25BD71406EAB5E2AA2033CED27AB0BBD08C931CC94C1792)

```javascript
ctx.beginPath();
ctx.arc(100, 75, 50, 0, 6.28);
ctx.stroke();
```

### rect()^5+^

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

创建矩形路径。

**参数：**

|参数|类型|必填|描述|
|:-----|:-----|:-|:------------------|
|x|number|是|指定矩形的左上角x坐标值，单位：vp。|
|y|number|是|指定矩形的左上角y坐标值，单位：vp。|
|width|number|是|指定矩形的宽度，单位：vp。|
|height|number|是|指定矩形的高度，单位：vp。|

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/B6YV6QndTCid8vFmIYHMgw/zh-cn_image_0000002805988102.png?HW-CC-KV=V1&HW-CC-Date=20261215T061803Z&HW-CC-Expire=31536000000&HW-CC-Sign=059D00D3E9220EDA88C57B00035984CD3F7B60A4847C0AF9E579E069061A1B54)

```javascript
ctx.rect(20, 20, 100, 100); // Create a 100*100 rectangle at (20, 20)
ctx.stroke(); // Draw it
```

