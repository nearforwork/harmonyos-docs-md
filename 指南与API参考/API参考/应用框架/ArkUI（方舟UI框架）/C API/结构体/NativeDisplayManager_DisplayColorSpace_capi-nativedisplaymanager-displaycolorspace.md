# NativeDisplayManager_DisplayColorSpace

> phone 14+ | 2in1 14+ | tablet 14+ | tv 19+ | car 26.0.1+ | wearable 18+

```c
typedef struct {...} NativeDisplayManager_DisplayColorSpace
```

## 概述

> phone | 2in1 | tablet | tv | car | wearable

显示设备支持的色域类型信息。

**起始版本：** 14

**相关模块：** [OH_DisplayManager](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-displaymanager)

**所在头文件：** [oh_display_info.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h)

## 汇总

> phone | 2in1 | tablet | tv | car | wearable

### 成员变量

> phone | 2in1 | tablet | tv | car | wearable

|名称|描述|
|:------------------------|:------------------|
|uint32_t colorSpaceLength|显示设备支持的色域类型数量。|
|uint32_t* colorSpaces|指向显示设备支持的色域类型数组的指针。|

