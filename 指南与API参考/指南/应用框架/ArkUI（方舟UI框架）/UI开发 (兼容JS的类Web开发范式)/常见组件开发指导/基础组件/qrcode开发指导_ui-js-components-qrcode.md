# qrcode开发指导

生成并显示二维码，具体用法请参考[qrcode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-basic-qrcode)。

## 创建qrcode组件

在pages/index目录下的hml文件中创建一个qrcode组件。

```html
<!-- xxx.hml-->
<div class="container">
  <qrcode value="Hello"></qrcode>
</div>
```

```css
/* xxx.css */
.container {
  width: 100%;
  height: 100%;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background-color: #F1F3F5;
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/Z8tjmbEYRcSOPcPkzaD3_g/zh-cn_image_0000002812585044.png?HW-CC-KV=V1&HW-CC-Date=20261221T083109Z&HW-CC-Expire=31536000000&HW-CC-Sign=C81EC2F982A5361ABB93F56D833A2EEFD0DF43D84270F14D980424E5303C6A21)
> 说明
>
> qrcode组件在创建的时候value的值为必填项。

## 设置组件类型

通过设置qrcode的type属性来选择二维码类型，如定义qrcode为矩形二维码、圆形二维码。

```html
<!-- xxx.hml-->
<div class="container">
  <select onchange="settype">
    <option for="{{bcol_list}}" value="{{$item}}">{{$item}}</option>
  </select>
  <qrcode value="Hello" type="{{qr_type}}"></qrcode>
</div>
```

```css
/* xxx.css */
.container {
  width: 100%;
  height: 100%;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background-color: #F1F3F5;
}
select{
  margin-top: 50px;
  margin-bottom: 50px;
}
```

```js
// index.js
export default {
  data: {
    qr_type: 'rect',
    bcol_list: ['rect','circle']
  },
  settype(e) {
    this.qr_type = e.newValue
  },
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/izDg-LL7QmaGLqj9dOF73Q/zh-cn_image_0000002812745046.gif?HW-CC-KV=V1&HW-CC-Date=20261221T083109Z&HW-CC-Expire=31536000000&HW-CC-Sign=678B5961804B8D0FC844578A50F87E220558D8E7B8D8105F4C7E4C5638A1BBC3)

## 设置样式

通过color和background-color样式为二维码设置显示颜色和背景颜色。

```html
<!-- xxx.hml-->
<div class="container">
  <qrcode value="Hello" type="rect"></qrcode>
</div>
```

```css
/* xxx.css */
.container {
  width: 100%;
  height: 100%;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background-color: #F1F3F5;
}
qrcode{
  width: 300px;
  height: 300px;
 color: blue;  background-color: #ffffff;
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/qhj3PaSVRj24adDpupetiQ/zh-cn_image_0000002840744891.png?HW-CC-KV=V1&HW-CC-Date=20261221T083109Z&HW-CC-Expire=31536000000&HW-CC-Sign=04DD7402288025B570A3647490AA4EF5F0E4BB37D6E6E3F1F352A5A9F7A0B133)
> 说明
>
> * width和height不一致时，取二者较小值作为二维码的边长，且最终生成的二维码居中显示。
>
> * width和height只设置一个时，取设置的值作为二维码的边长。都不设置时，使用200px作为默认边长。

## 场景示例

在本场景中将二维码与输入框绑定，通过改变输入框的内容改变二维码。

```html
<!-- xxx.hml-->
<div class="container">
  <input style="margin-bottom: 100px;" onchange="change"></input>
  <qrcode value="{{textVal}}"></qrcode>
</div>
```

```css
/* xxx.css */
.container {
  width: 100%;
  height: 100%;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background-color: #F1F3F5;
}
qrcode{
  width: 400px;
  height: 400px;
}
```

```js
// index.js
export default {
  data: {
    textVal: ''
  },
  change(e){
    this.textVal = e.value
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/wyAz0F6lSni5_iVoE_Mqqw/zh-cn_image_0000002840624899.gif?HW-CC-KV=V1&HW-CC-Date=20261221T083109Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6456E238F02B9E822C1ED879565AF315A876388CB4D3D2E09CEF3122023681A)

