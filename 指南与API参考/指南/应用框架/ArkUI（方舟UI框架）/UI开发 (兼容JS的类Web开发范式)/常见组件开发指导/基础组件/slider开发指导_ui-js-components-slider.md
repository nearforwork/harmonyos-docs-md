# slider开发指导

slider为滑动条组件，用来快速调节音量、亮度等。具体用法请参考[slider](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-basic-slider)。

## 创建slider组件

在pages/index目录下的hml文件中创建一个slider组件。

```html
<!-- xxx.hml -->
<div class="container">
  <slider></slider>
</div>
```

```css
/* xxx.css */
.container {
  width: 100%;
  height: 100%;
  background-color: #F1F3F5;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/BCp2xmUBQXmnt799iYYncQ/zh-cn_image_0000002810523884.gif?HW-CC-KV=V1&HW-CC-Date=20261218T083438Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0B8F98885DC3165644335ECFCAA2CBFDECB60CDACCAA1C3CA0020ADC5E7A270)

## 设置样式和属性

slider组件通过color、scrollbar-color、background-color样式分别为滑动条设置背景颜色、滚动条颜色和背景颜色。

```html
<!-- xxx.hml -->
<div class="container">
  <slider class= "sli"></slider>
</div>
```

```css
/* xxx.css */
.container {
  width: 100%;
  height: 100%;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  background-color: #F1F3F5;
}
.sli{
  color: #fcfcfc;
  scrollbar-color: aqua;
  background-color: #b7e3f3;
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/7dx7BsJmQZS6ChquF6ngjQ/zh-cn_image_0000002838483817.gif?HW-CC-KV=V1&HW-CC-Date=20261218T083438Z&HW-CC-Expire=31536000000&HW-CC-Sign=8717F9AE251CA0CCA2A6DF48259A385F2F51500325D5855BD51F4813249398F7)

通过添加min、max、value、step、mode属性分别为滑动条设置最小值、最大值、初始值、滑动步长和滑动条样式。

```html
<!-- xxx.hml -->
<div class="container">
  <slider min="0" max="100" value="1" step="2" mode="inset" showtips="true"></slider>
</div>
```

```css
/* xxx.css */
.container {
  width: 100%;
  height: 100%;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  background-color: #F1F3F5;
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/_4Yq1N38RkaD-pmxUdrk5w/zh-cn_image_0000002810363890.gif?HW-CC-KV=V1&HW-CC-Date=20261218T083438Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C943C3ECB6ECD36C9E26C6040C4AE63AE0111C094473D139DC41A94226CC5E4)
> 说明
>
> mode属性为滑动条样式，可选值为：
>
> * outset：滑块在滑杆上。
>
> * inset：滑块在滑杆内。

## 绑定事件

向slider组件添加change事件，添加时需要传入ChangeEvent参数。

```html
<!-- xxx.hml -->
<div class="container">
  <text>slider start value is {{startValue}}</text>
  <text>slider current value is {{currentValue}}</text>
  <text>slider end value is {{endValue}}</text>
  <slider min="0" max="100" value="{{value}}" onchange="setValue"></slider>
</div>
```

```css
/* xxx.css */
.container {
  width: 100%;
  height: 100%;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  background-color: #F1F3F5;
}
```

```js
// xxx.js
export default {
  data: {
    value: 0,
    startValue: 0,
    currentValue: 0,
    endValue: 0,
  },
  setValue(e) {
    if (e.mode === "start") {
      this.value = e.value;
      this.startValue = e.value;
    } else if (e.mode === "move") {
      this.value = e.value;
      this.currentValue = e.value;
    } else if (e.mode === "end") {
      this.value = e.value;
      this.endValue = e.value;
    }
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/x4TrsN4uQmi5QTS0Ly1MHw/zh-cn_image_0000002838523787.gif?HW-CC-KV=V1&HW-CC-Date=20261218T083438Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BFC6ED41960546CC17198C7E5F676CC84E76D9D64428AE521ECB28BE05686B9)

## 场景示例

开发者可以通过调整滑动条的值来改变图片大小，并且动态打印当前图片的宽和高。

```html
<!-- xxx.hml -->
<div class="container">
  <image src="common/landscape3.jpg" style=" width: {{WidthVal}}px;height:{{HeightVal}}px;margin-top: -150px;"></image>
  <div class="text">
    <slider min="0" max="100" value="{{value}}" onchange="setValue"></slider>
    <text>The width of this picture is {{WidthVal}}</text>
    <text>The height of this picture is {{HeightVal}}</text>
  </div>
</div>
```

```css
/* xxx.css */
.container {
  width: 100%;
  height: 100%;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  background-color: #F1F3F5;
}
.text{
  flex-direction: column;
  justify-content: center;
  align-items: center;
  position: fixed;
  top: 65%;
}
.text{
  margin-top: 30px;
}
```

```js
// xxx.js
export default{
  data: {
    value: 0,
    WidthVal: 200,
    HeightVal: 200
  },
  setValue(e) {
    this.WidthVal = 200 + e.value;
    this.HeightVal = 200 + e.value;
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/LscNUVF3QVyOXeZYO91bEQ/zh-cn_image_0000002810523886.gif?HW-CC-KV=V1&HW-CC-Date=20261218T083438Z&HW-CC-Expire=31536000000&HW-CC-Sign=63696C64B06925B2AB9B35B721C937B8BB736D90F387DE12D084D414F1D1BBB0)

