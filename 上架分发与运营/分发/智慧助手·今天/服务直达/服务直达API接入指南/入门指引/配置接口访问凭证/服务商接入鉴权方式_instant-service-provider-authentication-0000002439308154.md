# 服务商接入鉴权方式

服务商代理商家元服务接入服务直达前，需先**[与商家建立授权关系](https://developer.huawei.com/consumer/cn/doc/SPPartnerCenter-develop-Guides/obtain-authorization-0000002554235493)**。"授权权限集"中须包含 "应用开发与发布管理" 或 "运营管理" 权限之一，方可代理该商家进行元服务的接入与配置。

服务商代理接入服务直达的鉴权方式为 Service Account 鉴权。

代调用流程

代调用华为开放服务的关键流程：

1. 服务商创建第三方平台时，在"权限集"列表页面，勾选代商家开发元服务的权限集"应用开发与发布管理" 或"运营管理"。详情请参见[创建第三方平台](https://developer.huawei.com/consumer/cn/doc/SPPartnerCenter-develop-Guides/create-platform-0000002523075512)。
2. 商家在授权页面授权服务商"运营管理"权限集。详情请参见[商家确认授权](https://developer.huawei.com/consumer/cn/doc/SPPartnerCenter-develop-Guides/confirm-authorization-0000002523235598)。
3. 创建服务账号秘钥文件，生成JWT Token
4. 服务商调用服务直达相关API。

**创建服务账号秘钥文件**

1. 第三方平台 -> 开发配置 -> 开发资料设置，点击管理。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/iv40vUGERxGZviHyzMQ6bg/zh-cn_image_0000002844028005.png?HW-CC-KV=V1&HW-CC-Date=20261225T013630Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFE73C412653448713ACF646EE7A221A25FDFE0BB08118E486F38F369A2D447F "单击放大")

2. 点击创建凭证，操作类型选择已有第三方平台，点击生成公私钥，点击添加并下载JSON，保存生成的服务账号秘钥文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/n6w_y22wTrOwkCF_jZeWyQ/zh-cn_image_0000002815988224.png?HW-CC-KV=V1&HW-CC-Date=20261225T013630Z&HW-CC-Expire=31536000000&HW-CC-Sign=B60A115B45717130439E32D82EDE91EC0A019B9B8137BEB67F32B6DA1858599B "单击放大")

申请的服务账号密钥样例文件形式可参考（文件内容已经经过脱敏处理）：

```screen
{
    "key_id": "*****",
    "private_key": "-----BEGIN PRIVATE KEY-----\nMIIJQgIBADANBgkqhkiG9w0BAQEFAASCCSwwggkoAgEAAoICAQCKw6kJKtCh7qmMvp1u1dI27z2TKZrPOzHbQaXO/Eez0AWZ2EN+ouF496R3pfo7fQXC1XOT/YTbVC4DNZwWSMA54fu3/AOCY9Zzyi46OK*****==\n-----END PRIVATE KEY-----\n",
    "sub_account": "*****",
    "auth_uri": "https://oauth-login.cloud.huawei.com/oauth2/v3/authorize",
    "token_uri": "https://oauth-login.cloud.huawei.com/oauth2/v3/token",
    "auth_provider_cert_uri": "https://oauth-login.cloud.huawei.com/oauth2/v3/certs",
    "client_cert_uri": "https://oauth-login.cloud.huawei.com/oauth2/v3/x509?client_id="
}
```

**生成JWT Header数据**

根据服务账号密钥文件中的key_id（对应示例中的kid）字段拼接以下JSON体，对JSON体进行BASE64编码。

**示例**

```screen
{
  "kid": "*****",
  "typ": "JWT",
  "alg": "PS256"
}
```

|字段名|描述|
|:--|:-----------------|
|kid|服务账号密钥文件中key_id字段。|
|typ|数据类型，固定为：JWT。|
|alg|算法类型，固定为：PS256。|

**生成JWT Payload数据**

根据服务账号密钥文件中的sub_account（对应示例中的iss）字段拼接以下JSON体，对JSON体进行BASE64编码。

**示例**

```screen
{
  "aud": "https://oauth-login.cloud.huawei.com/oauth2/v3/token",
  "iss": "*****",
  "exp": 1581410664,
  "iat": 1581407064
}
```

|字段名|描述|
|:--|:---------------------------------------------------------|
|iss|服务账号密钥文件中sub_account字段，标识数据生成者。|
|aud|固定为：https://oauth-login.cloud.huawei.com/oauth2/v3/token。|
|iat|JWT签发UTC时间戳，为自UTC时间1970年1月1日00:00:00的秒数（您的服务器时间需要校准为标准时间）。|
|exp|JWT到期UTC时间戳，比iat晚3600秒。|

**生成JWT Token**

将完成BASE64编码后的Header字符串与Payload字符串，通过"."进行连接，可在业务应用中，使用服务账号密钥文件中的private_key（华为不进行存储，请您妥善保管），通过SHA256withRSA/PSS算法对拼接的字符串签名。

至此，服务账号鉴权令牌JWT Token的生成已完成。更详细的生成方式可参见[生成服务帐号鉴权令牌](https://developer.huawei.com/consumer/cn/doc/HMSCore-Guides/open-platform-service-account-0000001053509221)。

**鉴权Header字段说明**

|参数|是否必选|参数类型|描述|
|:------------|:---|:---------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------|
|Authorization|是|String|通过[接口访问凭证](https://developer.huawei.com/consumer/cn/doc/service/instant-service-access-credentials-0000002438476396)获取的鉴权令牌。 Bearer后面拼接空格，再拼接获取的鉴权信息（JWT Token）。|
|appId|是|String(64)|在创建应用后，由华为开发者联盟为应用分配的唯一标识。参数取值详见[查看应用基本信息](https://developer.huawei.com/consumer/cn/doc/app/agc-help-view-app-info-0000002282674569)中的应用-APP ID。|

**请求示例**

```screen
GET https://connect-api.cloud.huawei.com/api/ability-platform-connect/hag-developer/v1/venues?venueId=1773242566167455872
Authorization: Bearer eyJr*****OiIx---****.eyJh*****iJodHR--***.QRod*****4Gp---****
Content-Type: application/json;charset=UTF-8
appId: 5981*****5845
```

