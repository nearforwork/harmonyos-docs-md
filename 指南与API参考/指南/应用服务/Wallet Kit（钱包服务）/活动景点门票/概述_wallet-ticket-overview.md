# 概述

活动/景点门票即为特定活动（如比赛，演唱会等）或景点所制作的电子入场凭证，用户通过活动/景点门票可以在手机上进行快速验票，以提升验票体验、活动运营效率及服务满意度。

## 系统架构

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/a_Fq84TyRZGBaThHUbFr-g/zh-cn_image_0000002826512985.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=B10EF7E1B24F1B222DC4A0C8375AD754DFBB051C6875302E94CC477331B70DF2)

|角色|说明|
|:------------|:--------------------------|
|开发者服务器|负责卡片管理的云侧实现。|
|Wallet Kit服务器|提供服务器接口，用于开发者进行云云对接，推送卡片数据。|
|受理端POS|提供扫码能力。|
|开发者客户端|负责卡片管理的端侧实现。|
|钱包App|实现数字卡片业务能力。|
|Wallet Kit框架|提供Wallet Kit对外接口。|

## UI设计

### 活动/景点门票开通

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/2Ym43tlLTCWGYZ01KPlvvQ/zh-cn_image_0000002826513005.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=176EAEEA533E1A16360416695550F27D0D4EBEE4B5D421A9B109DC17129F8493)

### 活动/景点门票展示

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/rVZp0_WGSX2w7l1Gnb0InQ/zh-cn_image_0000002798153008.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=61AD4FDCF6A88C7C7F697EE94570235E28DF1282115A7CFDE03968D20BF98AE0)

## 接入流程

开发者可以参考以下接入流程，完成活动/景点门票业务相关准备及场景化能力开发。

|序号|步骤|说明|
|:-|:-------------|:---------------------------------------------------------------------------------------------------------------------------|
|1|应用开发准备|请先参考[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)完成基本准备工作和指纹配置，再继续以下开发活动。|
|2|创建Wallet Kit服务|参考开发准备，[创建Wallet Kit服务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-ticket-prepare#创建wallet-kit服务)。|
|3|开通活动/景点门票|开通卡片，参考[开通活动/景点门票](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-ticket-scene-open)章节。|
|4|查看活动/景点门票|查看卡片，参考[查看活动/景点门票](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-ticket-scene-view)章节。|
|5|更新活动/景点门票|更新卡片，参考[更新活动/景点门票](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-ticket-scene-update)章节。|
|6|删除活动/景点门票|删除卡片，参考[删除活动/景点门票](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-ticket-scene-delete)章节。|

