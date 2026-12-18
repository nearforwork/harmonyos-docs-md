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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/YkbIt6EgRTqhsrP3gJE0lQ/zh-cn_image_0000002810525064.png?HW-CC-KV=V1&HW-CC-Date=20261217T121133Z&HW-CC-Expire=31536000000&HW-CC-Sign=881F0DE5A6AEE47F672AC5AA806E5BF87EEEC899AB1B239096FEBFB02982DFD7)
2. 申请绑定AppID后，应用管理员登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)网站选择对应的项目后，完成对应的商户"授权"操作， 操作路径如下：

   * **HarmonyOS应用**："应用管理 > 盈利 > 鸿蒙支付服务 > 支付服务（非虚拟类）> 待关联商户号"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/j-VZC-tBTKasS57fUFgPIQ/zh-cn_image_0000002838484997.png?HW-CC-KV=V1&HW-CC-Date=20261217T121133Z&HW-CC-Expire=31536000000&HW-CC-Sign=11357BCDD551225019E775152AB5D248324FECB62D1E1665329FE131B60B46D7)
   * **元服务**："应用管理 > 支付与交易 > 鸿蒙支付 > 支付服务（非虚拟类）> 待关联商户号"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/U1PQU5PYQt6EzlcAzXA0_g/zh-cn_image_0000002810365070.png?HW-CC-KV=V1&HW-CC-Date=20261217T121133Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBF042FE5CD9A7317424D9BC30505E0549246537C8D033D700ACF153F2F5C157)

## 服务商绑定

服务商绑定AppID涉及如下场景：

1. **服务商绑定AppID**

   服务商需要绑定服务商应用AppID可直接在华为支付商户平台发起绑定申请。
2. **服务商邀请特约商户绑定AppID**

   特约商户需要绑定特约商户应用AppID，需要服务商在华为支付商户平台发起邀请特约商户绑定AppID才可以进行绑定。

### 服务商绑定AppID

1. 服务商登录[华为支付商户平台](https://petalpay-merchant.cloud.huawei.com/)进入"商户中心 > 产品功能 > AppID管理"，在"服务商绑定的AppID"页签内点击"新增关联AppID"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/YlcmU9Y5QyW2ddCwCW4QzA/zh-cn_image_0000002838524969.png?HW-CC-KV=V1&HW-CC-Date=20261217T121133Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1EA00B1A836A4ECA26C8333B1B0BC5285DE055BA2411C50C85D4678906E1423)
2. 申请绑定AppID后，应用管理员登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)网站选择对应的项目后，完成对应的商户"授权"操作， 操作路径如下：

   * **HarmonyOS应用**："应用管理 > 盈利 > 鸿蒙支付服务 > 支付服务（非虚拟类）> 待关联商户号"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/DxrUu4OhQ729qsLb9uaesg/zh-cn_image_0000002838484997.png?HW-CC-KV=V1&HW-CC-Date=20261217T121133Z&HW-CC-Expire=31536000000&HW-CC-Sign=80242475FE9F149D41737FCFE62505C96347096D8CDEFAF7167FABE1AFE3D820)
   * **元服务**："应用管理 > 支付与交易 > 鸿蒙支付 > 支付服务（非虚拟类）> 待关联商户号"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/vYhiNLW3Q-OmMVh4CFi7sQ/zh-cn_image_0000002810365070.png?HW-CC-KV=V1&HW-CC-Date=20261217T121133Z&HW-CC-Expire=31536000000&HW-CC-Sign=B63806EDCB969EABF5379ED12E92A494FE7A42AAA1B85F13996276897202CD2C)

### 服务商邀请特约商户绑定AppID

1. 服务商登录[华为支付商户平台](https://petalpay-merchant.cloud.huawei.com/)进入"商户中心 > 产品功能 > AppID管理"，在"特约商户绑定的AppID"页签内根据服务商下的特约商户列表，选择特约商户发起AppID绑定申请邀请。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/qXdbjTGOQD6WX6KrPPosFA/zh-cn_image_0000002810525066.png?HW-CC-KV=V1&HW-CC-Date=20261217T121133Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB79257427647FD7C5410BD951BEFBA3CA248EE6797069FD0213090B7C690DBA)
2. 特约商户登录[华为支付商户平台](https://petalpay-merchant.cloud.huawei.com/)进入"商户中心 > 产品功能 > AppID管理"选择"服务商为我绑定的AppID列表"中的数据，点击去确认，对服务商邀请绑定AppID进行确认。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/Jet6tZVLQv2rWwLQGqvWJA/zh-cn_image_0000002838484999.png?HW-CC-KV=V1&HW-CC-Date=20261217T121133Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F77993D4EB9C83966FCED899C6804661FA55857FFFF96751EB297793E7B5AD8)
3. 特约商户确认绑定AppID后，应用管理员登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)网站选择对应的项目后，完成对应的商户"授权"操作， 操作路径如下：

   * **HarmonyOS应用**："应用管理 > 盈利 > 鸿蒙支付服务 > 支付服务（非虚拟类）> 待关联商户号"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/w84Swp5CQH--y96DWwAYiQ/zh-cn_image_0000002838484997.png?HW-CC-KV=V1&HW-CC-Date=20261217T121133Z&HW-CC-Expire=31536000000&HW-CC-Sign=85BF000DB72F627E08CA841D6438D0655CF6F6B1EB2B9599EAA8F95A73B15B39)
   * **元服务**："应用管理 > 支付与交易 > 鸿蒙支付 > 支付服务（非虚拟类）> 待关联商户号"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/C6fLj_GjS1mezEK7YXY7sg/zh-cn_image_0000002810365070.png?HW-CC-KV=V1&HW-CC-Date=20261217T121133Z&HW-CC-Expire=31536000000&HW-CC-Sign=78685CF301A56799EFA3A154408A331368D97619B8120B1910C748EF9EF2ED28)

