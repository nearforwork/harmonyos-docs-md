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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/VQHz_xu3SsCyHnGYmFTXoQ/zh-cn_image_0000002805986598.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCDDEEBCC184CA15521949AEF04A0307BB2BE27F166762B9AE97B51A0F9FF9BB)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/WDxNAW-PTCmLXPcVPr0vxg/zh-cn_image_0000002834466281.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E260E93E00BC5B27CFECE12BE5974906403C3F4A2A453BEF2083273954B2BB2)
3. 开通服务，操作路径如下：

   * **元服务**："应用管理 > 支付与交易 > 鸿蒙支付 > 支付服务（非虚拟类）> 立即开通"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/gRz6H2vUT7i7_AGZut0nvQ/zh-cn_image_0000002806146528.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7E18A511EFA15827127AB092572D393065AA5A14F9A1693A981858ABC3CF8CC)
   * **HarmonyOS应用**："应用管理 > 盈利 > 鸿蒙支付服务 > 支付服务（非虚拟类）> 立即开通"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/VVTpkirERW2q9r9RIjhhcA/zh-cn_image_0000002834386287.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1E963BA907051A554072C7C520D0E24A72E5D75BAA205940324D1E44865D258)
4. 如涉及商户入网，在服务开通后需要为商户号申请绑定AppID，详细参见[商户号绑定AppID](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/payment-binding-appid-to-merc)（如未完成商户入网，可点击"申请支付商户号"先进行商户入网，详细介绍参考[商户入网](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/payment-merc-regist-apply)章节）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/JeRqLlleQy-LM6MSJHsamg/zh-cn_image_0000002805986600.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=D158843252076C297FB8B3B1C247BC0F78582F0715A89E51D0A4A1E4B92A5C70)

