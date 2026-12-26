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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/s1srGJJlQsWFkM_SrX_T-Q/zh-cn_image_0000002843860427.png?HW-CC-KV=V1&HW-CC-Date=20261225T101756Z&HW-CC-Expire=31536000000&HW-CC-Sign=94FBDCA893D5B76C5FFFA228EFC318622C2F3B0694890D57A7C3AAE74BEAD0C6)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/s3gRIkE0R6-iG0Wwn5b00A/zh-cn_image_0000002843780447.png?HW-CC-KV=V1&HW-CC-Date=20261225T101756Z&HW-CC-Expire=31536000000&HW-CC-Sign=A15F6695926EE6D10B7BBDE9FD592B8D960C245D608C14A46F7F899D0A3ADADD)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/7rk4xgW_SPueDJHihU8Nhw/zh-cn_image_0000002815740658.png?HW-CC-KV=V1&HW-CC-Date=20261225T101756Z&HW-CC-Expire=31536000000&HW-CC-Sign=531113ED2AAD26A08BF2983CC9C05B06A7377375CFA3ACC4DAC724823983874A)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/okFtnm5bQumqZMIMonlX_A/zh-cn_image_0000002815580688.png?HW-CC-KV=V1&HW-CC-Date=20261225T101756Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C3AC4BD8C24FB58FE76ADEE2249754DA0632ECC787870AF7DD180AC8C530938)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/Zk3Gi71yQ4mFACaGEBfcwg/zh-cn_image_0000002843860429.png?HW-CC-KV=V1&HW-CC-Date=20261225T101756Z&HW-CC-Expire=31536000000&HW-CC-Sign=73BF8E538C5F3C3AFAD55D566F3C6CAE14662C6D57774D8C3468DA1BC6FD7DA7)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/rt9rgBwOTjiCYDNAL1Id-w/zh-cn_image_0000002843780449.png?HW-CC-KV=V1&HW-CC-Date=20261225T101756Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4D96B01AF6118BADBE1A3E5E5A884BB8C03C385110CD294DD3751BB4EFA211C)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/jOlTMwTITo6C95fPtNtZTQ/zh-cn_image_0000002815740660.png?HW-CC-KV=V1&HW-CC-Date=20261225T101756Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E89D6E49D49028B64B5ED66C859337FAE33D8227B7B4F863A922F5EC4EF8154)

```javascript
ctx.lineWidth = 10;
ctx.strokeStyle = '#0000ff';
ctx.strokeRect(25, 25, 155, 105);
```

### stroke()^5+^

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

进行边框绘制操作。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/8aR4Ned4RfqBoCyX2rAlUg/zh-cn_image_0000002815580690.png?HW-CC-KV=V1&HW-CC-Date=20261225T101756Z&HW-CC-Expire=31536000000&HW-CC-Sign=359DB61452FD2716B604DE7F8E585F29FF5AB20BB63293E84DAAA95B9EFE48EC)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/iWD77cU9S7iyfqDmnLHx_g/zh-cn_image_0000002843860431.png?HW-CC-KV=V1&HW-CC-Date=20261225T101756Z&HW-CC-Expire=31536000000&HW-CC-Sign=0969082A61C7E2CD853AEDCC7F79C78F5E560BBA0C7A8DFDD519DA235F16BC15)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/f4Yes8rMRvK-jbPxxZDJPQ/zh-cn_image_0000002843780451.png?HW-CC-KV=V1&HW-CC-Date=20261225T101756Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC3B7162BA9A8F72B016BC554AFA66A4D0F537CFE2D73958A214B98C1EF5E23B)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/wgQD_JV7QTmRYdaHfqLMYw/zh-cn_image_0000002815740662.png?HW-CC-KV=V1&HW-CC-Date=20261225T101756Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1767675105726B2C64ECC7E7C1E7307CB1E2546C15878AE3D41C38A85ECFB1D)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/eVfL_5bbRLqDn3SVto96Pw/zh-cn_image_0000002815580692.png?HW-CC-KV=V1&HW-CC-Date=20261225T101756Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EA57ED0727E8246960DF916D0164C280788E359964695F3387116F71ED63BAE)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/cuTNhmCdTZuu-7x_Adj7Sg/zh-cn_image_0000002843860433.png?HW-CC-KV=V1&HW-CC-Date=20261225T101756Z&HW-CC-Expire=31536000000&HW-CC-Sign=13C2A408BC8F722D8693587B30C90A7D2CCE9E60563E32251E89602C4018E0DF)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/hLfZUyMKSF-GE9eyw-Skww/zh-cn_image_0000002843780453.png?HW-CC-KV=V1&HW-CC-Date=20261225T101756Z&HW-CC-Expire=31536000000&HW-CC-Sign=15BA58CF57793B6989DAFE7AD76CC63EA48644CD706DDEFE32512DBA6D749E1B)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/-I5bmu7xS8Sew_J5rA2dzA/zh-cn_image_0000002815740664.png?HW-CC-KV=V1&HW-CC-Date=20261225T101756Z&HW-CC-Expire=31536000000&HW-CC-Sign=12EA37CAC962129BFA9C11E660E935FD7A55307BDBC172076DCF70224382ED6D)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/yUGoRWT8T8K4HpeeO0bJ5g/zh-cn_image_0000002815580694.png?HW-CC-KV=V1&HW-CC-Date=20261225T101756Z&HW-CC-Expire=31536000000&HW-CC-Sign=9EFF2DA3C1D9E84220BF6F8F4EC18F30D2AC7A2BE9F6BEAE2A714028A8A0DD76)

```javascript
ctx.rect(20, 20, 100, 100); // Create a 100*100 rectangle at (20, 20)
ctx.stroke(); // Draw it
```

