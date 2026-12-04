# HarmonyOS标签开发流程

您可以使用HarmonyOS标签服务API实现批量创建和查询HarmonyOS应用标签或元服务标签。

## 前提条件

Software Hardware Synergy API支持Service Account方式和API客户端方式访问，在访问前需[获取服务端API授权](https://developer.huawei.com/consumer/cn/doc/app/agc-help-harmonyoslabel-api-authorize-0000002553919617)。

* HarmonyOS应用：创建HarmonyOS应用标签前，在HarmonyOS 开发者中心创建应用链接，并[配置网址域名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-linking-startupapp#在agc为应用创建关联的网址域名)，确保域名发布状态为"成功"。
* 元服务：创建元服务标签前，请确保您已在HarmonyOS 开发者中心为该元服务[创建元服务链接](https://developer.huawei.com/consumer/cn/doc/atomic-guides/atomic-applinking#section48651523147)，并确保链接状态为"已生效"。

## 创建HarmonyOS标签

您可以调用标签服务API为HarmonyOS应用或元服务[创建HarmonyOS标签](https://developer.huawei.com/consumer/cn/doc/app/agc-help-harmonyoslabel-api-create-0000002382856341)。

## 查询HarmonyOS标签

HarmonyOS应用标签或元服务标签创建成功后，您可以[查询HarmonyOS标签](https://developer.huawei.com/consumer/cn/doc/app/agc-help-harmonyoslabel-api-query-0000002349016172)信息，包含标签名称、标签类型和标签下载路径等内容。

