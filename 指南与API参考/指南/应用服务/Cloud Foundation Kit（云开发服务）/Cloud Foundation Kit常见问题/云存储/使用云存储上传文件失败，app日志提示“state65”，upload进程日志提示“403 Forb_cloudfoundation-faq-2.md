# 使用云存储上传文件失败，app日志提示""state":65"，upload进程日志提示"403 Forbidden"

**问题现象**

使用云存储上传文件失败，出现如下错误提示：

* app日志提示""state":65"

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/ELFrV9kCTzakkc8tLuW-Lw/zh-cn_image_0000002843778741.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BFD0D58B1F69F37C812CB06FC309FC5C41D427C6F9C50C7CE7ED08811990971)
* upload进程的日志提示"403 Forbidden"（通过设置"No filters"模式、过滤"C01C50"关键字查找）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/y-6-UvtGTrezk8WxJecv_g/zh-cn_image_0000002815738950.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=08EA65B395689346E684165DBF34BF601F2E8BDE424FEA79168EF5C4A6DE2148)

**解决措施**

出现此问题，可按照如下步骤排查和解决：

1. 请确认应用的签名方式正确。当前Cloud Foundation Kit支持[关联注册应用进行自动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-auto#section6333421192714)和[手动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual)两种方式。

2. 请确认已通过[AuthProvider](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/cloudfoundation-cloudcommon#authprovider)获取用户凭据。未配置用户凭据的情况下，服务端会返回"403 Forbidden"错误。

