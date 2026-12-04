# 概述

各类实体会员卡添加至华为钱包后，不仅可随时查看积分、权益和品牌活动，还能第一时间接收商家推送的会员专属信息。这种便捷的触达方式，帮助商家持续与用户保持连接，有效提升会员活跃度与忠诚度。

开发者可通过Wallet Kit快速接入会员卡服务，商户可通过多种方式轻松将卡券集成到华为钱包中。

## 系统架构

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/RGLIlPQRRqCLv7v7RPBqEw/zh-cn_image_0000002826512985.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=054285943B5D8B17171CD17E95C8C80B9346747B1B1C25F1C321F60BCC21504A)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/ewnnesF1Qqey-kJB96cu2g/zh-cn_image_0000002798152988.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E88C9E730165EE29D4BB89D0FC7671960B54FC1B511B5421D31C304B14AB967)

### 会员卡展示

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/Yt_EwvfSTN6J3If9Z9dxGQ/zh-cn_image_0000002797993060.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E36AD4CD83F98E3CD4FC9096A4180C35077FA5659A55CDB75C52D30B8D148F6)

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

