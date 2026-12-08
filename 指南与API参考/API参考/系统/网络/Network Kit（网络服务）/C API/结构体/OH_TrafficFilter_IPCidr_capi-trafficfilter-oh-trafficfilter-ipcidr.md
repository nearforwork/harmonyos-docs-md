# OH_TrafficFilter_IPCidr

> phone | 2in1 | tablet | tv | car | wearable

```c
typedef struct OH_TrafficFilter_IPCidr {...} OH_TrafficFilter_IPCidr
```

## 概述

> phone | 2in1 | tablet | tv | car | wearable

CIDR（Classless Inter-Domain Routing，无类别域间路由）匹配的IP匹配值。

**起始版本：** 26.0.0

**相关模块：** [TrafficFilter](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-trafficfilter)

**所在头文件：** [net_trafficfilter_type.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-net-trafficfilter-type-h)

## 汇总

> phone | 2in1 | tablet | tv | car | wearable

### 成员变量

> phone | 2in1 | tablet | tv | car | wearable

|名称|描述|
|:-------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------|
|[OH_TrafficFilter_IPAddress](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-trafficfilter-oh-trafficfilter-ipaddress) base|CIDR（无类别域间路由）块的基IP地址。 **起始版本：** 26.0.0|
|uint8_t prefixLen|CIDR前缀长度，表示网络掩码中前导1的位数（如24表示子网掩码255.255.255.0）。 **起始版本：** 26.0.0|

