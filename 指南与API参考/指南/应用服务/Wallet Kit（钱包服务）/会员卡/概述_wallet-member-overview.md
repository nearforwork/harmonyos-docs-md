# 概述

各类实体会员卡添加至华为钱包后，不仅可随时查看积分、权益和品牌活动，还能第一时间接收商家推送的会员专属信息。这种便捷的触达方式，帮助商家持续与用户保持连接，有效提升会员活跃度与忠诚度。

开发者可通过Wallet Kit快速接入会员卡服务，商户可通过多种方式轻松将卡券集成到华为钱包中。

## 系统架构

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/ido339sZTzam01PRELdl2Q/zh-cn_image_0000002838525115.png?HW-CC-KV=V1&HW-CC-Date=20261217T121131Z&HW-CC-Expire=31536000000&HW-CC-Sign=282EBB925F5D5ED5B9DBFD22C1EF3A8952BD0EE89D96656AAD7F59D4F1D195F2)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/V0Ay3eS_QGydwoT10VFXzQ/zh-cn_image_0000002810525212.png?HW-CC-KV=V1&HW-CC-Date=20261217T121131Z&HW-CC-Expire=31536000000&HW-CC-Sign=57185DFB6E0BF5F7CE239A550379A9846329439487A662E339CF8005AE778B79)

### 会员卡展示

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/VDcwPqn8T12UpE123pfYzA/zh-cn_image_0000002838485145.png?HW-CC-KV=V1&HW-CC-Date=20261217T121131Z&HW-CC-Expire=31536000000&HW-CC-Sign=8489691C9E72452E1F91EACCBC94603ABCD29AB08B6DF37F039054162EF068CF)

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

