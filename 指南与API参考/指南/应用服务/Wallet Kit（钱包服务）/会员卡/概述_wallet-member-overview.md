# 概述

各类实体会员卡添加至华为钱包后，不仅可随时查看积分、权益和品牌活动，还能第一时间接收商家推送的会员专属信息。这种便捷的触达方式，帮助商家持续与用户保持连接，有效提升会员活跃度与忠诚度。

开发者可通过Wallet Kit快速接入会员卡服务，商户可通过多种方式轻松将卡券集成到华为钱包中。

## 系统架构

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/c64WY--VTgS8o8jR45FmGQ/zh-cn_image_0000002815579344.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB00CDAA88D9B196055E91E9FEE63F44B00CD3A19493F26F688B2AFE49C63014)

|角色|说明|
|:------------|:--------------------------|
|开发者服务器|负责卡片管理的云侧实现。|
|Wallet Kit服务器|提供服务器接口，用于开发者进行云云对接，推送卡片数据。|
|受理端POS|提供扫码能力。|
|开发者客户端|负责卡片管理的端侧实现。|
|钱包App|实现数字卡片业务能力。|
|Wallet Kit框架|提供Wallet Kit对外接口。|

## UI设计

### 会员卡开通

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/FTLTRuJKQ-a5S2-xF0g_ag/zh-cn_image_0000002843859087.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=721263C09823DBFA53ED651238E27E56B841077850413D78FB88803668B3D483)

### 会员卡展示

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/5h0eQ0aZQwWmCs-QgUX32Q/zh-cn_image_0000002843779107.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CCE89ADC436E66221569E155FD19A3F5692299A21F9E609DE632DB7EC277968)

## 接入流程

开发者可以参考以下接入流程，完成会员卡业务相关准备及场景化能力开发。

|序号|步骤|说明|
|:-|:-------------|:---------------------------------------------------------------------------------------------------------------------------|
|1|应用开发准备|请先参考[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)完成基本准备工作和指纹配置，再继续以下开发活动。|
|2|创建Wallet Kit服务|参考开发准备，[创建Wallet Kit服务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-member-prepare#创建wallet-kit服务)。|
|3|开通会员卡|开通卡片，参考[开通会员卡](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-member-scene-open)章节。|
|4|查看会员卡|查看卡片，参考[查看会员卡](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-member-scene-view)章节。|
|5|更新会员卡|更新卡片，参考[更新会员卡](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-member-scene-update)章节。|
|6|删除会员卡|删除卡片，参考[删除会员卡](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-member-scene-delete)章节。|

