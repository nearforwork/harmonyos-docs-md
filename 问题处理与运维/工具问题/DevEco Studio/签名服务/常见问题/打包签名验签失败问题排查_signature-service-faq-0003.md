# 打包签名验签失败问题排查

**Q：打包签名提示"Verify Signature failed"错误。**

**A**：

**问题原因**：签名使用密钥库文件内的私钥与证书不匹配，导致工具验证签名失败。

**错误场景**：

场景1、打包签名场景，签名时使用的证书和密钥不一致，证书文件中包含的公钥与签名密钥库文件内keyalias对应的私钥不匹配。

场景2、验证包完整性场景，已签名的HAP包被篡改。

**解决方案**：

场景1：检查配置的证书文件和密钥库文件是否匹配，检查步骤如下：

1、查看签名配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/V9uygU06SI2tbRnkezkRPQ/zh-cn_image_0000002802125865.png?HW-CC-KV=V1&HW-CC-Date=20261225T062447Z&HW-CC-Expire=31536000000&HW-CC-Sign=E87FC3C2A6DF31E1B97ABD27A440D06DE8E87847C61B3217B8A2CC37662509AC "点击放大")

2、查看密钥库文件签名密钥关联的证书公钥信息（SubjectKeyIdentifier），示例：keytool -list -v -keystore ${Store file} -storepass ${Store password} -alias ${Key alias}。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/XsvEEVQlS_6EeYYYzI3GsQ/zh-cn_image_0000002772846016.png?HW-CC-KV=V1&HW-CC-Date=20261225T062447Z&HW-CC-Expire=31536000000&HW-CC-Sign=D163C58A9D332FB0069F2EF30C8FE883BEB2F069554DC4DB31156A7DAF0B0FE8 "点击放大")

3、查看配置的证书文件中公钥信息，应用市场申请的证书，发布者是CN=Huawei CBG Developer Relations CA G2, OU=Huawei CBG, O=Huawei, C=CN，示例：keytool -printcert -file ${Certpath file}。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/oBu6R5vKRMWN3IiL5ZXHfg/zh-cn_image_0000002802045771.png?HW-CC-KV=V1&HW-CC-Date=20261225T062447Z&HW-CC-Expire=31536000000&HW-CC-Sign=29FE2ED418FD927384068BCF8B889D247E9DD6ABA0F8EA19A116AF386D312848 "点击放大")

步骤2与步骤3中的公钥信息（SubjectKeyIdentifier）不一致，则配置的证书文件和密钥库文件不匹配。

场景2：重新打包签名。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/hMtGgU30S3Wf7AVPJlVyXg/zh-cn_image_0000002772686040.png?HW-CC-KV=V1&HW-CC-Date=20261225T062447Z&HW-CC-Expire=31536000000&HW-CC-Sign=766809DDCA25D35355562F0EC3ED2D07708CCA0A73BF4532F3B1803188A6A3B4 "点击放大")

