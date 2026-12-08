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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/rZXiaJ3hTe-UAyyJXmNi-g/zh-cn_image_0000002801307090.png?HW-CC-KV=V1&HW-CC-Date=20261208T060802Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FC0E8464A8822095A94513F54168296639F7A6223440D77C7ABAD488033F8B1)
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/C5yMHB9VTjaaH4nUsnixYA/zh-cn_image_0000002801147144.gif?HW-CC-KV=V1&HW-CC-Date=20261208T060802Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7E56D778350CD6C56A3B53CE7404F76B64031D04D8372345924EE65077A6446)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/6j7AVfcARZ-l9oPR06xWFA/zh-cn_image_0000002829707003.png?HW-CC-KV=V1&HW-CC-Date=20261208T060802Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3E7A97B91F0AC20B66DD635272046EA283D88B4E46838A18D4B92740D8F80E2)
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/yCSLWDSjSAyj1yirsYQ0rQ/zh-cn_image_0000002829746943.gif?HW-CC-KV=V1&HW-CC-Date=20261208T060802Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2310EB89173E9F7DB1B6394A80375B019A1FCC26F9CE276ED2F4DF04784E3EE)

