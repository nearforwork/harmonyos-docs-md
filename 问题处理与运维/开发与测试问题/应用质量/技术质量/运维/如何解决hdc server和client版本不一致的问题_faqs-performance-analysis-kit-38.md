# 如何解决hdc server和client版本不一致的问题

**问题现象**

hdc.log 中的报错信息为"Daemon Session Handshake failed"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/bSTwWw8DSDegMmFysamQJg/zh-cn_image_0000002624476472.png?HW-CC-KV=V1&HW-CC-Date=20261218T030520Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB0B7EEB896B3383997C5ED77214E71A666090E1D00A070F9B06FBCCF22CE8A4 "点击放大")

**解决措施**

1. 通过以下命令检查server和client的版本是否匹配。 hdc checkserver

2. 执行以下命令，终止其他版本的服务器。 hdc kill

