# OH_TrafficFilter_PacketCopyMode

> phone | 2in1 | tablet | tv | car | wearable

```c
typedef enum OH_TrafficFilter_PacketCopyMode {...} OH_TrafficFilter_PacketCopyMode
```

## 概述

> phone | 2in1 | tablet | tv | car | wearable

报文复制模式枚举。

**起始版本：** 26.0.1

**相关模块：** [TrafficFilter](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-trafficfilter)

**所在头文件：** [net_trafficfilter_type.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-net-trafficfilter-type-h)

## 汇总

> phone | 2in1 | tablet | tv | car | wearable

### 枚举项

> phone | 2in1 | tablet | tv | car | wearable

|名称|说明|
|:------------------------------------|:-------------------------|
|OH_TRAFFICFILTER_COPY_MODE_META = 0|仅复制元数据（不复制报文数据）。|
|OH_TRAFFICFILTER_COPY_MODE_HEADER = 1|仅复制报文头部（由packetCopyLen指定）。|
|OH_TRAFFICFILTER_COPY_MODE_FULL = 2|复制整个报文。|
|OH_TRAFFICFILTER_COPY_MODE_MAXLEN = 3|复制指定最大长度的报文。|

