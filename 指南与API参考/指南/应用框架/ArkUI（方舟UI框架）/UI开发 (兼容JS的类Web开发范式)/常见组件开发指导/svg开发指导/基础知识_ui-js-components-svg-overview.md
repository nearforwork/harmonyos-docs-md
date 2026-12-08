# 基础知识

svg组件主要作为svg画布的根节点使用，也可以在svg中嵌套使用。具体用法请参考[svg](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-svg)。
> 说明
>
> svg父组件或者svg组件需要定义宽高值，否则不进行绘制。

## 创建svg组件

在pages/index目录下的hml文件中创建一个svg组件。

```html
<!-- xxx.hml -->
<div class="container">
  <svg width="400" height="400">  </svg>
</div>
```

```css
/* xxx.css */
.container{
  width: 100%;
  height: 100%;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background-color: #F1F3F5;
}
svg{
  background-color: blue;
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/1IKU_kCvTbyhIxqlY74IdQ/zh-cn_image_0000002829707015.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E9B82B5B3C15044440AA1FED6CB968F5EA86258E32C5306607EC8E32B10B04F)

## 设置属性

通过设置width、height、x、y和viewBox属性为svg设置宽度、高度、x轴坐标、y轴坐标和svg视口。

```html
<!-- xxx.hml -->
<div class="container">
  <svg width="400" height="400" viewBox="0 0 100 100">    
    <svg class="rect" width="100" height="100" x="20" y="10">    
    </svg>  
  </svg>
</div>
```

```css
/* xxx.css */
.container{
  width: 100%;
  height: 100%;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background-color: #F1F3F5;
}
svg{
  background-color: yellow;
}
.rect{
  background-color: red;
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/PFW9TPcrTaWOqXMbdo3pRA/zh-cn_image_0000002829746955.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=198EEC2BF6B76DDEAB614421DFD3548B8A9F7B79634FD7E62B55C81C333E5DE9)
> 说明
>
> * x和y设置的是当前svg的x轴和y轴坐标，如果当前svg为根节点，x轴和y轴属性无效。
>
> * viewBox的宽高和svg的宽高不一致，会以中心对齐进行缩放。

