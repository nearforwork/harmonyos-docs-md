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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/Y5JkMHk7StC3CxA73kjxUQ/zh-cn_image_0000002812747720.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=46A74ACCB99164F1A223E94F436CCC91E86033E004A5D27501C0B35BCFC21549)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/huzNFUyoT76TZaCcUKh0EQ/zh-cn_image_0000002840747563.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=0700B79267724324DE4750EC214D3A7B6FEBC6E55994CCEA852AEBD3FCABC732)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/6f2AkNhCT--rWrGv68mkaQ/zh-cn_image_0000002840627575.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD1EB6586EDC07D4DBE185E6F020BAE7FD92A4AF38A1BC9F69BA79F457E55743)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/emdbkJVxR8SdRUBymHoGWg/zh-cn_image_0000002812587718.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=17CAFA28338C4FF82428B91AA8A6B054BBDE02AF33AB1C2FF49FF4EFEC54C9AF)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/syyDWq26QVG54RNxxyFOXA/zh-cn_image_0000002812747722.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=80F8A531D81951E8ADF9E536E0CB3B47F4EEC817B39A032E0FB288A90E439CB3)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/vKIa2eAOQaioUuwR2O7LkQ/zh-cn_image_0000002840747565.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=361079A807A7E693761F90067D5895E9CA310AD4D37610997E710E9B9107811A)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/marBj_m_TBSgT-cbGWKhxA/zh-cn_image_0000002840627577.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=140F9CF9F9C61B476A21F623B01049CD709D036D130C6C50C7D757BF1C4FA321)

```javascript
ctx.lineWidth = 10;
ctx.strokeStyle = '#0000ff';
ctx.strokeRect(25, 25, 155, 105);
```

### stroke()^5+^

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

进行边框绘制操作。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/yCOfOwkTTgiQTfiEFzkutQ/zh-cn_image_0000002812587720.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=492436434E8CE06C29DBEE6FB4B58F8334BF07B2E4B5078FC6B5DC528D731B51)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/lJqkgbtyTl6AAMxxXRUugA/zh-cn_image_0000002812747724.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BB37EF736049B451681956AD4927B481017D940013D34461466DB581309C639)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/VQBn_047ScW7iIcMWdCmqw/zh-cn_image_0000002840747567.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=63081898CB004BA56A21E8464E7E9DE1BDDDEBADCC4F64E269690FA61F2C83D7)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/WBT40eF9SbKe0gpja2I5IA/zh-cn_image_0000002840627579.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=549FE0787E16B295037A60F7A11C6EB4D67C2D1AEEC542FEF22D2A56FC5557FA)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/25AXiIOfS4WrLnzj4efR9w/zh-cn_image_0000002812587722.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9D3A5CA7327ED01EFEE7A9787EF6BB94DBA9756BCD0297817BEB5C755B5B427)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/2eHdScsVSSadYLEP8-IHDw/zh-cn_image_0000002812747726.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=56A5EACBAAAB6EE81615702A35A06F6C54543A4560E1FDF7EA7E51147C2217A3)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/4RUdd_WFQDChjIFh_PrgvQ/zh-cn_image_0000002840747569.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6C85D5BDD5F690C1849F58B514FA92154FA6A009492B79A639363693A9D7CB5)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/b_gPo2tkTX2G5Ic0WvY-Yw/zh-cn_image_0000002840627581.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABC783AC498322A504143E856EFFBAE9596819C5681316F59BC84CF7201F8B5B)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/_t-LQTXXSaSslGDU_qwVNQ/zh-cn_image_0000002812587724.png?HW-CC-KV=V1&HW-CC-Date=20261221T083201Z&HW-CC-Expire=31536000000&HW-CC-Sign=682C9248430D02476E443B34AB888344259578B6F8794D24B5BFBE2FE11D5218)

```javascript
ctx.rect(20, 20, 100, 100); // Create a 100*100 rectangle at (20, 20)
ctx.stroke(); // Draw it
```

