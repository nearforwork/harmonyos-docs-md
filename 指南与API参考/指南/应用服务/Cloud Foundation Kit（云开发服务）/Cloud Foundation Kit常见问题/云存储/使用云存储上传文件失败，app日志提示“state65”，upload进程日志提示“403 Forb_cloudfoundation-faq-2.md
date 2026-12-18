# 使用云存储上传文件失败，app日志提示""state":65"，upload进程日志提示"403 Forbidden"

**问题现象**

使用云存储上传文件失败，出现如下错误提示：

* app日志提示""state":65"

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/BMMKAsbRSlKi8u0OllSfBA/zh-cn_image_0000002838524749.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB42E25DF475246FB91172874180102209750B56C162417A3A1962886FD60346)
* upload进程的日志提示"403 Forbidden"（通过设置"No filters"模式、过滤"C01C50"关键字查找）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/8-6ZBiiJQXa4cTya-7fcrg/zh-cn_image_0000002810524848.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC3D49D999FDCB5C26FCCFD7970BA11CAFEA77679C55E846F593AB53CC3F63F4)

**解决措施**

出现此问题，可按照如下步骤排查和解决：

1. 请确认应用的签名方式正确。当前Cloud Foundation Kit支持[关联注册应用进行自动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-auto#section6333421192714)和[手动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual)两种方式。

2. 请确认已通过[AuthProvider](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/cloudfoundation-cloudcommon#authprovider)获取用户凭据。未配置用户凭据的情况下，服务端会返回"403 Forbidden"错误。

