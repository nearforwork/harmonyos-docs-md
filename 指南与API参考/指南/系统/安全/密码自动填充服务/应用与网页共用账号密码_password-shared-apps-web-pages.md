# 应用与网页共用账号密码

## 简介

密码保险箱支持在应用和网页中保存和填充账号密码，为了提供更好的密码管理体验，提供了应用和网页共用账号数据的能力。

当接入本能力后，触发填充能力将优先推荐当前应用/网页的保存的账号，如当前应用/网页没有保存的账号时，则会推荐关联网页/应用的账号。

同时，选择密码时也会将关联网站/应用的密码展示为推荐密码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/peYAboD3QciKplaLicSmTg/zh-cn_image_0000002815578340.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=65A8A948C59B2DB5F1DFA83C17EB9E636C4250015CB048E78461955FA13763ED)

## 适用场景

当应用和网页均存在账号密码登录场景，且已经接入密码保险箱能力的情况下，期望其中一方保存密码之后，能够直接在另一方进行使用时，可以通过本能力进行实现。

## 接入方式

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/gFG_WtU-Tc2OlN9EZMPCQQ/zh-cn_image_0000002843858083.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CA4F6557CF040180437AF21684F48C3261365230FCCCB38CB45DDFEBD0F1BBF)

应用及网页接入App Linking后绑定关联关系，密码保险箱将基于这个关系完成识别。

完成如下配置，即可实现共用密码的能力：

1. 应用和网页均已接入密码保险箱自动填充能力。

   接入参考：[应用接入密码保险箱](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/passwordvault-quick-adaptation)、[网页接入密码保险箱](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkweb-access-password-safe)
2. 应用和网页通过App Linking完成关联关系的绑定。

   接入需完成三步：[开通App Linking服务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/applinking-enable-applinking) > [建立域名与应用关联关系](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-linking-startupapp#建立域名与应用关联关系) > [在HarmonyOS 开发者中心为应用创建关联的网址域名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-linking-startupapp#在harmonyos-开发者中心为应用创建关联的网址域名)

