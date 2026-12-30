# 编译时DevEco Studio提示Signing material error

**问题现象**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/Qeut_u45QMOzJZOHxSOjWg/zh-cn_image_0000002654797871.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA4C71D2395AD3E0E8FFF0F2207BBD289C430FDDA7715A7E57DBEFFF4474EB72 "点击放大")

**解决措施**

删除C盘用户路径下 .hvigor 文件夹中的 meta 文件，然后重新签名并编译。

