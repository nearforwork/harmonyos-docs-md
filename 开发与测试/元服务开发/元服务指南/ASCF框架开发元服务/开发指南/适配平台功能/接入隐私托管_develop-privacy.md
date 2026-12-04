# 接入隐私托管

1. 隐私托管

   为统一用户体验和上架审核更快更省心，元服务须接入平台隐私托管，平台统一向用户弹出隐私协议弹窗。

   不允许开发者使用自行设计的隐私弹窗。

   不允许同时弹出2个隐私弹框影响用户体验。

   隐私托管后，开发者仅需要配置隐私内容，用户协议。接入方法请参考[隐私托管](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/develop-privacy-hosting)。
2. 申请权限

   元服务根据所属类目向平台申请开通对应类目允许的权限。权限获取应遵从在合理必要的场景、最小化申请使用敏感权限，并告知敏感权限使用目的。不允许在首次启动元服务非必要场景时提前向用户申请权限。非必要权限关闭，不影响基本功能使用。用户拒绝授权后，不应频繁弹框申请与当前服务场景无关的权限。具体如何申请权限请参考[授权](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/develop-authorization)。

