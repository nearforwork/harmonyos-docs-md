# 删除通用凭证

用户主动删除，将通用凭证从钱包中移除。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/WD6otaWuRN2NX9mM7c1aew/zh-cn_image_0000002829748279.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED981119D2A37F3D63BA9C289730A2E7A6AC22D4A4F70238574780037262465E)

## 服务端开发

删除通用凭证的场景主要分为如下两个场景：

* **钱包侧触发删除**

  用户在钱包App中手动删除（包括恢复出厂、退出账号等场景）。
* **开发者客户端侧触发删除**

  用户在开发者客户端中手动删除，开发者客户端请求开发者服务器触发删除。

服务端开发参考[通用凭证更新](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/wallet-rest-api-generalcard#通用凭证数据更新)，采用PATCH方式进行局部更新，请求体如下：

```json
{
  "fields": {
    "status": {
      "state": "expired"
    }
  }
}
```

