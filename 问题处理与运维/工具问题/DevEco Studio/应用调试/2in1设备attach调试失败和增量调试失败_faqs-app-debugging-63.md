# 2in1设备attach调试失败和增量调试失败

**问题现象**

1、2in1设备应用调试失败，报错信息如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/5pNhxEOXSYeEyRCq_yFvhw/zh-cn_image_0000002654838125.png?HW-CC-KV=V1&HW-CC-Date=20261211T092743Z&HW-CC-Expire=31536000000&HW-CC-Sign=1719E45FF1E707A582F3AE45947F260D83B036DD55761D5A066C571E882DA417)

2、2in1设备应用使用增量调试失败，报错信息如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/20Njy9EHTcqqKe9uygo4Jg/zh-cn_image_0000002624478808.png?HW-CC-KV=V1&HW-CC-Date=20261211T092743Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BADF541D7E6DBA1BA0118E8079D2E25B1F620FFDB46542C7D3775D70E333318)

**解决措施**

2in1设备报上述错误可能原因是应用开启了应用加速服务功能，请在设备的**设置 > 应用加速服务**中，查看应用是否开启了应用加速服务，并关闭应用的加速服务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/50NYNpwiRoyy-C8ky7nHKg/zh-cn_image_0000002654798173.png?HW-CC-KV=V1&HW-CC-Date=20261211T092743Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4CB4F7BBAFDF75C160395BF4FDCA0234F3A6FBB74117A15117CC09F20D6A8AD)

