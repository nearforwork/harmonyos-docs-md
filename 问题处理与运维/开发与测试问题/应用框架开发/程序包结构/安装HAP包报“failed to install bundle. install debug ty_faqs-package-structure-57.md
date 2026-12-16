# 安装HAP包报"failed to install bundle. install debug type not same"错误

**原因**

HAP包与设备上已安装的HAP的debug信息不一致导致的问题。

**解决措施**

1. 查看设备上应用的debug配置，如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/hzBq-NBnRz-nfTYYQY7M1w/zh-cn_image_0000002624635768.png?HW-CC-KV=V1&HW-CC-Date=20261216T093735Z&HW-CC-Expire=31536000000&HW-CC-Sign=06A12FB1524FA371CE2B60A91527E881412F11A53C6ED70217A06F57DD6B6015 "点击放大")

2. 检查当前应用代码工程中module下的build-profile.json5文件中的debuggable字段配置（该字段可缺省，缺省值为false），确保与设备上本应用的debug配置一致。如果不一致，需要进行修改。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/84lXzBvXT42UVRx49vSPHA/zh-cn_image_0000002624475866.png?HW-CC-KV=V1&HW-CC-Date=20261216T093735Z&HW-CC-Expire=31536000000&HW-CC-Sign=0398E00C2BF0A962D773556C2D73709A63384A630927358CD4FE42E9A8253E08 "点击放大")

