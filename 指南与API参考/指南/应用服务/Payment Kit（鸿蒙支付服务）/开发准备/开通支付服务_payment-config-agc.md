# 开通支付服务

请先参考"[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)"完成基本准备工作及指纹配置，再继续进行以下开发活动。
> 说明
>
> 1. 后续接入涉及AppID绑定，仅限企业开发者接入。开发者注册后发起实名认证请选择[企业开发者实名认证](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/hdc-edrna-0000002752527889)，并且需要准备企业营业执照等必要材料。
>
> 2. 每个应用/元服务最多支持添加4个签名证书指纹。
>
> 3. **[配置签名信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview#配置签名信息)需选择手动签名**。

## 开通步骤

1. 登录[HarmonyOS开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)。

2. 点击"开发者管理"，左侧导航栏选择"ID、证书和Profile > APP ID"，进入"APP ID列表"页签，点击右上角"创建"。在打开的"新建APP ID"页面，创建应用及项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/zaaqZrJjSGWC_G4sdCH77g/zh-cn_image_0000002812586212.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=C89E5C6DC5A15184C0B90C114D71FF3E235FBD1B6D5E6C11F330C578EE8E1BAD)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/09uF5-uaS-6qCrPMYqJdQg/zh-cn_image_0000002812746216.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=86179EDCDAD64F2401F8A6C3213C8CAA0626525AB36412ABEB480FE7F3B1D72E)
3. 开通服务，操作路径如下：

   * **元服务**："应用管理 > 支付与交易 > 鸿蒙支付 > 支付服务（非虚拟类）> 立即开通"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/p6hkBvJLT32qqmWJwmNcGA/zh-cn_image_0000002840746059.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C37D7DA1948CF66F711F87FBA38BF3A01719DD9A3B3CC7DFFC4583C35BA4312)
   * **HarmonyOS应用**："应用管理 > 盈利 > 鸿蒙支付服务 > 支付服务（非虚拟类）> 立即开通"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/sEiJ6FU8RfK9nSTJlAeEmg/zh-cn_image_0000002840626069.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=C566D2A48344A844CCFDF0DEE867EAF1B3A0D826F2DF410562F317DB56B28A3C)
4. 如涉及商户入网，在服务开通后需要为商户号申请绑定AppID，详细参见[商户号绑定AppID](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/payment-binding-appid-to-merc)（如未完成商户入网，可点击"申请支付商户号"先进行商户入网，详细介绍参考[商户入网](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/payment-merc-regist-apply)章节）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/IDnglepFQcOOL3ZCjtTyxQ/zh-cn_image_0000002812586214.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=E93A8C29409D63D4E8B16A53516E2A31D168EFB58ABD47792B2CC183481D04C5)

