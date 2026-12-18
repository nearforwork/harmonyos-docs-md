# 概述

出行凭证即在用户购买机票或车票后所产生的电子乘车凭据，用户可在华为钱包中方便查看。

## 系统架构

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/lb47zXjbRDK02SRATverQg/zh-cn_image_0000002838525115.png?HW-CC-KV=V1&HW-CC-Date=20261217T121131Z&HW-CC-Expire=31536000000&HW-CC-Sign=E73A63B192B8982304F3D373810D753FCE23E68A3D25AA4434CD41A49B1B5C61)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/7FtZZbllRvCsIYgHhulaJA/zh-cn_image_0000002810365230.png?HW-CC-KV=V1&HW-CC-Date=20261217T121131Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5F1449C5C52538224661F108328AB898AEDBD7057FAED551BD5F18D7649A29A)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/NCIjkbyNQ8ayPWfkfOfGVA/zh-cn_image_0000002838525129.png?HW-CC-KV=V1&HW-CC-Date=20261217T121131Z&HW-CC-Expire=31536000000&HW-CC-Sign=854E556D06CC774714DB8D0F03EC22386BEE2D1B006361B7D826A656DB980CDB)

### 出行凭证展示

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/aArKojueTqCvLyMdFRPz3w/zh-cn_image_0000002810525226.png?HW-CC-KV=V1&HW-CC-Date=20261217T121131Z&HW-CC-Expire=31536000000&HW-CC-Sign=10721017DC82E340AD66BD7599B60A0E6DC44D992FB04BE1C43D5ECABB1E434E)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/6uGAgYM0RtmV4G3Tes4Rog/zh-cn_image_0000002838485159.png?HW-CC-KV=V1&HW-CC-Date=20261217T121131Z&HW-CC-Expire=31536000000&HW-CC-Sign=438EEA99F3231AC7296479E5B60CCB69242BD4FF407BE8F127E3979687BFF1DF)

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

