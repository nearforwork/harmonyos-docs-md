# OH_TrafficFilter_PortMulti

> phone | 2in1 | tablet | tv | car | wearable

```c
typedef struct OH_TrafficFilter_PortMulti {...} OH_TrafficFilter_PortMulti
```

## 概述

> phone | 2in1 | tablet | tv | car | wearable

多端口匹配的端口匹配值。

**起始版本：** 26.0.0

**相关模块：** [TrafficFilter](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-trafficfilter)

**所在头文件：** [net_trafficfilter_type.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-net-trafficfilter-type-h)

## 汇总

> phone | 2in1 | tablet | tv | car | wearable

### 成员变量

> phone | 2in1 | tablet | tv | car | wearable

|名称|描述|
|:----------------------------------------------------|:-------------------------|
|uint32_t portCount|数组中的端口数量。 **起始版本：** 26.0.0|
|uint16_t ports[OH_TRAFFICFILTER_MAX_MULTI_PORT_COUNT]|端口数组。 **起始版本：** 26.0.0|

