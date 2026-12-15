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
|CLEAR|0|清除模式，r = 0，设置为全透明。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/2HbmBccFTH6oM4nfX66IWQ/zh-cn_image_0000002805988554.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=A92D6A1FAE7F2161A71E87DC0BAC469294E7D872B40A0C41EEB8CF2B84A2B917)|
|SRC|1|r = s，result的4个通道都等于source的4个通道，即结果等于源。使用源像素替换目标像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/7Ctjnc5dSpSEDXqpOJV0QA/zh-cn_image_0000002834468247.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF49397C56BD8428175C6E19B3A6D24A372227B7DCDCE4BD7C8BBDA34EB9F8D8)|
|DST|2|r = d，result的4个通道都等于destination的4个通道，即结果等于目标。保持目标像素不变。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/yx6eX7wnTWO4_gzM91Hkqg/zh-cn_image_0000002806148490.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C1834A6B9016A108692B80FD10CED7E796A80ED6984F691C6128BD6CFAC25C7)|
|SRC_OVER|3|r = s + (1 - sa) * d，在目标像素上方绘制源像素，考虑源像素的透明度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/i5GrZRGVTyyqDxeURj-raw/zh-cn_image_0000002834388251.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=0592FC20FA52A175940FA0B816720CDFD20BB77D82D07A9BC29BBA885D61F158)|
|DST_OVER|4|r = d + (1 - da) * s，在源像素上方绘制目标像素，考虑目标像素的透明度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/G4Em_VsuTxGydZm2v3gkBw/zh-cn_image_0000002805988556.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5F32BDCF6D514AEFFE365CE0A9BF0B586D9A0DC3A180FE33DDB33A34A7E340B)|
|SRC_IN|5|r = s * da，仅保留源像素与目标不透明部分的交集。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/JC4jAdThRDGKivoyURBJzA/zh-cn_image_0000002834468249.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D836C0C6A012518113673F1DEDDE86942D09A753BC6FC27E7D6ED466B4AAB7F)|
|DST_IN|6|r = d * sa，仅保留目标像素与源不透明部分的交集。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/LFVw9qDITyWyL8M5tEgDog/zh-cn_image_0000002806148492.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8DBC916443A35ACF0696A03CF69A4646DEC73E5A40CC425C446EB438A408452)|
|SRC_OUT|7|r = s * (1 - da)，保留源像素中不与目标重叠的部分。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/1iRY3tGfTuaq_yh5Hbvq_A/zh-cn_image_0000002834388253.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=806DD1B29168427F27CE752FFD7A76295681537D75FA77295D3F56624955B6CB)|
|DST_OUT|8|r = d * (1 - sa)，保留目标像素中不与源重叠的部分。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/fJmMPpm3SJmetDrTn2NTsA/zh-cn_image_0000002805988558.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F1180D01B35C43CFE9B8393511AD18FBF41B1BEC051BEC6C707F5A1ED11A0F7)|
|SRC_ATOP|9|r = s * da + d * (1 - sa)，源像素覆盖在目标像素上，仅在目标不透明部分显示源像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/MKlidP3pSxm_CeJmfQDWRw/zh-cn_image_0000002834468251.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B87949EFC99068D66EEABD800E29CA29E06B2364D65542ABFC965E0C2CAE5A3)|
|DST_ATOP|10|r = d * sa + s * (1 - da)，目标像素覆盖在源像素上，仅在源不透明部分显示目标像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/Y6tKxvNCTOCu2yHe64HVTA/zh-cn_image_0000002806148494.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE7E7B49FD1499D46FF88464D0843AE396E009EB2C3951A18524BF214F79B488)|
|XOR|11|r = s * (1 - da) + d * (1 - sa)，仅显示源像素和目标像素中不重叠的部分。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/Cey35i80Qzq5ZjQ52yNsDQ/zh-cn_image_0000002834388255.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=735DFF517335475374C3E55E42501532AF8436FB61FC3CF81E4756620F7C4A17)|
|PLUS|12|r = min(s + d, 1)，源和目标像素的颜色值相加。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/D_ikVP0uQriJDoZ-47UbUA/zh-cn_image_0000002805988560.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFF4647E91E150AF2C2ACA234A3679B229D9DD7F7D753733F0CF622067FF637F)|
|MODULATE|13|r = s * d，源和目标像素的颜色值相乘。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/dFdEkzZwRx-yvWHfUVIoJQ/zh-cn_image_0000002834468253.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=927B735B294E605938B8FD3EDECD4486F9FC2680FA65EC6A3A8C95C81BAD9F8D)|
|SCREEN|14|滤色模式，r = s + d - s * d，反转源和目标像素的颜色值，相乘后再反转，结果通常更亮。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/YLxFf-a1QwuTmNdSiOUa0Q/zh-cn_image_0000002806148496.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C431182069FB64DD75BA7681F2FDBBAD0E92EA4A7FC3602AFDB2138B3711ACD)|
|OVERLAY|15|叠加模式，根据目标像素的亮度，选择性地应用MULTIPLY或SCREEN模式，增强对比度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/wIwN9t5-T7WqudmnNUDj_g/zh-cn_image_0000002834388257.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CF1DA43F413C7CB725B6353CF20F7F01353F9940065E07EA44E851017698BD7)|
|DARKEN|16|变暗模式，rc = s + d - max(s * da, d * sa), ra = s + (1 - sa) * d，取源和目标像素中较暗的颜色值。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/BAx5OO__QlyHn-_M0AKbpA/zh-cn_image_0000002805988562.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=FEF6B03F0C973D079D38D8D52A3C2D9930C2DBBC1EE1E6488EFF5B121E49F1A7)|
|LIGHTEN|17|变亮模式，rc = s + d - min(s * da, d * sa), ra = s + (1 - sa) * d，取源和目标像素中较亮的颜色值。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/euPZWYLuSFaN1dDutEoXwQ/zh-cn_image_0000002834468255.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B8E73433EF8159E6B6B9ADDE358643229B3C05F8836CCE09A75FA8B681EFF30)|
|COLOR_DODGE|18|颜色减淡模式，通过减小对比度使目标像素变亮以反映源像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/gHWR8FJNS5qjs-K8PKox4A/zh-cn_image_0000002806148498.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9E73E061B80A9134DDFEC0A3D2CE5EDFBE0BD8F30AC295B187C9F4FE9262900)|
|COLOR_BURN|19|颜色加深模式，通过增加对比度使目标像素变暗以反映源像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/CCYGNcGjTpW_AbktGD0_hg/zh-cn_image_0000002834388259.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC9C6F63DE0F803308D7A3CEBF9E6051506ED33CC8AC1155B801CBBC18B037EE)|
|HARD_LIGHT|20|强光模式，根据源像素的亮度，选择性地应用MULTIPLY或SCREEN模式。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/eDwM7YGJTOeLUCUH9Ev8oA/zh-cn_image_0000002805988564.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=897A07B41BCC0697D4B86EBA91F350B96A94F1AD607AB21AF7F7A44CBEF8D6C3)|
|SOFT_LIGHT|21|柔光模式，根据源像素的亮度，柔和地变亮或变暗目标像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/3IkWMQLlTwuDUq2aNxNZJA/zh-cn_image_0000002834468257.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=80F2D35024A6CD1C6449A10A77A774D0C8564EA2CB1F0283C2659F61C2BEFC6C)|
|DIFFERENCE|22|差值模式，rc = s + d - 2 * (min(s * da, d * sa)), ra = s + (1 - sa) * d，计算源和目标像素颜色值的差异。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/ZXgUdOJCRvWANliIvsJ_Zw/zh-cn_image_0000002806148500.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A3098F5A10B5964989F3930F6E94D1E208B726C04F8EB55DEF604A3FD8D8125)|
|EXCLUSION|23|排除模式，rc = s + d - 2 * (s * d), ra = s + (1 - sa) * d，类似于DIFFERENCE，但对比度较低。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/75ToNMzEQDaEUZyB-KUkUg/zh-cn_image_0000002834388261.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4E2C254DDF732FF2024AB72B366E975A6A4235FBDA4F30462DEC39A662AC938)|
|MULTIPLY|24|正片叠底，r = s * (1 - da) + d * (1 - sa) + s * d，源和目标像素的颜色值相乘，结果通常更暗。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/rqVmBKFNTUSdcUZLzJin5w/zh-cn_image_0000002805988566.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5D597A0518F7DD5E2475611E92378003FD4F1E3DB588CACE422570F1B7CC562)|
|HUE|25|色相模式，使用源像素的色相，目标像素的饱和度和亮度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/GHYgSmIlRUmtUhN6eAbv1g/zh-cn_image_0000002834468259.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECF87A585A5C87090775F89F6400FB9F9B05613EE6FBC6096C15301E14175A25)|
|SATURATION|26|饱和度模式，使用源像素的饱和度，目标像素的色相和亮度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/1opBsP65T-yy3A5JNycWww/zh-cn_image_0000002806148502.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=00B4CEFC0B18819AA2D346F6BFDC96F40B7AD950585F584E3B6152D3445169D5)|
|COLOR|27|颜色模式，使用源像素的色相和饱和度，目标像素的亮度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/BN0mT93JS761YDwIMvrm0A/zh-cn_image_0000002834388263.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5A02E58576C150E9D9B13AED0733BD8C12ECB0E27A463C7A7806E9402D36478)|
|LUMINOSITY|28|亮度模式，使用源像素的亮度，目标像素的色相和饱和度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/NfBHjMzcRBSDRoBg3e1fug/zh-cn_image_0000002805988568.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C4A4901CEA74D7E506A97FBBBD3F3EB7ED2C38A89931B96DB41DED26B3998DF)|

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
|DIFFERENCE|0|将指定区域裁剪（取差集）。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/mf9ocWc5RjujNP2qHepQ5Q/zh-cn_image_0000002834468261.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE27897F7D5ABD50CEA96EC25DB25946068CD84334FA87DC7ED3F9CEA97CD3B4)|
|INTERSECT|1|将指定区域保留（取交集）。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/2nu_RrxNSMixQ5a7_pj_Xw/zh-cn_image_0000002806148504.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=035A442DC0A6215A5A1EC1B530C9FCAB959FCAAACC42CEBCBD7F875957C4A934)|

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
> ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/D0f08a4DRVat87rkYIgtNA/zh-cn_image_0000002834388265.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=0331F00640DB0918B01D8D3FC30EB87EA5F857C66C67B681D97C53E3A0AAAA0E)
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
|MITER_JOIN|0|转角类型为尖角，如果折线角度比较小，则尖角会很长，需要使用限制值（miter limit）进行限制。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/bRj7u5jsSTulEH1vw8-ZFQ/zh-cn_image_0000002805988572.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0209FFCE0A0B4AE7EC71B09CBF403A4D3EA76DC76EB26DCA75F7BD02B270BF5)|
|ROUND_JOIN|1|转角类型为圆头。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/ofTZTvNlTqiEdOxe9KrTXg/zh-cn_image_0000002834468263.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC03572DF3AA298B2A965DAAF25AA09F39D61A0630DE3D2CC44DABFAC2158E76)|
|BEVEL_JOIN|2|转角类型为平头。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/MrELd90OQ1SfHa88FcxlhQ/zh-cn_image_0000002806148506.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDBFBABF9A70A607EB5C5061324B018AB704080D0F495F50AEDA087612F319B6)|

## CapStyle^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

定义线帽样式的枚举，即画笔在绘制线段时，在线段头尾端点的样式。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|示意图|
|:---------|:-|:---------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FLAT_CAP|0|没有线帽样式，线条头尾端点处横切。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/1OlmhEpxRfq1fzy0pxPeQA/zh-cn_image_0000002834388267.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=3664A633DA11B30F185F760A5D6F7A737CBD185677E50DE7932AE2ED14826C5D)|
|SQUARE_CAP|1|线帽的样式为方框，线条的头尾端点处多出一个方框，方框宽度和线段一样宽，高度是线段宽度的一半。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/zFdNJyFNQEethEoe9rfAOg/zh-cn_image_0000002805988574.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EADADC1C5E4BFC0313D79E47AB729ED3ED753A633F6426C8CB24BAF6EA664C9)|
|ROUND_CAP|2|线帽的样式为圆弧，线条的头尾端点处多出一个半圆弧，半圆的直径与线段宽度一致。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/vbE-sFxXT-O5J4WNTx-tXw/zh-cn_image_0000002834468265.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C06D6FFD59287E1861B11F2B5EF4CDF07383F850CA372A24141BA3A5D5328A9)|

## BlurType^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

定义蒙版滤镜模糊中操作类型的枚举。蒙版用于定义图像的可绘制区域，滤镜用于应用模糊等视觉效果。该枚举控制模糊效果如何应用到蒙版定义的区域内。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|示意图|
|:-----|:-|:------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|NORMAL|0|全面模糊，外圈边缘和内部实体一起模糊。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/VxpD5p-QQE2DEZ6u2wIupQ/zh-cn_image_0000002806148508.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=41F3B4D6AE9CA99A9A45382E68A35304599DB523D2E1F77FA03F1E9BB72AD922)|
|SOLID|1|内部实体不变，只模糊外圈边缘部分。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/W3hTy8PxSAyuKhTczMAQpQ/zh-cn_image_0000002834388269.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=614091C01100F80F3B25583F447B0EA0F9DFD4CDC24CDB806420CFA47D62DFC2)|
|OUTER|2|只有外圈边缘模糊，内部实体完全透明。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/mx-KCqMcQOSTXl4XT_1x8A/zh-cn_image_0000002805988576.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BA87F1BFEAAC8D4201DBD8CBF898DBC5620CE2E2CC58FF6EA26219A5EACF7CB)|
|INNER|3|只有内部实体模糊，外圈边缘清晰。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/22EVv8RsR02NMqLyWD8RiQ/zh-cn_image_0000002834468267.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=273E948D73C66527675F70C96E4D5A2190FE30F032288466B42195CCD8A1D513)|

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
|DIFFERENCE|0|两个区域的相减操作，从第一个区域中减去第二个区域。适用于需要裁剪掉特定区域的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/iGCuSUKeQ9mbGfmyvVQ6ug/zh-cn_image_0000002806148510.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3957007DA94BD574BDEEC827634CA7864A757C1926E653978941C20F6D45711)|
|INTERSECT|1|两个区域的相交操作，保留两个区域重叠的部分。适用于需要获取公共区域的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/_lpUob6QTK2ccSKyRCzXBQ/zh-cn_image_0000002834388271.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E9BE522F83F2886966E7F8375A17335D55654AF988E83153D6F71009BD4747A)|
|UNION|2|两个区域的联合操作，合并两个区域的所有部分。适用于需要合并区域的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/tqyUTrMJRAWDdjwcsuNwRg/zh-cn_image_0000002805988578.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=168962A67D43EE595151C5CAEE960F7FA3473EF63156FA13C091CC683004AD2B)|
|XOR|3|两个区域的异或操作，保留两个区域不重叠的部分。适用于需要获取非重叠区域的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/P2KJslp9SgmyfZbNfwikcw/zh-cn_image_0000002834468269.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=595E91392D955403E8708586A21302E0EC15E4EC8F543A36FF3E9875E4B3A917)|
|REVERSE_DIFFERENCE|4|两个区域的反向相减操作，从第二个区域中减去第一个区域。适用于需要反向裁剪的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/3xkUo15YT6SWqNhnb8EJ7w/zh-cn_image_0000002806148512.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=276214336EFC3243617DD2C6783327B86EEC85C738EF19E33B751F955F948972)|
|REPLACE|5|两个区域替换操作，用第二个区域完全替换第一个区域。适用于需要完全覆盖的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/LWGNVqvsTnqfa_9L9u5VaA/zh-cn_image_0000002834388273.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F3858ADE080AF3C3A51F6889595FA1F48EAC7D49DA27D518ECB2F071C6497EB)|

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
|TRIANGLES_VERTEXMODE|0|顶点按顺序每三个一组，分别构成独立的三角形。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/A127et0pSUu-RB14mNI84g/zh-cn_image_0000002805988580.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=413DBB28368D37313419E06238705C81CC381BBED5221C6232CE2FE23BF60CB2)|
|TRIANGLESSTRIP_VERTEXMODE|1|连续的三角形共享一条边，对于连续表面效率高。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/bUrATyGLQZyHUGmg1596ug/zh-cn_image_0000002834468271.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F01251B639D4746CDA3C7B47980785B376CDA38CED3F7C44D6CD3CD5EF1D1EC)|
|TRIANGLESFAN_VERTEXMODE|2|所有三角形共享一个顶点。适用于绘制圆形/扇形的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/YSWaPXNIRvOCSAAnXmm--A/zh-cn_image_0000002806148514.png?HW-CC-KV=V1&HW-CC-Date=20261215T061740Z&HW-CC-Expire=31536000000&HW-CC-Sign=C28B639013F2CD4EF8E1449D72DE74BB3B1E47DB9796A27FB846FDACC7A49F18)|

