# 更新活动/景点门票

当门票信息发生变更时，如座位变更、入场提醒等，更新钱包中的凭证数据。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/J8zUy3NrQ8ay6M5OY_Nn4g/zh-cn_image_0000002826632931.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EA5E1765C3E621FE4616F6E017EAC20C28EE4BC47334F396BFE5BA572CB2E99)

## 服务端开发

1. 用户进入钱包卡详情页面后，钱包服务器向开发者服务器主动触发[检测更新](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/wallet-rest-api-public#检测更新)。
2. 开发者服务器检测到变化，通知钱包服务器进行[活动/景点门票数据更新](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/wallet-rest-api-ticket#门票数据更新)，钱包服务端给钱包推送更新通知。

