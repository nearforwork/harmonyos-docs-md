# 渐变样式

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

组件普遍支持在style或css中设置渐变样式，可以平稳过渡两个或多个指定的颜色。
> 说明
>
> 从API version 8开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

开发框架支持线性渐变 (linear-gradient)和重复线性渐变 (repeating-linear-gradient)两种渐变效果。

## 线性渐变/重复线性渐变

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

使用渐变样式，需要定义过渡方向和过渡颜色。

### 过渡方向

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

通过direction或者angle指定过渡方向。

* direction：进行方向渐变。

* angle：进行角度渐变。

```css
background: linear-gradient(direction/angle, color, color, ...);
background: repeating-linear-gradient(direction/angle, color, color, ...);
```

### 过渡颜色

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

支持以下四种方式：#ff0000、#ffff0000、rgb(255, 0, 0)、rgba(255, 0, 0, 1)，需要指定至少两种颜色。

**参数：**

|名称|类型|默认值|必填|描述|
|:--------|:----------------------------------------------------------------------|:-----------------|:-|:-------------------------------------------------------|
|direction|to <side-or-corner> <side-or-corner> = [left | right] || [top | bottom]|to bottom (由上到下渐变)|否|指定过渡方向，如：to left (从右向左渐变) ，或者to bottom right (从左上角到右下角)。|
|angle|<deg>|180deg|否|指定过渡方向，以元素几何中心为坐标原点，水平方向为X轴，angle指定了渐变线与Y轴的夹角(顺时针方向)。|
|color|<color> [<length>|<percentage>]|-|是|定义使用渐变样式区域内颜色的渐变效果。|

**示例：**

1. 默认渐变方向为从上向下渐变。

   ```css
   #gradient {
     height: 300px;
     width: 600px;
     /* 从顶部开始向底部由红色向绿色渐变 */
     background: linear-gradient(red, #00ff00);
   }
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/dyloygSZQ8aG1GJlT_GGfg/zh-cn_image_0000002801309774.png?HW-CC-KV=V1&HW-CC-Date=20261208T060840Z&HW-CC-Expire=31536000000&HW-CC-Sign=E51825D5B9B64838F5A20E36517DA158D66B4CB735CC1584B79B3CB45D5D1A87)
2. 45度夹角渐变。

   ```css
   /* 45度夹角，从红色渐变到绿色 */
   background: linear-gradient(45deg, rgb(255, 0, 0),rgb(0, 255, 0));
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/xmluF7QkRHqKqN2TNYYvuA/zh-cn_image_0000002801149828.png?HW-CC-KV=V1&HW-CC-Date=20261208T060840Z&HW-CC-Expire=31536000000&HW-CC-Sign=915D20E60989FD221A5E3D27F9A7F5E561B43D0E6A03447F52AD71C24F21B61D)
3. 设置方向从左向右渐变。

   ```css
   /* 从左向右渐变，在距离左边90px和距离左边360px (600*0.6) 之间270px宽度形成渐变 */
   background: linear-gradient(to right, rgb(255, 0, 0) 90px, rgb(0, 255, 0) 60%);
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/DG86o05dQfOD3Yn7OjRcFw/zh-cn_image_0000002829709683.png?HW-CC-KV=V1&HW-CC-Date=20261208T060840Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA4236CAEE4482E4618C06136A07F7EE32419AF4751ED40E6D1AE4C4A2C5AEB5)
4. 重复渐变。

   ```css
   /* 从左向右重复渐变，重复渐变区域30vp（60-30）透明度0.5 */
   background: repeating-linear-gradient(to right, rgba(255, 255, 0, 1) 30vp,rgba(0, 0, 255, .5) 60vp);
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/p9Ykpfy5Qza7mvBEJ9znhQ/zh-cn_image_0000002829749629.png?HW-CC-KV=V1&HW-CC-Date=20261208T060840Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FB2E2BFF29FFA7CA24F86799E5255906EFECD6435075FE691B14CC3740C7063)

