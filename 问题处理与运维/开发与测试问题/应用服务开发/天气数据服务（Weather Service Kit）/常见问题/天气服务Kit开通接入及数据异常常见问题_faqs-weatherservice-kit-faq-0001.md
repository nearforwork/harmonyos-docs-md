# 天气服务Kit开通接入及数据异常常见问题

**Q：依据修改建议，在HarmonyOS 开发者中心中，选不到开通"天气服务"能力开关，无法开通天气服务，是什么原因？**

**A：** [天气服务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/weather-service-preparations#开通天气服务)当前仅面向系统应用开放。

**Q：Weather Service Kit小时数据HourlyWeather里面的空气质量aqi数据为空，文档里面有这个字段，但是实际发现没返回数据。**

**A：** [HourlyWeather](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/weather-service-weatherservice#hourlyweather)里面的空气质量aqi为可选项，是可能为空的，不是必有数据项。

**Q：三方应用根据文档接入Weather Service Kit后无法使用，文档与实际开放策略不符，是什么原因？**

**A：** [Weather Service Kit](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/weather-service-introduction#约束与限制)当前仅面向系统应用开放，暂不向三方应用开放。文档需要面向系统内置应用、厂商定制应用等开放，这部分开发者确实需要接入Weather Service Kit，所以文档需要保留。

