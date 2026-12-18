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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/vsG-NhUaQYaJuCxqnMzqxA/zh-cn_image_0000002838523797.png?HW-CC-KV=V1&HW-CC-Date=20261218T083438Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A5755DBF7E292D9AB011C687D31ABDC08AC526BD0E63A73FEAE6F71A0B49A92)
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/v2Zq_LnuRrOt8v3zIBM32g/zh-cn_image_0000002810523896.gif?HW-CC-KV=V1&HW-CC-Date=20261218T083438Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1CB45858E32FA4536510E14330271FA1C6A3645F37727F1081810F56943878F)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/ZB0QjZrHSVesUqp4Klufyg/zh-cn_image_0000002838483829.png?HW-CC-KV=V1&HW-CC-Date=20261218T083438Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE1B962EAFAFA7C3BF67E3C85747E81A3966F14F644715B01C146C3A755FF026)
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/2rAQ4vL9TLuAeGwgGrqgcQ/zh-cn_image_0000002810363902.gif?HW-CC-KV=V1&HW-CC-Date=20261218T083438Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0BA944966C0B2BFA484B2169B39F02D5F17F9B359CAD3E2193E032F52E77811)

