# 2in1设备attach调试失败和增量调试失败

**问题现象**

1、2in1设备应用调试失败，报错信息如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/5pNhxEOXSYeEyRCq_yFvhw/zh-cn_image_0000002654838125.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=995A0F4902D724D23B338F17D1076DE1945169FCB078452A12EC9B424B2533C9)

2、2in1设备应用使用增量调试失败，报错信息如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/20Njy9EHTcqqKe9uygo4Jg/zh-cn_image_0000002624478808.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=011019011394A1A5A1FE0495B6E45BE7576CF8CEE55F694880D61BAB3C4D79C3)

**解决措施**

2in1设备报上述错误可能原因是应用开启了应用加速服务功能，请在设备的**设置 > 应用加速服务**中，查看应用是否开启了应用加速服务，并关闭应用的加速服务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/50NYNpwiRoyy-C8ky7nHKg/zh-cn_image_0000002654798173.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=355CDBD668E405E8F2D3A3E430A91434F58382E36051CEE9D4A56131FDE020FD)

