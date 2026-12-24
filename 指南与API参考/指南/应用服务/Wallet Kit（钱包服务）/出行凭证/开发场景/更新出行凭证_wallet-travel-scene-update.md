# 更新出行凭证

当出行凭证信息发生变更时，如登机口变更、延误信息等，更新钱包中的凭证数据。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/JN7Ch-IwSJ69jia3Wsk3zA/zh-cn_image_0000002840626223.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EC686FDD0A4EDB31D212CB30DA5479ACC51EFD0B232099F203C1B5A1EDC6BE9)

## 服务端开发

1. 用户进入钱包卡详情页面后，钱包服务器向开发者服务器主动触发[检测更新](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/wallet-rest-api-public#检测更新)。
2. 开发者服务器检测到变化，通知钱包服务器进行[出行凭证数据更新](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/wallet-rest-api-travel#出行凭证数据更新)，钱包服务端给钱包推送更新通知。

