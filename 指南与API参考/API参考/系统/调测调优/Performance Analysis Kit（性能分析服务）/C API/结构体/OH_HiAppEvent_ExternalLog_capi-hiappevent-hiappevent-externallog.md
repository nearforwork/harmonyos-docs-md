# OH_HiAppEvent_ExternalLog

> phone 26.0.1+ | 2in1 26.0.1+ | tablet 26.0.1+ | tv 26.0.1+ | car 26.0.1+ | wearable 26.0.1+

```c
typedef struct OH_HiAppEvent_ExternalLog {...} OH_HiAppEvent_ExternalLog
```

## 概述

> phone | 2in1 | tablet | tv | car | wearable

OH_HiAppEvent_ExternalLog结构体用于描述external_log故障文件信息，包含文件路径，文件生成时间戳，文件大小和系统事件类型。

**起始版本：** 26.0.1

**相关模块：** [HiAppEvent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-hiappevent)

**所在头文件：** [hiappevent.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-hiappevent-h)

## 汇总

> phone | 2in1 | tablet | tv | car | wearable

### 成员变量

> phone | 2in1 | tablet | tv | car | wearable

|名称|描述|
|:-----------------------------------------------------------------------------------------------------------------------------------------|:-----------|
|const char* filePath|故障文件路径。|
|long long generationTs|故障文件生成时间戳。|
|long fileSize|故障文件大小，单位KB。|
|[OH_HiAppEvent_SysEvent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-hiappevent-h#oh_hiappevent_sysevent) event|系统事件类型。|

