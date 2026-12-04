# 如何定位安全基础质量测试检测不通过问题

## 问题现象

使用DevEco Testing执行[安全基础质量测试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/other-test#section2492910181110)，检测报告中部分检测项不通过，可以点击检测失败项后面的"查看"按钮，然后进入详情页中查看具体的报错详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/-ObAzGnMS0qvEqxMGRvgaw/zh-cn_image_0000002631296864.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEB55D69ABAD734422AF8CC7CFD06FC2A0BE384CE29D9C4A68BCD7DF9D93906A "点击放大")

问题一：测试报告中"应用权限申请遵循最小化原则"测试结果不通过。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/gApspj-BSSGYJmO9iBdOeg/zh-cn_image_0000002631296866.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=95C3A9E4288692E7F1BE217E3BB4E68C60CB07FF44DD1CB2F1AC5E0575FBB95E "点击放大")

问题二：测试报告中"应用所需权限必须在应用的配置文件中严格按照权限开发指导逐个声明"测试结果不通过。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/PcQ9iXt-Qg-R_x1vf5ETAg/zh-cn_image_0000002661496107.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD368C0871BE3520E1F25225C2DED5A0BB0C9E40C2F4B56DD0713F4B34FD3439 "点击放大")

## 解决方案

问题一解决方案：

1. 查看问题描述中所列的异常权限： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/JvfKlE1TT2C66IdA9ACOgQ/zh-cn_image_0000002631137366.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6DD482FA1D3D269391202B371A16720DBF6633A3F059481AA16ED948B1D131D "点击放大")

2. 在[module.json5配置文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)中requestPermissions字段下面找到问题描述所列的权限，在[应用权限列表](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-permissions)中查找权限名称：确认是否支持、权限是否废弃、权限拼写是否有误。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/BMzLKegoRKm3Wp1WXrg5jQ/zh-cn_image_0000002661496509.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=90D05D3BF9F89A941B5EB74CE7D265DC84A62B283660962BE3A82A7237EFFFE5)

问题二解决方案：

1. 查看问题描述中报错原因（以下为举例）。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/q72JrVAbQeGHu-aDvwcTzw/zh-cn_image_0000002631137422.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAF0D34669B66DBE87C639041434155596140BF5F98D83FE544527B54FB0A3AC "点击放大")

2. 在module.json5配置文件中查找该权限，因为ohos.permission.ACCESS_BLUETOOTH是UserGrant权限，所以usedScene是必填项，需要补充usedScene属性。参考文档[声明权限](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/declare-permissions#在配置文件中声明权限)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/3LnNb9F6RiSorrPn-OvoOA/zh-cn_image_0000002661376615.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A1C34FFDB418207A7E98CEB542F4DE152B8368387B56D90D7FC11021844664D)

   权限类型确认可查看[应用权限列表](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-permissions)。

