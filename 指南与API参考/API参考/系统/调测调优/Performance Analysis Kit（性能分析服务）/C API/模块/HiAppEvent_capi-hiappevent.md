# HiAppEvent

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

## 概述

> phone | 2in1 | tablet | tv | car | wearable

HiAppEvent模块提供应用事件打点功能。为应用提供事件打点功能，记录故障、统计、安全、用户行为等运行过程中上报的事件。通过事件信息，可以分析应用程序的运行状态。
> 注意
>
> 本模块的部分接口涉及I/O操作，调用耗时与设备I/O性能相关，在部分设备上可能耗时较长。为避免阻塞主线程、造成应用卡顿，建议在子线程中调用相关接口。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**起始版本：** 8

## 文件汇总

> phone | 2in1 | tablet | tv | car | wearable

|名称|描述|
|:--------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|[hiappevent.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-hiappevent-h)|HiAppEvent模块的应用事件打点函数定义。在执行应用事件打点之前，开发者必须先构造一个参数列表对象来存储输入的事件参数，并指定事件领域、事件名称和事件类型。 事件领域：用于标识事件打点的领域的字符串。 事件名称：用于标识事件打点的名称的字符串。 事件类型：故障、统计、安全、行为。 参数列表：用于存储事件参数的链表，每个参数由参数名和参数值组成。|
|[hiappevent_cfg.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-hiappevent-cfg-h)|定义事件打点配置函数的所有配置项名称。如果开发者想要对应用事件打点功能进行配置，可以直接使用配置项常量。|
|[hiappevent_event.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-hiappevent-event-h)|定义所有预定义事件的事件名称。除了与特定应用关联的自定义事件之外，开发者还可以使用预定义事件进行打点。|
|[hiappevent_param.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-hiappevent-param-h)|定义所有预定义事件的参数名称。除了与特定应用关联的自定义事件之外，开发者还可以使用预定义事件进行打点。|

