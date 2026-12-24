# 签名密钥库文件口令错误

**问题现象**

打包签名提示"**Init keystore failed: keystore password was incorrect**"错误。

**可能原因**

签名密钥库文件口令错误。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/9cHPq9gWRFqjDJ5Xm2qrnw/zh-cn_image_0000002624638648.png?HW-CC-KV=V1&HW-CC-Date=20261224T062307Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA0EE6E66BF7CFED3257A77B49AB36E56D20C293C11BCF90BC479714E62F57C0)

**解决措施**

使用正确的密钥库文件口令，密钥库文件口令验证方式如下：

打开DevEco Studio Terminal窗口，使用keytool命令行工具验证密钥库文件口令，示例：keytool -list -keystore ${Store file} -storepass ${Store password}。

* 口令正确示例

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/K8kymzo3QICQqJHc0Mm8Zg/zh-cn_image_0000002654838049.png?HW-CC-KV=V1&HW-CC-Date=20261224T062307Z&HW-CC-Expire=31536000000&HW-CC-Sign=23AFE824E38FD1671E4759DEEBE9B3C0443B55C0E90A25A253E164155E454F9B)

* 口令错误示例

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/48h_s6mvTceOPU2S0qDSkA/zh-cn_image_0000002624478740.png?HW-CC-KV=V1&HW-CC-Date=20261224T062307Z&HW-CC-Expire=31536000000&HW-CC-Sign=08A9187E2F22CE1CA11EEA6E94F74832D4C6D89F99F02E2FE5761642E2677D0A)

