# 更新酒店房卡

当用户更换房间时，更新钱包中的房卡数据，自动同步为新房间号，无需重新开卡。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/Sedt9xhNSaiXOQGbyB1n-Q/zh-cn_image_0000002843859099.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=785AB6507C890775733AFD32C7533BD0F284CBA79A592199D52C942BA395FD43)

## 服务端开发

1. 用户进入钱包卡详情页面后，钱包服务器向开发者服务器主动触发[酒店房卡检测更新](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/wallet-rest-api-hotel#酒店房卡检测更新)（每日最多一次）。
2. 开发者服务器检测到变化，通知钱包服务器进行[酒店房卡数据更新](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/wallet-rest-api-hotel#酒店房卡数据更新)。

