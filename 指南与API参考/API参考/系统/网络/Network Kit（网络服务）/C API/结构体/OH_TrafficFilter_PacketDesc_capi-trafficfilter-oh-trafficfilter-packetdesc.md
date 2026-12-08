# OH_TrafficFilter_PacketDesc

> phone | 2in1 | tablet | tv | car | wearable

```c
typedef struct OH_TrafficFilter_PacketDesc {...} OH_TrafficFilter_PacketDesc
```

## 概述

> phone | 2in1 | tablet | tv | car | wearable

报文描述符。

**起始版本：** 26.0.1

**相关模块：** [TrafficFilter](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-trafficfilter)

**所在头文件：** [net_trafficfilter_type.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-net-trafficfilter-type-h)

## 汇总

> phone | 2in1 | tablet | tv | car | wearable

### 成员变量

> phone | 2in1 | tablet | tv | car | wearable

|名称|描述|
|:--------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------|
|uint32_t packetId|报文ID（报文到达netfilter（Network Filter，网络过滤器）时由内核分配）。|
|uint8_t protocol|协议类型。|
|[OH_TrafficFilter_IPAddress](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-trafficfilter-oh-trafficfilter-ipaddress) srcIp|源IP地址（支持IPv4和IPv6）。|
|uint16_t srcPort|源端口。|
|[OH_TrafficFilter_IPAddress](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-trafficfilter-oh-trafficfilter-ipaddress) dstIp|目的IP地址（支持IPv4和IPv6）。|
|uint16_t dstPort|目的端口。|
|uint32_t packetLen|报文长度。|
|uint8_t* data|报文数据指针（用户可修改，内存由系统管理，**仅在回调期间有效，回调返回后不可再访问该指针**）。|
|void* userData|用户数据（在回调中使用）。|

