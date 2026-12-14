# 安装HAP包报"failed to install bundle. install debug type not same"错误

**原因**

HAP包与设备上已安装的HAP的debug信息不一致导致的问题。

**解决措施**

1. 查看设备上应用的debug配置，如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/hzBq-NBnRz-nfTYYQY7M1w/zh-cn_image_0000002624635768.png?HW-CC-KV=V1&HW-CC-Date=20261214T021103Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CE8B12DBD9ECA60534E23FE3F05EC76200E2FA56A3CF2FD2DFCDB2264BEED62 "点击放大")

2. 检查当前应用代码工程中module下的build-profile.json5文件中的debuggable字段配置（该字段可缺省，缺省值为false），确保与设备上本应用的debug配置一致。如果不一致，需要进行修改。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/84lXzBvXT42UVRx49vSPHA/zh-cn_image_0000002624475866.png?HW-CC-KV=V1&HW-CC-Date=20261214T021103Z&HW-CC-Expire=31536000000&HW-CC-Sign=CAC7651BB441679D5763545B67605FA92B385A671D889A21427B3F7960533FED "点击放大")

