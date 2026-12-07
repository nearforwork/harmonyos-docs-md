# 申请企业应用重签名证书

对于通过企业MDM应用或者离线安装器分发的企业应用，当前仅使用开发者自身的证书进行签名，存在一定安全风险。为提升企业应用分发的安全性，HarmonyOS 开发者中心提供了企业应用重签名证书，用于对企业应用进行安全检测与签名。

在发布企业应用时，您需要使用企业应用重签名证书对应用包签名。请参考本文档申请并下载企业应用重签名证书。
> 说明
>
> 企业应用重签名证书仅支持企业开发者使用，且每个账号仅可申请2个企业应用重签名证书。

## 申请开通权限

您需满足如下条件，才可申请企业应用重签名证书：

1. [注册华为开发者账号](https://developer.huawei.com/consumer/cn/doc/start/registration-and-verification-0000001053628148)并[完成企业开发者实名认证](https://developer.huawei.com/consumer/cn/doc/start/ht-edrna-0000001154848578)
2. 申请开通权限，方法如下：
   * 申请须知：权限申请请使用企业邮箱提交，个人邮箱不予受理。
   * 申请邮箱地址：agconnect@huawei.com。
   * 邮件标题：[申请企业应用重签名证书]-[应用名称]-[应用包名]-[APP ID]-[Developer ID]，Developer ID等查询方法可参见[查看应用信息](https://developer.huawei.com/consumer/cn/doc/app/agc-help-view-app-info-0000002282674569)。
   * 邮件正文：请说明申请原因。

## 准备工作

* 请准备好[证书请求文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual#section1245916381106)。
* 请确保您的账号角色已[获取"访问发布类证书"权限](https://developer.huawei.com/consumer/cn/doc/app/hdc-team-account-guide-0000002752529227#ZH-CN_TOPIC_0000002789634982__li554810202712)。

## 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"开发者管理"页面。
2. 左侧导航栏选择"ID、证书和Profile > 证书"，进入"证书"页面，点击"新增证书"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/3f7fieSxTtS2AMZX-1Lauw/zh-cn_image_0000002789795888.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=723B61B7915CC4764F0916B635F1A061F0EBE00781C6C690D989675FD3DB4589)

3. 在弹出的"新增证书"窗口填写要申请的证书信息，点击"提交"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/xyIO86T1QGyI3b2RJIE4Hw/zh-cn_image_0000002789795890.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9A99B84184DFDB609C8D42FCB6B38C706EF48A8005545BB40A55B4E90CD211B)

   |参数|说明|
   |:------------|:-----------------|
   |证书名称|自定义证书名称，不超过100个字符。|
   |证书类型|选择"企业应用重签名证书"。|
   |选取证书请求文件（CSR）|上传准备好的证书请求文件。|

4. 证书申请成功后，"证书"页面展示证书名称等信息。点击"下载"，将生成的证书保存至本地，供后续发布签名使用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/83QjYuafSWS175oc8QUA4Q/zh-cn_image_0000002818955275.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DA6B6419BB50FDA23E757A0CFE0CA2F7252BF427A9854F9BE5D479633DD659B)

   > 注意
   > * 证书申请成功即为"生效"状态。若证书状态变为"失效"，表示当前证书已不可用，您需要重新申请证书。
   > * 证书一旦废除将不可恢复，请谨慎操作。

