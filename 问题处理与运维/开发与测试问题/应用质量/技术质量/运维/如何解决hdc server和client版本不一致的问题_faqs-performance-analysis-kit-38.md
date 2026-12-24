# 如何解决hdc server和client版本不一致的问题

**问题现象**

hdc.log 中的报错信息为"Daemon Session Handshake failed"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/bSTwWw8DSDegMmFysamQJg/zh-cn_image_0000002624476472.png?HW-CC-KV=V1&HW-CC-Date=20261224T071150Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5649A4FAD6C6FE136FB987E50D9B21B3704211549F671D4CA7EF3152DF7D675 "点击放大")

**解决措施**

1. 通过以下命令检查server和client的版本是否匹配。 hdc checkserver

2. 执行以下命令，终止其他版本的服务器。 hdc kill

