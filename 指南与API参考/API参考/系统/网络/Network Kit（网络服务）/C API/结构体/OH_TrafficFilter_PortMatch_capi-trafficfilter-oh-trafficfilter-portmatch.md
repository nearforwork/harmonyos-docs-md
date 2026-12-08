# OH_TrafficFilter_PortMatch

> phone | 2in1 | tablet | tv | car | wearable

```c
typedef struct OH_TrafficFilter_PortMatch {...} OH_TrafficFilter_PortMatch
```

## 概述

> phone | 2in1 | tablet | tv | car | wearable

端口匹配条件。

**起始版本：** 26.0.0

**相关模块：** [TrafficFilter](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-trafficfilter)

**所在头文件：** [net_trafficfilter_type.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-net-trafficfilter-type-h)

## 汇总

> phone | 2in1 | tablet | tv | car | wearable

### 成员变量

> phone | 2in1 | tablet | tv | car | wearable

|名称|描述|
|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|[OH_TrafficFilter_PortMatchType](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-net-trafficfilter-type-h#oh_trafficfilter_portmatchtype) type|匹配类型。 **起始版本：** 26.0.0|
|bool invert|是否反转匹配结果。true表示反转匹配结果，false表示不反转匹配结果。 **起始版本：** 26.0.0|
|union value|匹配规则。 （uint16_t single、[OH_TrafficFilter_PortRange](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-trafficfilter-oh-trafficfilter-portrange) range、[OH_TrafficFilter_PortMulti](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-trafficfilter-oh-trafficfilter-portmulti) multi）|

