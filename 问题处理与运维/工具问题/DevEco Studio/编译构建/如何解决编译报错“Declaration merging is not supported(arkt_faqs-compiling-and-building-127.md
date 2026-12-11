# 如何解决编译报错"Declaration merging is not supported(arkts-no-decl-merging)" 或 "Cannot redeclare block-scoped variable 'xxx'"的问题

**问题现象**

在不同的文件中声明相同变量、interface、enum等类型，DevEco Studio不报错，但编译时会报错。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/G9m5Oq25QFG_fyEkX1Rsfw/zh-cn_image_0000002624478606.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6B281FF3E37304B9528E793D6B2FBD5619DEE7906F1003A82B9EE07FD53339F)

**解决方案**

如果文件中不包含export关键字，该文件将视为全局命名空间的一部分。

