# 端侧应用配置

可下载并参考[示例代码-客户端](https://gitcode.com/HarmonyOS_Samples/payment-kit-sample-code-clientdemo-arkts)，以此来快速的完成商户端侧应用开发环境的构建。

通过下载示例代码或商户自行创建端侧应用后，需完成以下配置：

* 配置bundleName

* 配置应用属性

## 配置bundleName

在HarmonyOS应用/元服务"AppScope/app.json5"下的**bundleName** 配置需要与开发者在[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)中[创建应用](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/agc-help-create-app-0000002247955506)时的包名保持一致。

配置内容示例如下：

```json
{
  "app": {
    "bundleName": "com.huawei.******.******.demo"
  }
}
```

## 配置应用属性

在HarmonyOS应用/元服务"entry/src/main/module.json5"文件中**module** 的**metadata** 节点下增加**client_id** 和**app_id**属性配置。

配置内容示例如下：

```json
{
    "module": {
        "metadata": [
            {
                "name": "app_id",
                "value": "..."
            },
            {
                "name": "client_id",
                "value": "..."
            }
        ]
    }
}
```

* 其中**app_id** 的value值为应用的APP ID（在[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)平台点击"开发者管理"，选择"ID、证书和Profile > APP ID"，在APP ID列表页面点击应用名称，进入应用详情页面，获取"APP ID"的值），详见下图的**标号1**处。

* 其中**client_id** 的value值为应用的OAuth 2.0客户端ID（在[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)平台"开发者管理"，选择"ID、证书和Profile > APP ID"，在APP ID列表页面点击应用名称，进入应用详情页面，获取"OAuth 2.0客户端ID（凭据）：Client ID"的值），详见下图的**标号2**处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/WpM16rmdTg25FhviUW3xgw/zh-cn_image_0000002798152846.png?HW-CC-KV=V1&HW-CC-Date=20261130T072732Z&HW-CC-Expire=31536000000&HW-CC-Sign=850572FF86689ADEC1F5F92A14668D7358214E394E80CC79EDADC6D0B3B349CC)

