# 设置消费提醒

HarmonyOS 开发者中心支持您为应用服务相关的消费设置提醒，以便在您每月的消费金额达到设定的阈值时给您发送邮件提醒，避免支出超过预算。
> 说明
>
> 最多支持设置100条消费提醒。

## 前提条件

* 您已[注册华为开发者账号并实名认证](https://developer.huawei.com/consumer/cn/doc/app/hdc-registration-verification-0000002722787594)。
* 您已[开通付费服务](https://developer.huawei.com/consumer/cn/doc/app/hdc-payment-service-0000002723176334)。

## 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"开发者管理"页面。
2. 左侧导航栏选择"财务结算 > 费用 > 账单"，进入"消费明细账单"页签，点击右上角"消费提醒"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/DV4wew38TLmu4QA6CqqPSw/zh-cn_image_0000002759425515.png?HW-CC-KV=V1&HW-CC-Date=20261230T112030Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D015AD8EC5A04CD0C11DC555602A653AADF2D88B00918D87507CB387B59D161 "点击放大")


3. 进入"消费提醒"页面，点击"创建"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/t7AAooxYQVWhnoqOJ39HLQ/zh-cn_image_0000002729784188.png?HW-CC-KV=V1&HW-CC-Date=20261230T112030Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9F71F97A582124542DDA681C32713AE647FF595D559748E57AD8F86155997E8)

4. 设置消费提醒参数。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/MnwJtlykSRSrV1pFuqLzvg/zh-cn_image_0000002759463793.png?HW-CC-KV=V1&HW-CC-Date=20261230T112030Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE6D7471D611397F648684F81AD010515E35D00A4BDE1C602912CE12D155B82C)

   |参数|说明|
   |:------|:------------------------------------------------------------------------------------------------------------------------|
   |提醒名称|输入消费提醒的名称。|
   |提醒阈值|当您的消费金额达到设置的阈值后，系统将给您发送提醒。例如，币种为人民币，阈值100表示消费超过100元后会发送提醒。 仅支持正整数。|
   |应用项目|可选项。 您可以选择对某个项目或所有项目设置消费提醒。如果选择"全部"，则"应用产品"和"应用服务"不可选。|
   |应用产品|可选项。 * 如果"应用项目"选择"全选"，则此选项不可选。 * 如果"应用项目"选择某指定项目： * 在此处选择该项目下指定的产品，系统将针对该产品发送提醒。 * 在此处选择"全选"，系统将针对该项目的所有产品发送提醒，"应用服务"不可选。|
   |应用服务|可选项。 * 如果"应用产品"选择"全选"，则此选项不可选。 * 如果"应用产品"选择某指定产品： * 在此处选择该产品下指定的服务，系统将针对该服务发送提醒。 * 在此处选择"全选"，系统将针对该产品的所有服务消费发送提醒。|
   |是否包含优惠券|可选项。 设置的提醒阈值是否包含优惠券消费金额。|

5. 点击"确认"，消费提醒创建成功，并展示在列表页。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/Ne-LituVTnuUFhbGm03Khg/zh-cn_image_0000002759423709.png?HW-CC-KV=V1&HW-CC-Date=20261230T112030Z&HW-CC-Expire=31536000000&HW-CC-Sign=7735A70CED3CF7C38B5E1631B6CC22808E1A9040F4296410D32CE81614B5666D)

