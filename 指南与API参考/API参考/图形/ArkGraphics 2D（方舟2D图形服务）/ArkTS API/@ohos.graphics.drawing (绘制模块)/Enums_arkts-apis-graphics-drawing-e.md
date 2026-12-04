# Enums

> phone | 2in1 | tablet | tv | wearable

> 说明
>
> * 本模块首批接口从API version 11开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
>
> * 本模块使用屏幕物理像素单位px。
>
> * 本模块为单线程模型策略，需要调用方自行管理线程安全和上下文状态的切换。

## BlendMode

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

混合模式枚举。混合模式会将两种颜色（源色、目标色）以特定的方式混合生成一种新的颜色，通常用于叠加、滤镜和遮罩等图形操作场景。混合操作会分别作用于红、绿、蓝三个颜色通道，采用相同的混合逻辑，而透明度（Alpha通道）则根据各模式的定义另行处理。

为简洁起见，我们使用以下缩写：

s : source 源的缩写；d : destination 目标的缩写；sa : source alpha 源透明度的缩写；da : destination alpha 目标透明度的缩写。

计算结果用如下缩写表示：

r : 如果4个通道（透明度、红、绿、蓝）的计算方式相同，用r表示。 ra : 如果只操作透明度通道，用ra表示。 rc : 如果操作3个颜色通道，用rc表示。

以黄色矩形为源图像，蓝色圆形为目标图像，各混合模式枚举生成的效果示意图请参考下表。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|示意图|
|:----------|:-|:---------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|CLEAR|0|清除模式，r = 0，设置为全透明。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/renKBPM3SpmqEv4-IyC0lg/zh-cn_image_0000002797994594.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=39B398CAD93F4A1345A675BA8166D7B80578BCA7BBE56AD98D4E7C55E1174CBF)|
|SRC|1|r = s，result的4个通道都等于source的4个通道，即结果等于源。使用源像素替换目标像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/ZcmCHckUROGPxXWuH5oYSw/zh-cn_image_0000002826634461.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8CD5831F7A0275E7002DB1A28E8CC11CC680B1EB73C1CE2D48EFC7B39E70EAB)|
|DST|2|r = d，result的4个通道都等于destination的4个通道，即结果等于目标。保持目标像素不变。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/se0w-zb6REyg6-sv19EoDw/zh-cn_image_0000002826514523.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC8114379EC955236368E3568853D70333A93FFC0471ED7139F6F9BE1639BAA2)|
|SRC_OVER|3|r = s + (1 - sa) * d，在目标像素上方绘制源像素，考虑源像素的透明度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/SeHK3xRkRWuaNC9kPHVvEw/zh-cn_image_0000002798154528.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=E56F9CF04E9194F5635177D73249A2DB06F7E18560D704BCE78BA40FCCCB0CDC)|
|DST_OVER|4|r = d + (1 - da) * s，在源像素上方绘制目标像素，考虑目标像素的透明度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/vFB3SLrlRe6V-GiWLMyuMQ/zh-cn_image_0000002797994596.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=1996ADFDAB5124F65548A710D47EA58F8A02D55E63B9D8D9C553C23C45BF6223)|
|SRC_IN|5|r = s * da，仅保留源像素与目标不透明部分的交集。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/udDDJph7ShyrV1l4nmo9vw/zh-cn_image_0000002826634465.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5F451A8EA59AC91889C9E833DC638E8946C5F49DB47EEFA6F6888F31433DF20)|
|DST_IN|6|r = d * sa，仅保留目标像素与源不透明部分的交集。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/Wg8C-_7UQeyUWobNLa3quw/zh-cn_image_0000002826514525.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE3D11CA2B876E4EFF37025A29EAC3D9840BBCE976C2A7D04B69E943592D795C)|
|SRC_OUT|7|r = s * (1 - da)，保留源像素中不与目标重叠的部分。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/hLYAJdfUSmqa9IzoXgcJAg/zh-cn_image_0000002798154530.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA155433BD03E2DF75F933209E12B31A2D02A58DA0DFD2C37462F0D361FF8C30)|
|DST_OUT|8|r = d * (1 - sa)，保留目标像素中不与源重叠的部分。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/2PJqvzXiRcygA_ePIymHhg/zh-cn_image_0000002797994598.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=B35CC44A93ED0847BC91B89DD1C7CF129A1E283BD2CD89693DE16C15F5DF4F3A)|
|SRC_ATOP|9|r = s * da + d * (1 - sa)，源像素覆盖在目标像素上，仅在目标不透明部分显示源像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/-O08IxKDQ3KjIb8B_8B6Ag/zh-cn_image_0000002826634467.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=65E68AD660B31A408F07D279DDB0DFC7A80C56208EABFB07040DBF1F9EF37104)|
|DST_ATOP|10|r = d * sa + s * (1 - da)，目标像素覆盖在源像素上，仅在源不透明部分显示目标像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/uR7P4417T5uSETVxTfIknw/zh-cn_image_0000002826514527.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D63E1CD810779CBE9903457625E207FF4F8924F3CF781400FDA1DCA8B2D3710)|
|XOR|11|r = s * (1 - da) + d * (1 - sa)，仅显示源像素和目标像素中不重叠的部分。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/zTq26S5fSrmoSMXeLePE6Q/zh-cn_image_0000002798154532.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2D085B5F5E9919DF56A88D2F038E470AF1AF143EFA845E7CAA9C34C21DA497D)|
|PLUS|12|r = min(s + d, 1)，源和目标像素的颜色值相加。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/W_HFCptsT_OXXyp4mhzuZw/zh-cn_image_0000002797994600.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=F89563D09044DD8689CED9FB3B3B56DA10FAF079E9270698AA4CEE2BEC5D634A)|
|MODULATE|13|r = s * d，源和目标像素的颜色值相乘。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/OEg1QTfET6y5NEFc4G74yA/zh-cn_image_0000002826634469.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=F67D93CD63120930CC4CE4D260E6D90E5DB4520516FDA97A37C320AA308A1D53)|
|SCREEN|14|滤色模式，r = s + d - s * d，反转源和目标像素的颜色值，相乘后再反转，结果通常更亮。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/zjBwWsDBScOUJ8ZDKZHXcg/zh-cn_image_0000002826514529.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=94A49411E3DB9241D97B64956D69E15DF08F1BFD8018F34214B97C86F5C56AB1)|
|OVERLAY|15|叠加模式，根据目标像素的亮度，选择性地应用MULTIPLY或SCREEN模式，增强对比度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/DPZYdlXxQzCME8bTz0s8Dw/zh-cn_image_0000002798154534.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=C57BD85C9BE69D8FDAE4A9CFB9D64260CEA91941C2EC5AD0BB562FF067D22AE2)|
|DARKEN|16|变暗模式，rc = s + d - max(s * da, d * sa), ra = s + (1 - sa) * d，取源和目标像素中较暗的颜色值。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/9IfHDysIR0SJ75_OopO-Ww/zh-cn_image_0000002797994602.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C81CB594FF1AF21178F574DD6241E7B5D9FE4807FEB5A1404F3247A26A88E8C)|
|LIGHTEN|17|变亮模式，rc = s + d - min(s * da, d * sa), ra = s + (1 - sa) * d，取源和目标像素中较亮的颜色值。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/Sy6hzkMRRjm5yr1_WhJlvQ/zh-cn_image_0000002826634471.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=01DCAB9EA02E727E5EE15C751102F5A79B30231BEB1A6273A073C9F48C7BACCA)|
|COLOR_DODGE|18|颜色减淡模式，通过减小对比度使目标像素变亮以反映源像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/r3MJAhlaSx2LMGEqehmEtg/zh-cn_image_0000002826514531.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F6989B85392AFA547653F1DA59CCB0189B24954C667562FC44D160146F20949)|
|COLOR_BURN|19|颜色加深模式，通过增加对比度使目标像素变暗以反映源像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/JrDJ_c94QomOf7J6lmycHA/zh-cn_image_0000002798154536.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2E047A3DACFF30BEFF71C2B4980E6DE3AEC737FE57C9A2D926F1DE517272F8E)|
|HARD_LIGHT|20|强光模式，根据源像素的亮度，选择性地应用MULTIPLY或SCREEN模式。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/6uDzar5RQ1aS8lyPoeGZqw/zh-cn_image_0000002797994604.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD3051BD7F64246802722511893CCECDAE83DBB0F8E2AB3FCB99550B9A23E24E)|
|SOFT_LIGHT|21|柔光模式，根据源像素的亮度，柔和地变亮或变暗目标像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/YgIGKZYyQ8-Y-TLyNtFAuA/zh-cn_image_0000002826634473.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=E001BDD9AD89EE3120D1C5518775881AA8260C67234F2DCD3D798A751DF81228)|
|DIFFERENCE|22|差值模式，rc = s + d - 2 * (min(s * da, d * sa)), ra = s + (1 - sa) * d，计算源和目标像素颜色值的差异。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/YTS5RqtBR1C1vUimC6b7UQ/zh-cn_image_0000002826514533.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=D444DE21AA7B7396AB9BAC7778AF4D6EB2CAEAF742969EA8887C422863F66B62)|
|EXCLUSION|23|排除模式，rc = s + d - 2 * (s * d), ra = s + (1 - sa) * d，类似于DIFFERENCE，但对比度较低。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/BoTKjR82S7aEwycVQqqQgw/zh-cn_image_0000002798154538.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A34316CA19224E67B77EEAB58C77248A45BB4BFAA2BFD4A30045DE7CA1E5637)|
|MULTIPLY|24|正片叠底，r = s * (1 - da) + d * (1 - sa) + s * d，源和目标像素的颜色值相乘，结果通常更暗。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/BWGtY9KEQiOU5V8QimImew/zh-cn_image_0000002797994606.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8B9A7C363AE237733CE3AD80BCB38F429ACD84A78BCDC1CB5223CA0EE19BE78)|
|HUE|25|色相模式，使用源像素的色相，目标像素的饱和度和亮度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/XtNcmYwGRBuHraBX0D5xBA/zh-cn_image_0000002826634475.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=8940B7F5A8A648F2ACBCB180C57678E40B64F4C969C368B6ADEC4327BA1D44A3)|
|SATURATION|26|饱和度模式，使用源像素的饱和度，目标像素的色相和亮度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/FUSHpIHFQzagzkxaEo2CgQ/zh-cn_image_0000002826514535.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DAAAF9BB577E91E02BC406161AFEF5B49088FAF15136248A27E70F237CF3464)|
|COLOR|27|颜色模式，使用源像素的色相和饱和度，目标像素的亮度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/2LjLPaJrQru5ZehnHWRpKQ/zh-cn_image_0000002798154540.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E8AC9B92354D5FEDA60D92FEB11D0D4063A597ED6A15766487300196E57F05C)|
|LUMINOSITY|28|亮度模式，使用源像素的亮度，目标像素的色相和饱和度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/VBn9AeQKSeCTPzxT3CkO-A/zh-cn_image_0000002797994608.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AF78D47DF820A543F04DAF171F65D8CE7F6742653832E96C497C4A64C1D348A)|

## PathMeasureMatrixFlags^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

路径测量中的矩阵信息维度枚举，常用于控制物体沿路径移动的动画场景。位置矩阵包含路径上某点的坐标平移信息；切线矩阵包含路径上某点切线方向的旋转变换信息；位置和切线矩阵同时包含位置和切线信息，提供完整的路径几何信息。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:------------------------------|:-|:--------------|
|GET_POSITION_MATRIX|0|获取位置信息对应的矩阵。|
|GET_TANGENT_MATRIX|1|获取切线信息对应的矩阵。|
|GET_POSITION_AND_TANGENT_MATRIX|2|获取位置和切线信息对应的矩阵。|

## SrcRectConstraint^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

源矩形区域约束类型枚举，用于在画布绘制图像时指定是否将采样范围（图像像素读取范围）限制在源矩形区域内。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:-----|:-|:--------------------|
|STRICT|0|严格限制采样范围在源矩形区域内，速度较慢。|
|FAST|1|允许采样范围超出源矩形范围，速度较快。|

## ShadowFlag^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

控制阴影绘制行为的枚举。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:-------------------|:-|:--------------------------------------|
|NONE|0|不使用任何阴影处理选项。|
|TRANSPARENT_OCCLUDER|1|遮挡物是半透明的。|
|GEOMETRIC_ONLY|2|仅使用几何阴影效果。|
|ALL|3|使用所有可用的阴影处理选项，以生成组合阴影效果，包括半透明遮挡和几何阴影效果。|

## PathOp^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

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

> phone 18+ | 2in1 18+ | tablet 18+ | tv 19+ | wearable 18+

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

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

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

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

画布裁剪方式的枚举。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|示意图|
|:---------|:-|:------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|DIFFERENCE|0|将指定区域裁剪（取差集）。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/ROmKpcV4QiSSqIuleU4y0Q/zh-cn_image_0000002826634477.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=43FEE5DB110334BCDEAFF4351DF1529A3467B4E30DAA9E8DFE8D45073A3B6DD1)|
|INTERSECT|1|将指定区域保留（取交集）。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/SA63FawyTSKo6nCjmaAtdw/zh-cn_image_0000002826514537.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=64F33D3BD20A20B2350E845724D9D457C2AE02335E76E39DD305E6583DFE3F84)|

> 说明
>
> 示意图展示了以INTERSECT方式裁剪一个矩形后，使用不同枚举值继续裁剪一个圆形的结果，绿色区域为最终的裁剪区域。

## FilterMode^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

过滤模式枚举。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:------------------|:-|:------------------------|
|FILTER_MODE_NEAREST|0|邻近过滤模式，使用最近的像素点进行采样。|
|FILTER_MODE_LINEAR|1|线性过滤模式，使用周围像素点的加权平均值进行采样。|

## PathDirection^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

添加闭合轮廓方向的枚举。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:----------------|:-|:-----------|
|CLOCKWISE|0|顺时针方向添加闭合轮廓。|
|COUNTER_CLOCKWISE|1|逆时针方向添加闭合轮廓。|

## PathFillType^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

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
> ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/DvD5ue5XR4a-kZZaqDTx0g/zh-cn_image_0000002798154542.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=66AE6A8473A2CEC93FB96875B303C2407287FF8AB43E70D97D705222B5317E1A)
>
> 如图所示圆环为路径，箭头指示路径的方向，p为区域内任意一点，蓝色线条为点p出发的射线，黑色箭头所指为对应填充规则下使用蓝色填充路径的结果。WINDING填充规则下，射线与路径的交点计数为2，不为0，点p被涂色；EVEN_ODD填充规则下，射线与路径的相交次数为2，是偶数，点p不被涂色。

## PointMode^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

绘制点数组的方式的枚举。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:------|:-|:------------|
|POINTS|0|分别绘制每个点。|
|LINES|1|将每对点绘制为线段。|
|POLYGON|2|将点阵列绘制为开放多边形。|

## FontEdging^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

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

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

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

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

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

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

定义填充网格的矩形类型的枚举，用于在图像分割绘制时指定各个矩形区域的填充方式。仅在[Lattice](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-graphics-drawing-lattice)中使用。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:----------|:-|:--------------------------------------------------------------------------------------------------------------------------------------|
|DEFAULT|0|将图像绘制到矩形网格中。|
|TRANSPARENT|1|将矩形网格设置为透明的。|
|FIXEDCOLOR|2|将[Lattice](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-graphics-drawing-lattice)中fColors数组的颜色绘制到矩形网格中。|

## PathDashStyle^18+^

> phone 18+ | 2in1 18+ | tablet 18+ | tv 19+ | wearable 18+

路径效果的绘制样式枚举。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:--------|:-|:--------------------------------|
|TRANSLATE|0|不会随着路径旋转，只会平移。|
|ROTATE|1|随着路径的旋转而旋转。|
|MORPH|2|随着路径的旋转而旋转，并在转折处进行拉伸或压缩等操作以增加平滑度。|

## TileMode^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

着色器效果平铺模式的枚举。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:-----|:-|:----------------------------------|
|CLAMP|0|如果着色器效果超出其原始边界，剩余区域使用着色器的边缘颜色填充。|
|REPEAT|1|在水平和垂直方向上重复着色器效果。|
|MIRROR|2|在水平和垂直方向上重复着色器效果，交替镜像图像，以便相邻图像始终接合。|
|DECAL|3|仅在其原始边界内渲染着色器效果。|

## JoinStyle^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

定义线条转角样式的枚举，即画笔在绘制折线段时，在折线转角处的样式。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|示意图|
|:---------|:-|:-------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|MITER_JOIN|0|转角类型为尖角，如果折线角度比较小，则尖角会很长，需要使用限制值（miter limit）进行限制。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/R1E2YPX7SqS7wNaFiHv07g/zh-cn_image_0000002797994610.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDD7324C3160D2B7C486CA635F7D7B94940F0EBB3721A9DACB170B24F222B104)|
|ROUND_JOIN|1|转角类型为圆头。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/eFceBBygRYeMjpRmsy3SOw/zh-cn_image_0000002826634479.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=62A972910420CD80E0D93C2C3B348D93178762C1C7F71973BE79AAE72C657DC8)|
|BEVEL_JOIN|2|转角类型为平头。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/rVthlgTAS8yk1yieyx-WEA/zh-cn_image_0000002826514539.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=5179A44930E7F0FD1AF464AF0682E7F161CFE19F1C478651D4F43AB17300F6F7)|

## CapStyle^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

定义线帽样式的枚举，即画笔在绘制线段时，在线段头尾端点的样式。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|示意图|
|:---------|:-|:---------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FLAT_CAP|0|没有线帽样式，线条头尾端点处横切。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/PNhoxVFXS1SdaUwOSr0Zzw/zh-cn_image_0000002798154544.jpg?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=E351F17B704C73DC5E2DF0032DACD320FCA99616E8BF58A03FA74D9B19BC7DF9)|
|SQUARE_CAP|1|线帽的样式为方框，线条的头尾端点处多出一个方框，方框宽度和线段一样宽，高度是线段宽度的一半。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/doJFQEfgRJWNjMFWwgWF2w/zh-cn_image_0000002797994612.jpg?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=37880F9D88FB922610AE878B8A344AAD6D475B393ED74E6536A844A66E8D07E0)|
|ROUND_CAP|2|线帽的样式为圆弧，线条的头尾端点处多出一个半圆弧，半圆的直径与线段宽度一致。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/qgCW66c8Q4ychPydrxbHyQ/zh-cn_image_0000002826634481.jpg?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0232BCA2DA723EBB28801ED738A95F76039F846AB916EC6A5FC797B0C9A169D)|

## BlurType^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

定义蒙版滤镜模糊中操作类型的枚举。蒙版用于定义图像的可绘制区域，滤镜用于应用模糊等视觉效果。该枚举控制模糊效果如何应用到蒙版定义的区域内。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|示意图|
|:-----|:-|:------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|NORMAL|0|全面模糊，外圈边缘和内部实体一起模糊。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/OxfyWzBpTVm4G1Cj3oW6FQ/zh-cn_image_0000002826514541.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=EEC7F41E70AFEDDAFBDB68EFA149FC723616EC04C1511E69082A7D5FDB040DE6)|
|SOLID|1|内部实体不变，只模糊外圈边缘部分。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/KJgLOXd1Si-cAjoNjuJ5Bw/zh-cn_image_0000002798154546.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=97BD21CF64C5ED62372C993BC424E797B494370AB65F2D84151CABB908743200)|
|OUTER|2|只有外圈边缘模糊，内部实体完全透明。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/ZwxfaJ6HTUuQpQUVZruMjQ/zh-cn_image_0000002797994614.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=10BD6D2E8F68D5D62A9F0E3EBD56960E294E653823D7A1213E11C41670B73185)|
|INNER|3|只有内部实体模糊，外圈边缘清晰。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/aQdoryq2Tj2XkeqTQ9q0OA/zh-cn_image_0000002826634483.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=68BD80DDF4F0FE0F2F5E58AF4983D4C9EC928F19B899B0530773D5AD7555F50F)|

## ScaleToFit^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

源矩形到目标矩形的缩放方式枚举。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:------------------|:-|:-----------------------------|
|FILL_SCALE_TO_FIT|0|将源矩形缩放以填充满整个目标矩形，可能会改变源矩形的长宽比。|
|START_SCALE_TO_FIT|1|保持源矩形的长宽比进行缩放，并对齐到目标矩形的左上方。|
|CENTER_SCALE_TO_FIT|2|保持源矩形的长宽比进行缩放，并居中对齐到目标矩形。|
|END_SCALE_TO_FIT|3|保持源矩形的长宽比进行缩放，并对齐到目标矩形的右下方。|

## RegionOp^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

两个区域合并时的操作的枚举。常用于图形编辑、裁剪区域计算等需要组合多个区域的场景。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|示意图|
|:-----------------|:-|:----------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|DIFFERENCE|0|两个区域的相减操作，从第一个区域中减去第二个区域。适用于需要裁剪掉特定区域的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/tVZaPMAtRj2oGcPJHy4e5Q/zh-cn_image_0000002826514543.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=93BC2DA8C8380338257D121183A51D715C1A0E92529B9AA3B715A939FFE6A4EF)|
|INTERSECT|1|两个区域的相交操作，保留两个区域重叠的部分。适用于需要获取公共区域的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/PkLPmWEVQNu03yaS4ZWe5w/zh-cn_image_0000002798154548.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BA84251B7EA4014734C17A2D8E89B006B7240B22DD3019BC02EF826264A53E9)|
|UNION|2|两个区域的联合操作，合并两个区域的所有部分。适用于需要合并区域的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/n6kdec0jRWOVuHBHt1z2jg/zh-cn_image_0000002797994616.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=F96B38FAAF071C65BCE1A6EA3C4862015F1F77163273170B26B4EBF85FDB39C7)|
|XOR|3|两个区域的异或操作，保留两个区域不重叠的部分。适用于需要获取非重叠区域的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/24N3jfNyTgWuGH5sQja0Bg/zh-cn_image_0000002826634485.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=74444DB6447E37AAEAD38F62235678B44C9426BD5F24B1E7A5B66BD1A1D327C2)|
|REVERSE_DIFFERENCE|4|两个区域的反向相减操作，从第二个区域中减去第一个区域。适用于需要反向裁剪的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/H0H3DRkMQySFlCID4iT3CQ/zh-cn_image_0000002826514545.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=45C5CEF21290C629012FBBD59616C3951CF9FEE96EA42A0337FE32BE1A702176)|
|REPLACE|5|两个区域替换操作，用第二个区域完全替换第一个区域。适用于需要完全覆盖的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/4YIZqNI9SpCg8F8IK685VQ/zh-cn_image_0000002798154550.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=D89262C051FAA05AA745B8009DB2F27DD276EFD9649F756F855763749EEAFBEC)|

> 说明
>
> 示意图展示了一个以红色区域为基础，使用不同枚举值与另一个蓝色区域合并后获得的结果，其中绿色区域为最终得到的区域。

## CornerPos^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

圆角位置枚举。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|
|:---------------|:-|:-------|
|TOP_LEFT_POS|0|左上角圆角位置。|
|TOP_RIGHT_POS|1|右上角圆角位置。|
|BOTTOM_RIGHT_POS|2|右下角圆角位置。|
|BOTTOM_LEFT_POS|3|左下角圆角位置。|

## VertexMode^23+^

> phone 23+ | 2in1 23+ | tablet 23+ | tv 23+ | wearable 23+

顶点绘制的连接方式枚举。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|示意图|
|:------------------------|:-|:-------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|TRIANGLES_VERTEXMODE|0|顶点按顺序每三个一组，分别构成独立的三角形。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/7IFlfMkYRmG0_4oPqPKMgg/zh-cn_image_0000002797994618.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD2890B268DC5CC6B7163B3F0C8E76C33187B81AA27BA90DFC5851C717D64986)|
|TRIANGLESSTRIP_VERTEXMODE|1|连续的三角形共享一条边，对于连续表面效率高。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/eB9VGGBPSn6xR_yzvjbkBg/zh-cn_image_0000002826634487.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=934E54139C3294FFEC8AB4BDBDED41B7F29456E450C99E2B6D3425338C83855C)|
|TRIANGLESFAN_VERTEXMODE|2|所有三角形共享一个顶点。适用于绘制圆形/扇形的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/F_D26YMaSAae8nB6eNvQTA/zh-cn_image_0000002826514549.png?HW-CC-KV=V1&HW-CC-Date=20261130T072748Z&HW-CC-Expire=31536000000&HW-CC-Sign=64A0A0118417047E8D652D3191D000F390BBB0F2A639C1B4553C9FE0992BB62B)|

