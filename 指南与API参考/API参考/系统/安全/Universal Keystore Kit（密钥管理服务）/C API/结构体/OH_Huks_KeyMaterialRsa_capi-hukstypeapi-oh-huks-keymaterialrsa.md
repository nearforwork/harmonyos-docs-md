# OH_Huks_KeyMaterialRsa

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

```c
struct OH_Huks_KeyMaterialRsa {...}
```

## 概述

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

定义RSA密钥的结构体类型。

**起始版本：** 9

**相关模块：** [HuksTypeApi](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-hukstypeapi)

**所在头文件：** [native_huks_type.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-native-huks-type-h)

## 汇总

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

### 成员变量

> phone | 2in1 | tablet | tv | car | wearable | lite_wearable

|名称|描述|
|:-------------------------------------------------------------------------------------------------------------------------------------|:-------------|
|enum [OH_Huks_KeyAlg](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-native-huks-type-h#oh_huks_keyalg) keyAlg|密钥的算法类型。|
|uint32_t keySize|密钥的长度，单位：Bit。|
|uint32_t nSize|n值的长度，单位：Byte。|
|uint32_t eSize|e值的长度，单位：Byte。|
|uint32_t dSize|d值的长度，单位：Byte。|

