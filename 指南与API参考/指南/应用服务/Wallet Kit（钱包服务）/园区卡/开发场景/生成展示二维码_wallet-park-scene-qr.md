# 生成展示二维码

用户可以通过钱包动态展示的二维码，实现支付功能，同时支持实时通知扫码结果并刷新页面。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/ShRMbzCDQCSTxurLmoTmWg/zh-cn_image_0000002840626217.png?HW-CC-KV=V1&HW-CC-Date=20261221T083059Z&HW-CC-Expire=31536000000&HW-CC-Sign=18478A7475EE08C97A72265A64564BC89BFAA1C6704160756845DC4D92C391BB)

## 服务端开发

接入Wallet Kit服务时，若选择动态二维码方式，开发者服务器需要实现以下服务器接口，以便钱包实时请求二维码，并支持扫码后跳转到结果页。

1. 用户操作钱包进入刷卡页，请求开发者服务器[申请二维码](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/wallet-rest-api-park#申请二维码)。
2. 钱包使用二维码进行扫码，开发者服务器[通知扫码结果](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/wallet-rest-api-park#通知扫码结果)给钱包服务器，钱包进行扫码结果刷新。

