# 概述

华为钱包将酒店房卡与会员卡合二为一。用户在线上领取会员卡，办理入住后自动激活房卡，手机轻碰门锁即可通行电梯、房门、洗衣房及健身房等场景。

对酒店而言，这一模式的价值在于：

* 入住前即可获客，即使宾客离店后仍可借会员卡持续触达用户，提升忠诚度。
* 入住后降本增效，减少实体制卡成本与前台人力，宾客体验也由此更加流畅、智能。

## 系统架构

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/RLUDMxM-SBWzApdh0YOpAA/zh-cn_image_0000002834466437.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=0149FE6978FD42B13EF9742117D8D3829945C38A7AA641D12701272F31D40DF3)

|角色|说明|
|:----------------|:----------------------------|
|酒店应用后台服务|负责酒店会员身份管理的云侧实现。|
|Wallet Kit服务器|提供服务器接口，用于开发者进行云云对接，推送酒店房卡数据。|
|酒店PMS系统|负责酒店门锁钥匙的管理和发卡。|
|门锁管理系统|酒店门锁的边缘服务，负责门锁侧的钥匙管理。|
|酒店应用|负责酒店会员身份管理的端侧实现。|
|钱包App|实现酒店房卡业务能力，提供刷卡开门、梯控等功能|
|Wallet Kit框架|提供Wallet Kit对外接口。|
|Wallet Kit Applet|安全存储酒店房卡数据，支持nfc刷卡。|
|酒店卡闸机|作为酒店门禁，和移动终端进行身份核验。|

## UI设计

### 酒店房卡开通

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/NhcuOj2XS72dRle08vsDKg/zh-cn_image_0000002806146684.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DC998253238554158BF9DB241B38EF292E9346FB25270771989C9C9BACEA748)

### 酒店房卡展示

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/QWEkWwoOTvWrQqdh422tSQ/zh-cn_image_0000002834386445.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8A600C6D9917F07812D349EEF5DD89192146E62FA80A7B410D338B5507E8C7F)

### 酒店房卡更新

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/dS8Ij9_jQgih4IoE7TyxfA/zh-cn_image_0000002805986756.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=6050FD87109A999BCF8EAFC431C4F63142C87323D7E3C3F2325EC74B29E9F4B5)

## 接入流程

开发者可以参考以下接入流程，完成酒店房卡业务相关准备及场景化能力开发。

|序号|步骤|说明|
|:-|:-------------|:---------------------------------------------------------------------------------------------------------------------------|
|1|应用开发准备|请先参考[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)完成基本准备工作和指纹配置，再继续以下开发活动。|
|2|创建Wallet Kit服务|参考开发准备，[创建Wallet Kit服务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-hotel-prepare#创建wallet-kit服务)。|
|3|开通酒店房卡|开通卡片，参考[开通酒店房卡](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-hotel-scene-open)章节。|
|4|查看酒店房卡|查看卡片，参考[查看酒店房卡](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-hotel-scene-view)章节。|
|5|更新酒店房卡|更新卡片，参考[更新酒店房卡](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-hotel-scene-update)章节。|
|6|删除酒店房卡|删除卡片，参考[删除酒店房卡](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-hotel-scene-delete)章节。|

