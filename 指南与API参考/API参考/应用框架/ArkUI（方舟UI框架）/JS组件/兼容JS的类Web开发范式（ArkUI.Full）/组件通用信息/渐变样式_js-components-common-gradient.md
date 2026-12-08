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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/jVQM0a_0TPKS8slW-SWgeA/zh-cn_image_0000002829749377.png?HW-CC-KV=V1&HW-CC-Date=20261208T060840Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD14799376EA78050AF7F386DC3DCCF271C628B5959DAF3436339050A06C0183)
2. 45度夹角渐变。

   ```css
   /* 45度夹角，从红色渐变到绿色 */
   background: linear-gradient(45deg, rgb(255,0,0),rgb(0, 255, 0));
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/40hN9WT-TdqYqa6HC9O5ZA/zh-cn_image_0000002801309526.png?HW-CC-KV=V1&HW-CC-Date=20261208T060840Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F51D449E2509753051FA10B0F54985C8DFB2217882C167EDC11BCBBE9F7D318)
3. 设置方向从左向右渐变。

   ```css
   /* 从左向右渐变，在距离左边90px和距离左边360px (600*0.6) 之间270px宽度形成渐变 */
   background: linear-gradient(to right, rgb(255,0,0) 90px, rgb(0, 255, 0) 60%);
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/UsWV3aJrT5eonwjiM3imHg/zh-cn_image_0000002801149580.png?HW-CC-KV=V1&HW-CC-Date=20261208T060840Z&HW-CC-Expire=31536000000&HW-CC-Sign=290B16B49A2EA70304FBBE14EA23221C21467E9554A75C53D6832C71A563EE6F)
4. 重复渐变。

   ```css
   /* 从左向右重复渐变，重复渐变区域30px（60-30）透明度0.5 */
   background: repeating-linear-gradient(to right, rgba(255, 255, 0, 1) 30px,rgba(0, 0, 255, .5) 60px);
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/_ocQ2faTS-GzbUMa-yakpA/zh-cn_image_0000002829709435.png?HW-CC-KV=V1&HW-CC-Date=20261208T060840Z&HW-CC-Expire=31536000000&HW-CC-Sign=227440B3E01C342290FE5490735F731D578D88F9B8A245E7916F0E4C3712F66F)

