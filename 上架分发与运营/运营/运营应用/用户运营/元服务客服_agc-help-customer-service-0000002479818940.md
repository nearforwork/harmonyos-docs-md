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

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/#/home/)，点击"应用管理"，在左上角应用卡片处点击"![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/77jvzcz4S_6e2jNAxYZ_KA/zh-cn_image_0000002763975532.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=74680AC141927BAFD098CEC1739CE491486D2DD267FAB14ACFCB1A955928F862)"，选择要配置地址的项目及项目下的元服务。
2. 选择目标元服务后，左侧导航栏选择"基础服务 > 客服管理"进入客服管理页面，点击"立即开通"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/r7Y9lO-zSoywj2cFmf5AAA/zh-cn_image_0000002793374067.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=65A8C0F46E8769246E272F021F34ABF10BCB422FE81EB31B8E40DACA35E7DFFD)

## 配置客服人员

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/#/home/)，左侧导航选择选择"用户与访问 > 团队账号"点击"团队账号"，进入对应页面，点击"添加成员账号"邀请新用户加入团队。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/ZIOJ1Vi9SqeblYGFCmHLYw/zh-cn_image_0000002793374061.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DCFF1CBAA0DAC1A720CC6537208AC623319892572DCC1452F0D542046C9CF48)
2. 选择客服角色与要该成员与用户会话的元服务，点击"提交"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/sETyASW-TOe78rXySmKIeQ/zh-cn_image_0000002793454265.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=66703AF35503842C643898EACC145EAE7DB126F02199D6C051890D312976F3FE)

3. 添加成功后，被邀请成员需要登录联系邮箱接受邀请。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/NZjlsZXFSF-I8pE6myqsqQ/zh-cn_image_0000002793454273.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=065C540CE61E5675E8D3B52EB57CF4A5440D261678D3D4401417880766B9D006 "点击放大")

## 进入客服工作台

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/#/home/)网站，点击"应用管理"，从列表中选择您的元服务。
2. 左侧导航选择选择"基础服务 > 客服工作台"，进入客服工作台页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/JbTmpqH_SSiB_ZNUGuXmJQ/zh-cn_image_0000002764135440.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=26E054E443B2D718E40FBA4DE9B310FE34EE2950BD30141894E007DD1CEC28D1)

## 切换客服状态

* 空闲状态：系统会自动接入5个会话。
* 小休或忙碌状态：系统将不会自动接入会话，您可以点击左上角排队人数手动接入会话。
* 下班状态：您将无法收到会话消息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/BD4snnkrTt-RdXLGV4cQCA/zh-cn_image_0000002763975534.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=278379FCD41C946FB92E2A0FC174D0EE6B443B99A4261197A7210469B3749E0F)

## 接入会话消息与发送会话消息

您可以点击左上角排队人数手动接入会话，目前支持发送文本、图片、表情等类型的消息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/8mfUFhbQTQe2MmgmfOPjGw/zh-cn_image_0000002764135436.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=A18F959E1FF221037EC223CA5C70987F326F4AD04E37BB9857ADC5E6426448B9)

## 转接会话

1. 您可以将会话转接给其他处于空闲状态的客服。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/OF2QDkr1QzaTISOxqn5nxw/zh-cn_image_0000002764135430.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E0B862A1DE434F093A07401BC630C36F74AF4D74E35C96F4BFEBC23B447BD7F)

2. 选择空闲状态的客服后，点击"确定"转接会话。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/hx8vxzE3QNG-eA3e4L6quw/zh-cn_image_0000002793454263.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9EF01304691003131B8871F858DA2A8F098B655BCAF48B2C01E852744E54E33)

## 结束会话

您可以主动结束会话。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/QZUP3dFeTdiZYxM_joF3jw/zh-cn_image_0000002793374069.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AD20BBFD6EFAC3BFC4E0DAD3BCBEE2045F0AB3B3502413ECEBE41E5AE2F532D)

已结束的会话无法收发消息，操作后用户再次咨询，会话会重新排队后接入。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/RVBoXYBxR6Oatci_JUc_5g/zh-cn_image_0000002763975526.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=3632146AEC2923C57A42FFFD2202521BBD2999BDB1214B8F26BFD68C95C9B72C)

## 邀请评价

您可以主动向用户发送评价邀请，收集用户对服务满意度、问题解决情况等方面的反馈。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/GKdzSGaESi-m7000h1Eezw/zh-cn_image_0000002764135432.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=94F1BDA659BBCF237E698DF67614BB4FC667C723EE0F73AA981CC35F16967987)

## 使用原则

* 禁止使用客服功能向用户发送与用户发送的消息没有关联的、对用户造成骚扰的消息.
* 禁止使用客服功能营销向用户发送涉嫌虚假夸大的营销信息。
* 禁止使用客服功能向用户发送违规消息（如广告、涉赌、涉黄等）。

## FAQ

### 元服务客服功能开通后，能否关闭客服功能？

元服务客服功能开通后，可在客服管理页面主动关闭功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/K9SMxsOWQ4SqhQVjrA5Eig/zh-cn_image_0000002763975530.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A10CBED57E6DCF2EC4477EBED1817D36FEC4522D353420B1BEF64E8ECC1BD37)

### 为什么联系客服入口没有对用户展示？

元服务联系客服入口需同时满足以下3个条件才会展示：

* 开通元服务功能。
* 已为对应元服务添加客服角色。
* 用户设备版本在HarmonyOS 5.1及以上。
