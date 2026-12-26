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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/DMRrwVZRQSGK6mFvNewhGA/zh-cn_image_0000002815579194.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=5155C17A4281FF31C9A754C10A33B6B17CFA607C762663832B524E6240FB6021)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/w7598vz8StaLzLmmmOfT4Q/zh-cn_image_0000002843858937.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=5883BF1992928AE4EA7EDED178B2D3A83BAF06D3C4244841DDEF34A55E710A46)
3. 开通服务，操作路径如下：

   * **元服务**："应用管理 > 支付与交易 > 鸿蒙支付 > 支付服务（非虚拟类）> 立即开通"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/bnNUcaRwS0idu0YdPzop0Q/zh-cn_image_0000002843778957.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=1ACB2D2CCC102F85F7E29B853D7F101A9857F7ADCCBDB105EC21F9C3548BC273)
   * **HarmonyOS应用**："应用管理 > 盈利 > 鸿蒙支付服务 > 支付服务（非虚拟类）> 立即开通"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/_r0Gfh74S3moeVi3OMQPaA/zh-cn_image_0000002815739166.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=CEE24296A470E73A306B94710663CA794114896C21B35CA88558F1E952ED5B09)
4. 如涉及商户入网，在服务开通后需要为商户号申请绑定AppID，详细参见[商户号绑定AppID](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/payment-binding-appid-to-merc)（如未完成商户入网，可点击"申请支付商户号"先进行商户入网，详细介绍参考[商户入网](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/payment-merc-regist-apply)章节）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/V9J830VsTjiPnz0YwAVtHQ/zh-cn_image_0000002815579196.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8B1BF5BC3723295FCB31BDE0306192119CE5AB0B5B220891991F6F2E5C3875B)

