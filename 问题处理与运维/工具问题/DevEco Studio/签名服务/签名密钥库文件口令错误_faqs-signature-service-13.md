# 签名密钥库文件口令错误

**问题现象**

打包签名提示"**Init keystore failed: keystore password was incorrect**"错误。

**可能原因**

签名密钥库文件口令错误。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/9cHPq9gWRFqjDJ5Xm2qrnw/zh-cn_image_0000002624638648.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=75E6EFCB6499E0284C2B9D674B78E960204560FA57CE9292FB16F14B7871F482)

**解决措施**

使用正确的密钥库文件口令，密钥库文件口令验证方式如下：

打开DevEco Studio Terminal窗口，使用keytool命令行工具验证密钥库文件口令，示例：keytool -list -keystore ${Store file} -storepass ${Store password}。

* 口令正确示例

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/K8kymzo3QICQqJHc0Mm8Zg/zh-cn_image_0000002654838049.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=4316D48C8C940BFB4232BD11CBBE5E4D34AF4C9D04B63209C2581B179AEA53E6)

* 口令错误示例

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/48h_s6mvTceOPU2S0qDSkA/zh-cn_image_0000002624478740.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=D00E90D2F90502A5A81D9E27CA3B3B3B406B9EB348125784E4CB9B4B6B7186C1)

