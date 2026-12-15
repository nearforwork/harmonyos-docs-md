# 更新通用凭证

当通用凭证信息发生变更时，如预约时间变更、状态更新等，更新钱包中的凭证数据。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/sWsQTsZRTuSfuOKTth1M-Q/zh-cn_image_0000002834386443.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=141013EA37B3DF8E9EC20C7973659BBE8D813196AB5A23F97619B430E0AE5C59)

## 服务端开发

1. 用户进入钱包卡详情页面后，钱包服务器向开发者服务器主动触发[检测更新](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/wallet-rest-api-public#检测更新)。
2. 开发者服务器检测到变化，通知钱包服务器进行[通用凭证数据更新](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/wallet-rest-api-generalcard#通用凭证数据更新)，钱包服务端给钱包推送更新通知。

