# 如何定位安全基础质量测试检测不通过问题

## 问题现象

使用DevEco Testing执行[安全基础质量测试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/other-test#section2492910181110)，检测报告中部分检测项不通过，可以点击检测失败项后面的"查看"按钮，然后进入详情页中查看具体的报错详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/-ObAzGnMS0qvEqxMGRvgaw/zh-cn_image_0000002631296864.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=43D18019FBB424B2905EA850C544F6A98FEFF7E97E1FC34AC94BCC6E960C6DC7 "点击放大")

问题一：测试报告中"应用权限申请遵循最小化原则"测试结果不通过。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/gApspj-BSSGYJmO9iBdOeg/zh-cn_image_0000002631296866.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=B742F610E8C1073561B4962531AB9663327A620F2121E3E5CB80989468A39498 "点击放大")

问题二：测试报告中"应用所需权限必须在应用的配置文件中严格按照权限开发指导逐个声明"测试结果不通过。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/PcQ9iXt-Qg-R_x1vf5ETAg/zh-cn_image_0000002661496107.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=637AED97761C44E5D2DDD38DB9E75DE7B622307EC7DE8B77AE3C92B5E6F32C92 "点击放大")

## 解决方案

问题一解决方案：

1. 查看问题描述中所列的异常权限： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/JvfKlE1TT2C66IdA9ACOgQ/zh-cn_image_0000002631137366.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=365ACC12DD1F935A0AE965E60E6FF47DD475205AD7305B4081323BC4C416161E "点击放大")

2. 在[module.json5配置文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)中requestPermissions字段下面找到问题描述所列的权限，在[应用权限列表](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-permissions)中查找权限名称：确认是否支持、权限是否废弃、权限拼写是否有误。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/BMzLKegoRKm3Wp1WXrg5jQ/zh-cn_image_0000002661496509.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=F753F8AF4A68FFB33ECA217EE5BC50F02161D2B40F8C8523938B69063A576065)

问题二解决方案：

1. 查看问题描述中报错原因（以下为举例）。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/q72JrVAbQeGHu-aDvwcTzw/zh-cn_image_0000002631137422.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABCD695A2D55F9CD3B912A30F8C34847522E1B2ECC9E606A6CF7628A4C70140E "点击放大")

2. 在module.json5配置文件中查找该权限，因为ohos.permission.ACCESS_BLUETOOTH是UserGrant权限，所以usedScene是必填项，需要补充usedScene属性。参考文档[声明权限](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/declare-permissions#在配置文件中声明权限)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/3LnNb9F6RiSorrPn-OvoOA/zh-cn_image_0000002661376615.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=27C0D6AB8AEADFCD459591512F0F899345DB711A2C88CF182D1AD1C060A05C98)

   权限类型确认可查看[应用权限列表](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-permissions)。

