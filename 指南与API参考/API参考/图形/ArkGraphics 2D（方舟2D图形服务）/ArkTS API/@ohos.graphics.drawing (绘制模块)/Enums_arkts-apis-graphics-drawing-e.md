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
|CLEAR|0|清除模式，r = 0，设置为全透明。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/K3nMlNCxSU6h6pCcv5QAxg/zh-cn_image_0000002812588172.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC27B723CC4CD12D206C612E104A66CC89477574A1D69E3CE4405BA61E50F914)|
|SRC|1|r = s，result的4个通道都等于source的4个通道，即结果等于源。使用源像素替换目标像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/Wo0Wm6jMTBKYAwLyg9k9bw/zh-cn_image_0000002812748176.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=767F0BC890C9F2F4FCEFA1869EECB98038FDFF2362B143C4AC2682E9A60B1F7A)|
|DST|2|r = d，result的4个通道都等于destination的4个通道，即结果等于目标。保持目标像素不变。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/asiBP9MTQo2zoXiNJ5aVGQ/zh-cn_image_0000002840748019.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=08CE417956B1D28F9958840BA6D89C9B3895C79F04717091B43ADEB4A050AEE9)|
|SRC_OVER|3|r = s + (1 - sa) * d，在目标像素上方绘制源像素，考虑源像素的透明度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/1LqJeHEvSo2nnc6y8c-tYA/zh-cn_image_0000002840628033.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=77A64FB369A5E1EF2D2A916D0C6B054AB1A049851D0C2D21CFBA05C1F08CCB6B)|
|DST_OVER|4|r = d + (1 - da) * s，在源像素上方绘制目标像素，考虑目标像素的透明度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/OXHo0MWCRLWykVE9sN0fmg/zh-cn_image_0000002812588174.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F756133B543855A8DA3D5E33387FD7FA294A16B6858BB57DC7488675EAEB88B)|
|SRC_IN|5|r = s * da，仅保留源像素与目标不透明部分的交集。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/NADH817URLSGYfEGcZkRJg/zh-cn_image_0000002812748178.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=83E53C0C5D44DC94136B772B87862AAB85A41EFA5C5FBA89BBC5BE99DE537E7D)|
|DST_IN|6|r = d * sa，仅保留目标像素与源不透明部分的交集。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/eUlm2iJOTb62uM_ME8NX8g/zh-cn_image_0000002840748021.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=530BC3939E4321CA3604A5496DBB89BF8DDC9DFEAE72E85F2EAE8F5532EA659A)|
|SRC_OUT|7|r = s * (1 - da)，保留源像素中不与目标重叠的部分。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/18WZ9CvXRFOymetNkkViog/zh-cn_image_0000002840628035.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=519F055D7B92040382525FED82B9ECCC6836D355E482705673094F3F822D6578)|
|DST_OUT|8|r = d * (1 - sa)，保留目标像素中不与源重叠的部分。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/efXpbGCqTTGMVsJMDipsXQ/zh-cn_image_0000002812588176.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=201492126931FCD2B356D72A497FE3AAC9D6B0CE2E4436F6B88855E99398661A)|
|SRC_ATOP|9|r = s * da + d * (1 - sa)，源像素覆盖在目标像素上，仅在目标不透明部分显示源像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/HlVaVZ1sSAuFhSziQ-dHcw/zh-cn_image_0000002812748180.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=874B9B62CDA55A28C9F1189C5FF00B013FC640B226BF98C04CF9D01E587BA5CF)|
|DST_ATOP|10|r = d * sa + s * (1 - da)，目标像素覆盖在源像素上，仅在源不透明部分显示目标像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/UliPgLWBRqeNmptdSSqFFg/zh-cn_image_0000002840748023.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=811DCFEB4AED1F3512FE38F0C008575441B68C78559BDB0CD5F5AE2A66518153)|
|XOR|11|r = s * (1 - da) + d * (1 - sa)，仅显示源像素和目标像素中不重叠的部分。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/K06bu1u9Q_ivgzx9A4GYWQ/zh-cn_image_0000002840628037.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA92ED4379082578D7305C13258924F62B373A003797684DD71A4BBD765E9F97)|
|PLUS|12|r = min(s + d, 1)，源和目标像素的颜色值相加。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/qx6fzgY4SVu7C9WKNs233A/zh-cn_image_0000002812588178.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=1985931B69A83072B3C55E3D8A86720BE3B61EE3412783B22429A2DB7362A956)|
|MODULATE|13|r = s * d，源和目标像素的颜色值相乘。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/QbugkjfRS_CfhML1KPgHQA/zh-cn_image_0000002812748182.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C82B3FFE9F939853F8F1DB38BCFA0D1252E33D5CE3A5BD6A388F877BCEC4AE2)|
|SCREEN|14|滤色模式，r = s + d - s * d，反转源和目标像素的颜色值，相乘后再反转，结果通常更亮。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/T7oAHO3XQ6yxX93A7c3dXQ/zh-cn_image_0000002840748025.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=C16A9D9C9840F25592C7628CE241EEE42D1154F8C54E980AF4075F578C93D10D)|
|OVERLAY|15|叠加模式，根据目标像素的亮度，选择性地应用MULTIPLY或SCREEN模式，增强对比度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/r-Aka5JERGS1nzKNvCiUJQ/zh-cn_image_0000002840628039.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D97FA1B08DFF1B347EA2C85946D5EEE30EC1CE0C93FF047A63D2D5BB620538B)|
|DARKEN|16|变暗模式，rc = s + d - max(s * da, d * sa), ra = s + (1 - sa) * d，取源和目标像素中较暗的颜色值。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/bqzXo1zmQvqVxNOzLEsNIQ/zh-cn_image_0000002812588180.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4F81821010F6161A263530549C834AAFE99AAFE1CADAC8DA7B61657D3A0D0A6)|
|LIGHTEN|17|变亮模式，rc = s + d - min(s * da, d * sa), ra = s + (1 - sa) * d，取源和目标像素中较亮的颜色值。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/hXdUAzx2Spu-vlO4-1KmTQ/zh-cn_image_0000002812748184.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=7354DACC945F6BAC805627C36F04C1D22555CD5D9AEECB954D5E579A9D0233A1)|
|COLOR_DODGE|18|颜色减淡模式，通过减小对比度使目标像素变亮以反映源像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/Dq95hwfyRsaylBqKfYdMYA/zh-cn_image_0000002840748027.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=08919E31F132AA9C7102D51A868068FFD1231740EC6173D0C95E3B987F17B5C4)|
|COLOR_BURN|19|颜色加深模式，通过增加对比度使目标像素变暗以反映源像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/fR7mp_b0SiqumUVb8Sjzmg/zh-cn_image_0000002840628041.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=610CD7AB1CF96F507DC205F578AB2C767F87B807BC09FBBCE8D97FD8D4CAC34E)|
|HARD_LIGHT|20|强光模式，根据源像素的亮度，选择性地应用MULTIPLY或SCREEN模式。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/_YVQfumURVen1mwPC9LZ5Q/zh-cn_image_0000002812588182.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=30086351E1978B81F1FD8EC090030A6018A8D99215402D1D896E078792818534)|
|SOFT_LIGHT|21|柔光模式，根据源像素的亮度，柔和地变亮或变暗目标像素。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/kKs8G88qThKeYWfCMHnCnw/zh-cn_image_0000002812748186.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=50E296E3C6E88DB59D8DA3E14BEF5E599296A73CCB7615421CAD0B7742F264F2)|
|DIFFERENCE|22|差值模式，rc = s + d - 2 * (min(s * da, d * sa)), ra = s + (1 - sa) * d，计算源和目标像素颜色值的差异。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/dc4nOiBPSiGlNesWWNgIEg/zh-cn_image_0000002840748029.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=047B0B22DF8DF6A4DB0FEDDA51C8D18F52F957CE2E80D839F117BAAC292682A7)|
|EXCLUSION|23|排除模式，rc = s + d - 2 * (s * d), ra = s + (1 - sa) * d，类似于DIFFERENCE，但对比度较低。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/u5Ki13g7TGmHHYTEzXwziA/zh-cn_image_0000002840628043.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3EEE0DC90BF7F376039ADA6388657A17BC5D0839758EEDEC6639927F7F48974)|
|MULTIPLY|24|正片叠底，r = s * (1 - da) + d * (1 - sa) + s * d，源和目标像素的颜色值相乘，结果通常更暗。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/uNLx1wusQT6vukT7ulVcSA/zh-cn_image_0000002812588184.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=01990D796B4D1FE00C29874BEDB026C2252D7519A6C1D32FE8D30A1CFFB1BABB)|
|HUE|25|色相模式，使用源像素的色相，目标像素的饱和度和亮度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/ZhbADDRPSpi8f1mvGTblRg/zh-cn_image_0000002812748188.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=25F8C078E69F4296033A7CAF4E96B74B261282BEB2E988B38B5579125086D4B9)|
|SATURATION|26|饱和度模式，使用源像素的饱和度，目标像素的色相和亮度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/DnOCY9qySaO0n93IIm7lsw/zh-cn_image_0000002840748031.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB4CA86921FEAF31859367E29F8210F1E456D1513E12569103A1167EC6317F04)|
|COLOR|27|颜色模式，使用源像素的色相和饱和度，目标像素的亮度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/1DYjXPrFSzGgKcDWzI6e_A/zh-cn_image_0000002840628045.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=86E2F56169644C2D3FCC32EDE8C4A60BC729B9FA6DE173211FE6636ADE11994E)|
|LUMINOSITY|28|亮度模式，使用源像素的亮度，目标像素的色相和饱和度。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/zfQ085rTSiGjE0BHwfP9xQ/zh-cn_image_0000002812588186.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=465BF62DC73FDF81C2F4DB5B3CE3AC0616F6C8181BB574281B2A389CF2E40ED7)|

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
|DIFFERENCE|0|将指定区域裁剪（取差集）。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/ou8jOvEPSjqFTcrJDwyaNg/zh-cn_image_0000002812748190.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E7942938815F58DF43D9ED6054CFAEA7A76A25A4DD9C0702C475AB317FFD340)|
|INTERSECT|1|将指定区域保留（取交集）。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/6QtX1Y2iQNyixOfXhYM5-Q/zh-cn_image_0000002840748033.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E3AD5F25D554E6A6630EA1EA82D0989B6711F8B055EC0AC52B1CAC8F6FB9EED)|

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
> ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/LwG_q3lMTPif_h2Haiwg4Q/zh-cn_image_0000002840628047.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=B563DEEC6887E4472EFDDA69DF18C7692CFAE439BD3513055CD433BBC03F55F3)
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
|MITER_JOIN|0|转角类型为尖角，如果折线角度比较小，则尖角会很长，需要使用限制值（miter limit）进行限制。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/LXkHMD0BQNOgeyLWT6ctmA/zh-cn_image_0000002812588188.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=32F2B6233579E78FC6A57B523AB400611589E8651D02DE37FC9C34FDDA0E741A)|
|ROUND_JOIN|1|转角类型为圆头。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/y24URuQBRfqU8JxKas6fsg/zh-cn_image_0000002812748192.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=44061A051AC2A0C180D1DA5A120705C1488C5F37C6F9E0D85F041400AD79976D)|
|BEVEL_JOIN|2|转角类型为平头。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/Z3-Bd_yoTdqT5xA98RuaNA/zh-cn_image_0000002840748035.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEDF26301EA07858B22AD711EA8575EDA6CD0AF5E1D7CFD229EDEBC922688D59)|

## CapStyle^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

定义线帽样式的枚举，即画笔在绘制线段时，在线段头尾端点的样式。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|示意图|
|:---------|:-|:---------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FLAT_CAP|0|没有线帽样式，线条头尾端点处横切。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/ss45HTIZQ06_oTFSVWilpg/zh-cn_image_0000002840628049.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FEBAB7C64F872EC4AFA7248F9C9B2418B95D06FF75B3E178B69C15A077958FD)|
|SQUARE_CAP|1|线帽的样式为方框，线条的头尾端点处多出一个方框，方框宽度和线段一样宽，高度是线段宽度的一半。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/yCe5vXBaR9Wc0XRDc-ivTg/zh-cn_image_0000002812588190.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DAE80485F4E2DF05146A1A4C48951EF1AFD4BDB01CA75B98735D335B127D77E)|
|ROUND_CAP|2|线帽的样式为圆弧，线条的头尾端点处多出一个半圆弧，半圆的直径与线段宽度一致。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/5lQGJbYFRrajn4iW4aTRzA/zh-cn_image_0000002812748194.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4A3267DC4D653191B0308B2BB62829511BBF05E6D3112A22722F27B854BC6A9)|

## BlurType^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

定义蒙版滤镜模糊中操作类型的枚举。蒙版用于定义图像的可绘制区域，滤镜用于应用模糊等视觉效果。该枚举控制模糊效果如何应用到蒙版定义的区域内。

**系统能力：** SystemCapability.Graphics.Drawing

|名称|值|说明|示意图|
|:-----|:-|:------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|NORMAL|0|全面模糊，外圈边缘和内部实体一起模糊。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/m_ze9p37SpiygDrE2Ri9FA/zh-cn_image_0000002840748037.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=7264E91096255FD605BAB9A3C464CF6C9502B0649D65B253C9E23647C9B7C2AE)|
|SOLID|1|内部实体不变，只模糊外圈边缘部分。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/C_N0fKVJTaaWUZiqr9AvXQ/zh-cn_image_0000002840628051.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=D433E769ED3AA4365A46990E6903CFDD505CFEC21446F9038D83543E977E96C6)|
|OUTER|2|只有外圈边缘模糊，内部实体完全透明。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/RzOzLfOUTKuMtUBB2IkjGg/zh-cn_image_0000002812588192.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C55C831C5E5B3D83160962576D4F6184EFC7A774449B59EA11D5701DFABE4FD)|
|INNER|3|只有内部实体模糊，外圈边缘清晰。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/vdGGoSOJRCOKxPqBS6LBHQ/zh-cn_image_0000002812748196.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D8BBF05FD61879176DB09D9ED251096BA2EFE2DE18984668FE35777D9F28C5B)|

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
|DIFFERENCE|0|两个区域的相减操作，从第一个区域中减去第二个区域。适用于需要裁剪掉特定区域的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/CpEeTacKSAmqiOukGQXbcw/zh-cn_image_0000002840748039.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=16537E34402B997B1AB4292EC2CB5168207D96D96921AD7FDBCF5380F375B004)|
|INTERSECT|1|两个区域的相交操作，保留两个区域重叠的部分。适用于需要获取公共区域的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/9MzhF0m4SlW5jq1jcJw20A/zh-cn_image_0000002840628053.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=73A16935090B4192B7FB44E82C6A9D76675240535693DCF6CA5B44AEEA46E34C)|
|UNION|2|两个区域的联合操作，合并两个区域的所有部分。适用于需要合并区域的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/xCDPw9YZTTSTopOHqXh9bA/zh-cn_image_0000002812588194.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE1A5FB98B63438136B693579305BBC7EED8A8DFE0DAEF7A757CC9AAF2648A34)|
|XOR|3|两个区域的异或操作，保留两个区域不重叠的部分。适用于需要获取非重叠区域的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/GU82mbreRdOiG0Zm048UDA/zh-cn_image_0000002812748198.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=330BF8CC736708BE580C1357841A8BE934FBC4FE212D39D8DCC3B59D83EF1ADC)|
|REVERSE_DIFFERENCE|4|两个区域的反向相减操作，从第二个区域中减去第一个区域。适用于需要反向裁剪的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/gS0CoQWGSIiAUmOSxOaLmQ/zh-cn_image_0000002840748041.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B5A36471B6A8236E50684015195B60E52023977C4DC2DDCE3D4964B69BF180C)|
|REPLACE|5|两个区域替换操作，用第二个区域完全替换第一个区域。适用于需要完全覆盖的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/kuYeT9n3Sdqm83QZ6mP_sQ/zh-cn_image_0000002840628055.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E25E7FBE1B52C3E9C7AF29AA0715766186924A97130516ECB0EA34030487B9F)|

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
|TRIANGLES_VERTEXMODE|0|顶点按顺序每三个一组，分别构成独立的三角形。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/Y8RvE_5fSbeyo9Occ3OK1w/zh-cn_image_0000002812588196.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB73629D18365D7D3768D5A9253484AC255F8D9469E0C30E1C7CB27A1F312355)|
|TRIANGLESSTRIP_VERTEXMODE|1|连续的三角形共享一条边，对于连续表面效率高。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/Q2jxqtQ6Snq1hbI4Y09R-Q/zh-cn_image_0000002812748200.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B5E0ACD99086C0A5126CD83E40ED5FC1C0371979211A4048940B48953FC4838)|
|TRIANGLESFAN_VERTEXMODE|2|所有三角形共享一个顶点。适用于绘制圆形/扇形的场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/jxLVaqeSSmun8_NRF_C7ig/zh-cn_image_0000002840748043.png?HW-CC-KV=V1&HW-CC-Date=20261221T083124Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C5C00E5F39DAA45B19043A17BFD06321DCEA3604C67EBFBA0E17E5FC846CD65)|

