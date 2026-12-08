# OH_TrafficFilter_TCPFlagsMatch

> phone | 2in1 | tablet | tv | car | wearable

```c
typedef struct OH_TrafficFilter_TCPFlagsMatch {...} OH_TrafficFilter_TCPFlagsMatch
```

## 概述

> phone | 2in1 | tablet | tv | car | wearable

TCP标志位匹配条件。仅对TCP协议有效。

**起始版本：** 26.0.1

**相关模块：** [TrafficFilter](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-trafficfilter)

**所在头文件：** [net_trafficfilter_type.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-net-trafficfilter-type-h)

## 汇总

> phone | 2in1 | tablet | tv | car | wearable

### 成员变量

> phone | 2in1 | tablet | tv | car | wearable

|名称|描述|
|:---------------|:------------------------------------------------|
|bool enable|是否启用TCP标志位匹配，true表示启用TCP标志位匹配，false表示不启用TCP标志位匹配。|
|uint8_t flagMask|标志位掩码（指定检查的标志位）。|
|uint8_t flagComp|标志位比较值（标志位比对值）。|

