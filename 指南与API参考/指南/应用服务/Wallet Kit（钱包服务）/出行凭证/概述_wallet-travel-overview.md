# 概述

出行凭证即在用户购买机票或车票后所产生的电子乘车凭据，用户可在华为钱包中方便查看。

## 系统架构

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/sA3wQFROTyK_fXWpgnWb5A/zh-cn_image_0000002815579344.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3A22D8DD726F6B9654CA636E6F77C2DBBFA5C3E99C5B473F3588DCD0D06FB84)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/XOeF1E3VQk23k5y1SBI9IQ/zh-cn_image_0000002815739328.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=1232D3F845C9C76A9EE57F1CB6FFAFE192B306FD5153E43DB88ED15C5C3BA67F)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/ht4r__vsTdqk14c9XHWp9A/zh-cn_image_0000002815579358.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=A942AB33BEE21E64381829F999A85245F302FA56FC2237282CE3AFD70DD95ADB)

### 出行凭证展示

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/2zVVdE1QTuaBEu9Qbsd6lw/zh-cn_image_0000002843859101.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF9ED609AEA8424384D460D73B00927B73B95DBC5B2C6664E650640FB9ABEA47)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/D04sKGL0SLOMiI3c1zC9mg/zh-cn_image_0000002843779121.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF049B01D9370BB041565BFC368883D943D0F5CA621626A5BE777F6E49265B72)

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

