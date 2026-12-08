# Rcp_QuicIpAddress

> phone 26.0.0+ | 2in1 26.0.0+ | tablet 26.0.0+ | tv 26.0.0+ | car 26.0.1+ | wearable 26.0.0+

## 概述

> phone | 2in1 | tablet | tv | car | wearable

用于存储IP地址的数据结构。

**起始版本：** 26.0.0

**相关模块：** [RemoteCommunication](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/remote-communication-overview)

**所在头文件：** [rcp_quic.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/rcp_quic_h)

## 汇总

> phone | 2in1 | tablet | tv | car | wearable

### 成员变量

> phone | 2in1 | tablet | tv | car | wearable

|名称|描述|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------|
|char [ip](#ip) [[RCP_QUIC_IP_MAX_LEN](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/remote-communication-overview#rcp_quic_ip_max_len)]|用于存储IP地址。长度不超过40字节。|

## 结构体成员变量说明

> phone | 2in1 | tablet | tv | car | wearable

### ip

> phone 26.0.0+ | 2in1 26.0.0+ | tablet 26.0.0+ | tv 26.0.0+ | car 26.0.1+ | wearable 26.0.0+

```cpp
char Rcp_QuicIpAddress::ip[RCP_QUIC_IP_MAX_LEN]
```

**描述**

用于存储IP地址。长度不超过40字节。

