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
|CLEAR|0|清除模式，r = 0，设置为全透明。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/LurDpSALSXyTEPAb6Vj0Uw/zh-cn_image_0000002838526911.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD335A1EA43835FD8B33132CD724D54EDE8F7629E9FB5ADDC001757ABE1E24C1)|
|SRC|1|r = s，result的4个通道都等于source的4个通道，即结果等于源。使用源像素替换目标像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/ZxQhh7IvTpOElR-ac78x7A/zh-cn_image_0000002810527008.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=12683315C724B1CC71A735975A52D48D3785F695C4D7341D6A9B358963C1084F)|
|DST|2|r = d，result的4个通道都等于destination的4个通道，即结果等于目标。保持目标像素不变。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/HpiWcJJ6QNOQKxmus5lQvQ/zh-cn_image_0000002838486941.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9B53BD9076B5E2595F8036369676FAD01375EB13881CB486B58218B8D626372)|
|SRC_OVER|3|r = s + (1 - sa) * d，在目标像素上方绘制源像素，考虑源像素的透明度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/I9VdK78nSBWDmgY0ru_3lA/zh-cn_image_0000002810367014.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=242DE89F3DA58F69CABBB7045196435CC1E4A1E83DF769FD726D01E187452029)|
|DST_OVER|4|r = d + (1 - da) * s，在源像素上方绘制目标像素，考虑目标像素的透明度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/SH_RLMwSR5qjGg_hu4kY0w/zh-cn_image_0000002838526913.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=B06B9BA604555E4A1BD0E77F2B54E4EF1B9A297963A218F6AE98DA4DF0E11984)|
|SRC_IN|5|r = s * da，仅保留源像素与目标不透明部分的交集。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/KdezUwYmQWmo1pwRCNt16Q/zh-cn_image_0000002810527010.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=4266A17BAF75C569D78019554D872B90CF11F07F8765B7E56C06978323D32288)|
|DST_IN|6|r = d * sa，仅保留目标像素与源不透明部分的交集。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/e7LxCh8DSOayKWj10pWoXA/zh-cn_image_0000002838486943.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=906C11F2BD8E8F2D13A3833840B2966A3D5FF7D3BC8DC8E6B34A44F85246CA4F)|
|SRC_OUT|7|r = s * (1 - da)，保留源像素中不与目标重叠的部分。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/jEiUFXDCSeWVbdcZezSS0w/zh-cn_image_0000002810367016.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=72787B221D2EE79D3403575149BFB9465D31EBD317660F2881E428FA706A92E4)|
|DST_OUT|8|r = d * (1 - sa)，保留目标像素中不与源重叠的部分。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/iLrIGd-pS-OgDUqNtKiM1w/zh-cn_image_0000002838526915.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1968CC960A2AEBD3A64D097F9EBE8133A13E400248EEC3F847C279B079ECFC7)|
|SRC_ATOP|9|r = s * da + d * (1 - sa)，源像素覆盖在目标像素上，仅在目标不透明部分显示源像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/3jooo098SYa8xLoNWvGNhA/zh-cn_image_0000002810527012.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0B3A650ECE76AB4357DD0EE8011ACC48F7D6C77E2E99E773B0CA79C5E85E85E)|
|DST_ATOP|10|r = d * sa + s * (1 - da)，目标像素覆盖在源像素上，仅在源不透明部分显示目标像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/0WVXo_gdTyO8bY7NhPRIfg/zh-cn_image_0000002838486945.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E38200B23FD23BE8D0CE87899715B08ECAF235AE9B017CCF47EF692A66EE3C4)|
|XOR|11|r = s * (1 - da) + d * (1 - sa)，仅显示源像素和目标像素中不重叠的部分。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/xRN9pTlkRT2JBr6a-AGeRg/zh-cn_image_0000002810367018.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E32BD19C563910686C6CADB71E2112FA3D097CB2FAE0313B7982048EA5DDC58)|
|PLUS|12|r = min(s + d, 1)，源和目标像素的颜色值相加。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/5ccroyW7Quq6vndOe30whA/zh-cn_image_0000002838526917.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6C271176D40D3480A9FD7531F96DDB235875D76E46261424E7C5FD728D2E5D4)|
|MODULATE|13|r = s * d，源和目标像素的颜色值相乘。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/iMvVZF9MTqKmBvJgPCmwHg/zh-cn_image_0000002810527014.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=1843835FAE0E9DA07B0CDC7C35CC50E08F95EBA27CE3DE9BEC8C7556F63BBB1A)|
|SCREEN|14|滤色模式，r = s + d - s * d，反转源和目标像素的颜色值，相乘后再反转，结果通常更亮。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/_3-MWJ_-TCWUuX2N1hlXCA/zh-cn_image_0000002838486947.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=34464C8613DB594B45046FBE2A3E8C1E953AC65F6D9EE24E675527E80E79BDAD)|
|OVERLAY|15|叠加模式，根据目标像素的亮度，选择性地应用MULTIPLY或SCREEN模式，增强对比度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/uWColUr_QX2TrjIbqVmgUQ/zh-cn_image_0000002810367020.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=20AB572BEEA9D72BCB612D7CC3BD43D5A74C73283BC22C50F6E2D6C36CB2F09C)|
|DARKEN|16|变暗模式，rc = s + d - max(s * da, d * sa), ra = s + (1 - sa) * d，取源和目标像素中较暗的颜色值。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/psL81ibkQmu8k11FtePRqg/zh-cn_image_0000002838526919.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B357E6560A7F11D257641DEA5E04EFA5B18EC920FE346ECEF79382DE9AB58A9)|
|LIGHTEN|17|变亮模式，rc = s + d - min(s * da, d * sa), ra = s + (1 - sa) * d，取源和目标像素中较亮的颜色值。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/xGiEJcNxQE-wGOClsFh8FQ/zh-cn_image_0000002810527016.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE83BF4EB31424534D3EB4FF76B1ED189BB93AC2D93EBA6C454F7F4D2941E99F)|
|COLOR_DODGE|18|颜色减淡模式，通过减小对比度使目标像素变亮以反映源像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/jLk3LYayQVm3gx0BninypA/zh-cn_image_0000002838486949.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=77DAA5D78E5CEB173AC92A9D2B9487F96C38410B4C6340189806C17866A51AA2)|
|COLOR_BURN|19|颜色加深模式，通过增加对比度使目标像素变暗以反映源像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/eHUgpz2HSh2HrAUSDkkhwg/zh-cn_image_0000002810367022.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF62F81545CF927F8B7C793148FEB0EBD7EE6C03C1FDE12077D9D25B921CAEAD)|
|HARD_LIGHT|20|强光模式，根据源像素的亮度，选择性地应用MULTIPLY或SCREEN模式。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/v3PDmJHfRQ-NulHCOF01Pg/zh-cn_image_0000002838526921.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED3BD640691A17BBD1B98684AE978B418E1838AA68C0FC8373F312A0F0C3F3CE)|
|SOFT_LIGHT|21|柔光模式，根据源像素的亮度，柔和地变亮或变暗目标像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/LYkJu4pxQpmykejjlgwZkg/zh-cn_image_0000002810527018.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=A89DAAB303AE58FF3BC101558BFA162C995AD015909C5B2B88CC0D822E9CC096)|
|DIFFERENCE|22|差值模式，rc = s + d - 2 * (min(s * da, d * sa)), ra = s + (1 - sa) * d，计算源和目标像素颜色值的差异。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/i11g6sQTQO-8Hhk83eM3uw/zh-cn_image_0000002838486951.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED74622E4C9D931993C8E28AD8442AD0763A0A005B737D4C0EBD88527BD0D6AB)|
|EXCLUSION|23|排除模式，rc = s + d - 2 * (s * d), ra = s + (1 - sa) * d，类似于DIFFERENCE，但对比度较低。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/dL4-6cNNQ06gsazdaJAa3w/zh-cn_image_0000002810367024.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE4D0FD23247161E224C54FF0EA8508B251715A15EC870FD2E5F5AE858BD1D8A)|
|MULTIPLY|24|正片叠底，r = s * (1 - da) + d * (1 - sa) + s * d，源和目标像素的颜色值相乘，结果通常更暗。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/P8WcMEyzT_mBhckUwfvNxA/zh-cn_image_0000002838526923.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=67430F0456F859E89CBE2955E1D40CF825EBA73B2DB9319D4FEB3B8F52C1DDF4)|
|HUE|25|色相模式，使用源像素的色相，目标像素的饱和度和亮度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/AM-bFQMiQ8iJLVaMy4Bu4Q/zh-cn_image_0000002810527020.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=149161ABA4104A623AE5A459CF9431663CEBB53560AFA668FA385E1B22336260)|
|SATURATION|26|饱和度模式，使用源像素的饱和度，目标像素的色相和亮度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/VHOo6td7QlqTUN2wwk77jw/zh-cn_image_0000002838486953.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=878F1B28D942F447512551B822F9FBEFE9D30B77566AB4138E56A15253FC8EE9)|
|COLOR|27|颜色模式，使用源像素的色相和饱和度，目标像素的亮度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/megMKb5xQj2qDGnti3vYUw/zh-cn_image_0000002810367026.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=F41A1C1584CADBDA1E57890403D287868C2063084421C138B07B86D250ACE250)|
|LUMINOSITY|28|亮度模式，使用源像素的亮度，目标像素的色相和饱和度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/LzpSJ5h1QBCgydBqsYU1QQ/zh-cn_image_0000002838526925.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=93304E38B2DA9A3544832563EDBD4C63C0CD8E60F956FFF7CC7F2B04245B7A88)|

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
|DIFFERENCE|0|将指定区域裁剪（取差集）。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/bP4jETItSZOAtb4TajMZ6g/zh-cn_image_0000002810527022.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=4957C4F0BC4E28B6EF1EA839737D109D3DA8FB1252A5769E48095CE85212AEFA)|
|INTERSECT|1|将指定区域保留（取交集）。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/NhUDD9DiQWem-2zVKOcRyQ/zh-cn_image_0000002838486955.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=F849012472791C195FBDC7F26B59A379B78BC8C6E11EBB6407997209FFECFE81)|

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
> ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/vx7bALlLQQ2nvCnJsvsFJw/zh-cn_image_0000002810367028.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=C797F97AFEB748B7BF3B077501DAF2D3A3A7F2C0DA1C8CEBC86116F732754108)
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
|MITER_JOIN|0|转角类型为尖角，如果折线角度比较小，则尖角会很长，需要使用限制值（miter limit）进行限制。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/8gh4SvA9R8C0PqHw96OVUw/zh-cn_image_0000002838526927.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=270DCE677B071DCAB09CC994353DF590F2950C1C9E46CC03C92D3E8D777926D8)|
|ROUND_JOIN|1|转角类型为圆头。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/eXqxV_FhTReNmHpDE-DT5Q/zh-cn_image_0000002810527024.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=037C9718E0E64FEC3BD992ABBC5BD6C5C36A46FE67CFC1284799061477D1D58A)|
|BEVEL_JOIN|2|转角类型为平头。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/EfPha1hORx2sl8l-E4_KbQ/zh-cn_image_0000002838486957.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=92B87B2D46E53F74B36497E948570C699FC5D6DE3F8260853F71B488499789C8)|

## CapStyle^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

定义线帽样式的枚举，即画笔在绘制线段时，在线段头尾端点的样式。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|示意图|
|:---------|:-|:---------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FLAT_CAP|0|没有线帽样式，线条头尾端点处横切。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/AhwZbW9_Qp-ze2vfaolH1Q/zh-cn_image_0000002810367030.jpg?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=002B85ECCE331D820BE7D3116669F2689C93F1BDB96FDABF34044FD9AA4D86D3)|
|SQUARE_CAP|1|线帽的样式为方框，线条的头尾端点处多出一个方框，方框宽度和线段一样宽，高度是线段宽度的一半。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/2DUDs8-YRUet40P4ZvZhvg/zh-cn_image_0000002838526929.jpg?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=7502B0684A83F0436EE649A3CDE0E77082E1EBFA18B7864372DCA0C7B7210DAF)|
|ROUND_CAP|2|线帽的样式为圆弧，线条的头尾端点处多出一个半圆弧，半圆的直径与线段宽度一致。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/rOOGxlZOThSFfwVxmF91mA/zh-cn_image_0000002810527026.jpg?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=62FF7F1CFF8F2E1996433CDD6BAF710D7C74EF7C68D4810B962EC3A813226A7F)|

## BlurType^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

定义蒙版滤镜模糊中操作类型的枚举。蒙版用于定义图像的可绘制区域，滤镜用于应用模糊等视觉效果。该枚举控制模糊效果如何应用到蒙版定义的区域内。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|示意图|
|:-----|:-|:------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|NORMAL|0|全面模糊，外圈边缘和内部实体一起模糊。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/6Tqcj6DdQKCw9aileN7VEQ/zh-cn_image_0000002838486959.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3D70384D8C172ABD04A7B752A059609C3C3299F3C4F882BDEC1B03B9A72BA5D)|
|SOLID|1|内部实体不变，只模糊外圈边缘部分。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/ds0ImWQVS26s60bN8MTUJQ/zh-cn_image_0000002810367032.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC5BFF4B5589EAD9EF0A1F5BF9ADFAD0963AF0B50D32137F87D7584464E221F1)|
|OUTER|2|只有外圈边缘模糊，内部实体完全透明。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/TQWlZ5UdRyKaQaQlOITD4A/zh-cn_image_0000002838526931.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAECCE45B91F2FD14640B8835A5F96D1F079E0BD042CAD36DEB6B2F3A0DDC2F7)|
|INNER|3|只有内部实体模糊，外圈边缘清晰。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/L7lf3pv8Qi2Sf5wTIHa42Q/zh-cn_image_0000002810527028.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=F864BEBE583F6FB55874051CF0116ECDABC39CC1FB64EAA9ACC86F05FA29F929)|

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
|DIFFERENCE|0|两个区域的相减操作，从第一个区域中减去第二个区域。适用于需要裁剪掉特定区域的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/LZwNQK2IRi2jsOmEn_5xWg/zh-cn_image_0000002838486961.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=9310940C9E5700AEF0BB7BB12F2F9E7CB2BEA9680BFE823EC666FDE391E9B884)|
|INTERSECT|1|两个区域的相交操作，保留两个区域重叠的部分。适用于需要获取公共区域的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/p4mDNCB5StW9f6Z_a1ArPQ/zh-cn_image_0000002810367034.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=36C1D2C043670CD67209ADD810418D092DFDD8348D4F5D453C44122DBCB2C188)|
|UNION|2|两个区域的联合操作，合并两个区域的所有部分。适用于需要合并区域的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/e4qSyrEoSwONDmQ13wo01Q/zh-cn_image_0000002838526933.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=48B7110D764B34E7DA23D7849328BEFFDFCE1127861D8E7ABF478A633A1BACB2)|
|XOR|3|两个区域的异或操作，保留两个区域不重叠的部分。适用于需要获取非重叠区域的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/2HZGgcTBRFye-9AZ_eaX5w/zh-cn_image_0000002810527030.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DD7EE18F225A40122919DBCF0E229445AFF929C1A3051957F90870F22660A5E)|
|REVERSE_DIFFERENCE|4|两个区域的反向相减操作，从第二个区域中减去第一个区域。适用于需要反向裁剪的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/RDdglROERgyLBJ2oJtmPVA/zh-cn_image_0000002838486963.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DD7B057E210FAF2F9CE2CD4537F38FA56B9EDF3C00C7D8EC8EEB01885AE9526)|
|REPLACE|5|两个区域替换操作，用第二个区域完全替换第一个区域。适用于需要完全覆盖的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/Nl4AGLelQRae2cp1McpN7w/zh-cn_image_0000002810367036.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=302D4ACC0DC559BC5E95523F79B3DB6CC14A14C751A34F749715FAB3711159D3)|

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
|TRIANGLES_VERTEXMODE|0|顶点按顺序每三个一组，分别构成独立的三角形。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/yUft69EFQPSTF8pxnl0iXw/zh-cn_image_0000002838526935.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=54E85DB01579C0EB1549C12D7033868EC9E64757A1E54F797ACEE3F330B19B8F)|
|TRIANGLESSTRIP_VERTEXMODE|1|连续的三角形共享一条边，对于连续表面效率高。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/Ecm2-p8fTCGp71mnfBNosw/zh-cn_image_0000002810527032.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=06183D42B36AB09889F18FAFD67DB75F6930B7675CDE262470CFB1CADFB972B2)|
|TRIANGLESFAN_VERTEXMODE|2|所有三角形共享一个顶点。适用于绘制圆形/扇形的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/MoVqvHN1TPuMmS4P8hKmdQ/zh-cn_image_0000002838486965.png?HW-CC-KV=V1&HW-CC-Date=20261217T121155Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE8BB83DA1B88C8F45018BD165C0014442820DBD2ACAB3A96BC967CA460C2818)|

