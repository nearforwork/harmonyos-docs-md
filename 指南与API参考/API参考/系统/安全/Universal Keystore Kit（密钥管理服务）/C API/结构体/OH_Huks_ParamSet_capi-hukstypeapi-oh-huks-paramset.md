# OH_Huks_ParamSet

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

```c
struct OH_Huks_ParamSet {...}
```

## 概述

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

定义参数集的结构体类型。

**起始版本：** 9

**相关模块：** [HuksTypeApi](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-hukstypeapi)

**所在头文件：** [native_huks_type.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-native-huks-type-h)

## 汇总

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

### 成员变量

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

|名称|描述|
|:--------------------------------------------------------------------------------------------------------------------------------|:--------|
|uint32_t paramSetSize|参数集的内存大小。|
|uint32_t paramsCnt|参数的个数。|
|struct [OH_Huks_Param](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-hukstypeapi-oh-huks-param) params[]|参数数组。|

