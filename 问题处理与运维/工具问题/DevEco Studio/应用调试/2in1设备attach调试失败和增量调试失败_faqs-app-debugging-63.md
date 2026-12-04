# 2in1设备attach调试失败和增量调试失败

**问题现象**

1、2in1设备应用调试失败，报错信息如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/5pNhxEOXSYeEyRCq_yFvhw/zh-cn_image_0000002654838125.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=F81467D545190543A36C08C25EF65BF9CC8D1E8BD07AEDDB4FD87EEB0F3ECEC3)

2、2in1设备应用使用增量调试失败，报错信息如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/20Njy9EHTcqqKe9uygo4Jg/zh-cn_image_0000002624478808.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AEF312067C569E87772BAE06F767DCCB44096B37D1227EFD2885FD056D22DF6)

**解决措施**

2in1设备报上述错误可能原因是应用开启了应用加速服务功能，请在设备的**设置 > 应用加速服务**中，查看应用是否开启了应用加速服务，并关闭应用的加速服务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/50NYNpwiRoyy-C8ky7nHKg/zh-cn_image_0000002654798173.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FFA623C8553DDBBE819BDD6C519FEAEE1D0B7098BAE903E8239B331C42369CA)

