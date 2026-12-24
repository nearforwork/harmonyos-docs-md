# 删除出行凭证

用户主动删除，将出行凭证从钱包中移除。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/Fcg4V-2LTFGamYSjkoSqhw/zh-cn_image_0000002812586368.png?HW-CC-KV=V1&HW-CC-Date=20261221T083059Z&HW-CC-Expire=31536000000&HW-CC-Sign=FED26936F98D965BBF22E3EAC31D2F2BAEADE6C69D344F05193561EB861C6264)

## 服务端开发

删除出行凭证的场景主要分为如下两个场景：

* **钱包侧触发删除**

  用户在钱包App中手动删除（包括恢复出厂、退出账号等场景）。
* **开发者客户端侧触发删除**

  用户在开发者客户端中手动删除，开发者客户端请求开发者服务器触发删除。

服务端开发参考[出行凭证更新](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/wallet-rest-api-travel#出行凭证数据更新)，采用PATCH方式进行局部更新，请求体如下：

```json
{
  "fields": {
    "status": {
      "state": "expired"
    }
  }
}
```

