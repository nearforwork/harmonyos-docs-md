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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/D_pvB_uzS9mgal_QL3mUOg/zh-cn_image_0000002801309766.png?HW-CC-KV=V1&HW-CC-Date=20261208T060838Z&HW-CC-Expire=31536000000&HW-CC-Sign=732C8CCB6C9A3063FE9BF9504F87F1085023B5D3E00D68F16E5B0997270E9D68)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/tsQumxdcTnGUO913ZPJt0A/zh-cn_image_0000002801149820.png?HW-CC-KV=V1&HW-CC-Date=20261208T060838Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F67610E9F6D8642776D9C6F9F4C1BA259C486710A6601D6D0314946688BB3CE)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/DLJk7uM0RC2kHMYUV54p2g/zh-cn_image_0000002829709675.png?HW-CC-KV=V1&HW-CC-Date=20261208T060838Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C3E20A243FA64E3D782C97DBBD814F5A4EB4169918C98BE448A556583EF2AD4)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/KuCK-G1sR--iEKTp0e9gbw/zh-cn_image_0000002829749621.png?HW-CC-KV=V1&HW-CC-Date=20261208T060838Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE907DAEC1A03A1C1E2B91F71897B221ECD43FFB62AAADB06111731D15A6CA7F)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/oKdqhW5VTVaXrVWIRnYDzQ/zh-cn_image_0000002801309768.png?HW-CC-KV=V1&HW-CC-Date=20261208T060838Z&HW-CC-Expire=31536000000&HW-CC-Sign=25B7C553EF4E04D1A31F3C3D82780032C8D9C7CDDFC5ED565B65AD16B4D030A2)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/Yt2Jfjf0SFCBavIeTI-3RA/zh-cn_image_0000002801149822.png?HW-CC-KV=V1&HW-CC-Date=20261208T060838Z&HW-CC-Expire=31536000000&HW-CC-Sign=720AE9A42FCE76F75D7B7FC459156E4EC00E5D3EFA71A8DC3A417C53DC3A40EB)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/nBZ7uB8SSw6Mw4BiSplKdg/zh-cn_image_0000002829709677.png?HW-CC-KV=V1&HW-CC-Date=20261208T060838Z&HW-CC-Expire=31536000000&HW-CC-Sign=55ED09F05A3D302604369AA299F2D8A1587431C6595B27B554A93D3CB9E73045)

```javascript
ctx.lineWidth = 10;
ctx.strokeStyle = '#0000ff';
ctx.strokeRect(25, 25, 155, 105);
```

### stroke()^5+^

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

进行边框绘制操作。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/s1WU4GzCRoG3C9dpO-s3oQ/zh-cn_image_0000002829749623.png?HW-CC-KV=V1&HW-CC-Date=20261208T060838Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C824D423E39FD48DBB61CD4B37673C33993A8F188139C0739EFC971E5524A35)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/ywiNI8VlSUaTupIUGjmmow/zh-cn_image_0000002801309770.png?HW-CC-KV=V1&HW-CC-Date=20261208T060838Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5DFDFDEC52300AB4CFC072431D974FF5AAA40B54965B3428CEC367422960FDA)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/TO7FBcypTKecw7DECl46WA/zh-cn_image_0000002801149824.png?HW-CC-KV=V1&HW-CC-Date=20261208T060838Z&HW-CC-Expire=31536000000&HW-CC-Sign=07CCE7B82F47F279E08C0C60D73271FAB591F8082DE71B8D114C253155C69E19)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/aw9o5dmPRWmsnmbn6iqAyQ/zh-cn_image_0000002829709679.png?HW-CC-KV=V1&HW-CC-Date=20261208T060838Z&HW-CC-Expire=31536000000&HW-CC-Sign=431A68B5B707192A3267743718A9782FBF1A3DDE02910B709664CF81D7FF170D)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/GVVIhDlUTDSEqWV3Lb6YIw/zh-cn_image_0000002829749625.png?HW-CC-KV=V1&HW-CC-Date=20261208T060838Z&HW-CC-Expire=31536000000&HW-CC-Sign=8ED4896A76C54CF78CA461F5A2591814F35BAD1408A23D4B4C437F9BF0E48161)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/OH10oJEkSEGMrJzhASfQhw/zh-cn_image_0000002801309772.png?HW-CC-KV=V1&HW-CC-Date=20261208T060838Z&HW-CC-Expire=31536000000&HW-CC-Sign=22B7C6B1E59592FCEEF21D1D9887820F613FC1A3842205F7E1E4FDDB45423213)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/22yzsC7jTiu_1s_R_wM9uw/zh-cn_image_0000002801149826.png?HW-CC-KV=V1&HW-CC-Date=20261208T060838Z&HW-CC-Expire=31536000000&HW-CC-Sign=750DDBE0E77F5CD31B50753592281B3BDDB559DB47F995326029E8A3FC5772A6)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/i3WjT2czQI6VLxFR4U6wcg/zh-cn_image_0000002829709681.png?HW-CC-KV=V1&HW-CC-Date=20261208T060838Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F9D1D27E26E0CDFC69B4389CDD334B743D01614B632E279FBA36D76A61C361F)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/ytrAlUAcQLClIkwJmWglrA/zh-cn_image_0000002829749627.png?HW-CC-KV=V1&HW-CC-Date=20261208T060838Z&HW-CC-Expire=31536000000&HW-CC-Sign=66A33B5D0B1A02AF40DA53C7AD9CD3F034DC02F2ED1B9A16FBE911EE7072E195)

```javascript
ctx.rect(20, 20, 100, 100); // Create a 100*100 rectangle at (20, 20)
ctx.stroke(); // Draw it
```

