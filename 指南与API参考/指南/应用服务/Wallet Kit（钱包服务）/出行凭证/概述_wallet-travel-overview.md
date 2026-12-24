# 概述

出行凭证即在用户购买机票或车票后所产生的电子乘车凭据，用户可在华为钱包中方便查看。

## 系统架构

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/XFXx31mTSS6LplZPen8w7A/zh-cn_image_0000002812586362.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7D960FBC1C43B4BB1ABB086326712A88C66912F72F3B4AC39E22193DDEC5CBF)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/fajDyOCvTHmifL2xXbNKEA/zh-cn_image_0000002840626231.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=D572FD531748B586601F82A2DAE8E7258465D61A40BFBE70CE4D648128E85798)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/GjXISSCHQX2RWj-XeuPO1w/zh-cn_image_0000002812586376.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=972B28E709B1C938456AE6B93242B42B4634AF2681B3E07FDCFE8A6A1E8E0D28)

### 出行凭证展示

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/y3RbrF2dTwOrxxIQlDEaiQ/zh-cn_image_0000002812746382.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=22D8EB39B5A5C1ECE31EDF8539A5475813912CA95A9B7464B5908CD9C63F842C)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/L2Nuk2JtR6mpIORaPrR-2Q/zh-cn_image_0000002840746223.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=07E881CD62D578E146D8E6E02242A223C08BE3033DED2616F92307B8D8DC918B)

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

