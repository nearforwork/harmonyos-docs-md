# 商户号绑定AppID

> 说明
>
> 商户号绑定AppID的商户需要通过[华为支付商户平台](https://petalpay-merchant.cloud.huawei.com/)入网，详见[商户入网和获取商户号](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/payment-merc-regist-apply)。通过[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)开通[商户服务](https://developer.huawei.com/consumer/cn/doc/doccenter-distribution/open-0000001959074873)入网的商户暂不支持直接接入华为支付以及绑定AppID操作。

商户（以下所称商户均包含所有商户模型）后续支付交易依赖于[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)中[创建应用](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/agc-help-create-app-0000002247955506)生成的AppID与商户号的关联关系。商户在请求预下单接口传递AppID入参，后续可以在[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)网站上基于应用维度查看交易报表数据。传递AppID参数后，华为支付侧会校验商户号与传递的AppID是否匹配，如不匹配则会直接响应异常。因此，接入鸿蒙支付服务前商户需要为商户号绑定AppID，如无商户号则需要先申请，详细介绍参考[商户入网和获取商户号](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/payment-merc-regist-apply)。

AppID绑定详细可参见[AppID管理及关联](https://developer.huawei.com/consumer/cn/doc/pay-docs/hwzf-appidguanli-0000001757041165)。

## 基本概念

**同主体**：商户号与AppID所关联的营业主体信息一致。

**异主体**：商户号与AppID关联的营业主体信息不一致。

## 绑定AppID说明

1. 暂不支持平台子商户及特约商户发起绑定AppID申请。

2. 商户发起绑定AppID申请，异主体绑定需要商户与华为支付侧沟通申请开通异主体绑定权限（可参考[产品开通操作](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/payment-product-configuration#场景一产品开通操作)）后才可在[华为支付商户平台](https://petalpay-merchant.cloud.huawei.com/)发起异主体AppID绑定操作。

3. AppID关联的营业主体与特约商户商户号或与服务商商户号关联的营业主体一致，都认为是同主体，可直接发起绑定。

4. 商户发起绑定申请后，商户应用管理员登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)网站才能对商户号绑定AppID进行授权（提示"主体不一致"可[参见这里](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/payment-faq-26)）。

## 直连商户/平台类商户绑定

1. 请登录[华为支付商户平台](https://petalpay-merchant.cloud.huawei.com/)进入"商户中心 > 产品功能 > AppID管理 > 新增关联AppID"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/Oexs9RQfRdavUhYcxy8QnQ/zh-cn_image_0000002812746218.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C111479BD626FB7DF34DCDA76C6CC25A6E1E3C190F9AC7AC0EBC916CD2A150B)
2. 申请绑定AppID后，应用管理员登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)网站选择对应的项目后，完成对应的商户"授权"操作， 操作路径如下：

   * **HarmonyOS应用**："应用管理 > 盈利 > 鸿蒙支付服务 > 支付服务（非虚拟类）> 待关联商户号"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/FMMuhd1qQtqA5C5GhI5xfQ/zh-cn_image_0000002840746061.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=24282651578B34146474CC6FCDA61144EFF92ACB493735CD6039C360CA9C0D23)
   * **元服务**："应用管理 > 支付与交易 > 鸿蒙支付 > 支付服务（非虚拟类）> 待关联商户号"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/tK0kBic4TS2mDTDdmWjhyg/zh-cn_image_0000002840626071.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AEE5DB68AF4D41161519AE885FCEFDDAA530636F56C6C9CE178B133CDCEBBEB)

## 服务商绑定

服务商绑定AppID涉及如下场景：

1. **服务商绑定AppID**

   服务商需要绑定服务商应用AppID可直接在华为支付商户平台发起绑定申请。
2. **服务商邀请特约商户绑定AppID**

   特约商户需要绑定特约商户应用AppID，需要服务商在华为支付商户平台发起邀请特约商户绑定AppID才可以进行绑定。

### 服务商绑定AppID

1. 服务商登录[华为支付商户平台](https://petalpay-merchant.cloud.huawei.com/)进入"商户中心 > 产品功能 > AppID管理"，在"服务商绑定的AppID"页签内点击"新增关联AppID"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/_ANRkzNlTbSuUW3LP5HHHQ/zh-cn_image_0000002812586216.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=98F25180E2D8107A3862BFB762D1FBAE350E2A0D7EBD291A25A2E36DAD4953D4)
2. 申请绑定AppID后，应用管理员登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)网站选择对应的项目后，完成对应的商户"授权"操作， 操作路径如下：

   * **HarmonyOS应用**："应用管理 > 盈利 > 鸿蒙支付服务 > 支付服务（非虚拟类）> 待关联商户号"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/KgbjhcG0S3Wfh43wPkJqgA/zh-cn_image_0000002840746061.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C66D89CFF8586E1BC5323939F4DC40185EE622CDC41B8DB335D94DED600B204)
   * **元服务**："应用管理 > 支付与交易 > 鸿蒙支付 > 支付服务（非虚拟类）> 待关联商户号"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/4mgCX7YhTW6A5E0w13bAUw/zh-cn_image_0000002840626071.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5AAC2C6C5D279D6C03A0FD29F0251D897537E6F5703E5DD5E039CEEF454FA97)

### 服务商邀请特约商户绑定AppID

1. 服务商登录[华为支付商户平台](https://petalpay-merchant.cloud.huawei.com/)进入"商户中心 > 产品功能 > AppID管理"，在"特约商户绑定的AppID"页签内根据服务商下的特约商户列表，选择特约商户发起AppID绑定申请邀请。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/IXxh5xaqTjOFt9jWvRjL6A/zh-cn_image_0000002812746220.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF1A2CC14C5252C2F43DC3A68F77759090128514F58706F5E50311E3CB695EAC)
2. 特约商户登录[华为支付商户平台](https://petalpay-merchant.cloud.huawei.com/)进入"商户中心 > 产品功能 > AppID管理"选择"服务商为我绑定的AppID列表"中的数据，点击去确认，对服务商邀请绑定AppID进行确认。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/P6SzM0GwQFeGZIN4yztfBw/zh-cn_image_0000002840746063.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=4820B35D6B68A7ACDCAFE45C8033B9CCC8EB6C2CC79C516B55D03B290E95E042)
3. 特约商户确认绑定AppID后，应用管理员登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)网站选择对应的项目后，完成对应的商户"授权"操作， 操作路径如下：

   * **HarmonyOS应用**："应用管理 > 盈利 > 鸿蒙支付服务 > 支付服务（非虚拟类）> 待关联商户号"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/Lyjdkxl3QC2XYNBnuIdf6g/zh-cn_image_0000002840746061.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AB8853C0809073ED6632E4E4CE69987AD4E8F6DCAA3F6B1376E2A7351D5754C)
   * **元服务**："应用管理 > 支付与交易 > 鸿蒙支付 > 支付服务（非虚拟类）> 待关联商户号"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/Itc7bgwbQr648ai-McIovw/zh-cn_image_0000002840626071.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=E26BBDEE7353483E698823B04ED4896DEB3D58BF6B456CF239D197653B761B01)

