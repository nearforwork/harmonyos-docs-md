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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/nSTMVwy3T6aiX0IHT9B6pw/zh-cn_image_0000002810526552.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=760E59836D78E808500C0E10BFE6C3540D4D22C063A41EA9DCA7A9043CFB3DB5)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/DGeHgDAIRD200KHxK_75uA/zh-cn_image_0000002838486485.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D5B3379E697B0F9C9C779DF1CFADAA410A7EB78553ABF6A1FB0F2494BF60EB9)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/b7FPRL3BTWyqfqcB1M4pfQ/zh-cn_image_0000002810366558.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E699F7D297A6D4BA81FC21CA85FF70F0ED4D1D8FE2354A00B5D1AA160539B76)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/wr3_xfB4QxuOilRxGfvs_A/zh-cn_image_0000002838526457.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=8330D8E62507616F3086D1D98D6CFD58E0AC6E165D0B255689A73641CF32F5F7)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/lOmYTzfTSp688nteWeBRfw/zh-cn_image_0000002810526554.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE78B3F4985A161F314F6BA2CB7E118F1045229DEE21D91EC56B68A1F4A15162)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/TjWoZNrjSRaPKuhuVPtOgg/zh-cn_image_0000002838486487.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=417CDC6CC5CAFCC276001840D6F28D1CA54001148D3D11E7B079A439A6FD0D84)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/_nOPHOPuQ4iCrGnOlwQTPQ/zh-cn_image_0000002810366560.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B1CBFECEC4BB9EC6526DCE0C36E63FD00C429BB765CD1EDF93CE896D58D0224)

```javascript
ctx.lineWidth = 10;
ctx.strokeStyle = '#0000ff';
ctx.strokeRect(25, 25, 155, 105);
```

### stroke()^5+^

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

进行边框绘制操作。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/RW7HxQbGQ9a8bap22nnKRw/zh-cn_image_0000002838526459.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EC23707FEFA06D59657D7B2D8962907B1C6D54F0FD3B20E904D9DC48AED86DA)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/DTMwLtaEQdmA2FnVCfNPrg/zh-cn_image_0000002810526556.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B79FF8FDB1C6E9163338892AB6A4D4ED96733A2E29FCF06780276FBB078DD0A)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/Gx-9_1TeRFeFLkuyeCfroQ/zh-cn_image_0000002838486489.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=746FEC863DF3661D4CB988948C4ED11CB489C3D77A6E56E16472E742507B4BA2)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/ipjq174zR5KPqBJGA8IkDA/zh-cn_image_0000002810366562.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=50B474CB32038DEDC1A8FF68F6DFD4B5E29CE90DA63E1A32446F03C583F29837)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/SCjoy1e9TO6iSmtjx__jFg/zh-cn_image_0000002838526461.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=56903627ED4D8428B53EFAC49BE3511E65544A796490F908262ABDAE95FB8E85)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/y_xnOwAKRKi52Iio-AV6yQ/zh-cn_image_0000002810526558.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=63AA5F332E323568EA777DAA2ED82A42F5E822B89B4BA8D7D1B5C18DA77AB95D)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/H64AuxV6RWixKvNNZPPS0g/zh-cn_image_0000002838486491.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=F063BCF5AB677FFCC00D8140AD1A7C28EC8CC38F3FAE7A92B54AC1E39F209845)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/66H0WX99SbmYbBaB3_lOyw/zh-cn_image_0000002810366564.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E5AA0B970D7DEC07768FCA43D115AAAC9413DC860FC9A33304A6587B18701A2)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/epT7FCdUQWqc6dxBYJZlqA/zh-cn_image_0000002838526463.png?HW-CC-KV=V1&HW-CC-Date=20261217T121232Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8D3AEC20440D100519E6144A1510933616A5BDF83C5DCC0E8048D61B2725215)

```javascript
ctx.rect(20, 20, 100, 100); // Create a 100*100 rectangle at (20, 20)
ctx.stroke(); // Draw it
```

