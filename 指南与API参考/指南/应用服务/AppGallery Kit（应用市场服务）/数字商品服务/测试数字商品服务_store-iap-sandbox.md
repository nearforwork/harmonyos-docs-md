# 测试数字商品服务

沙盒测试允许开发者在接入数字商品服务的调测过程中无需真实付款即可完成数字商品的购买等相关测试。
> 说明
>
> 沙盒订单并非真实订单，无法在[开发者中心]->[我的报表]->[支付报表]中查询。

## 配置沙盒测试

* 设置测试账号

  在进行测试前，需要在[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)中的"用户与访问"中添加测试账号，这些测试账号都是真实的华为账号。开发者在HarmonyOS上接入IAP沙盒测试时，需要在测试设备上登录已配置的测试账号。添加沙盒测试账号步骤如下：
  1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)网站，选择"用户与访问"。

  2. 左侧导航栏选择"沙盒测试 > 测试账号"，点击"新增"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/Mb0b4JEARG-HuJAbU4mzuQ/zh-cn_image_0000002834465955.png?HW-CC-KV=V1&HW-CC-Date=20261215T061722Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A5528774B06436EB9210B78444F1D1CF63333B7FC815BD26DED8887E0629635)
  3. 填写测试账号信息后，点击"确认"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/kVF0_OyNRIO3-oaIl53Vyg/zh-cn_image_0000002806146204.png?HW-CC-KV=V1&HW-CC-Date=20261215T061722Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FB35C1C830F787F5ACA372810AD291326BE26DF4C022A4B7D9A58C72982AADD)

  > 说明
  >
  > 沙盒测试账号必须填写已注册、真实的华为账号。添加完成之后需要5~10min才能生效。使用时请检查当前的账号是否支持沙盒测试。
* 构建debug签名的应用

  接入的应用必须是debug签名的应用。构建debug签名应用步骤如下：
  1. 手动签名：开发者需要在[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)中[申请调试证书](https://developer.huawei.com/consumer/cn/doc/app/agc-help-debug-cert-0000002283256797)、[注册调试设备](https://developer.huawei.com/consumer/cn/doc/app/agc-help-add-device-0000002283189937)、[申请调试Profile](https://developer.huawei.com/consumer/cn/doc/app/agc-help-debug-profile-0000002248181278)后，再[手动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual)。

  2. 在[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)中[配置公钥指纹](https://developer.huawei.com/consumer/cn/doc/app/agc-help-cert-fingerprint-0000002278002933)。

## 沙盒测试能力未生效自检

如果配置的沙盒账号未生效，可参见[配置沙盒测试](#配置沙盒测试)检查当前是否满足沙盒测试的两个条件：

* 是否已在[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)添加测试账号。

* 应用是否是debug签名。

此外也可在应用中使用[isSandboxActivated](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/iap-iap#iapissandboxactivated)接口来检查当前沙盒环境不可用的原因。

## 测试消耗/非消耗型商品购买

在满足沙盒测试条件下，开发者调用[createPurchase](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/iap-iap#iapcreatepurchase)接口拉起收银台，跳过实际支付环节，直接购买成功。

* 沙盒环境下的购买流程与正式环境的购买流程一致，仍需要完成绑定付款方式，但该过程不会真实扣费。

* 购买成功后的收据信息[PurchaseOrderPayload](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/iap-data-model#purchaseorderpayload)中，会携带值为"SANDBOX"的environment字段，标识此次购买为沙盒测试的记录。

* 沙盒环境下购买非消耗型商品，购买之后可以确认发货以完成购买，之后可以再次购买，以方便测试。

  > 说明
  >
  > 正式环境下，非消耗型商品仅允许用户购买一次，不能重复购买。
* 沙盒测试拉起收银台时，会在收银台展示沙盒测试提示，结果页也有沙盒环境的标志，如下图所示。

> 说明
>
> 如果未显示截图的提示页面，表示本次交易未进入沙盒测试环境，继续测试会实际扣费，请检查当前是否满足沙盒测试的两个条件。开发者也可在应用中使用[isSandboxActivated](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/iap-iap#iapissandboxactivated)接口来检查当前沙盒环境不可用的原因。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/zrd7PGGDTwGaNZqUJBV1dA/zh-cn_image_0000002834385963.png?HW-CC-KV=V1&HW-CC-Date=20261215T061722Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F9BCD5491A9A9C5C23500C44A97C7368BC31483546C6E36279840C2D97E651C)

## 测试自动续期订阅商品

自动续期订阅商品的购买流程和消耗型/非消耗型商品的购买流程类似，但订阅还有其他细节场景，比如续订成功或失败，续订周期时长。为了帮助开发者快速测试应用的订阅场景，沙盒环境下的订阅续订时间会比正常情况更快，引入"**时光机**"概念，沙盒环境中的订阅换算时间为10秒/天。比如订阅周期为1周，商品将在首次购买成功70秒后发生续期。

* 沙盒环境下的订阅流程与正式环境的订阅流程一致，仍需要完成绑定付款方式，但该过程不会真实扣费。

* IAP扣费成功后的收据信息[PurchaseOrderPayload](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/iap-data-model#purchaseorderpayload)中，会携带值为"SANDBOX"的environment字段，标识此次购买为沙盒测试的记录。

* 自动续期处理不需要完成真实扣款，IAP会直接返回成功。

* 在沙盒测试环境下，订阅首期由用户发起后会自动续期五次（累计共六期），后续需用户手动操作以恢复订阅；若同时涉及[促销场景](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-subscription-functions#提供优惠)，系统将优先完成优惠周期内的自动续期，再继续进行六次续期，此场景下总续期次数为优惠周期数与六次续期之和。

* 沙盒测试拉起收银台时，会在收银台展示沙盒测试提示，结果页也有沙盒环境的标志，如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/-7PDB9KtSiKo9YBNyJILig/zh-cn_image_0000002805986274.png?HW-CC-KV=V1&HW-CC-Date=20261215T061722Z&HW-CC-Expire=31536000000&HW-CC-Sign=F972AA8213EBFD6856749231FB7C484C38CAFBC210DD0F435BAB71512569500A)

## 测试非续期订阅商品购买

在满足沙盒测试条件下，开发者调用[createPurchase](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/iap-iap#iapcreatepurchase)接口拉起收银台，用户按照正常流程完成购买，但实际不会产生真实扣费。

* 沙盒环境下的购买流程与正式环境的购买流程一致，仍需要完成绑定付款方式，但该过程不会真实扣费。

* IAP购买成功后的收据信息[PurchaseOrderPayload](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/iap-data-model#purchaseorderpayload)中，会携带值为"SANDBOX"的environment字段，标识此次购买为沙盒测试的记录。

* 沙盒测试拉起收银台时，会在收银台展示沙盒测试提示，结果页也有沙盒环境的标志，如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/50aYn9fgRDadEqSJgDPzHQ/zh-cn_image_0000002834465957.png?HW-CC-KV=V1&HW-CC-Date=20261215T061722Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4E54C774F06AAB8F9A5FC567515A015C0FE02F0C6F31EDD2558F2CA37BE8E0C)

## 清除沙盒账号的购买历史记录

开发者可以清除沙盒账号的购买历史记录，以便继续使用同一个沙盒账号进行测试。清除购买历史记录后，该测试账号在沙盒环境中产生的所有商品购买记录（包括自动续期订阅和消耗型/非消耗型商品）都将被删除，删除后该账号即可在沙盒环境中重新购买自动续期订阅商品、消耗型/非消耗型商品。清除购买历史记录后无法撤销操作。此操作不会影响生产环境数据。

清除沙盒账号购买历史记录的操作步骤如下：

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)网站，选择"用户与访问"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/OSOnAqbGTZ6Cx_nwGjVDKw/zh-cn_image_0000002806146206.png?HW-CC-KV=V1&HW-CC-Date=20261215T061722Z&HW-CC-Expire=31536000000&HW-CC-Sign=6596ED58BC232EA696B21432E886829F480C87CE199433C3A0AD96948E030418)
2. 左侧导航栏选择"沙盒测试 > 测试账号"，勾选对应的测试账号，点击右上角的"清除购买历史记录"按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/ED3KdZZxRmSwTSn9e-3xKw/zh-cn_image_0000002834385965.png?HW-CC-KV=V1&HW-CC-Date=20261215T061722Z&HW-CC-Expire=31536000000&HW-CC-Sign=51C7D23324031669556B14C16E84758A029986E1CE55281521880DFDA7CF1884)
3. 在出现的提示弹窗中，点击"确认"按钮，随后该账号在沙盒环境中产生的购买历史记录将被清除，此操作无法被撤销。如果该沙盒账号的购买次数较多，则清除其购买历史记录可能需要更长时间。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/6z0eLGmfQW-Z4hon8VkjUA/zh-cn_image_0000002805986276.png?HW-CC-KV=V1&HW-CC-Date=20261215T061722Z&HW-CC-Expire=31536000000&HW-CC-Sign=08D8D7F9F8F0E9E86FC42DE88984F7918A92EF789A3F7DB56A7C0B4DD4F132B1)

