# 签名时，提示"Failed to query agreement signing records"

**问题现象**

使用未实名认证的华为账号登录会导致签名错误。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/h3k9QKAmSXKVxpf2uJXJPQ/zh-cn_image_0000002654838047.png?HW-CC-KV=V1&HW-CC-Date=20261201T073120Z&HW-CC-Expire=31536000000&HW-CC-Sign=892EAA68BD8AA4F3FFDB366C54FA24E306D31FDC2148C369E2523F9DC3AE2CA2)

**解决措施**

出现该问题的原因是签名过程中，DevEco Studio与查询协议的连接通道发生异常

请尝试以下两种方法解决此问题

方式一：该问题可能是由于DevEco Studio的HTTP代理问题引起的，请参考[配置代理](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-environment-config)。

方式二：进行开发者实名认证，具体指导可以参考[实名认证介绍](https://developer.huawei.com/consumer/cn/doc/app/hdc-verification-introduction-0000002752607793)。

