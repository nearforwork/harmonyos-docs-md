# 更新通用凭证

当通用凭证信息发生变更时，如预约时间变更、状态更新等，更新钱包中的凭证数据。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/899GMKB6TriRD3BWKgNnJw/zh-cn_image_0000002815739320.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E509F02973DCF4D1D25F1FA4A4474817509D94A7AA2E290CA2F1EA821E234CE)

## 服务端开发

1. 用户进入钱包卡详情页面后，钱包服务器向开发者服务器主动触发[检测更新](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/wallet-rest-api-public#检测更新)。
2. 开发者服务器检测到变化，通知钱包服务器进行[通用凭证数据更新](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/wallet-rest-api-generalcard#通用凭证数据更新)，钱包服务端给钱包推送更新通知。

