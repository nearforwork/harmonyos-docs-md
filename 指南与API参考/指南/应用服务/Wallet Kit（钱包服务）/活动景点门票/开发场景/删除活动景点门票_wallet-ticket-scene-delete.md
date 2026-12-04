# 删除活动/景点门票

用户主动删除，将门票从钱包中移除。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/BMOO22AYSNGe1vriZzgZCA/zh-cn_image_0000002826512991.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=83E1F8D73E5ABAAAAD398395EB699D5A7067C3A82E338FA67A304AEC7FB05FA2)

## 服务端开发

删除活动/景点门票的场景主要分为如下两个场景：

* **钱包侧触发删除**

  用户在钱包App中手动删除（包括恢复出厂、退出账号等场景）。
* **开发者客户端侧触发删除**

  用户在开发者客户端中手动删除，开发者客户端请求开发者服务器触发删除。

服务端开发参考[活动/景点门票更新](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/wallet-rest-api-ticket#门票数据更新)，采用PATCH方式进行局部更新，请求体如下：

```json
{
  "fields": {
    "status": {
      "state": "expired"
    }
  }
}
```

