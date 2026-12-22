# 天气数据错误码及未返回问题排查与解决

## 1011900001错误码问题

### 问题现象

常见的查询天气数据失败的场景如下，该如何解决？

在使用weatherService获取天气信息时，报1011900001错误码。

### 定位过程

查询错误码含义，检查是否已在HarmonyOS 开发者中心平台开通天气服务和相关权限。

### 分析结论

1011900001表示未开通天气服务，或者应用签名配置不正确；

### 修改建议

开发前请先参考[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)完成基本准备工作及指纹配置，并在HarmonyOS 开发者中心平台上开通天气服务相关功能。接口调用过程中，天气服务会对您的Profile文件进行鉴权，所以在开发应用之前，您需要按照调试HarmonyOS应用的流程，申请并[配置调试签名信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing)；在发布应用之前，要按照[发布HarmonyOS应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-app-0000002271695230)的流程，申请并配置正式签名信息。

## 天气数据未返回问题

### 问题现象

请求了分钟级降水预报/天气预警/潮汐，未返回任何数据。

### 定位过程

请求没有返回数据，确认区域当时是否有短时降水、天气预警发布、潮汐站点。

### 分析结论

如果查询区域当时无短时降水、无天气预警发布或预警已经解除、无潮汐站点时，没有数据返回属于正常现象。

### 修改建议

获取用户当前位置的天气数据需要调用位置服务，需要申请[位置权限](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/weather-service-preparations#可选申请位置权限)。如果查询区域当时无短时降水、无天气预警发布或预警已经解除、无潮汐站点时，没有数据返回属于正常现象。

