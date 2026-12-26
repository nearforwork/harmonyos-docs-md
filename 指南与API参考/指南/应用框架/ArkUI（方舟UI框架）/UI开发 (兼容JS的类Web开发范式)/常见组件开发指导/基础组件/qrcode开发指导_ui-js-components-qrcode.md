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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/92nPB8AYSHG-V64GwzW1ow/zh-cn_image_0000002843777787.png?HW-CC-KV=V1&HW-CC-Date=20261225T101716Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0BCD48CFD0B958F4CDF1474A72D468C7DF5AAE71C16CB7492434B93609D5EC8)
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/-s0soKrmSoKciDy5NaB5tw/zh-cn_image_0000002815737998.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101716Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B7CEEC6DEBA1B55C08026DDC824E9D1A77F455BDEF3B3F5E4EACFC846E01298)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/rLIkNstES4aEIi87iUNIsA/zh-cn_image_0000002815578028.png?HW-CC-KV=V1&HW-CC-Date=20261225T101716Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB76903E134F5EF76AF3A1CDEDA1A664A6F91262766866E2A7C54396FE188A38)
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/ya1ytbnqS9SVbBK7LsCEtQ/zh-cn_image_0000002843857771.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101716Z&HW-CC-Expire=31536000000&HW-CC-Sign=46A3F399B3F82028D245A955A74DF89D04A7CE6123AAEA4F57C1CECBF20FA44C)

