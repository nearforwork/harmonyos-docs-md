# 概述

出行凭证即在用户购买机票或车票后所产生的电子乘车凭据，用户可在华为钱包中方便查看。

## 系统架构

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/RAiRsjNKSYCvqDPUzXKGew/zh-cn_image_0000002829748273.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=87A0900704998E46F1F7E784A9CACD154925AFD5A6BF3E986B7129186F314394)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/HAhm-AS2RmS82ISrSFum4Q/zh-cn_image_0000002829708345.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A1CE04DD0A4BC935E29CC735B25EF2C2B816DDDD69AEE238CB56200CFEC2A9D)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/6YP8VNQZQz-THhW1DooDIw/zh-cn_image_0000002829748289.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=38FA73932015A8BF619E8B925D7AEAFAE4D70A13630B2DDCC5534E3F404FFABA)

### 出行凭证展示

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/77KsPbnORdqqPwVGCOsvFQ/zh-cn_image_0000002801308432.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=C07A4E63531DB8235E3EBB362FBCA120B2EC0D6DDA4038775E9FC0FADF78802A)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/Nvbo3_KnQeC6-h2GPvotwQ/zh-cn_image_0000002801148492.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=5393C765810BF0F4E0937E7E04CC7163979FD0A803C180CDEB1B927FE76A8E61)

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

