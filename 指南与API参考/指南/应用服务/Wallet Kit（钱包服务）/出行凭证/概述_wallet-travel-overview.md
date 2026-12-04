# 概述

出行凭证即在用户购买机票或车票后所产生的电子乘车凭据，用户可在华为钱包中方便查看。

## 系统架构

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/7KgkRtc4TcG5UDBvAwCvHw/zh-cn_image_0000002826512985.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF2F85E79982E83E6843FC2E36C627ED0DF857B65FA2AD29CB3822B1B73B6452)

|角色|说明|
|:------------|:--------------------------|
|开发者服务器|负责卡片管理的云侧实现。|
|Wallet Kit服务器|提供服务器接口，用于开发者进行云云对接，推送卡片数据。|
|受理端POS|提供扫码能力。|
|开发者客户端|负责卡片管理的端侧实现。|
|钱包App|实现数字卡片业务能力。|
|Wallet Kit框架|提供Wallet Kit对外接口。|

## UI设计

### 出行凭证开通

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/oBacIOt4Sqa0PcUrd-CndQ/zh-cn_image_0000002826632939.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=73AE3FB88DB9602B8A6531B592ACF2CD012E220CFE400056B69CBA5FB3591A01)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/jGSkIX75RYWcLLPTRHKB-g/zh-cn_image_0000002826512999.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FB28640699BDEBC0E28A0A26308631EC40AF73F02C6CE4D044A6336D3CC4A7F)

### 出行凭证展示

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/wyzCXncpT26kcfRawa6neQ/zh-cn_image_0000002798153002.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1D7856F04EC912B5B9970DC5809665F33F1C528C05FDB7A841BD04B1DF63AC6)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/RIXpy2ySS0KJDl5XJ7yLVg/zh-cn_image_0000002797993074.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=47B7021419400FD6CB7E5B7D05A7A786DDC0BA3B63B72223D27816D368C48A1C)

## 接入流程

开发者可以参考以下接入流程，完成出行凭证业务相关准备及场景化能力开发。

|序号|步骤|说明|
|:-|:-------------|:---------------------------------------------------------------------------------------------------------------------------|
|1|应用开发准备|请先参考[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)完成基本准备工作和指纹配置，再继续以下开发活动。|
|2|创建Wallet Kit服务|参考开发准备，[创建Wallet Kit服务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-travel-prepare#创建wallet-kit服务)。|
|3|开通出行凭证|开通卡片，参考[开通出行凭证](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-travel-scene-open)章节。|
|4|查看出行凭证|查看卡片，参考[查看出行凭证](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-travel-scene-view)章节。|
|5|更新出行凭证|更新卡片，参考[更新出行凭证](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-travel-scene-update)章节。|
|6|删除出行凭证|删除卡片，参考[删除出行凭证](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-travel-scene-delete)章节。|

