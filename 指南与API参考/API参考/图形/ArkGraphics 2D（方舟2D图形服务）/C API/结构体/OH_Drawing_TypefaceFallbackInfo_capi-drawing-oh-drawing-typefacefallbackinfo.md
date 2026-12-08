# OH_Drawing_TypefaceFallbackInfo

> phone 26.0.1+ | 2in1 26.0.1+ | tablet 26.0.1+ | tv 26.0.1+ | car 26.0.1+ | wearable 26.0.1+

```c
typedef struct {...} OH_Drawing_TypefaceFallbackInfo
```

## 概述

> phone | 2in1 | tablet | tv | car | wearable

定义字体回退信息的结构体，包含一组使用相同回退字体的字形数组。

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 26.0.1

**相关模块：** [Drawing](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drawing)

**所在头文件：** [drawing_font.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drawing-font-h)

## 汇总

> phone | 2in1 | tablet | tv | car | wearable

### 成员变量

> phone | 2in1 | tablet | tv | car | wearable

|名称|描述|
|:----------------------------------------------------------------------------------------------------------------------------------|:----------------------------------|
|[OH_Drawing_Typeface](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drawing-oh-drawing-typeface) *typeface|指向匹配到的字体对象的指针。 **起始版本：** 26.0.1|
|uint16_t *glyphIds|指向字形ID数组的指针。 **起始版本：** 26.0.1|
|uint32_t glyphCount|字形ID数组glyphIds的大小。 **起始版本：** 26.0.1|

