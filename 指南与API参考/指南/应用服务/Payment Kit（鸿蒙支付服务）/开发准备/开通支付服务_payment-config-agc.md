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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/6QKGizt2TDe3TOWDcHyqlQ/zh-cn_image_0000002826512833.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=75187F3709F5CB217EFD6B2E258F9FB6C06D20F96B4C009A7A6D449B54D88CC1)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/O811ohRUT1-UL4uv1KRTqA/zh-cn_image_0000002798152838.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA8769E0BF3A88EB2C47B1D88608AF6F5F4962403AE8EDE3D2CD34E2B087F496)
3. 开通服务，操作路径如下：

   * **元服务**："应用管理 > 支付与交易 > 鸿蒙支付 > 支付服务（非虚拟类）> 立即开通"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/8EmFUDKyRhuJh-hVMbYpCA/zh-cn_image_0000002797992910.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=C501118A68CE4F7E6B1F24835AC578B21D86E52BB451BF990C29A1423D040E21)
   * **HarmonyOS应用**："应用管理 > 盈利 > 鸿蒙支付服务 > 支付服务（非虚拟类）> 立即开通"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/3pyE8bMuRZi1I62njdag_Q/zh-cn_image_0000002826632777.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD4E96A077AF171CEC269C3FE53D4BCCA262856323B112771952A569F276D65A)
4. 如涉及商户入网，在服务开通后需要为商户号申请绑定AppID，详细参见[商户号绑定AppID](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/payment-binding-appid-to-merc)（如未完成商户入网，可点击"申请支付商户号"先进行商户入网，详细介绍参考[商户入网](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/payment-merc-regist-apply)章节）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/TQzE_6leRTW55lV1BE-c6A/zh-cn_image_0000002826512835.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=E87491731BC68FE8A4D45471E9E6505D63110E445F35F72A7FDF44700F28B1B9)

