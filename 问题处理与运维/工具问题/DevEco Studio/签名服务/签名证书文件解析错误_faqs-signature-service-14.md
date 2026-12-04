# 签名证书文件解析错误

**问题现象**

打包签名提示"**DerValue.getOID, not an OID 49 Detail: Please check the message from tools**"错误。

**可能原因**

解析证书文件失败，一般情况是由于用户传入了非标准证书文件或证书文件损坏而导致。

**常见错误场景**

Certpath file配置了错误的证书文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/mU5ixZTFQIWFBWM1YPK4zA/zh-cn_image_0000002654798101.png?HW-CC-KV=V1&HW-CC-Date=20261201T073120Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFD1458A7678BF4D5E10AAF3D1EF3486F7DE091401BDD5120BF92351DD59F516)

**解决措施**

检查Certpath file配置的证书文件是否为标准证书文件，检查方式如下：

DevEco Studio Terminal窗口使用keytool命令查看配置的证书文件，示例：keytool -printcert -file ${Certpath file}。

* 格式正确的证书文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/rAJUa7bZTHyXhfRXBEQsYQ/zh-cn_image_0000002624638650.png?HW-CC-KV=V1&HW-CC-Date=20261201T073120Z&HW-CC-Expire=31536000000&HW-CC-Sign=17497BAA3E426145232085EB576FE95DB96B24A505D142250E1AE3C943A574BB)

* 格式错误的证书文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/rmRyfGarTBasdh4j-lXN5g/zh-cn_image_0000002654838053.png?HW-CC-KV=V1&HW-CC-Date=20261201T073120Z&HW-CC-Expire=31536000000&HW-CC-Sign=255681C852CD09AB6FE9EEDC34E03B9BF04C94E2926F73EE9C6167DB831A6408)

