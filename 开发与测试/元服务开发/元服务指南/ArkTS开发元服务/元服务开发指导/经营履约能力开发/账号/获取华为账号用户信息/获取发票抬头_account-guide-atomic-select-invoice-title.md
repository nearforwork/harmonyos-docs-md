# 获取发票抬头

## 场景介绍

当元服务需要获取用户发票抬头时，可使用[选择发票抬头Button](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/scenario-fusion-button-invoice-title)，帮助用户打开发票抬头选择页面进行选择或管理发票抬头。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/ThYQzztoRPauGp-oKY0b9Q/zh-cn_image_0000002829710301.png?HW-CC-KV=V1&HW-CC-Date=20261204T123202Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE2150904CF368B166876C2CC4E94B7EA68546E4FDE10FEE638E1709C948FEA2 "单击放大")

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/0Or-EtttSoGa9cLdPWCI4Q/zh-cn_image_0000002829750241.png?HW-CC-KV=V1&HW-CC-Date=20261204T123202Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EDBE65D29DCF88848D3BB91563D49E78F57F8B18A28953E5B3BF57F9DE8F672)

流程说明：

1. 用户需要使用发票抬头时，元服务通过调用Scenario Fusion Kit对应的Button组件并设置openType为CHOOSE_INVOICE_TITLE，打开华为账号发票抬头选择页。

2. 用户可以在发票抬头选择页选择已有发票抬头或者跳转到发票抬头管理页进行增加，用户点击确认后将关闭发票抬头选择页面，并返回用户选择的发票抬头。

## 开发前提

在进行代码开发前，请确保已按照"开发准备"章节中的指导完成[配置签名和指纹](https://developer.huawei.com/consumer/cn/doc/atomic-guides/account-atomic-sign-fingerprints)、[配置Client ID](https://developer.huawei.com/consumer/cn/doc/atomic-guides/account-atomic-client-id)。该场景无需申请账号权限。

## 开发步骤

开发者可参考Scenario Fusion Kit的[选择发票抬头Button](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/scenario-fusion-button-invoice-title)开发指南完成代码开发。

