# 更新活动/景点门票

当门票信息发生变更时，如座位变更、入场提醒等，更新钱包中的凭证数据。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/j9Rvgk0FQZSPXCLFr37PhQ/zh-cn_image_0000002829708337.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C35C8C6E5182E1627E3BBADF7012627A13F6D710C820E9A8933C3E296852F8D)

## 服务端开发

1. 用户进入钱包卡详情页面后，钱包服务器向开发者服务器主动触发[检测更新](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/wallet-rest-api-public#检测更新)。
2. 开发者服务器检测到变化，通知钱包服务器进行[活动/景点门票数据更新](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/wallet-rest-api-ticket#门票数据更新)，钱包服务端给钱包推送更新通知。

