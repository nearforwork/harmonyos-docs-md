# 更新活动/景点门票

当门票信息发生变更时，如座位变更、入场提醒等，更新钱包中的凭证数据。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/05wLv9SLT6yPZEMdl6poWQ/zh-cn_image_0000002834386443.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=6908C332E9966356074BF1F32EE001CCD2A5EEC40DB36752CB50074503C9CF2F)

## 服务端开发

1. 用户进入钱包卡详情页面后，钱包服务器向开发者服务器主动触发[检测更新](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/wallet-rest-api-public#检测更新)。
2. 开发者服务器检测到变化，通知钱包服务器进行[活动/景点门票数据更新](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/wallet-rest-api-ticket#门票数据更新)，钱包服务端给钱包推送更新通知。

