# 概述

华为钱包将酒店房卡与会员卡合二为一。用户在线上领取会员卡，办理入住后自动激活房卡，手机轻碰门锁即可通行电梯、房门、洗衣房及健身房等场景。

对酒店而言，这一模式的价值在于：

* 入住前即可获客，即使宾客离店后仍可借会员卡持续触达用户，提升忠诚度。
* 入住后降本增效，减少实体制卡成本与前台人力，宾客体验也由此更加流畅、智能。

## 系统架构

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/kTL_lOqJSzSXi099uRIJiA/zh-cn_image_0000002810525218.png?HW-CC-KV=V1&HW-CC-Date=20261217T121131Z&HW-CC-Expire=31536000000&HW-CC-Sign=359DE21811A733017756919F721D1F8FFA4B4304AEE0FCB6739835986F84D2B0)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/P5MOmlWLSf6ezM5L3BRD-g/zh-cn_image_0000002838485151.png?HW-CC-KV=V1&HW-CC-Date=20261217T121131Z&HW-CC-Expire=31536000000&HW-CC-Sign=1524B91D2F7DED150B5B2B7CFD55713F8292A75AC900DF9E4EB14E9C49CBF044)

### 酒店房卡展示

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/X2Yd52DSTx2tV89CmEIndw/zh-cn_image_0000002810365224.png?HW-CC-KV=V1&HW-CC-Date=20261217T121131Z&HW-CC-Expire=31536000000&HW-CC-Sign=8255C8836DCFBC35295FA13F12B61DF07BFDFC7F470C233436E6C6CA0CC0DA9F)

### 酒店房卡更新

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/bP4SW5KPQa2vZialABFggA/zh-cn_image_0000002838525123.png?HW-CC-KV=V1&HW-CC-Date=20261217T121131Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DD6E3FE00BCCC4A94890539CF2FA1E3EDC22D573D34696CE8B09FD8D6FEAAD1)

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

