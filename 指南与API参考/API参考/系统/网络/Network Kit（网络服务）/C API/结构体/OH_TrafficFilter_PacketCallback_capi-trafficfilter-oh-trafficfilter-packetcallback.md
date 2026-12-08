# OH_TrafficFilter_PacketCallback

> phone | 2in1 | tablet | tv | car | wearable

```c
typedef OH_TrafficFilter_PacketDecision (*OH_TrafficFilter_PacketCallback)(
    const OH_TrafficFilter_PacketDesc* packet,
    void* userData
)
```

## 概述

> phone | 2in1 | tablet | tv | car | wearable

报文回调函数类型。

**起始版本：** 26.0.1

**相关模块：** [TrafficFilter](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-trafficfilter)

**所在头文件：** [net_trafficfilter_type.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-net-trafficfilter-type-h)

## 汇总

> phone | 2in1 | tablet | tv | car | wearable

### 参数

> phone | 2in1 | tablet | tv | car | wearable

|名称|描述|
|:------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----|
|[const OH_TrafficFilter_PacketDesc](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-trafficfilter-oh-trafficfilter-packetdesc)* packet|报文描述符。|
|void* userData|用户数据。|

### 返回

> phone | 2in1 | tablet | tv | car | wearable

|类型|说明|
|:------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------|
|[OH_TrafficFilter_PacketDecision](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-trafficfilter-oh-trafficfilter-packetdecision)|报文处理决策（接受或丢弃）。|

