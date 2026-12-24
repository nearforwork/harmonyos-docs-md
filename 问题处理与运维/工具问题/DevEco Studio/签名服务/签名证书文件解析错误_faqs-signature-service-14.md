# 签名证书文件解析错误

**问题现象**

打包签名提示"**DerValue.getOID, not an OID 49 Detail: Please check the message from tools**"错误。

**可能原因**

解析证书文件失败，一般情况是由于用户传入了非标准证书文件或证书文件损坏而导致。

**常见错误场景**

Certpath file配置了错误的证书文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/mU5ixZTFQIWFBWM1YPK4zA/zh-cn_image_0000002654798101.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0E7D0C2BC32C6FF23C7410EB55964D0DCE2C54045154033D4EAE251FB072229)

**解决措施**

检查Certpath file配置的证书文件是否为标准证书文件，检查方式如下：

DevEco Studio Terminal窗口使用keytool命令查看配置的证书文件，示例：keytool -printcert -file ${Certpath file}。

* 格式正确的证书文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/rAJUa7bZTHyXhfRXBEQsYQ/zh-cn_image_0000002624638650.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9546DBC5D0CE8014EC6632BC981FB5EBAE0624FFF0C222180BB6F90677A106A)

* 格式错误的证书文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/rmRyfGarTBasdh4j-lXN5g/zh-cn_image_0000002654838053.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=113E72D2078E6B409CEE67850651BE299BC5D7EAD0BA47B177DA2B4E74F66CD3)

