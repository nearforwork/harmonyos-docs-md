# 删除活动/景点门票

用户主动删除，将门票从钱包中移除。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/DjTp16H0TkmG_TB0lnCHjA/zh-cn_image_0000002805986754.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF7F130F31538E33D5ECB921768B34584EB17AAD8AAAE8ADF5BCCE91002BAC78)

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

