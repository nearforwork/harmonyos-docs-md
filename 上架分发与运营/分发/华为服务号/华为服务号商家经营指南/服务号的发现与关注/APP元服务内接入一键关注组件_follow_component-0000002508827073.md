# APP/元服务内接入一键关注组件

一键关注组件是服务号提供给商户用于拉新用户的工具。创建配置关注组件，用户通过使用元服务或应用集成的一键关注服务号组件，在元服务或应用中一键完成服务号的关注，提升服务号的关注用户数。进而通过发消息能力触达关注用户和促活，提高私域运营效率。

用户界面效果示意：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/j4L4FbvURE--_NhZG3WiyQ/zh-cn_image_0000002792100621.png?HW-CC-KV=V1&HW-CC-Date=20261223T081500Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8D2941CCACEBDC0AC04399E120BB717ACAFAAB88012D62CAE5FE7896857B34A "单击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/iunSz_8pRXWFBqsXOwxLkg/zh-cn_image_0000002762861974.png?HW-CC-KV=V1&HW-CC-Date=20261223T081500Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDA000DD518B92F025206357E7BAB240D93519B83646E8C214B34BA7F350FA52 "单击放大")

## 接入条件

1. 已通过认证的服务号支持一键关注组件，没有认证或认证过期的不支持一键关注服务号。
2. 元服务接入组件需要与服务号建立关联关系，参见[添加关联服务号](https://developer.huawei.com/consumer/cn/doc/service/atomicservice-0000002650275250#section984413167201)。
3. 应用接入组件需要先需要开通权限，可通过邮件（联系邮箱：atomicservice@huawei.com）提供相关信息，由服务号平台运营人员进行处理和开通权限。

```screen
邮件申请模板：
邮件标题：【应用抿成：xxxx】应用申请开通一键关注组件
邮件内容：
应用APPID：xxxxxxxxxxxx
应用包名：xxxxxxxxxxxx
应用名称：xxxxxxxxxxxx
服务号名称：xxxx
服务号id：xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

4.开发者未按规范使用的，平台有权收回和禁止一键关注组件能力使用。

## 接入文档

请参考[Scenario Fusion Kit（融合场景服务）-关注组件](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/scenario-fusion-api-followcomponent)

## 组件功能

1.关注服务号：提供服务号关注功能，可以在应用/元服务调用该接口在页面展示服务号关注组件，用户点击关注按钮可关注对应服务号.

* 用户关注服务号成功，提示关注成功，关注按钮会变为"查看"，如果用户无操作，在5秒后关注组件会自动隐藏；如果用户点击"查看"会拉起服务号主页，进入主页，返回元服务或应用后关注组件会自动隐藏；
* 用户关注服务号失败，则会出现错误提示。

2.获取服务号下用户的Openid：可通过组件获取服务号已关注用户Openid，用于后续发送服务通知与消息。

前提：完成开发配置的服务号（[如何完成开发配置](https://developer.huawei.com/consumer/cn/doc/doccenter-distribution/developer_information-0000002633581712)），才能获取到关注用户Openid。

* 新用户关注服务号后，可以获取用户Openid，历史已关注用户也可获取到用户Openid。
* 没有关注/取消关注的用户，无法获取Openid。

## 关注组件展示/隐藏规则

* 组件创建后，未关注服务号用户默认展示组件，开发者可调接口控制隐藏组件；如果用户已关注服务号，默认不展示组件。
* 用户主动点击关闭组件后， 24小时内不再展示该服务号的关注组件，用户主动关闭3次后，不再向该用户展示此服务号的关注组件。
* 关注成功后，组件5秒钟后会自动隐藏。

