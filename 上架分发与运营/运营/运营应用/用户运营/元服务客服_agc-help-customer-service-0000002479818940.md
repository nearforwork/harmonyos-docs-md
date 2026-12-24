# 元服务客服

## 概述

元服务客服是元服务平台官方提供的、增强元服务服务能力和提升元服务服务质量的客服系统，帮助开发者与元服务用户进行快速高效的沟通。

## 覆盖范围与前提条件

* 本功能仅适用于在华为应用市场上架的元服务。
* 本功能仅适用于分发至手机或平板设备的元服务。
* 您需要发送邮件至atomicservice@huawei.com申请，审核通过后方可使用元服务客服功能。
* 管理客服功能的操作账号必须是对元服务拥有"客服消息管理"权限的账号持有者、管理员、APP管理员、开发角色。 使用客服工作台的操作账号必须是对应拥有"查看客服工作台"权限的客服角色（不包含账号持有者）。

  关于账号角色与权限的详细信息，可参考[角色与权限](https://developer.huawei.com/consumer/cn/doc/app/hdc-rolepermission-admin-0000002732287028)。

## 开通元服务客服功能

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/#/home/)，点击"应用管理"，在左上角应用卡片处点击"![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/77jvzcz4S_6e2jNAxYZ_KA/zh-cn_image_0000002763975532.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=C583A136055BF56CD5537298214C708A1151745471307480A5500F535944153C)"，选择要配置地址的项目及项目下的元服务。
2. 选择目标元服务后，左侧导航栏选择"基础服务 > 客服管理"进入客服管理页面，点击"立即开通"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/r7Y9lO-zSoywj2cFmf5AAA/zh-cn_image_0000002793374067.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=17148E47030F56AD7E1C25483DADAEFE1B254D75F5CEA632F2DBAA2C0129FDD4)

## 配置客服人员

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/#/home/)，左侧导航选择选择"用户与访问 > 团队账号"点击"团队账号"，进入对应页面，点击"添加成员账号"邀请新用户加入团队。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/ZIOJ1Vi9SqeblYGFCmHLYw/zh-cn_image_0000002793374061.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=E753F6D9DA2774C027BCFFDA31C8159C1F8DB67D9CB92309882A2CE8B26B311C)
2. 选择客服角色与要该成员与用户会话的元服务，点击"提交"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/sETyASW-TOe78rXySmKIeQ/zh-cn_image_0000002793454265.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=A212626AFE079DBE9F4E3CB71FF0194F53300401F4F495686EED1CF23060604C)

3. 添加成功后，被邀请成员需要登录联系邮箱接受邀请。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/NZjlsZXFSF-I8pE6myqsqQ/zh-cn_image_0000002793454273.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=587B21C8F1FA9CEEC11E506C33DFD12AF63248323B3C1A16BBE3DB0BC15B2913 "点击放大")

## 进入客服工作台

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/#/home/)网站，点击"应用管理"，从列表中选择您的元服务。
2. 左侧导航选择选择"基础服务 > 客服工作台"，进入客服工作台页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/JbTmpqH_SSiB_ZNUGuXmJQ/zh-cn_image_0000002764135440.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=C936E48F3E0B4B6EA3095D579414577A3893AD8D525FD337B6FD3AC7A2756554)

## 切换客服状态

* 空闲状态：系统会自动接入5个会话。
* 小休或忙碌状态：系统将不会自动接入会话，您可以点击左上角排队人数手动接入会话。
* 下班状态：您将无法收到会话消息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/BD4snnkrTt-RdXLGV4cQCA/zh-cn_image_0000002763975534.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=3975DED0423667FF5BAE77E16CBB4998368FBD3F71050CE300ECA0CEA7341F51)

## 接入会话消息与发送会话消息

您可以点击左上角排队人数手动接入会话，目前支持发送文本、图片、表情等类型的消息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/8mfUFhbQTQe2MmgmfOPjGw/zh-cn_image_0000002764135436.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9E5E201D22E75E848CAD271CAFE6875EF73B58EC90246F6612337A9DEB034EA)

## 转接会话

1. 您可以将会话转接给其他处于空闲状态的客服。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/OF2QDkr1QzaTISOxqn5nxw/zh-cn_image_0000002764135430.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5125B7CC792BE3E9608EB665728506B6D5989D66671B65DEF340CC0CF479249)

2. 选择空闲状态的客服后，点击"确定"转接会话。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/hx8vxzE3QNG-eA3e4L6quw/zh-cn_image_0000002793454263.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CD61B2C1EF93D47A32DA74B2C2DD0316A41309C657A9E514733FB808BA29298)

## 结束会话

您可以主动结束会话。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/QZUP3dFeTdiZYxM_joF3jw/zh-cn_image_0000002793374069.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=43B5F1D36690E9E1849469634FEA2CD919385A2F4FF4BE0F85F91D4C1BAD8EEC)

已结束的会话无法收发消息，操作后用户再次咨询，会话会重新排队后接入。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/RVBoXYBxR6Oatci_JUc_5g/zh-cn_image_0000002763975526.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F4260AE5C0A5A9DA6075B8360058004EC919746C77790EFC59F7A5A0E5F8F42)

## 邀请评价

您可以主动向用户发送评价邀请，收集用户对服务满意度、问题解决情况等方面的反馈。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/GKdzSGaESi-m7000h1Eezw/zh-cn_image_0000002764135432.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EAFBBC79FF4D510F3F3FEB49F9F19399F0BCFD7C3DF71A4D0508D69F3D0F81A)

## 使用原则

* 禁止使用客服功能向用户发送与用户发送的消息没有关联的、对用户造成骚扰的消息.
* 禁止使用客服功能营销向用户发送涉嫌虚假夸大的营销信息。
* 禁止使用客服功能向用户发送违规消息（如广告、涉赌、涉黄等）。

## FAQ

### 元服务客服功能开通后，能否关闭客服功能？

元服务客服功能开通后，可在客服管理页面主动关闭功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/K9SMxsOWQ4SqhQVjrA5Eig/zh-cn_image_0000002763975530.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FC9DB80FDFC0F00D34D9EF5C015C25AA136B7849FA92865193F0B47B6AD953B)

### 为什么联系客服入口没有对用户展示？

元服务联系客服入口需同时满足以下3个条件才会展示：

* 开通元服务功能。
* 已为对应元服务添加客服角色。
* 用户设备版本在HarmonyOS 5.1及以上。
