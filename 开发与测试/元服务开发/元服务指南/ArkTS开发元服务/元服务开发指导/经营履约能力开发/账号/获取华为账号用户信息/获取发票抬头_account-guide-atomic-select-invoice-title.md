# 获取发票抬头

## 场景介绍

当元服务需要获取用户发票抬头时，可使用[选择发票抬头Button](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/scenario-fusion-button-invoice-title)，帮助用户打开发票抬头选择页面进行选择或管理发票抬头。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/dC7com-7Qf6nt2omUjOcWw/zh-cn_image_0000002834388353.png?HW-CC-KV=V1&HW-CC-Date=20261214T074731Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F04F74C464A6A9347D6CC19EB81AE05433359B3D205787988A3D700D6EBC508 "单击放大")

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/SqQfkabXR165hY4AkSkJZA/zh-cn_image_0000002805988660.png?HW-CC-KV=V1&HW-CC-Date=20261214T074731Z&HW-CC-Expire=31536000000&HW-CC-Sign=30B810CFC5181A5B43EF336B053FE56CE4CA8F83842BC924144D6A98ECB87899)

流程说明：

1. 用户需要使用发票抬头时，元服务通过调用Scenario Fusion Kit对应的Button组件并设置openType为CHOOSE_INVOICE_TITLE，打开华为账号发票抬头选择页。

2. 用户可以在发票抬头选择页选择已有发票抬头或者跳转到发票抬头管理页进行增加，用户点击确认后将关闭发票抬头选择页面，并返回用户选择的发票抬头。

## 开发前提

在进行代码开发前，请确保已按照"开发准备"章节中的指导完成[配置签名和指纹](https://developer.huawei.com/consumer/cn/doc/atomic-guides/account-atomic-sign-fingerprints)、[配置Client ID](https://developer.huawei.com/consumer/cn/doc/atomic-guides/account-atomic-client-id)。该场景无需申请账号权限。

## 开发步骤

开发者可参考Scenario Fusion Kit的[选择发票抬头Button](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/scenario-fusion-button-invoice-title)开发指南完成代码开发。

