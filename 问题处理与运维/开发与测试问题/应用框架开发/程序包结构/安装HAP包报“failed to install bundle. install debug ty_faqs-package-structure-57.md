# 安装HAP包报"failed to install bundle. install debug type not same"错误

**原因**

HAP包与设备上已安装的HAP的debug信息不一致导致的问题。

**解决措施**

1. 查看设备上应用的debug配置，如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/hzBq-NBnRz-nfTYYQY7M1w/zh-cn_image_0000002624635768.png?HW-CC-KV=V1&HW-CC-Date=20261224T071136Z&HW-CC-Expire=31536000000&HW-CC-Sign=96873C80170FE3E41FC18077052B86049A919A43D76BFBA52A37B1DDEB0120CB "点击放大")

2. 检查当前应用代码工程中module下的build-profile.json5文件中的debuggable字段配置（该字段可缺省，缺省值为false），确保与设备上本应用的debug配置一致。如果不一致，需要进行修改。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/84lXzBvXT42UVRx49vSPHA/zh-cn_image_0000002624475866.png?HW-CC-KV=V1&HW-CC-Date=20261224T071136Z&HW-CC-Expire=31536000000&HW-CC-Sign=5248FA0DB39025789B17B7D2D4C05454A0B013B59589CE1606C3DF9EAEB5CD1C "点击放大")

