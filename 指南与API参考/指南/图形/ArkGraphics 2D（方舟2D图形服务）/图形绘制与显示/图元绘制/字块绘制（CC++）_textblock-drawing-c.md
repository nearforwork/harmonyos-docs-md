# 字块绘制（C/C++）

## 场景介绍

字块（TextBlob）是指文本的集合。无论是单个的文字还是大块的文本，都可以通过字块来绘制。

除了基本的字块绘制之外，还可以给文字添加各种绘制效果。常见的字块绘制场景包括[文字描边](#文字描边)、[文字渐变](#文字渐变)、[字体回退](#字体回退)等，更多效果请见[绘制效果](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/drawing-effect-overview)。

本节不涉及文本测量和布局排版相关内容，如需在开发中处理此类文本绘制需求，可参考[文本开发概述](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/text-overview)，该文档系统讲解了排版策略与相关使用指导。

## 基本字块绘制

使用OH_Drawing_CanvasDrawTextBlob()接口绘制字块，接口接受4个参数，分别为：画布Canvas对象、字块对象、文字基线左端点的x坐标和y坐标。

画布Canvas对象具体可见[画布的获取与绘制结果的显示（C/C++）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/canvas-get-result-draw-c)。

字块对象可以通过多种方式创建得到，详细的字块创建方式请参考[drawing_text_blob.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drawing-text-blob-h)。

此处以使用OH_Drawing_TextBlobCreateFromString()接口创建字块为例，接口接受3个参数，分别为：

* 需要显示的文本字符串内容。

* 指向OH_Drawing_Font字体对象的指针。OH_Drawing_Font用于设置和获取字体的各种属性，如字体大小、文本样式、字体对齐方式、字体渲染方式、字体描边方式等，详细的API介绍请参考[drawing_font.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drawing-font-h)。

* 文本编码方式。

简单示例和示意图如下所示：

    // 创建字体对象
    OH_Drawing_Font *font = OH_Drawing_FontCreate();
    // 设置字体大小
    OH_Drawing_FontSetTextSize(font, value100_);
    // 需要绘制的文字
    const char *str = "Hello world";
    // 创建字块对象
    OH_Drawing_TextBlob *textBlob =
        OH_Drawing_TextBlobCreateFromString(str, font, TEXT_ENCODING_UTF8);
    // 绘制字块
    OH_Drawing_CanvasDrawTextBlob(canvas, textBlob, value200_, value800_);
    // 释放字块对象
    OH_Drawing_TextBlobDestroy(textBlob);
    // 释放字体对象
    OH_Drawing_FontDestroy(font);

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/OBsK7oEASS6GCphkvrqJPw/zh-cn_image_0000002810524612.jpg?HW-CC-KV=V1&HW-CC-Date=20261217T121127Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF10AB83C6E5360DA6B2D30D0AD69E1BCCA92CDB4145481DE7AC0B338DD4146E)

## 文字描边

基于基本的字块绘制，还可以通过画笔实现文字描边效果，描边效果的更多介绍请参考[描边效果](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/basic-drawing-effect-c#描边效果)。

以下以英文文字描边和中文文字描边给出示例和指导。

### 英文文字描边

英文文字描边的简要示例和示意图如下：

    // 创建画笔
    OH_Drawing_Pen *pen = OH_Drawing_PenCreate();
    // 设置抗锯齿
    OH_Drawing_PenSetAntiAlias(pen, true);
    // 设置描边颜色
    OH_Drawing_PenSetColor(pen, OH_Drawing_ColorSetArgb(RGBA_MAX, RGBA_MAX, RGBA_MIN, RGBA_MIN));
    // 设置描边线宽为3
    OH_Drawing_PenSetWidth(pen, 3);
    // 设置画笔描边效果
    OH_Drawing_CanvasAttachPen(canvas, pen);
    // 创建字型对象
    OH_Drawing_Font *font = OH_Drawing_FontCreate();
    // 设置字体大小
    OH_Drawing_FontSetTextSize(font, value150_);
    const char *str = "Hello world";
    // 创建字块对象
    OH_Drawing_TextBlob *textBlob =
        OH_Drawing_TextBlobCreateFromString(str, font, TEXT_ENCODING_UTF8);
    // 绘制字块
    OH_Drawing_CanvasDrawTextBlob(canvas, textBlob, value200_, value800_);
    // 去除描边效果
    OH_Drawing_CanvasDetachPen(canvas);
    // 销毁各类对象
    OH_Drawing_TextBlobDestroy(textBlob);
    OH_Drawing_FontDestroy(font);
    OH_Drawing_PenDestroy(pen);

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/_fNXS-DVTiqDnZStFyY2yg/zh-cn_image_0000002838484545.jpg?HW-CC-KV=V1&HW-CC-Date=20261217T121127Z&HW-CC-Expire=31536000000&HW-CC-Sign=59FB5CD1390D185973C7BE86349AA6CF8A40B78908CD9D95CCA61D335FDA4DCB)

### 中文文字描边

首先需要通过画笔描边，然后需要调用画刷填充内部颜色，去除字体中间的杂质和重叠部分，实现中文文字描边效果。

中文文字描边的简要示例和示意图如下：

    // 创建画刷
    OH_Drawing_Brush *brush = OH_Drawing_BrushCreate();
    // 创建画笔
    OH_Drawing_Pen *pen = OH_Drawing_PenCreate();
    // 设置画刷抗锯齿
    OH_Drawing_BrushSetAntiAlias(brush, true);
    // 设置画刷填充颜色
    OH_Drawing_BrushSetColor(brush, OH_Drawing_ColorSetArgb(0xFF, 0xFF, 0xFF, 0xFF));
    // 设置画笔抗锯齿
    OH_Drawing_PenSetAntiAlias(pen, true);
    // 设置描边线宽为3
    OH_Drawing_PenSetWidth(pen, 3);
    // 设置画笔描边颜色
    OH_Drawing_PenSetColor(pen, OH_Drawing_ColorSetArgb(0xFF, 0xFF, 0x00, 0x00));
    // 设置画笔描边效果
    OH_Drawing_CanvasAttachPen(canvas, pen);
    // 创建字型对象
    OH_Drawing_Font *font = OH_Drawing_FontCreate();
    // 设置字体大小
    OH_Drawing_FontSetTextSize(font, value150_);
    const char *str = "你好";
    // 创建字块对象
    OH_Drawing_TextBlob *textBlob =
        OH_Drawing_TextBlobCreateFromString(str, font, TEXT_ENCODING_UTF8);
    // 绘制字块
    OH_Drawing_CanvasDrawTextBlob(canvas, textBlob, value200_, value800_);
    // 去除描边效果
    OH_Drawing_CanvasDetachPen(canvas);
    // 设置画刷填充效果
    OH_Drawing_CanvasAttachBrush(canvas, brush);
    OH_Drawing_CanvasDrawTextBlob(canvas, textBlob, value200_, value800_);
    // 去除画布中的画刷
    OH_Drawing_CanvasDetachBrush(canvas);

    // 销毁各类对象
    OH_Drawing_TextBlobDestroy(textBlob);
    OH_Drawing_FontDestroy(font);
    OH_Drawing_PenDestroy(pen);
    OH_Drawing_BrushDestroy(brush);

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/eZqIrN7fSK6yj3Uhf1fXCA/zh-cn_image_0000002810364618.png?HW-CC-KV=V1&HW-CC-Date=20261217T121127Z&HW-CC-Expire=31536000000&HW-CC-Sign=E197246477135431762A5836B86455D0319FFC91F78DA4826CAFABF6FF29A199)

## 文字渐变

基于基本字块绘制，还可以通过着色器实现文字渐变的效果，着色器的更多介绍请参考[着色器效果](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/complex-drawing-effect-c#着色器效果)。

以下为文字添加了线性渐变着色器效果的简要示例和示意图：

    // 开始点
    OH_Drawing_Point *startPt = OH_Drawing_PointCreate(value100_, value100_);
    // 结束点
    OH_Drawing_Point *endPt = OH_Drawing_PointCreate(value900_, value900_);
    // 颜色数组
    uint32_t colors[] = {0xFFFFFF00, 0xFFFF0000, 0xFF0000FF};
    // 相对位置数组
    float pos[] = {0.0f, 0.5f, 1.0f};
    // 创建线性渐变着色器效果
    OH_Drawing_ShaderEffect *colorShaderEffect =
        OH_Drawing_ShaderEffectCreateLinearGradient(startPt, endPt, colors, pos, 3, CLAMP);
    // 创建画刷对象
    OH_Drawing_Brush *brush = OH_Drawing_BrushCreate();
    // 基于画刷设置着色器效果
    OH_Drawing_BrushSetShaderEffect(brush, colorShaderEffect);
    // 设置画刷填充效果
    OH_Drawing_CanvasAttachBrush(canvas, brush);
    // 创建字型对象
    OH_Drawing_Font *font = OH_Drawing_FontCreate();
    // 设置字体大小
    OH_Drawing_FontSetTextSize(font, value150_);
    const char *str = "Hello world";
    // 创建字块对象
    OH_Drawing_TextBlob *textBlob =
        OH_Drawing_TextBlobCreateFromString(str, font, TEXT_ENCODING_UTF8);
    // 绘制字块
    OH_Drawing_CanvasDrawTextBlob(canvas, textBlob, value200_, value800_);
    // 取消填充效果
    OH_Drawing_CanvasDetachBrush(canvas);
    // 销毁各类对象
    OH_Drawing_TextBlobDestroy(textBlob);
    OH_Drawing_FontDestroy(font);
    OH_Drawing_BrushDestroy(brush);
    OH_Drawing_ShaderEffectDestroy(colorShaderEffect);
    OH_Drawing_PointDestroy(startPt);
    OH_Drawing_PointDestroy(endPt);

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/yqNoJxjRTweli46RoeKSug/zh-cn_image_0000002838524515.jpg?HW-CC-KV=V1&HW-CC-Date=20261217T121127Z&HW-CC-Expire=31536000000&HW-CC-Sign=583C3A191697EACF41E6823E6AA375ADDE128E87FBA39F94A52B66DDADEEA61D)

## 主题字体

主题字体，特指系统**主题应用** 中能使用的字体，属于一种特殊的自定义字体。如需涉及文本测量和布局排版相关内容，可参考[使用主题字体（C/C++）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/theme-font-c)。

设置跟随主题字体的示例代码和效果图如下：

    // 创建字型对象
    OH_Drawing_Font *font = OH_Drawing_FontCreate();
    // 设置文字大小
    OH_Drawing_FontSetTextSize(font, value100_);
    // 设置跟随主题字体
    OH_Drawing_FontSetThemeFontFollowed(font, true);
    // 需要绘制的文字
    const char *str = "Hello World";
    // 创建字块对象
    OH_Drawing_TextBlob *textBlob =
        OH_Drawing_TextBlobCreateFromString(str, font, TEXT_ENCODING_UTF8);
    // 绘制字块
    OH_Drawing_CanvasDrawTextBlob(canvas, textBlob, value200_, value800_);
    // 释放字块对象
    OH_Drawing_TextBlobDestroy(textBlob);
    // 释放字型对象
    OH_Drawing_FontDestroy(font);

|未跟随主题字体的效果图|跟随主题字体的效果图（不同主题字体显示效果不同，此处仅示意）|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/9E9XnxXMRleQfGKFQVG31Q/zh-cn_image_0000002838524505.jpg?HW-CC-KV=V1&HW-CC-Date=20261217T121127Z&HW-CC-Expire=31536000000&HW-CC-Sign=72FC8832E960E9566525142DC22A6FD04DBC1220CB1C68FD884110D1791E025D)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/1qbzUG5cR3KqJjVcq6f9Ew/zh-cn_image_0000002810524604.jpg?HW-CC-KV=V1&HW-CC-Date=20261217T121127Z&HW-CC-Expire=31536000000&HW-CC-Sign=43055C39CBB1FE614DD3F36EDA15B5E8626CC661A7D1485B8685F7DFE4F7DCD5)|

> 说明
>
> 需要在应用入口文件（默认工程中为EntryAbility.ets）中重写onConfigurationUpdate函数，以响应切换主题字体的操作，确保切换后页面能够及时刷新并生效。具体实现可参考[使用主题字体（C/C++）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/theme-font-c)。

## 单字绘制

单字绘制是图形渲染中针对文本渲染的一种精细化控制技术。相比字块绘制，其核心优势在于能够利用字体退化机制，在当前字体无法显示某字符时，自动退化到使用系统字体绘制字符，提升对特殊字符的兼容性，避免字符缺失。同时，单字绘制支持逐字符配置字体特征（如连字、替代字形），满足复杂排版需求，增强用户体验。详细API说明请见[drawing_canvas.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drawing-canvas-h#oh_drawing_canvasdrawsinglecharacter)。

基础场景：绘制无字体特征的字符。

对于无需字体特征的常规文本渲染场景，可以使用OH_Drawing_CanvasDrawSingleCharacter绘制单个字符，使用OH_Drawing_FontMeasureSingleCharacter测量单个字符的宽度，示例代码和效果图如下：

    // 创建字型对象
    OH_Drawing_Font *font = OH_Drawing_FontCreate();
    // 设置文字大小
    OH_Drawing_FontSetTextSize(font, value100_);
    float startX = 100;
    float startY = 100;
    int strLen = 5;
    const char* str = "Hello";
    for (int i = 0; i < strLen; ++i) {
        // 单字绘制
        OH_Drawing_CanvasDrawSingleCharacter(canvas, &str[i], font, startX, startY);
        float textWidth = 0.f;
        // 测量单个字符的宽度
        OH_Drawing_FontMeasureSingleCharacter(font, &str[i], &textWidth);
        startX += textWidth;
    }
    // 释放字型对象
    OH_Drawing_FontDestroy(font);

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/o1IKE6r4RQKdlb9SRiQr_Q/zh-cn_image_0000002838484537.jpg?HW-CC-KV=V1&HW-CC-Date=20261217T121127Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CF92B45DC330FB86844FB993755E72C2EA92874A05269D7C5852ED6F22F9F23)

进阶场景：绘制带字体特征的字符。

对于需要字体特征的文本渲染场景，可以使用OH_Drawing_CanvasDrawSingleCharacterWithFeatures绘制单个字符，使用OH_Drawing_FontMeasureSingleCharacterWithFeatures测量单个字符的宽度，示例代码和效果图如下：

    // 创建字型对象
    OH_Drawing_Font *font = OH_Drawing_FontCreate();
    // 设置文字大小
    OH_Drawing_FontSetTextSize(font, value100_);
    // 创建字体特征对象
    OH_Drawing_FontFeatures* features = OH_Drawing_FontFeaturesCreate();
    OH_Drawing_FontFeaturesAddFeature(features, "frac", 1);
    float startX = 100;
    float startY = 100;
    int strLen = 5;
    const char* str = "a2+b2";
    for (int i = 0; i < strLen; ++i) {
        // 单字绘制
        OH_Drawing_CanvasDrawSingleCharacterWithFeatures(canvas, &str[i], font, startX, startY, features);
        float textWidth = 0.f;
        // 测量单个字符的宽度
        OH_Drawing_FontMeasureSingleCharacterWithFeatures(font, &str[i], features, &textWidth);
        startX += textWidth;
    }
    // 释放字体特征对象
    OH_Drawing_FontFeaturesDestroy(features);
    // 释放字型对象
    OH_Drawing_FontDestroy(font);

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/m3zi14G3RzO3p8IaF0n9pw/zh-cn_image_0000002810364610.png?HW-CC-KV=V1&HW-CC-Date=20261217T121127Z&HW-CC-Expire=31536000000&HW-CC-Sign=8192AD5A47886545EB7B91B51E98A35CC09F43655D5014080E25BBF390935119)
> 说明
>
> 如果 OH_Drawing_CanvasDrawSingleCharacterWithFeatures 与 OH_Drawing_FontMeasureSingleCharacter 混合使用，或者 OH_Drawing_CanvasDrawSingleCharacter 与 OH_Drawing_FontMeasureSingleCharacterWithFeatures 混合使用，字体绘制可能会重叠。

## 字体回退

在实际开发中，开发者指定的字体未必能覆盖文本中的全部字符，例如一个仅包含拉丁字符的字体无法显示中文、阿拉伯文等字符。此时若直接使用该字体绘制文本，不在字体覆盖范围内的字符将无法正常显示。字体回退（Font Fallback）能力可以自动从系统字体中查找能够支持这些字符的字体进行显示，从而兼顾字体风格统一与文本的完整呈现，开发者无需自行判断字符覆盖范围，也无需为不同语言单独指定字体。若系统字体中仍无支持某字符的字体，则该字符依旧无法正常显示。

当需要注意字符覆盖范围、或需要在一段文本中混用多种语言时，即可使用本节介绍的支持字体回退的接口。[单字绘制](#单字绘制)也具备字体回退能力，适用于逐字符渲染场景；本节介绍的是字块创建、字形转换与文本测量场景下的字体回退接口。详细的API介绍请参考[drawing_text_blob.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drawing-text-blob-h)和[drawing_font.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drawing-font-h)。
> 说明
>
> 从API版本26.0.1开始，新增字体回退功能。

### 字块绘制支持字体回退

当指定的字体无法覆盖文本中的所有字符时，可以使用支持字体回退的字块创建接口[OH_Drawing_TextBlobCreateFromTextWithFallback()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drawing-text-blob-h#oh_drawing_textblobcreatefromtextwithfallback)、[OH_Drawing_TextBlobCreateFromPosTextWithFallback()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drawing-text-blob-h#oh_drawing_textblobcreatefrompostextwithfallback)或[OH_Drawing_TextBlobCreateFromStringWithFallback()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drawing-text-blob-h#oh_drawing_textblobcreatefromstringwithfallback)。接口会自动为不支持的字符查找系统回退字体，并按字体将文本分组，生成一组字块对象。绘制时，需将所有字块绘制在同一坐标原点，即可完整呈现整段文本。

主要实现步骤如下：创建字体与字型对象并设置字体 → 调用回退接口获取字块数组 → 遍历字块数组在同一坐标原点绘制 → 释放字块数组资源。

使用[OH_Drawing_TextBlobCreateFromStringWithFallback()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drawing-text-blob-h#oh_drawing_textblobcreatefromstringwithfallback)接口从字符串创建支持字体回退的字块数组并绘制的示例代码如下：

    // 通过文件创建字体对象
    OH_Drawing_Typeface *typeface = OH_Drawing_TypefaceCreateFromFile(
        "/system/fonts/NotoSansArmenian[wdth,wght].ttf", 0);
    // 创建字型对象
    OH_Drawing_Font *font = OH_Drawing_FontCreate();
    // 为字型设置字体
    OH_Drawing_FontSetTypeface(font, typeface);
    // 设置字体大小
    OH_Drawing_FontSetTextSize(font, value100_);
    // 需要绘制的文字
    const char *str = "Hello世界";
    // 声明输出参数
    OH_Drawing_TextBlob **textBlobs = nullptr;
    uint32_t textBlobsCount = 0;
    // 创建支持字体回退的字块数组
    OH_Drawing_TextBlobCreateFromStringWithFallback(str, font, TEXT_ENCODING_UTF8,
        &textBlobs, &textBlobsCount);
    // 遍历字块数组并绘制，每个TextBlob绘制在相同原点
    for (uint32_t i = 0; i < textBlobsCount; i++) {
        OH_Drawing_CanvasDrawTextBlob(canvas, textBlobs[i], value200_, value800_);
    }
    // 销毁字块数组
    OH_Drawing_TextBlobsArrayDestroy(textBlobs, textBlobsCount);
    // 释放字型对象
    OH_Drawing_FontDestroy(font);
    // 释放字体对象
    OH_Drawing_TypefaceDestroy(typeface);

|使用不回退接口OH_Drawing_TextBlobCreateFromString()的效果图|使用回退接口OH_Drawing_TextBlobCreateFromStringWithFallback()的效果图|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/u9n85TI-TKi5HkKBW7ymhw/zh-cn_image_0000002810524614.png?HW-CC-KV=V1&HW-CC-Date=20261217T121127Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB826FFA3D1355CCEF2FB0B6D1BD8D97FE01C76D49F3526D2DA31CE17224EB12)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/kF1PaJMnQzymmSqe7cDzgQ/zh-cn_image_0000002838484547.png?HW-CC-KV=V1&HW-CC-Date=20261217T121127Z&HW-CC-Expire=31536000000&HW-CC-Sign=9893AA0D5B386C866D1E7BE3381F971EABBEB2D657CA4AFA4D7D920594CEDF58)|

使用[OH_Drawing_TextBlobCreateFromTextWithFallback()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drawing-text-blob-h#oh_drawing_textblobcreatefromtextwithfallback)接口从文本创建支持字体回退的字块数组并绘制的示例代码如下：

    // 通过文件创建字体对象
    OH_Drawing_Typeface *typeface = OH_Drawing_TypefaceCreateFromFile(
        "/system/fonts/NotoSansArmenian[wdth,wght].ttf", 0);
    // 创建字型对象
    OH_Drawing_Font *font = OH_Drawing_FontCreate();
    // 为字型设置字体
    OH_Drawing_FontSetTypeface(font, typeface);
    // 设置字体大小
    OH_Drawing_FontSetTextSize(font, value100_);
    // 需要绘制的文字
    const char *text = "Hello世界";
    uint32_t byteLength = strlen(text);
    // 声明输出参数
    OH_Drawing_TextBlob **textBlobs = nullptr;
    uint32_t textBlobsCount = 0;
    // 创建支持字体回退的字块数组
    OH_Drawing_TextBlobCreateFromTextWithFallback(text, byteLength, font, TEXT_ENCODING_UTF8,
        &textBlobs, &textBlobsCount);
    // 遍历字块数组并绘制
    for (uint32_t i = 0; i < textBlobsCount; i++) {
        OH_Drawing_CanvasDrawTextBlob(canvas, textBlobs[i], value200_, value800_);
    }
    // 销毁字块数组
    OH_Drawing_TextBlobsArrayDestroy(textBlobs, textBlobsCount);
    // 释放字型对象
    OH_Drawing_FontDestroy(font);
    // 释放字体对象
    OH_Drawing_TypefaceDestroy(typeface);

|使用不回退接口OH_Drawing_TextBlobCreateFromText()的效果图|使用回退接口OH_Drawing_TextBlobCreateFromTextWithFallback()的效果图|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/PuDG-8o0TEiRWg6dAPQAKw/zh-cn_image_0000002810364620.png?HW-CC-KV=V1&HW-CC-Date=20261217T121127Z&HW-CC-Expire=31536000000&HW-CC-Sign=C59D13F0FD22BED4863F7C13158CA6F370469E0206CD6F47B8629D637D76CB1C)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/3bujPwy7SSif2ZBGh3NNwg/zh-cn_image_0000002838524517.png?HW-CC-KV=V1&HW-CC-Date=20261217T121127Z&HW-CC-Expire=31536000000&HW-CC-Sign=942EEBB91858042C69E5545059C7B39044379B970D4B0CA81CE50219A6D21F5A)|

使用[OH_Drawing_TextBlobCreateFromPosTextWithFallback()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drawing-text-blob-h#oh_drawing_textblobcreatefrompostextwithfallback)接口从文本和坐标点数组创建支持字体回退的字块数组并绘制的示例代码如下：

    // 通过文件创建字体对象
    OH_Drawing_Typeface *typeface = OH_Drawing_TypefaceCreateFromFile(
        "/system/fonts/NotoSansArmenian[wdth,wght].ttf", 0);
    // 创建字型对象
    OH_Drawing_Font *font = OH_Drawing_FontCreate();
    // 为字型设置字体
    OH_Drawing_FontSetTypeface(font, typeface);
    // 设置字体大小
    OH_Drawing_FontSetTextSize(font, value100_);
    // 需要绘制的文字
    const char *text = "Hello世界";
    uint32_t byteLength = strlen(text);
    // 获取glyph数量
    int glyphCount = OH_Drawing_FontCountText(font, text, byteLength, TEXT_ENCODING_UTF8);
    // 校验glyph数量合法性，避免申请非法大小的内存
    if (glyphCount <= 0) {
        SAMPLE_LOGE("DrawTextBlobPosTextFallback: glyphCount is invalid");
        OH_Drawing_FontDestroy(font);
        OH_Drawing_TypefaceDestroy(typeface);
        return;
    }
    // 为每个字符指定坐标位置
    OH_Drawing_Point2D *points = new OH_Drawing_Point2D[glyphCount];
    float xOffset = 0;
    for (int i = 0; i < glyphCount; i++) {
        points[i].x = value200_ + xOffset;
        points[i].y = value800_;
        xOffset += value100_;
    }
    // 声明输出参数
    OH_Drawing_TextBlob **textBlobs = nullptr;
    uint32_t textBlobsCount = 0;
    // 创建支持字体回退的字块数组
    OH_Drawing_TextBlobCreateFromPosTextWithFallback(text, byteLength, points, font,
        TEXT_ENCODING_UTF8, &textBlobs, &textBlobsCount);
    // 遍历字块数组并绘制
    for (uint32_t i = 0; i < textBlobsCount; i++) {
        OH_Drawing_CanvasDrawTextBlob(canvas, textBlobs[i], 0, 0);
    }
    // 销毁字块数组
    OH_Drawing_TextBlobsArrayDestroy(textBlobs, textBlobsCount);
    // 释放坐标点数组
    delete[] points;
    // 释放字型对象
    OH_Drawing_FontDestroy(font);
    // 释放字体对象
    OH_Drawing_TypefaceDestroy(typeface);

|使用不回退接口OH_Drawing_TextBlobCreateFromPosText()的效果图|使用回退接口OH_Drawing_TextBlobCreateFromPosTextWithFallback()的效果图|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/EXB3dtC0RZGdn-4ClrF0_g/zh-cn_image_0000002810524616.png?HW-CC-KV=V1&HW-CC-Date=20261217T121127Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4B23F877B775612649A8EBDD288E08ED4EE2E94FB7B502DF37922E552FA4786)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/nn7fxytfRmun8X8cCMzyew/zh-cn_image_0000002838484549.png?HW-CC-KV=V1&HW-CC-Date=20261217T121127Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AAAAF120DB05C14CA0059E46FFC479E0A22B89805306E731074850F1BFC4787)|

> 说明
>
> 使用字块数组等资源后，请调用对应的销毁接口及时释放，避免内存泄漏；具体接口请参考[drawing_text_blob.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drawing-text-blob-h)。

### 字形转换与文本宽度测量支持字体回退

当需要将文本转换为字形进行绘制，或测量文本在字体回退后的实际宽度时，可以使用Font提供的支持字体回退的字形转换接口[OH_Drawing_FontTextToGlyphsWithFallback()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drawing-font-h#oh_drawing_fonttexttoglyphswithfallback)和文本宽度测量接口[OH_Drawing_FontMeasureTextWithFallback()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drawing-font-h#oh_drawing_fontmeasuretextwithfallback)、[OH_Drawing_FontMeasureTextWithBrushOrPenWithFallback()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drawing-font-h#oh_drawing_fontmeasuretextwithbrushorpenwithfallback)。

使用[OH_Drawing_FontTextToGlyphsWithFallback()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drawing-font-h#oh_drawing_fonttexttoglyphswithfallback)将文本转换为字形信息（转换时自动按回退字体分组），再逐组设置对应字体、根据字形宽度计算位置，最后通过[OH_Drawing_CanvasDrawGlyphs()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drawing-canvas-h#oh_drawing_canvasdrawglyphs)绘制。示例代码如下：

    // 创建字型对象
    OH_Drawing_Font *font = OH_Drawing_FontCreate();
    // 设置字体大小
    OH_Drawing_FontSetTextSize(font, value100_);
    // 需要转换的文本
    const char *text = "Hello世界";
    uint32_t byteLength = strlen(text);
    // 声明输出参数
    OH_Drawing_TypefaceFallbackInfo *fallbackInfos = nullptr;
    uint32_t infosCount = 0;
    // 将文本转换为glyph索引，支持字体回退
    OH_Drawing_FontTextToGlyphsWithFallback(font, text, byteLength, TEXT_ENCODING_UTF8,
        &fallbackInfos, &infosCount);
    // 遍历回退信息，每个元素包含相同typeface的glyph ID数组
    float xOffset = 0;
    for (uint32_t i = 0; i < infosCount; i++) {
        uint32_t glyphCount = fallbackInfos[i].glyphCount;
        // 为该回退组设置typeface
        OH_Drawing_FontSetTypeface(font, fallbackInfos[i].typeface);
        // 将uint16_t的glyphIds转换为int数组
        int *intGlyphIds = new int[glyphCount];
        for (uint32_t j = 0; j < glyphCount; j++) {
            intGlyphIds[j] = fallbackInfos[i].glyphIds[j];
        }
        // 为每个字形指定坐标位置
        OH_Drawing_Point2D *positions = new OH_Drawing_Point2D[glyphCount];
        for (uint32_t j = 0; j < glyphCount; j++) {
            positions[j].x = value200_ + xOffset;
            positions[j].y = value800_;
            xOffset += value100_;
        }
        // 绘制字形数组
        OH_Drawing_CanvasDrawGlyphs(canvas, intGlyphIds, glyphCount, 0,
            positions, glyphCount, 0, glyphCount, font);
        delete[] intGlyphIds;
        delete[] positions;
    }
    // 释放回退信息数组
    OH_Drawing_FontTypefaceFallbackInfoDestroy(fallbackInfos, infosCount);
    // 释放字体对象
    OH_Drawing_FontDestroy(font);

|使用不回退接口OH_Drawing_FontTextToGlyphs()的效果图|使用回退接口OH_Drawing_FontTextToGlyphsWithFallback()的效果图|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/GOSla3D6R6-_mSo7WfJaYQ/zh-cn_image_0000002810364622.png?HW-CC-KV=V1&HW-CC-Date=20261217T121127Z&HW-CC-Expire=31536000000&HW-CC-Sign=79ADB94AB22ABFD1D3ACDE8FC70E801A19586C1993562B6E6A1C807E25399980)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/c3H9Io0uR0CcpKPO2Vz4cw/zh-cn_image_0000002838524519.png?HW-CC-KV=V1&HW-CC-Date=20261217T121127Z&HW-CC-Expire=31536000000&HW-CC-Sign=9975CB71900C8144B86A4A99C460A228AA153C85B7C5478E99481FD568E7F2C1)|

使用[OH_Drawing_FontMeasureTextWithFallback()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drawing-font-h#oh_drawing_fontmeasuretextwithfallback)接口测量文本在字体回退后的实际宽度和边界框，并绘制文本与边界框的示例代码如下：

    // 创建字型对象
    OH_Drawing_Font *font = OH_Drawing_FontCreate();
    // 设置字体大小
    OH_Drawing_FontSetTextSize(font, value100_);
    // 需要测量的文本
    const char *text = "Hello世界";
    uint32_t byteLength = strlen(text);
    // 创建矩形对象用于接收边界框
    OH_Drawing_Rect *bounds = OH_Drawing_RectCreate(0, 0, 0, 0);
    float textWidth = 0;
    // 测量文本宽度，支持字体回退
    OH_Drawing_FontMeasureTextWithFallback(font, text, byteLength, TEXT_ENCODING_UTF8,
        bounds, &textWidth);
    SAMPLE_LOGI("DrawFontMeasureTextFallback: textWidth = %{public}f, bounds left = %{public}f, "
        "top = %{public}f, right = %{public}f, bottom = %{public}f",
        textWidth, OH_Drawing_RectGetLeft(bounds), OH_Drawing_RectGetTop(bounds),
        OH_Drawing_RectGetRight(bounds), OH_Drawing_RectGetBottom(bounds));
    // 绘制文本的起点
    float startX = value200_;
    float startY = value800_;
    // 创建支持字体回退的字块数组并绘制文本
    OH_Drawing_TextBlob **textBlobs = nullptr;
    uint32_t textBlobsCount = 0;
    OH_Drawing_TextBlobCreateFromStringWithFallback(text, font, TEXT_ENCODING_UTF8,
        &textBlobs, &textBlobsCount);
    SAMPLE_LOGI("DrawFontMeasureTextFallback: textBlobsCount = %{public}u", textBlobsCount);
    for (uint32_t i = 0; i < textBlobsCount; i++) {
        OH_Drawing_CanvasDrawTextBlob(canvas, textBlobs[i], startX, startY);
    }
    OH_Drawing_TextBlobsArrayDestroy(textBlobs, textBlobsCount);
    // 获取边界框坐标，并平移到文本绘制起点
    float left = OH_Drawing_RectGetLeft(bounds) + startX;
    float top = OH_Drawing_RectGetTop(bounds) + startY;
    float right = OH_Drawing_RectGetRight(bounds) + startX;
    float bottom = OH_Drawing_RectGetBottom(bounds) + startY;
    // 创建画笔用于绘制边界框
    OH_Drawing_Pen *pen = OH_Drawing_PenCreate();
    OH_Drawing_PenSetAntiAlias(pen, true);
    OH_Drawing_PenSetColor(pen, OH_Drawing_ColorSetArgb(RGBA_MAX, RGBA_MAX, RGBA_MIN, RGBA_MIN));
    OH_Drawing_CanvasAttachPen(canvas, pen);
    // 绘制边界框矩形
    OH_Drawing_Rect *measureBounds = OH_Drawing_RectCreate(left, top, right, bottom);
    OH_Drawing_CanvasDrawRect(canvas, measureBounds);
    OH_Drawing_CanvasDetachPen(canvas);
    // 销毁各类对象
    OH_Drawing_RectDestroy(measureBounds);
    OH_Drawing_PenDestroy(pen);
    // 释放矩形对象
    OH_Drawing_RectDestroy(bounds);
    // 释放字体对象
    OH_Drawing_FontDestroy(font);

使用[OH_Drawing_FontMeasureTextWithBrushOrPenWithFallback()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drawing-font-h#oh_drawing_fontmeasuretextwithbrushorpenwithfallback)接口结合画刷或画笔测量文本在字体回退后的实际宽度和边界框，并绘制文本与边界框的示例代码如下：

    // 创建字型对象
    OH_Drawing_Font *font = OH_Drawing_FontCreate();
    // 设置字体大小
    OH_Drawing_FontSetTextSize(font, value100_);
    // 需要测量的文本
    const char *text = "Hello世界";
    uint32_t byteLength = strlen(text);
    // 创建画刷对象
    OH_Drawing_Brush *brush = OH_Drawing_BrushCreate();
    OH_Drawing_BrushSetAntiAlias(brush, true);
    OH_Drawing_BrushSetColor(brush, OH_Drawing_ColorSetArgb(RGBA_MAX, RGBA_MAX, RGBA_MIN, RGBA_MIN));
    // 创建画笔对象
    OH_Drawing_Pen *pen = OH_Drawing_PenCreate();
    OH_Drawing_PenSetAntiAlias(pen, true);
    OH_Drawing_PenSetColor(pen, OH_Drawing_ColorSetArgb(RGBA_MAX, RGBA_MAX, 0x00, 0x00));
    // 绘制文本的起点
    float startX = value200_;
    float startY = value800_;
    // 设置画刷填充效果并绘制文本
    OH_Drawing_CanvasAttachBrush(canvas, brush);
    OH_Drawing_TextBlob **textBlobs = nullptr;
    uint32_t textBlobsCount = 0;
    OH_Drawing_TextBlobCreateFromStringWithFallback(text, font, TEXT_ENCODING_UTF8,
        &textBlobs, &textBlobsCount);
    SAMPLE_LOGI("DrawFontMeasureTextWithBrushOrPenFallback: textBlobsCount = %{public}u",
        textBlobsCount);
    for (uint32_t i = 0; i < textBlobsCount; i++) {
        OH_Drawing_CanvasDrawTextBlob(canvas, textBlobs[i], startX, startY);
    }
    OH_Drawing_TextBlobsArrayDestroy(textBlobs, textBlobsCount);
    OH_Drawing_CanvasDetachBrush(canvas);
    // 创建矩形对象用于接收边界框
    OH_Drawing_Rect *bounds = OH_Drawing_RectCreate(0, 0, 0, 0);
    float textWidth = 0;
    // 使用画刷测量文本宽度，支持字体回退（brush和pen不能同时传入）
    OH_Drawing_FontMeasureTextWithBrushOrPenWithFallback(font, text, byteLength,
        TEXT_ENCODING_UTF8, brush, nullptr, bounds, &textWidth);
    SAMPLE_LOGI("DrawFontMeasureTextWithBrushOrPenFallback: textWidth = %{public}f, bounds left = "
        "%{public}f, top = %{public}f, right = %{public}f, bottom = %{public}f",
        textWidth, OH_Drawing_RectGetLeft(bounds), OH_Drawing_RectGetTop(bounds),
        OH_Drawing_RectGetRight(bounds), OH_Drawing_RectGetBottom(bounds));
    // 获取边界框坐标，并平移到文本绘制起点
    float left = OH_Drawing_RectGetLeft(bounds) + startX;
    float top = OH_Drawing_RectGetTop(bounds) + startY;
    float right = OH_Drawing_RectGetRight(bounds) + startX;
    float bottom = OH_Drawing_RectGetBottom(bounds) + startY;
    // 设置画笔描边效果并绘制边界框矩形
    OH_Drawing_CanvasAttachPen(canvas, pen);
    OH_Drawing_Rect *measureBounds = OH_Drawing_RectCreate(left, top, right, bottom);
    OH_Drawing_CanvasDrawRect(canvas, measureBounds);
    OH_Drawing_CanvasDetachPen(canvas);
    // 销毁各类对象
    OH_Drawing_RectDestroy(measureBounds);
    OH_Drawing_PenDestroy(pen);
    // 释放矩形对象
    OH_Drawing_RectDestroy(bounds);
    // 释放画刷对象
    OH_Drawing_BrushDestroy(brush);
    // 释放字体对象
    OH_Drawing_FontDestroy(font);

## 示例代码

* [图形绘制（C/C++）](https://gitcode.com/HarmonyOS_Samples/guide-snippets/tree/master/ArkGraphics2D/Drawing/NDKGraphicsDraw)

