# 运动健康服务接口调用与数据常见问题

**Q：Health Service Kit接口是否支持在子线程调用？**

**A**：Health Service Kit接口，仅支持在主线程中调用，不支持在子线程中调用，否则getAuthorizations接口会报错："Failed to get authorization. Code: 1, message: System internal error. Now pid 62571 is not equal to tid 62682"。

**Q：提供了哪些运动健康数据？**

**A** ：运动健康服务提供了一系列运动和健康数据类型，主要分三组：[采样数据](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-samplepoint)、[锻炼记录数据](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-exercisesequence)、[健康记录数据](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-healthsequence)。

