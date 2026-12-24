# 渐变样式

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

> 说明
>
> 从API version 4开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

组件普遍支持在style或css中设置可以平滑过渡两个或多个指定的颜色。

开发框架支持线性渐变（linear-gradient）和重复线性渐变（repeating-linear-gradient）两种渐变效果。

## 线性渐变/重复线性渐变

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

使用渐变样式，需要定义过渡方向和过渡颜色。

### 过渡方向

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

通过direction或者angle指定过渡方向。

* direction：指定方向进行渐变。

* angle：指定角度进行渐变。

```js
// xxx.js
background: linear-gradient(direction/angle, color, color, ...);
background: repeating-linear-gradient(direction/angle, color, color, ...);
```

### 过渡颜色

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

支持以下四种方式：#ff0000、#ffff0000、rgb(255, 0, 0)、rgba(255, 0, 0, 1)，需要指定至少两种颜色。

**参数：**

|名称|类型|默认值|必填|描述|
|:--------|:---------------------------------------------------------------------|:-----------------|:-|:--------------------------------------------------------|
|direction|to <side-or-corner> <side-or-corner> = [left | right] | [top | bottom]|to bottom (由上到下渐变)|否|指定过渡方向，如：to left (从右向左渐变) ；或者 to bottom right (从左上角到右下角)。|
|angle|<deg>|180deg|否|指定过渡方向，以元素几何中心为坐标原点，水平方向为X轴，angle指定了渐变线与Y轴的夹角（顺时针方向）。|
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/kn8D_-PgQ4mRstbiQuDz2A/zh-cn_image_0000002812587476.png?HW-CC-KV=V1&HW-CC-Date=20261221T083204Z&HW-CC-Expire=31536000000&HW-CC-Sign=26EA907E4418E1E9B81B57EBCA571822D9F673E775E7735E5E9D5385E9F44496)
2. 45度夹角渐变。

   ```css
   /* 45度夹角，从红色渐变到绿色 */
   background: linear-gradient(45deg, rgb(255,0,0),rgb(0, 255, 0));
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/RnNF3CjZQQ-gXc8yPhjKig/zh-cn_image_0000002812747480.png?HW-CC-KV=V1&HW-CC-Date=20261221T083204Z&HW-CC-Expire=31536000000&HW-CC-Sign=363DE34091F36D35CFBE7512F15B1FBE9473440788D5EEDD4E5F8D3A0565D1C0)
3. 设置方向从左向右渐变。

   ```css
   /* 从左向右渐变，在距离左边90px和距离左边360px (600*0.6) 之间270px宽度形成渐变 */
   background: linear-gradient(to right, rgb(255,0,0) 90px, rgb(0, 255, 0) 60%);
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/Lex63KmmSIypSEvS6SI6iQ/zh-cn_image_0000002840747323.png?HW-CC-KV=V1&HW-CC-Date=20261221T083204Z&HW-CC-Expire=31536000000&HW-CC-Sign=8101713CF892414CA93A3192A3D7A8F25E1FA1B5FE5DF6D625D5DB8DA7B5197D)
4. 重复渐变。

   ```css
   /* 从左向右重复渐变，重复渐变区域30px（60-30）透明度0.5 */
   background: repeating-linear-gradient(to right, rgba(255, 255, 0, 1) 30px,rgba(0, 0, 255, .5) 60px);
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/XuMpgUqPT-CtyS7ZdO_wZg/zh-cn_image_0000002840627335.png?HW-CC-KV=V1&HW-CC-Date=20261221T083204Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8F15CF7437F0DA1FA18F17DFADE2E026DF29270FAF525A4A7AC82E555F50AAA)

