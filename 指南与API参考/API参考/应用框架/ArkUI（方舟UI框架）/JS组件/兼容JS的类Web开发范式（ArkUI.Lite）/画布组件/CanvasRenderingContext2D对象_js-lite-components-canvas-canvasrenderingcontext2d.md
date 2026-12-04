# CanvasRenderingContext2D对象

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/-SUc7ZNkRDmawiPmKUi2sQ/zh-cn_image_0000002798154344.png?HW-CC-KV=V1&HW-CC-Date=20261130T072818Z&HW-CC-Expire=31536000000&HW-CC-Sign=0385D8A4DC03B764D297229D80D09E60BCD96A806ABD77290189FF929B321837)

## fillRect()

> phone | 2in1 | tablet | tv | wearable | lite_wearable

填充一个矩形。

**参数：**

|参数|类型|描述|
|:-----|:-----|:------------|
|x|number|指定矩形左上角点的x坐标。|
|y|number|指定矩形左上角点的y坐标。|
|width|number|指定矩形的宽度。|
|height|number|指定矩形的高度。|

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/RZpfJ9-0RWq1sJIeHL7dVQ/zh-cn_image_0000002797994414.png?HW-CC-KV=V1&HW-CC-Date=20261130T072818Z&HW-CC-Expire=31536000000&HW-CC-Sign=3234E5C85F4398CEA7CB593ABDEE2907FB5D5C38636CF9B1E73C2ECA763136E0)

```javascript
ctx.fillRect(20, 20, 200, 150);
```

## fillStyle

> phone | 2in1 | tablet | tv | wearable | lite_wearable

指定绘制的填充色。

**参数：**

|参数|类型|描述|
|:----|:------|:---------|
|color|<color>|设置填充区域的颜色。|

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/45nhu56BRt6CxFGHG0etLA/zh-cn_image_0000002826634285.png?HW-CC-KV=V1&HW-CC-Date=20261130T072818Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA349EB5148EE0F25F8F39D3DCAED07AD450D53A55B5B2DCB590A44790FB9871)

```javascript
ctx.fillStyle = '#0000ff';
ctx.fillRect(20, 20, 150, 100);
```

## strokeRect()

> phone | 2in1 | tablet | tv | wearable | lite_wearable

绘制具有边框的矩形，矩形内部不填充。

**参数：**

|参数|类型|描述|
|:-----|:-----|:-----------|
|x|number|指定矩形的左上角x坐标。|
|y|number|指定矩形的左上角y坐标。|
|width|number|指定矩形的宽度。|
|height|number|指定矩形的高度。|

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/4cf9X_i9TiCh14xo5Kf-wQ/zh-cn_image_0000002826514345.png?HW-CC-KV=V1&HW-CC-Date=20261130T072818Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC672FBDDAFAB6F27016CA5DAC7B3939A79E3E836772488B24DEEA32D5F9D5D4)

```javascript
ctx.strokeRect(30, 30, 200, 150);
```

## fillText()

> phone | 2in1 | tablet | tv | wearable | lite_wearable

绘制填充类文本。

**参数：**

|参数|类型|描述|
|:---|:-----|:--------------|
|text|string|需要绘制的文本内容。|
|x|number|需要绘制的文本的左下角x坐标。|
|y|number|需要绘制的文本的左下角y坐标。|

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/Fgpo1qLQQ1e6x9QiO-1KgA/zh-cn_image_0000002798154346.png?HW-CC-KV=V1&HW-CC-Date=20261130T072818Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FA9DEE8A69C0151E9136FF906802F42986081B2D57601B798DADD2788B2689E)

```javascript
ctx.font = '35px sans-serif';
ctx.fillText("Hello World!", 20, 60);
```

## lineWidth

> phone | 2in1 | tablet | tv | wearable | lite_wearable

指定绘制线条的宽度值。

**参数：**

|参数|类型|描述|
|:--------|:-----|:---------|
|lineWidth|number|设置绘制线条的宽度。|

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/AHQL6V11R0m_HxkbE3JZHQ/zh-cn_image_0000002797994416.png?HW-CC-KV=V1&HW-CC-Date=20261130T072818Z&HW-CC-Expire=31536000000&HW-CC-Sign=90311C64A9A76FBF046EC95B32749C75F33F8717221128F998204A180508ED7E)

```javascript
ctx.lineWidth = 5;
ctx.strokeRect(25, 25, 85, 105);
```

## strokeStyle

> phone | 2in1 | tablet | tv | wearable | lite_wearable

设置描边的颜色。

**参数：**

|参数|类型|描述|
|:----|:------|:--------|
|color|<color>|指定描边使用的颜色|

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/EkOOQsisSDm194TRO78jng/zh-cn_image_0000002826634287.png?HW-CC-KV=V1&HW-CC-Date=20261130T072818Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C78B76851D9ED9DA8C2E1A944E656F7E113F6A971BD996723DCB5639B7AC08B)

```javascript
ctx.lineWidth = 10;
ctx.strokeStyle = '#0000ff';
ctx.strokeRect(25, 25, 155, 105);
```

### stroke()^5+^

> phone | 2in1 | tablet | tv | wearable | lite_wearable

进行边框绘制操作。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/RPaRC7HRTiWhbtopf4OT8Q/zh-cn_image_0000002826514347.png?HW-CC-KV=V1&HW-CC-Date=20261130T072818Z&HW-CC-Expire=31536000000&HW-CC-Sign=20263BEA971A987A0B63E75835AC1489CD189AAFBE92F9E5D313C591FADAFCEC)

```javascript
ctx.moveTo(25, 25);
ctx.lineTo(25, 105);
ctx.strokeStyle = 'rgb(0,0,255)';
ctx.stroke();
```

### beginPath()^5+^

> phone | 2in1 | tablet | tv | wearable | lite_wearable

创建一个新的绘制路径。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/_QfwCVGwToOrA4_4tFRMug/zh-cn_image_0000002798154348.png?HW-CC-KV=V1&HW-CC-Date=20261130T072818Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CA819E4FF2E19E71E99C16393F87F45734C1B9E3D2CEBA2579BA3BC792C9826)

```javascript
ctx.beginPath();
ctx.lineWidth = 6;
ctx.strokeStyle = '#0000ff';
ctx.moveTo(15, 80);
ctx.lineTo(280, 80);
ctx.stroke();
```

### moveTo()^5+^

> phone | 2in1 | tablet | tv | wearable | lite_wearable

路径从当前点移动到指定点。

**参数：**

|参数|类型|描述|
|:-|:-----|:--------|
|x|number|指定位置的x坐标。|
|y|number|指定位置的y坐标。|

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/Ok4A4sLyTPiyrDfpnNp7zQ/zh-cn_image_0000002797994418.png?HW-CC-KV=V1&HW-CC-Date=20261130T072818Z&HW-CC-Expire=31536000000&HW-CC-Sign=F34F9B75D571C30856DF038B11469D9E2C89410AADBFD9BA717EBC90FC81843B)

```javascript
ctx.beginPath();
ctx.moveTo(10, 10);
ctx.lineTo(280, 160);
ctx.stroke();
```

### lineTo()^5+^

> phone | 2in1 | tablet | tv | wearable | lite_wearable

从当前点到指定点进行路径连接。

**参数：**

|参数|类型|描述|
|:-|:-----|:--------|
|x|number|指定位置的x坐标。|
|y|number|指定位置的y坐标。|

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/8NBCmrRQSuyaOQ3QT9WELQ/zh-cn_image_0000002826634289.png?HW-CC-KV=V1&HW-CC-Date=20261130T072818Z&HW-CC-Expire=31536000000&HW-CC-Sign=7026AD1F5151F1C775B1E5E9AC65448AE8470BA8B767E3BB30809714745DED4D)

```javascript
ctx.beginPath();
ctx.moveTo(10, 10);
ctx.lineTo(280, 160);
ctx.stroke();
```

### closePath()^5+^

> phone | 2in1 | tablet | tv | wearable | lite_wearable

结束当前路径形成一个封闭路径。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/80ESElfBTcqArShB5ubQDA/zh-cn_image_0000002826514349.png?HW-CC-KV=V1&HW-CC-Date=20261130T072818Z&HW-CC-Expire=31536000000&HW-CC-Sign=D81896784EFAAE9E3A5FD152CA1B9B034FAC85F6F91EE9B867740F36D88FDD43)

```javascript
ctx.beginPath();
ctx.moveTo(30, 30);
ctx.lineTo(110, 30);
ctx.lineTo(70, 90);
ctx.closePath();
ctx.stroke();
```

## font

> phone | 2in1 | tablet | tv | wearable | lite_wearable

设置文本绘制中的字体样式。

**参数：**

|参数|类型|描述|
|:----|:-----|:-----------------------------------------------------------|
|value|string|字体样式支持：sans-serif, serif, monospace，该属性默认值为30px HYQiHei-65S。|

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/slmkdN_6Tqa7-ghGvI2hNQ/zh-cn_image_0000002798154350.png?HW-CC-KV=V1&HW-CC-Date=20261130T072818Z&HW-CC-Expire=31536000000&HW-CC-Sign=26DC4EE674217238AD3B9AA3D66C285393228630D503DE96D9444E3715FD80CA)

```javascript
ctx.font = '30px sans-serif';
ctx.fillText("Hello World", 20, 60);
```

## textAlign

> phone | 2in1 | tablet | tv | wearable | lite_wearable

设置文本绘制中的文本对齐方式。

**参数：**

|参数|类型|描述|
|:----|:-----|:------------------------------------------------------|
|align|string|可选值为： - left（默认）：文本左对齐； - right：文本右对齐； - center：文本居中对齐；|

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/1eGbgyCdRkaVp0O3zeoBIQ/zh-cn_image_0000002797994420.png?HW-CC-KV=V1&HW-CC-Date=20261130T072818Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B933DFF56E94F2B9A16450E649109B2951CEC35D11C385076AF163747E8BE94)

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

> phone | 2in1 | tablet | tv | wearable | lite_wearable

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/WhMH2FmYRim6tpMA7qU8UA/zh-cn_image_0000002826634291.png?HW-CC-KV=V1&HW-CC-Date=20261130T072818Z&HW-CC-Expire=31536000000&HW-CC-Sign=D01C30B891D82273D0FB0B002AF7B2440EC95A177734CA237EEFEDBDC1DC45CB)

```javascript
ctx.beginPath();
ctx.arc(100, 75, 50, 0, 6.28);
ctx.stroke();
```

### rect()^5+^

> phone | 2in1 | tablet | tv | wearable | lite_wearable

创建矩形路径。

**参数：**

|参数|类型|必填|描述|
|:-----|:-----|:-|:------------------|
|x|number|是|指定矩形的左上角x坐标值，单位：vp。|
|y|number|是|指定矩形的左上角y坐标值，单位：vp。|
|width|number|是|指定矩形的宽度，单位：vp。|
|height|number|是|指定矩形的高度，单位：vp。|

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/hKzDIN0WSgOthVIYnizmHw/zh-cn_image_0000002826514351.png?HW-CC-KV=V1&HW-CC-Date=20261130T072818Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3A8A2C64C49D5C453FEABFDBE1A8CB2B7A28819894368F0CC2E83B1AC952671)

```javascript
ctx.rect(20, 20, 100, 100); // Create a 100*100 rectangle at (20, 20)
ctx.stroke(); // Draw it
```

