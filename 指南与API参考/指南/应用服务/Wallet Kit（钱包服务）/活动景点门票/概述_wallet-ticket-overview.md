# 概述

活动/景点门票即为特定活动（如比赛，演唱会等）或景点所制作的电子入场凭证，用户通过活动/景点门票可以在手机上进行快速验票，以提升验票体验、活动运营效率及服务满意度。

## 系统架构

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/0JzwJ0e8RJiNH-1OzHfHxQ/zh-cn_image_0000002838525115.png?HW-CC-KV=V1&HW-CC-Date=20261217T121131Z&HW-CC-Expire=31536000000&HW-CC-Sign=37A85B4A9E6447C927667B406BDACCB31BA60D43BB52B03E06097082521924F9)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/GotMR-_USOeK8VA7jwjT9w/zh-cn_image_0000002838525135.png?HW-CC-KV=V1&HW-CC-Date=20261217T121131Z&HW-CC-Expire=31536000000&HW-CC-Sign=5080F2E62ADB77224001A696E351B5730219F5ADC8F3D254C4389A6674057BF3)

### 活动/景点门票展示

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/i7FDfeBcTRyLG6BTQQnbuQ/zh-cn_image_0000002810525232.png?HW-CC-KV=V1&HW-CC-Date=20261217T121131Z&HW-CC-Expire=31536000000&HW-CC-Sign=1845342D58F30DAE1760F13462B66DC4191881E9C523F9044411EDAA6316CEE2)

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

