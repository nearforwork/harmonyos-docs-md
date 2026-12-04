# 定向应用发布

## 概述

对于不适合面向所有用户公开分发，以及面向特定企业的私有化定制应用，您可以将应用的分发方式设置为"定向应用发布"，定向应用发布的应用不会出现在华为应用市场的任何类别、推荐、排行榜、搜索结果或其他列表中，仅能通过兑换码和链接供用户发现、下载和更新，且每个链接仅支持单次兑换下载。通过控制链接分发数量，实现安全可控分发。

## 前提条件

* 您和企业主都已注册华为账号并完成企业开发者实名认证。
* 您的账号必须是团队账号的持有者。
* 您发布的HarmonyOS应用的API ≥10。
* 您的应用的设备类型仅包含手机、平板和PC/2in1。
* 您的应用的分发国家必须是仅中国大陆。
* 您的应用的软件包必须选择加密。
* 您的应用没有发布过其他类型的应用版本（包含全网发布、分阶段发布、非公开发布、公开测试）。

## 获取企业主ID

1. 企业主注册华为开发者联盟账号并完成[实名认证](https://developer.huawei.com/consumer/cn/doc/start/ht-edrna-0000001154848578)。
2. 企业主登录[HEM管理台](https://developer.huawei.com/business/console/)，角色认证"企业主"，具体参考[HEM角色认证](https://developer.huawei.com/business/cn/doc/HEM/hem_user-guide_certification_rhjsrz-0000001547976112)。
3. 通过审核后，在界面右边栏点击您的企业名称，点击复制您的HEM ID。
4. 企业主将HEM ID传递给App开发者，以便其将企业ID添加到应用分发列表。

## 提交定向应用发布申请

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，点击"应用管理"。
2. 创建HarmonyOS应用，具体请参考[创建HarmonyOS应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-app-0000002247955506)。
3. 进入应用详情页，选择"分发 > 价格与销售范围"，进入定向应用发布配置页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/vdsyvVbXREGo2f3fKV7N6w/zh-cn_image_0000002764136322.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DFDE9598855D82999A47DF5CF4C46E98AAA6FF8A579F0C4C51689C5571AEF79 "点击放大")

4. 分发方式选择"定向应用发布"，填写"定向应用发布对象"信息，完成后点击"保存"。

   |参数|说明|
   |:----|:-------------------------|
   |企业主ID|长度不超过64位，上限100个。|
   |企业主名称|长度不超过256位。企业主名称必须与企业主ID一致。|

5. 分发方式填写完成后，进入版本信息页面，完善其他相关信息，点击"提交审核"。提交成功后，应用版本状态更新为"正在审核"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/Ku4H6bb0RvqhL6d-d_LK3w/zh-cn_image_0000002764136334.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=96841F533AA5BC522586D13987BFD8FD9940327B98F05748390EC99F172DECD0 "点击放大")

6. 应用审核通过后，版本状态更新为"已上架"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/wI7i6dUqSv-Cq1ne37Brrg/zh-cn_image_0000002763976424.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=B337A51F0109772B274502CD036690D58C74FB0130CB4A60A55B8202F0CB99E6 "点击放大")

> 注意
>
> * 上架过定向应用发布，不支持更改为公开发布。公开发布应用，不支持改为定向应用发布。
> * 付费应用不支持发布方式设置为定向应用发布。
> * 设置为定向应用发布的应用不支持邀请测试功能，请通过正式上架流程供用户测试，或使用[调试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-app)、[指定设备发布](https://developer.huawei.com/consumer/cn/doc/app/agc-help-internal-test-overview-0000002253054942)测试。

## 获取兑换码

定向发布应用上架成功后，企业用户可以到[HEM管理台](https://developer.huawei.com/business/cn/support)查看您上架的应用，并获取兑换码。

1. 进入HEM管理台，选择"应用管理 > 企业应用管理"，选择您的定向发布应用，输入数量，点击"获取"按钮，即可生成兑换码。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/gxhsYDF-RT2pR4ZOr-y-NQ/zh-cn_image_0000002803244681.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=25F0C9CAD75D7AF8AF0A9D7C6BD510ACD857B52F40A19F82B9CA021387AFD940 "点击放大")

2. 点击"生成兑换码"按钮，提示"兑换码导出任务已创建成功"后，点击右侧"查看任务"按钮，下载包含兑换码以及兑换码链接的表格文件。生成兑换链接总数无上限，兑换链接有效期为1年内。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/OgtfhNqdTUKAO_JXEODdOg/zh-cn_image_0000002763976420.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C37BC5DD43BDDB47FDA00D11AB48BE9E003CC4753301B20ED72424BA3C2F7F8 "点击放大")

3. 企业用户获取到兑换码以后，可以通过线下渠道向实际用户分发兑换码及链接。
4. 支持查看应用兑换使用情况，点击"采购数量"，支持查看应用兑换时间、使用情况、兑换账号。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/5d_CMwWMSmCcdCqeLFYOkw/zh-cn_image_0000002793374957.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=20AB076472CCFB0E952A00C4EC2B667BA08CEC596FE1B743576C65F39F73368A)

## 下载安装定向发布应用

获得兑换码和链接后，用户在终端设备上打开链接，终端会自动进入华为应用市场的权益兑换页面，链接可自动填充兑换码，点击"确认兑换"即可获取应用。

1. 点击下载链接，自动进入华为应用市场。
2. 点击"同意"后，进入权益兑换页面。如果未登录华为账号，需先登录华为账号。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/plPXALfyTBm2XA4V6d1sGQ/zh-cn_image_0000002763976428.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=202FF5B7168A46893D77BFE2FD26FBA9699B9843D8025C8B4F23CD31BD59E22C "点击放大")

3. 点击"确认兑换"，弹窗"兑换确认"提示，确认信息无误后，点击"确认兑换"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/pWOksqRzQFap5_pyRd85lQ/zh-cn_image_0000002793455173.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=182122BF257C2B06EE5BBDE94CF444F7E74E8EF20769284928E3BC34D6F5901B "点击放大")

4. 点击"确认兑换"，页面提示"兑换成功"，应用已下载安装，可以点击"查看详情"查看进度。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/r1DTzAMYSNCkiB70frM7jA/zh-cn_image_0000002793455165.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D2A43908F8E47E68E700AF3F299A4F4B78BAFB9CFDE9C8D33B164F649350199 "点击放大")

5. 应用安装成功，可以打开您的定向发布应用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/AZ14iiUaSWmnylHq2qo4xA/zh-cn_image_0000002793374953.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA3F32A0FAC9EE79079621FD79B0996C0B583F3A1226CCA88F35266634AE741F "点击放大")

6. 定向发布应用下载完成后，在华为应用市场"我的-App"页可查看，仅支持查看应用，点击此应用不支持查看详情。
7. 定向发布应用版本更新：应用发布更新后，可进入华为应用市场-我的-应用更新列表中更新下载。

## FAQ

### 定向应用发布是否需要工信部备案？

需要备案。

### 使用定向应用发布是否收费？

目前政策为免费使用。

### 应用提交了定向应用发布之后，能否再改为公开发布？

一旦申请为定向应用发布，无法再次更改为公开发布，请您务必谨慎操作。

### 应用发布新版本用户如何更新？

应用发布版本更新，可在应用市场-我的-app点击应用更新，不需要再次点击链接

### 同一用户存在多设备场景，是否需要多个兑换链接下载应用？

用户兑换过一次后，和华为账号绑定，切换到其他设备登录，可在应用市场-我的-app重新下载，不需要多个兑换链接再次兑换。

特别提醒：若您在应用市场-我的-app中左滑移除该应用，此后无法通过原兑换链接、账号记录或客服恢复下载。请务必谨慎操作。

