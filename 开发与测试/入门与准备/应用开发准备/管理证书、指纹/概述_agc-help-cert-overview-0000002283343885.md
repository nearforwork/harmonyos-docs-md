# 概述

证书是由HarmonyOS 开发者中心颁发的数字证书，用于验证应用的身份和签名。通过证书，验证应用身份，可以确保应用由合法开发者发布；对应用签名，可以确保应用的完整性和来源的可靠性。证书格式为.cer，包含公钥、证书指纹（即证书的摘要信息）等信息。

根据业务与场景需求，您可以使用不同类型的证书。

|证书类型|适用业务与场景|
|:-------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|[调试证书](https://developer.huawei.com/consumer/cn/doc/app/agc-help-debug-cert-0000002283256797)|用于应用/元服务调试场景。在调试阶段，使用手动签名时，需要配置调试证书。|
|[发布证书](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-cert-0000002283336729)|用于应用/元服务发布场景。在发布阶段，需要使用发布证书手动签名后，才能编译构建正式发布包。|
|[In-house发布证书](https://developer.huawei.com/consumer/cn/doc/app/agc-help-inhouse-cert-0000002248337770)|适用于企业内网向内部员工分发专属应用，不可公开渠道发布；无需上架华为应用市场，可自主托管包、灵活管控版本节奏，需保障仅员工可安全获取；仅支持 Stage 模型鸿蒙应用，暂不支持元服务、实况窗服务。|
|[企业应用发布证书](https://developer.huawei.com/consumer/cn/doc/app/agc-help-enterprise-cert-0000002248177978)|企业应用是指企业内部自研应用或者采购的三方应用，由于信息安全、网络保护等原因，不上架华为应用市场，在企业内部通过企业私有应用商店或者本地离线安装等方式分发，仅支持在搭载企业级操作系统的鸿蒙电脑上安装运行使用，不支持手机、平板等其他鸿蒙设备。|
|[二进制证书](https://developer.huawei.com/consumer/cn/doc/app/agc-help-binary-cert-0000002408063605)|用于二进制程序签名。二进制程序需使用二进制证书签名，才能在鸿蒙PC上正常运行。 二进制证书现已不再支持新增申请，如有鸿蒙PC分发需求请申请Developer ID 证书|
|[Developer ID证书](https://developer.huawei.com/consumer/cn/doc/app/hdc-developerid-cert-0000002794640291)|用于不上架鸿蒙PC分发的应用程序（含二进制程序），才能在鸿蒙PC上正常运行。|
|[云管理证书](https://developer.huawei.com/consumer/cn/doc/app/agc-help-cloud-cert-0000002572233173)|用于HUAWEI DevEco Studio自动重签名场景。使用DevEco Studio上传软件包，且上传类型选择AppGallery Connect、Testing Only、或Custom（签名管理方式选择Automatically manage signing）时，HarmonyOS 开发者中心将自动在开发者账号下生成一个云管理证书，开发者可以在HarmonyOS 开发者中心查看或轮换云管理证书。|

