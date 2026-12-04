# APP/元服务内接入一键关注组件

一键关注组件是服务号提供给商户用于拉新用户的工具。创建配置关注组件，用户通过使用元服务或APP集成的一键关注服务号组件，在元服务或APP中一键完成服务号的关注，提升服务号的关注用户数。进而通过发消息能力触达关注用户和促活，提高私域运营效率。

用户界面效果示意：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/X8-2TwnwQbi7GC3rcDJwvA/zh-cn_image_0000002792100621.png?HW-CC-KV=V1&HW-CC-Date=20261111T015100Z&HW-CC-Expire=31536000000&HW-CC-Sign=E887D607122975C267BA9214ECA52083C8D58DCAF023CEC93A5B36D8481FFEA0 "点击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/kfYgr5VaQLCCW8Wz7qOt7g/zh-cn_image_0000002762861974.png?HW-CC-KV=V1&HW-CC-Date=20261111T015100Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA311DB55368C12D0D0A74BAB3FE70E4FBCF62826E606CC9503130D61F1886E9 "点击放大")

## 接入条件

已通过认证的服务号支持一键关注组件，没有认证或认证过期的不支持一键关注服务号。

元服务、应用和服务号属于同开发者账号时，可以接入一键关注服务号。

## 元服务内一键关注组件

元服务一键关注组件：在元服务内集成一键关注组件，用户使用元服务时，可快速关注服务号。

接入此功能需要在元服务开发中调用一键关注组件，接入文档请参考[Scenario Fusion Kit（融合场景服务）-关注组件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/scenario-fusion-api-followcomponent)

规则说明：

元服务和服务号必须处于同一开发者账号下，才能集成一键关注组件。

未按规范使用的，平台有权收回和禁止一键关注组件能力使用。

用户端关注组件展示规则：

如果用户已关注该服务号，元服务内不会给用户展示一键关注组件。

用户不关注，主动点击关闭组件，24小时内不会重复出现关注组件；用户连续3次主动关闭关注组件后，元服务内不会再出现该服务号的关注组件。

## APP内一键关注组件

APP内一键关注组件：在APP内集成一键关注组件，用户使用APP时，可快速关注服务号。

接入此功能需要开发，接入文档请参考[Scenario Fusion Kit（融合场景服务）-关注组件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/scenario-fusion-api-followcomponent)

规则说明：

APP和服务号必须处于同一开发者账号下，才能集成一键关注组件。

未按规范使用的，平台有权收回和禁止一键关注组件能力使用。

一键关注组件展示规则：

如果用户已关注该服务号，元服务内不会给用户展示一键关注组件。

用户不关注，主动点击关闭组件，24小时内不会重复出现关注组件；用户连续3次主动关闭关注组件后，元服务内不会再出现该服务号的关注组件。

