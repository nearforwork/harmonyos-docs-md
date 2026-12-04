# 如何开通手机号码认证服务

## 问题现象

认证服务可以在应用中使用"手机号码+密码"或者"手机号码+验证码"的方式来登录应用，如何开通认证服务并完成手机号认证。

## 背景知识

* [认证服务](https://developer.huawei.com/consumer/cn/doc/app/agc-help-auth-0000002236336998)能为您的应用迅速搭建起安全可靠的用户认证系统，您只需在应用中调用认证服务的相关功能，无需担心云侧的设施和实现细节。认证服务提供了SDK和后端支持，内置多种认证方式，配备强大的管理平台，让您可以轻松完成用户认证的开发与管理工作。
* 开发准备：
  1. [创建项目](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-project-0000002242804048)和[创建HarmonyOS应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-app-0000002247955506)。
  2. [开通认证服务](https://developer.huawei.com/consumer/cn/doc/app/agc-help-auth-enable-service-0000002271422405#section260491731716)。

## 解决方案

1. 在[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/#/home/)中，启用手机号码认证。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/BGVtV8xVSIagxHXTwd_aag/zh-cn_image_0000002658555602.png?HW-CC-KV=V1&HW-CC-Date=20261201T073119Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A0EEF3701FE2460305250615B68121EE36028BF8A4D7B199E5647980C7ED17C "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/BMVjikkcRMKUUmIEARIMaw/zh-cn_image_0000002658395850.png?HW-CC-KV=V1&HW-CC-Date=20261201T073119Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CC38EA6ED29672F0277C03B82BCD76086E58D6A319E160125D39AFFBF336E8F "点击放大")
2. 获取SDK配置信息，添加到项目中。将"agconnect-services.json"文件拷贝到DevEco Studio项目的"AppScope/resources/rawfile"目录下，"AppScope/resources"目录下默认不存在"rawfile"文件夹，需要您手动创建。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/buqMHYyiQf2m98Kv24lHyQ/zh-cn_image_0000002688435381.png?HW-CC-KV=V1&HW-CC-Date=20261201T073119Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A20E54765805DDD5D73326C0043B49290F12CBB2E784EFB18056779E9C88B57 "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/1r3fa9LERmuoSRwdKeuiTA/zh-cn_image_0000002688435429.png?HW-CC-KV=V1&HW-CC-Date=20261201T073119Z&HW-CC-Expire=31536000000&HW-CC-Sign=E33339C20AE67DA58FA0EDBBF90B58CED4F9C617D3972CBA94A903721865B4DD "点击放大")
3. 添加配置文件后，需要在DevEco Studio项目中配置SDK依赖。可参考：[配置SDK依赖](https://developer.huawei.com/consumer/cn/doc/app/agc-help-auth-integration-sdk-0000002236337006#section118271917153716)。

   并在"entry/src/main/module.json5"文件中添加网络权限：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/Bjsi72QGTh6g1AZ0Sxt8QA/zh-cn_image_0000002688555733.png?HW-CC-KV=V1&HW-CC-Date=20261201T073119Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AEF31DCA76BAC682039A6C34592D3D3900B6EBF758AEA639E3DAED044F485D3 "点击放大")
4. 集成HarmonyOS 开发者中心 SDK，在EntryAbility的onCreate中初始化SDK，可参考：[集成SDK](https://developer.huawei.com/consumer/cn/doc/app/agc-help-auth-integration-sdk-0000002236337006#section643311286432)。

## 常见FAQ

Q：使用手机验证码登录，之前可以正常使用，为什么最近无法获取验证码？

A：依照国家反诈工作部署及相关行业监管政策要求，对认证服务的短信发送能力进行了调整，具体可以查看[关于认证服务短信发送能力调整的通知](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Guides/agc-auth-adjust-sms-sending-0000002287652381)。

开发者若需要使用认证服务的短信发送能力，需要自行购买三方短信服务，认证服务可对接开发者提供的短信发送接口，来进行后续短信的正常下发。具体可参考[启用手机号码](https://developer.huawei.com/consumer/cn/doc/app/agc-help-auth-enable-authentication-method-0000002383148278#section16830152153116)。

Q：如何集成统一认证服务？

A：可以通过[Account Kit](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-introduction)来集成统一认证服务，具体参考Account Kit简介文档。

## 总结

除手机号码登录外，其他的如邮箱、华为账号等登录方式的接入都是类似的，可以参考[认证服务-登录](https://developer.huawei.com/consumer/cn/doc/app/agc-help-auth-login-0000002271496189)文档进行接入。

