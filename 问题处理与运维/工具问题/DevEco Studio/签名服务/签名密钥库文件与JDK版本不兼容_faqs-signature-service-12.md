# 签名密钥库文件与JDK版本不兼容

**问题现象**

打包签名提示"**init keystore failed : parseAlgParameters failed:ObjectIdentifier()**"错误。

**可能原因**

使用高版本JDK生成签名密钥库文件，使用低版本的JDK执行签名，因为兼容性问题无法解析签名密钥库文件，导致签名失败。

**常见错误场景**

1. DevEco Studio自动生成签名密钥库文件（*.p12），使用DevEco Studio预置的JDK，用户使用本地的低版本JDK进行签名，导致签名失败。
2. 用户使用本地高版本JDK生成签名密钥库文件（*.p12），使用DevEco Studio进行打包签名，DevEco Studio中预置的JDK版本低于用户的JDK，导致签名失败。

**解决措施**

请检查当前使用的JDK版本和生成签名证书文件使用的JDK版本，确保JDK版本一致，JDK版本信息查看方法如下：

1. 查看DevEco Studio预置的JDK版本信息，DevEco Studio Terminal窗口执行java -version命令，当前示例DevEco Studio预置的JDK版本为21.0.6。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/StT7LEBDRGORab_ShDuG0A/zh-cn_image_0000002624478736.png?HW-CC-KV=V1&HW-CC-Date=20261224T062307Z&HW-CC-Expire=31536000000&HW-CC-Sign=661FC235ED03E91F69469857C61271FF25CAD50CB22A45F5A88819F8055A9719)

2. 查看本地系统JDK版本信息，CMD窗口执行java -version命令，当前示例本地系统JDK版本为1.8.0_292，与步骤1示例中DevEco Studio预置的JDK版本不一致。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/f_veWZISQdGZW5dlVuELoA/zh-cn_image_0000002654798099.png?HW-CC-KV=V1&HW-CC-Date=20261224T062307Z&HW-CC-Expire=31536000000&HW-CC-Sign=04D0F396AF3D08E1B46D77C558E01CB8B5E5DD8E8534169E9910E9AF7AE838B7)

