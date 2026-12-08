# Enums

> phone | 2in1 | tablet | tv | car | wearable

> 说明
>
> * 本模块首批接口从API version 11开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
>
> * 本模块使用屏幕物理像素单位px。
>
> * 本模块为单线程模型策略，需要调用方自行管理线程安全和上下文状态的切换。

## BlendMode

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

混合模式枚举。混合模式会将两种颜色（源色、目标色）以特定的方式混合生成一种新的颜色，通常用于叠加、滤镜和遮罩等图形操作场景。混合操作会分别作用于红、绿、蓝三个颜色通道，采用相同的混合逻辑，而透明度（Alpha通道）则根据各模式的定义另行处理。

为简洁起见，我们使用以下缩写：

s : source 源的缩写；d : destination 目标的缩写；sa : source alpha 源透明度的缩写；da : destination alpha 目标透明度的缩写。

计算结果用如下缩写表示：

r : 如果4个通道（透明度、红、绿、蓝）的计算方式相同，用r表示。 ra : 如果只操作透明度通道，用ra表示。 rc : 如果操作3个颜色通道，用rc表示。

以黄色矩形为源图像，蓝色圆形为目标图像，各混合模式枚举生成的效果示意图请参考下表。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|示意图|
|:----------|:-|:---------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|CLEAR|0|清除模式，r = 0，设置为全透明。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/u4_FbxM6QYm-rRdR87k-yw/zh-cn_image_0000002829750135.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=5356AC9FA350485B41A159BB73058E2A360EF110E79C922CB64156A10EF4B470)|
|SRC|1|r = s，result的4个通道都等于source的4个通道，即结果等于源。使用源像素替换目标像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/pxiausf7QyW1BgQwDqTrAg/zh-cn_image_0000002801310286.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B0D97DAC39ED2548AD6DB7C843D30DB8D14E7DFBA19B03FA00297EAD0E0700D)|
|DST|2|r = d，result的4个通道都等于destination的4个通道，即结果等于目标。保持目标像素不变。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/ni47bs28QE64ZP25kG2Z-A/zh-cn_image_0000002801150338.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA961E9CC56338BE5A727F4B9A039BA9869EFA6C941BED4C4D06BF62A989D791)|
|SRC_OVER|3|r = s + (1 - sa) * d，在目标像素上方绘制源像素，考虑源像素的透明度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/qWtFOJ1WS2-h7_7aXISJ2w/zh-cn_image_0000002829710197.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EF70072CCBBD5B2BFD18885D20227E57C35278F7383EDCB7B3CF58F278430D0)|
|DST_OVER|4|r = d + (1 - da) * s，在源像素上方绘制目标像素，考虑目标像素的透明度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/451m9OaQTwCDN45lMQJDHw/zh-cn_image_0000002829750137.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=40D20BB4F3819F197FD2693AB6EA897C4FEE9953EC606FF65FCE3FDACAF0A2D2)|
|SRC_IN|5|r = s * da，仅保留源像素与目标不透明部分的交集。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/LLZoqxY8R2O0BC9-G4Fd9g/zh-cn_image_0000002801310288.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF1ABF235FA5D4991F60460136F08A8DC6CDD429219E7C5949C17A284C6C775C)|
|DST_IN|6|r = d * sa，仅保留目标像素与源不透明部分的交集。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/Fgv3QR2eTgW-XiySWN5oRg/zh-cn_image_0000002801150340.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF15BAB190087932E3E4126DF7C1C3A1CCB247153928A9F3AA27731849766CEF)|
|SRC_OUT|7|r = s * (1 - da)，保留源像素中不与目标重叠的部分。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/UTmOg3yOQgOfzE9W0NYA7Q/zh-cn_image_0000002829710199.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4D405B2C052F70901CAEC1DE970ABCE7FE3398D4371899A42B2DAC478A6902A)|
|DST_OUT|8|r = d * (1 - sa)，保留目标像素中不与源重叠的部分。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/Trj2D9FQR-Cd16pWLvBRLQ/zh-cn_image_0000002829750139.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=09483DEB6188354C9F0A5C6F0108A7DE8E515DA02CEAA64431187E7C4545398D)|
|SRC_ATOP|9|r = s * da + d * (1 - sa)，源像素覆盖在目标像素上，仅在目标不透明部分显示源像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/zdOysXEjSiq8cxIRpE9W7Q/zh-cn_image_0000002801310290.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=5648652E225604C77E1CEF032DBFBF0503F3E1ADE5621FC2E5A0F2041F3C3589)|
|DST_ATOP|10|r = d * sa + s * (1 - da)，目标像素覆盖在源像素上，仅在源不透明部分显示目标像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/cYFgvAi4RMGwlrDZyp7FLQ/zh-cn_image_0000002801150342.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6EE39D12BFBD045425BCA1FD359F00F205D34DD26B7354D759342677D09F1C5)|
|XOR|11|r = s * (1 - da) + d * (1 - sa)，仅显示源像素和目标像素中不重叠的部分。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/wS58N5QHRX2D9eaIGH_4Jg/zh-cn_image_0000002829710201.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=01E296EE9F496CC1168798CC0FF533F6C8EBE070D1A37A5CB0C69EC7B33D3E8D)|
|PLUS|12|r = min(s + d, 1)，源和目标像素的颜色值相加。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/CZOImy_7S7ujCj_z428qIQ/zh-cn_image_0000002829750141.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED95C38F8DF748002A6FBDA9DBC95900895D15B0D42F6A68580E2B2AF82C096E)|
|MODULATE|13|r = s * d，源和目标像素的颜色值相乘。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/GsNcLY7fRoeV5zilSDqyiQ/zh-cn_image_0000002801310292.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=57D062FEC2791A0F2E9493CAB8A457E0F3EA10DEC1212CE870CD3DA9DD1A4CCA)|
|SCREEN|14|滤色模式，r = s + d - s * d，反转源和目标像素的颜色值，相乘后再反转，结果通常更亮。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/4aQPZ9nTTeCHm5mQBREd7A/zh-cn_image_0000002801150344.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=A10D24EBCBDD7F5E145C741E5C1D794FEEFFED2D923C38ECD19D86EE7E9F5D2A)|
|OVERLAY|15|叠加模式，根据目标像素的亮度，选择性地应用MULTIPLY或SCREEN模式，增强对比度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/gZ4Fvp_2T-ydI64VRrVZ_Q/zh-cn_image_0000002829710203.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=A92CEA28F29665A7BB3CA8A85716C48C48FAA58EB15D288AA826FABAD73AC600)|
|DARKEN|16|变暗模式，rc = s + d - max(s * da, d * sa), ra = s + (1 - sa) * d，取源和目标像素中较暗的颜色值。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/BYBPYEvuR8GhnXuWjpNGTQ/zh-cn_image_0000002829750143.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=7545E53D016BEBA772C5667AE55F6A244979C6FE58566A7C11205BC94C2514DC)|
|LIGHTEN|17|变亮模式，rc = s + d - min(s * da, d * sa), ra = s + (1 - sa) * d，取源和目标像素中较亮的颜色值。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/PLC_wIm6TT6CopxTQtBjBQ/zh-cn_image_0000002801310294.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BC2A73B61C2E64627E789A31AA2F894575F864136EC142CF5DF2E5C90800FFF)|
|COLOR_DODGE|18|颜色减淡模式，通过减小对比度使目标像素变亮以反映源像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/MmPl72ZoR261WHwW8Wz2Xw/zh-cn_image_0000002801150346.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=285594F8235397D8CFA0187FF4D3E528C4703BF4AAD6000C35AC2B706794493C)|
|COLOR_BURN|19|颜色加深模式，通过增加对比度使目标像素变暗以反映源像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/_IrHMeliTe6DUtJGBNFEpw/zh-cn_image_0000002829710205.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=50E7EE0C76AE7783701292227F5CEDBA9FAB6C67402FF4D8EE920CDC9A9F1B24)|
|HARD_LIGHT|20|强光模式，根据源像素的亮度，选择性地应用MULTIPLY或SCREEN模式。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/PoGk8BcdRG-Ez43y1eHk1g/zh-cn_image_0000002829750145.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=A058E461B6FECA36568585361ED93D8B4E8542C68C73707DBA069C9E6CD0F11C)|
|SOFT_LIGHT|21|柔光模式，根据源像素的亮度，柔和地变亮或变暗目标像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/q9M6BL_yRp6M6Gj7whmRrA/zh-cn_image_0000002801310296.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B4D4AF59011E72B86CAFAA31E2B9C9AE8CACE12BED4D0B261CBF783EE281A05)|
|DIFFERENCE|22|差值模式，rc = s + d - 2 * (min(s * da, d * sa)), ra = s + (1 - sa) * d，计算源和目标像素颜色值的差异。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/09dJDSgPStusXCCORic3sA/zh-cn_image_0000002801150348.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC1E6CB188FEAEE90892E537A6AD5B7E907738770BCB2732D6F7E32C5183CEF4)|
|EXCLUSION|23|排除模式，rc = s + d - 2 * (s * d), ra = s + (1 - sa) * d，类似于DIFFERENCE，但对比度较低。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/CUz2XqciRnahtx7dYTXe3w/zh-cn_image_0000002829710207.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE63A0C2F4BB77CA48D060EFC2E038B9FF0C4BECF9DE6033C09D1713F81E2014)|
|MULTIPLY|24|正片叠底，r = s * (1 - da) + d * (1 - sa) + s * d，源和目标像素的颜色值相乘，结果通常更暗。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/lBYZT4a4TTecyZ_WegLHYw/zh-cn_image_0000002829750147.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=67160EAF66D59BE8E650C57D18F244320F0A659D89A9C5E02C8EF479D4015DF8)|
|HUE|25|色相模式，使用源像素的色相，目标像素的饱和度和亮度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/jelXYYUxTTGfAIb5c_BeCw/zh-cn_image_0000002801310298.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=9881DEA46DD813052AEFF33360A50A3A96981596800F927FE8101747F2A329BA)|
|SATURATION|26|饱和度模式，使用源像素的饱和度，目标像素的色相和亮度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/qRZrYJkUQe2tVkVLB4dl5w/zh-cn_image_0000002801150350.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=37AD793D4FC725D88C8688413A2E313A2EA51BF92F422F4A7A98050A24DF5EB1)|
|COLOR|27|颜色模式，使用源像素的色相和饱和度，目标像素的亮度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/x7uNvevnRtig7JlbQrZsSg/zh-cn_image_0000002829710209.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=506A6614D2FD143BFCBE9C68AFEFADCAA9183157D67C945CEAAF49A5A59E1CFE)|
|LUMINOSITY|28|亮度模式，使用源像素的亮度，目标像素的色相和饱和度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/qFIUEc8gTqeWjA2KvVAMXA/zh-cn_image_0000002829750149.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EB20AA51AF8C209A1BFC987670F23D92D4C61538C0399AC3A97315D30486AA2)|

## PathMeasureMatrixFlags^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

路径测量中的矩阵信息维度枚举，常用于控制物体沿路径移动的动画场景。位置矩阵包含路径上某点的坐标平移信息；切线矩阵包含路径上某点切线方向的旋转变换信息；位置和切线矩阵同时包含位置和切线信息，提供完整的路径几何信息。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:------------------------------|:-|:--------------|
|GET_POSITION_MATRIX|0|获取位置信息对应的矩阵。|
|GET_TANGENT_MATRIX|1|获取切线信息对应的矩阵。|
|GET_POSITION_AND_TANGENT_MATRIX|2|获取位置和切线信息对应的矩阵。|

## SrcRectConstraint^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

源矩形区域约束类型枚举，用于在画布绘制图像时指定是否将采样范围（图像像素读取范围）限制在源矩形区域内。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:-----|:-|:--------------------|
|STRICT|0|严格限制采样范围在源矩形区域内，速度较慢。|
|FAST|1|允许采样范围超出源矩形范围，速度较快。|

## ShadowFlag^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

控制阴影绘制行为的枚举。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:-------------------|:-|:--------------------------------------|
|NONE|0|不使用任何阴影处理选项。|
|TRANSPARENT_OCCLUDER|1|遮挡物是半透明的。|
|GEOMETRIC_ONLY|2|仅使用几何阴影效果。|
|ALL|3|使用所有可用的阴影处理选项，以生成组合阴影效果，包括半透明遮挡和几何阴影效果。|

## PathOp^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

路径操作类型枚举，可用于合并或裁剪路径等功能。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:-----------------|:-|:--------------------------------------------|
|DIFFERENCE|0|差集操作，保留第一条路径中不与第二条路径重叠的区域。适用于需要从路径中减去某些区域的场景。|
|INTERSECT|1|交集操作，保留两条路径重叠的区域。适用于需要获取路径交集部分的场景。|
|UNION|2|并集操作，合并两条路径的所有区域。适用于需要合并多个路径的场景。|
|XOR|3|异或操作，保留两条路径不重叠的区域。适用于需要获取路径非重叠部分的场景。|
|REVERSE_DIFFERENCE|4|反向差集操作，保留第二条路径中不与第一条路径重叠的区域。适用于需要反向减去路径的场景。|

## PathIteratorVerb^18+^

> phone 18+ | 2in1 18+ | tablet 18+ | tv 19+ | car 26.0.1+ | wearable 18+

迭代器包含的路径操作类型枚举，可用于读取path的操作指令。常用于路径分析、路径转换、路径动画等需要解析路径构成的场景。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:----|:--------|:-----------|
|MOVE|0|设置起始点。|
|LINE|1|添加线段。|
|QUAD|2|添加二阶贝塞尔圆滑曲线。|
|CONIC|3|添加圆锥曲线。|
|CUBIC|4|添加三阶贝塞尔圆滑曲线。|
|CLOSE|5|路径闭合。|
|DONE|CLOSE + 1|路径设置完成。|

## TextEncoding

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

文本的编码类型枚举。

**元服务API：** 从API version 22开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:---------------------|:-|:-----------------------------------------------|
|TEXT_ENCODING_UTF8|0|UTF-8或ASCII编码，UTF-8使用1-4个字节表示字符，ASCII使用1个字节表示字符。|
|TEXT_ENCODING_UTF16|1|使用2个字节表示大部分Unicode。|
|TEXT_ENCODING_UTF32|2|使用4个字节表示全部Unicode。|
|TEXT_ENCODING_GLYPH_ID|3|使用2个字节表示glyph index。|

## ClipOp^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

画布裁剪方式的枚举。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|示意图|
|:---------|:-|:------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|DIFFERENCE|0|将指定区域裁剪（取差集）。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/X6xLzruzQKCdG5b-q6Dvgw/zh-cn_image_0000002801310300.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=C92523380C514BACC72059706F455483FB02C532A036DC43054868D2615AD187)|
|INTERSECT|1|将指定区域保留（取交集）。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/gS_nOjkdSVCOCIPeIdicHw/zh-cn_image_0000002801150354.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D0C55FDD2EF92C03F90B649B72F8FC5F2C5F62717C85E4D21305E4B6984984F)|

> 说明
>
> 示意图展示了以INTERSECT方式裁剪一个矩形后，使用不同枚举值继续裁剪一个圆形的结果，绿色区域为最终的裁剪区域。

## FilterMode^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

过滤模式枚举。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:------------------|:-|:------------------------|
|FILTER_MODE_NEAREST|0|邻近过滤模式，使用最近的像素点进行采样。|
|FILTER_MODE_LINEAR|1|线性过滤模式，使用周围像素点的加权平均值进行采样。|

## PathDirection^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

添加闭合轮廓方向的枚举。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:----------------|:-|:-----------|
|CLOCKWISE|0|顺时针方向添加闭合轮廓。|
|COUNTER_CLOCKWISE|1|逆时针方向添加闭合轮廓。|

## PathFillType^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

定义路径的填充类型枚举。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:---------------|:-|:-----------------------------------------------------------------------------------------------------------------------------------------------|
|WINDING|0|绘制区域中的任意一点，向任意方向射出一条射线，对于射线和路径的所有交点，初始计数为0，遇到每个顺时针的交点（路径从射线的左边向右穿过），计数加1，遇到每个逆时针的交点（路径从射线的右边向左穿过），计数减1，若最终的计数结果不为0，则认为这个点在路径内部，需要被涂色；若计数为0则不被涂色。|
|EVEN_ODD|1|绘制区域中的任意一点，向任意方向射出一条射线，若这条射线和路径相交的次数是奇数，则这个点被认为在路径内部，需要被涂色；若是偶数则不被涂色。|
|INVERSE_WINDING|2|WINDING涂色规则取反。若最终的计数结果不为0，则认为这个点在路径内部，不涂色；若计数为0则涂色。|
|INVERSE_EVEN_ODD|3|EVEN_ODD涂色规则取反。若这条射线和路径相交的次数是奇数，则这个点被认为在路径内部，不涂色；若是偶数则需要被涂色。|

> 说明
>
> ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/wbcFDI3RRN6YVdTvUMXM5A/zh-cn_image_0000002829710211.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7FA46CBC5C3CDBC8814DD97656F6513DC32066C99A450439D14DFC05CDEEC85)
>
> 如图所示圆环为路径，箭头指示路径的方向，p为区域内任意一点，蓝色线条为点p出发的射线，黑色箭头所指为对应填充规则下使用蓝色填充路径的结果。WINDING填充规则下，射线与路径的交点计数为2，不为0，点p被涂色；EVEN_ODD填充规则下，射线与路径的相交次数为2，是偶数，点p不被涂色。

## PointMode^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

绘制点数组的方式的枚举。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:------|:-|:------------|
|POINTS|0|分别绘制每个点。|
|LINES|1|将每对点绘制为线段。|
|POLYGON|2|将点阵列绘制为开放多边形。|

## FontEdging^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

字型边缘效果类型枚举。
> 说明
>
> FontEdging不支持位图字体（如点阵字体、emoji等）。

**元服务API：** 从API version 22开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:------------------|:-|:--------------------------------|
|ALIAS|0|无抗锯齿处理。|
|ANTI_ALIAS|1|使用抗锯齿来平滑字型边缘。|
|SUBPIXEL_ANTI_ALIAS|2|使用次像素级别的抗锯齿平滑字型边缘，可以获得更平滑的字型渲染效果。|

## FontHinting^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

字型轮廓效果类型枚举。

**元服务API：** 从API version 22开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:-----|:-|:----------------|
|NONE|0|不修改字型轮廓。|
|SLIGHT|1|最小限度修改字型轮廓以改善对比度。|
|NORMAL|2|修改字型轮廓以提高对比度。|
|FULL|3|修改字型轮廓以获得最大对比度。|

## FontMetricsFlags^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

字体度量标志枚举，指示字体度量中的各字段数据是否有效。常用于精确文本布局、自定义文本渲染等需要获取字体详细度量信息的场景。

**元服务API：** 从API version 22开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:----------------------------|:-----|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
|UNDERLINE_THICKNESS_VALID|1 << 0|表示[FontMetrics](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-graphics-drawing-i#fontmetrics)结构中的underlineThickness（下划线厚度）字段有效。|
|UNDERLINE_POSITION_VALID|1 << 1|表示[FontMetrics](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-graphics-drawing-i#fontmetrics)结构中的underlinePosition（下划线位置）字段有效。|
|STRIKETHROUGH_THICKNESS_VALID|1 << 2|表示[FontMetrics](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-graphics-drawing-i#fontmetrics)结构中的strikethroughThickness（删除线厚度）字段有效。|
|STRIKETHROUGH_POSITION_VALID|1 << 3|表示[FontMetrics](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-graphics-drawing-i#fontmetrics)结构中的strikethroughPosition（删除线位置）字段有效。|
|BOUNDS_INVALID|1 << 4|表示[FontMetrics](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-graphics-drawing-i#fontmetrics)结构中的边界度量值（如top、bottom、xMin、xMax）无效。|

## RectType^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

定义填充网格的矩形类型的枚举，用于在图像分割绘制时指定各个矩形区域的填充方式。仅在[Lattice](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-graphics-drawing-lattice)中使用。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:----------|:-|:--------------------------------------------------------------------------------------------------------------------------------------|
|DEFAULT|0|将图像绘制到矩形网格中。|
|TRANSPARENT|1|将矩形网格设置为透明的。|
|FIXEDCOLOR|2|将[Lattice](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-graphics-drawing-lattice)中fColors数组的颜色绘制到矩形网格中。|

## PathDashStyle^18+^

> phone 18+ | 2in1 18+ | tablet 18+ | tv 19+ | car 26.0.1+ | wearable 18+

路径效果的绘制样式枚举。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:--------|:-|:--------------------------------|
|TRANSLATE|0|不会随着路径旋转，只会平移。|
|ROTATE|1|随着路径的旋转而旋转。|
|MORPH|2|随着路径的旋转而旋转，并在转折处进行拉伸或压缩等操作以增加平滑度。|

## TileMode^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

着色器效果平铺模式的枚举。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:-----|:-|:----------------------------------|
|CLAMP|0|如果着色器效果超出其原始边界，剩余区域使用着色器的边缘颜色填充。|
|REPEAT|1|在水平和垂直方向上重复着色器效果。|
|MIRROR|2|在水平和垂直方向上重复着色器效果，交替镜像图像，以便相邻图像始终接合。|
|DECAL|3|仅在其原始边界内渲染着色器效果。|

## JoinStyle^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

定义线条转角样式的枚举，即画笔在绘制折线段时，在折线转角处的样式。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|示意图|
|:---------|:-|:-------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|MITER_JOIN|0|转角类型为尖角，如果折线角度比较小，则尖角会很长，需要使用限制值（miter limit）进行限制。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/dsuhcc6MQniEub-rHPratQ/zh-cn_image_0000002829750151.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=0399FD14A9E88181DAA768329D5BED79EB5B9E5F38B9BD2C3B6C1D7CF94D5E68)|
|ROUND_JOIN|1|转角类型为圆头。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/Hm0FOtEwReeAF_RMQjAVNA/zh-cn_image_0000002801310302.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=E38B8BCBACBBCA119BF3F205C90168D9F6396E62380DD3794F3EE332A1CD574E)|
|BEVEL_JOIN|2|转角类型为平头。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/En-JJKjGT5mLuZ_NblaP5w/zh-cn_image_0000002801150356.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=43583C33371C0FC97E03AB06B4943A29EC204763B8FB075F7EBD490CF31686C3)|

## CapStyle^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

定义线帽样式的枚举，即画笔在绘制线段时，在线段头尾端点的样式。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|示意图|
|:---------|:-|:---------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FLAT_CAP|0|没有线帽样式，线条头尾端点处横切。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/6ipAEneiRFqAAlWGl6xTZQ/zh-cn_image_0000002829710213.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=7ED0F8C6A5F7BE1F09655DE134F069AEF798D404E7B6C80B765570A655CF9C4B)|
|SQUARE_CAP|1|线帽的样式为方框，线条的头尾端点处多出一个方框，方框宽度和线段一样宽，高度是线段宽度的一半。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/_T4Og-oPRgOXAvrlvT0rtQ/zh-cn_image_0000002829750153.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=F327CC816484D1377C9E3568BBB2C13F799115408D9347554CC8A4AB47D25A64)|
|ROUND_CAP|2|线帽的样式为圆弧，线条的头尾端点处多出一个半圆弧，半圆的直径与线段宽度一致。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/4XMagb-cTyec4OWIC11ElA/zh-cn_image_0000002801310304.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=621A72A03F33BDEB51AC9D41C25ABAEA05A9FB1B09B700DBE0ECFD532B8CCD18)|

## BlurType^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

定义蒙版滤镜模糊中操作类型的枚举。蒙版用于定义图像的可绘制区域，滤镜用于应用模糊等视觉效果。该枚举控制模糊效果如何应用到蒙版定义的区域内。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|示意图|
|:-----|:-|:------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|NORMAL|0|全面模糊，外圈边缘和内部实体一起模糊。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/dGEiVlYmSRe7tuzOhOb2fA/zh-cn_image_0000002801150358.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0E04FE230298148D67F0284802A6CC9592F5780A20F2CFEA9B00978F553DAE8)|
|SOLID|1|内部实体不变，只模糊外圈边缘部分。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/rOgjK6lEQA6Kj_iqSQqgXQ/zh-cn_image_0000002829710215.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=0ACE2EAB2CFD5F2ACF09B6F11C17FE2C3ED6F1AE7177D450AAEE8759350906EB)|
|OUTER|2|只有外圈边缘模糊，内部实体完全透明。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/9OqAgkzlQdafTTeDSVRDGw/zh-cn_image_0000002829750155.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF89118836F1206484CE4DFF88C1C72C69FC442D285BC107F38639DAD30D0896)|
|INNER|3|只有内部实体模糊，外圈边缘清晰。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/QEcHjmm_SDKxRnHbx6W-FA/zh-cn_image_0000002801310306.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=739B10122AE892AD247E2C8CF90DFFF260B7CB8F91CFD72DDA3DF373962D264B)|

## ScaleToFit^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

源矩形到目标矩形的缩放方式枚举。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:------------------|:-|:-----------------------------|
|FILL_SCALE_TO_FIT|0|将源矩形缩放以填充满整个目标矩形，可能会改变源矩形的长宽比。|
|START_SCALE_TO_FIT|1|保持源矩形的长宽比进行缩放，并对齐到目标矩形的左上方。|
|CENTER_SCALE_TO_FIT|2|保持源矩形的长宽比进行缩放，并居中对齐到目标矩形。|
|END_SCALE_TO_FIT|3|保持源矩形的长宽比进行缩放，并对齐到目标矩形的右下方。|

## RegionOp^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

两个区域合并时的操作的枚举。常用于图形编辑、裁剪区域计算等需要组合多个区域的场景。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|示意图|
|:-----------------|:-|:----------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|DIFFERENCE|0|两个区域的相减操作，从第一个区域中减去第二个区域。适用于需要裁剪掉特定区域的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/Cy-jglKiT3-m2abBV4qHtw/zh-cn_image_0000002801150360.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=D17B561BC5A561EC524F8067290A0842955E855360533510C5FC0A49D15EE6BC)|
|INTERSECT|1|两个区域的相交操作，保留两个区域重叠的部分。适用于需要获取公共区域的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/9mnPu3H-Tua5tR11sIko8Q/zh-cn_image_0000002829710217.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=2638903B6872E0ADBE53F72A26051400869A9182337C8E09D9D0E5A3CBACB138)|
|UNION|2|两个区域的联合操作，合并两个区域的所有部分。适用于需要合并区域的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/ZKhLCtxJRL2IseIZZBpNXw/zh-cn_image_0000002829750157.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=91DCF20E071D8725F6F0A14D9133C1AF6BD0C000AA670F1927F2D92EACECECDD)|
|XOR|3|两个区域的异或操作，保留两个区域不重叠的部分。适用于需要获取非重叠区域的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/ziu7VcJ4THaDaNkT7R1m7g/zh-cn_image_0000002801310308.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=A94AAD5D56A6268E08D8E85D6B0A2F2EF738784AE55A78E9522ECA3A7CB1FCC9)|
|REVERSE_DIFFERENCE|4|两个区域的反向相减操作，从第二个区域中减去第一个区域。适用于需要反向裁剪的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/ShYH_bIQQsic_FfgImwqRQ/zh-cn_image_0000002801150362.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=30FD85993F0F36FF2269AC1AE07F2FA8F9371AA64D6B3F061BA8C21CFCEDA5DB)|
|REPLACE|5|两个区域替换操作，用第二个区域完全替换第一个区域。适用于需要完全覆盖的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/DG-UBN15QCe9Zgogt9KMFQ/zh-cn_image_0000002829710219.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C47862690BE1B83D576A1250B7525D2E40E600F6603A050BE441F736150D182)|

> 说明
>
> 示意图展示了一个以红色区域为基础，使用不同枚举值与另一个蓝色区域合并后获得的结果，其中绿色区域为最终得到的区域。

## CornerPos^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

圆角位置枚举。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:---------------|:-|:-------|
|TOP_LEFT_POS|0|左上角圆角位置。|
|TOP_RIGHT_POS|1|右上角圆角位置。|
|BOTTOM_RIGHT_POS|2|右下角圆角位置。|
|BOTTOM_LEFT_POS|3|左下角圆角位置。|

## VertexMode^23+^

> phone 23+ | 2in1 23+ | tablet 23+ | tv 23+ | car 26.0.1+ | wearable 23+

顶点绘制的连接方式枚举。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|示意图|
|:------------------------|:-|:-------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|TRIANGLES_VERTEXMODE|0|顶点按顺序每三个一组，分别构成独立的三角形。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/7Ax2WBtgR9qw71ExIcQNwQ/zh-cn_image_0000002829750159.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=B086704B0ECD6D88A61CECDB19BA1743756301533939B01EA61ACC0426973DA2)|
|TRIANGLESSTRIP_VERTEXMODE|1|连续的三角形共享一条边，对于连续表面效率高。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/QE3uAJVfQ4upWGcFBHmwlg/zh-cn_image_0000002801310310.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7C2454B3C001EEF80703702E180376E1B7BCD9F1EB4C95656573F7F6B71F5FB)|
|TRIANGLESFAN_VERTEXMODE|2|所有三角形共享一个顶点。适用于绘制圆形/扇形的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/HkTg_7R0SuqhsEYKf6I3Tw/zh-cn_image_0000002801150364.png?HW-CC-KV=V1&HW-CC-Date=20261208T060812Z&HW-CC-Expire=31536000000&HW-CC-Sign=76787A8E5EA9C398AD49FBE34AADEF7AFB992408C2B2C66D393E5608884384D8)|

