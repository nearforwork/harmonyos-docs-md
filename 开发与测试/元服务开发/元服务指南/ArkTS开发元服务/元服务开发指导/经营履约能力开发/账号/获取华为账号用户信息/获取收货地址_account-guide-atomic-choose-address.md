# 获取收货地址

## 场景介绍

当元服务需要获取用户收货地址时，可使用[选择收货地址Button](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/scenario-fusion-button-ship-to)，引导用户添加或选择已有的收货地址，并最终获取用户的收货地址。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/cR1POGGTRZ-Edn2rVNSEig/zh-cn_image_0000002825338345.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=F54C0071E315C29C64B9E57EBA04E4E1638BEE98865DB6273C619A39F650668D "点击放大")

## 约束与限制

收货地址中的手机号信息仅支持输入中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）手机号、地址信息只支持填写中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/5YYOi_pdQdaOZzz7ZB03ZQ/zh-cn_image_0000002797058350.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7164FFF2106CF94A1F22B85C8075E462EB978C4B6CD22DD8BBEA0608FA87B0F)

流程说明：

1. 用户需要使用收货地址时，元服务通过调用Scenario Fusion Kit对应的Button组件并设置openType为CHOOSE_ADDRESS，打开华为账号收货地址管理页面。

2. 用户可以在收货地址管理页面添加新的收货地址或者选择已有收货地址，点击确认后可将选择的收货地址返回给元服务。

## 开发前提

在进行代码开发前，请先确认以下准备工作是否完成：

1、是否完成[申请账号权限](https://developer.huawei.com/consumer/cn/doc/atomic-guides/account-guide-atomic-permissions)，未申请通过调用获取收货地址API，将返回[1008100005 应用未申请对应permissions权限](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-account-kit#section1008100005-应用未申请对应permissions权限)错误码，无法获取收货地址。
> 说明
>
> 如果在权限申请前已完成"配置签名和指纹"，则需要重新[申请调试Profile](https://developer.huawei.com/consumer/cn/doc/app/agc-help-debug-profile-0000002248181278)，并重新[手动配置签名信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual)。

2、是否完成[配置签名和指纹](https://developer.huawei.com/consumer/cn/doc/atomic-guides/account-atomic-sign-fingerprints)、[配置Client ID](https://developer.huawei.com/consumer/cn/doc/atomic-guides/account-atomic-client-id)，未配置调用获取收货地址API，将返回[1008100004 应用指纹证书校验失败](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-account-kit#section1008100004-应用指纹证书校验失败)错误码，无法获取收货地址。

## 开发步骤

开发者可参考Scenario Fusion Kit的[选择收货地址Button](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/scenario-fusion-button-ship-to)开发指南完成代码开发。

