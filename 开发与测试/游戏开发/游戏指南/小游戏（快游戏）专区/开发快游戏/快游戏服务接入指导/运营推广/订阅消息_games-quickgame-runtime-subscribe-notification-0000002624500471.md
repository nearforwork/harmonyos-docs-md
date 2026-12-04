# 订阅消息

## 功能介绍

为了向玩家提供更好的服务和更优的体验，快游戏提供了基于账号的消息订阅能力。

快游戏可以根据您选择的订阅模板向登录华为账号的玩家发起订阅请求，当玩家同意订阅后，快游戏会向登录华为账号的玩家推送订阅模板对应的消息。

服务通知支持在锁屏、通知中心等位置展示，效果图如下，真实样式请以实际效果为准：

|锁屏|通知中心|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/bZctyBSHQ1KZqy-c4fMlhg/zh-cn_image_0000002789321495.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=D83642FC31A930B2D9E7A4CD6F18BFF84D015E2720A90D3CC876F7339498B7C7)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/CDmWr13cQwSscU8NvRD16Q/zh-cn_image_0000002789481291.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=524EE7BBBC0806C339C8341828B7AE718F6D68C226DBBC8FAACC7953F9118466)|

## 服务通知订阅消息分类

### 一次性订阅消息

一次性订阅消息用于解决玩家游玩快游戏，后续游戏动态的通知问题。玩家订阅后，您可不限时间地下发一条对应的服务通知消息；每条消息可单独订阅或退订。当玩家勾选 "总是保持以上选择" 之后，订阅消息会被添加到玩家的快游戏设置页，下次发起订阅请求时将不会再向玩家弹窗，保持之前的选择，修改选择需要打开快游戏通知管理设置页进行修改 。

玩家订阅界面示例如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/oqS8OfCFRfCS52MniegurQ/zh-cn_image_0000002760082576.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D13E64F1E32EC36034BF6458DF323FEC531362DE3BDE073D3EB26D9E4792D37)

### 长期订阅消息

为了满足部分提醒需要多次发送的需求，快游戏提供了长期订阅消息，玩家订阅一次后，您可以长期下发多条消息。在玩家订阅长期订阅消息后，订阅消息会被添加到玩家的快游戏设置页，修改选择需要打开快游戏通知管理设置页进行修改。

玩家订阅界面示例如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/FCzq5PWtRFaYpPb189xXMg/zh-cn_image_0000002624500543.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=538A236253AF82670A6736FEF8137AC2272E1B7B7060D759E4C7C6E461F5D0F3)

## 前提条件

> 说明
>
> 如在2026年5月前使用订阅消息能力，您不需要自行配置订阅模板，只需提供[APP ID](https://developer.huawei.com/consumer/cn/doc/games-guides/games-quickgame-enable-account-kit-0000002317894820#section1148753814717)、应用名称、[项目ID](https://developer.huawei.com/consumer/cn/doc/games-guides/games-quickgame-enable-account-kit-0000002317894820#section67511056134110)和[应用的Client ID](https://developer.huawei.com/consumer/cn/doc/games-guides/games-quickgame-enable-account-kit-0000002317894820#section33514260433)给相关运营人员。

* 已在HarmonyOS 开发者中心开通[推送服务](https://developer.huawei.com/consumer/cn/doc/atomic-guides/push-as-prepare#section73941874447)。
* 已联系相关运营人员获取订阅模板ID。

## 开发指导

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/RpEwJ8SsSXSHmPA9L0l1Lw/zh-cn_image_0000002594220938.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AE79B86B70AAD09470665238691D688F1AF184A85FF62038D61D25228807B75)

1. 快游戏启动时调用[qg.gameLoginWithReal](https://developer.huawei.com/consumer/cn/doc/games-references/games-api-quickgame-runtime-account-0000002365996984#section73325514166)发起防沉迷登录，玩家登录后返回playerId。
2. 调用[qg.canIUse('MiniGame.SubscribePushMsg')](https://developer.huawei.com/consumer/cn/doc/games-references/games-api-quickgame-runtime-sysinfo-0000002399676789#section165771434195617)判断当前客户端是否支持订阅消息能力。
3. 调用[qg.requestSubscribeMessage](https://developer.huawei.com/consumer/cn/doc/games-references/games-api-quickgame-subscribe-message-0000002624502671#section917310297396)拉起快游戏订阅消息界面，玩家选择是否订阅消息及订阅的消息类型。
4. 玩家选择订阅消息后，返回[订阅模板ID](#section1867813082216)和订阅结果等信息。
5. 调用[批量查询openId](https://developer.huawei.com/consumer/cn/doc/HMSCore-References/query-openid-0000001452874029)接口，通过playerId查询得到openId。
6. 调用[服务通知](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/push-api-service-noti)接口，通过msgId、openId、[appId](https://developer.huawei.com/consumer/cn/doc/games-guides/games-quickgame-enable-account-kit-0000002317894820#section1148753814717)和[订阅模板ID](#section1867813082216)发送通知给玩家。

