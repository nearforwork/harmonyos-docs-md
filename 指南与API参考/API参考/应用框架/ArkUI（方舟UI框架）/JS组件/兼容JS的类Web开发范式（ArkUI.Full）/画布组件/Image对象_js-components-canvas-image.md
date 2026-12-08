# Image对象

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

> 说明
>
> 从API version 4开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

图片对象。

## 属性

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

|属性|类型|默认值|必填|描述|
|:------|:-------|:--|:-|:----------------|
|src|string|-|是|图片资源的路径。|
|width|<length>|0px|否|图片的宽度。|
|height|<length>|0px|否|图片的高度。|
|onload|Function|-|否|图片加载成功后触发该事件，无参数。|
|onerror|Function|-|否|图片加载失败后触发该事件，无参数。|

## 示例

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
        var ctx = el.getContext('2d');
        var img = new Image();
        // 图片路径建议放在common目录下
        img.src = 'common/images/example.jpg';
        img.onload = function () {
            console.info('Image load success');
            ctx.drawImage(img, 0, 0, 360, 250);
        };
        img.onerror = function () {
            console.error('Image load fail');
        };
    }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/brFrw20KTP-dm1Xih_0fDQ/zh-cn_image_0000002829709491.png?HW-CC-KV=V1&HW-CC-Date=20261208T060839Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5CFE0D495C16499B63190EB24E79D526D3C19D83751FCB85B0782F964505388)

