# 如何重命名本地引用库

## 问题现象

DevEco Studio升级到最新的release版本以后，添加本地的依赖重命名报错，有没有对本地引用库进行重命名的方法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/BActxGGsSAGbKiFPe_3T8g/zh-cn_image_0000002658928871.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5A6A86085D0094FF3A109B9E8AEDF11D77B513628037426CEC1B85BA7197B5F "点击放大")

## 背景知识

升级到DevEco Studio Beta1（5.0.3.800）及以上版本，新建工程的工程级build-profile.json5里[strictMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-build-profile-app#section13181758123312)下的useNormalizedOHMUrl字段默认为true，不允许通过相对路径跨模块或绝对路径导入文件，oh-package.json5中依赖的包使用的别名需要和依赖包的oh-package.json5的name保持一致。

## 解决方案

对本地引用库进行重命名，需确保oh-package.json5中依赖的包使用的别名和依赖包的oh-package.json5的name保持一致，否则编译会报错，具体的适配指导请参考[变更说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-releases/ide-changelog-500-release#section1130320228353)。

错误示例：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/V5zddT-SSd2_v7cf272FRA/zh-cn_image_0000002628409656.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=5499CB57A0DD70EA25F996708B7858336B335D48E19990CE267074C6AF1183FE "点击放大")

图左框选内容为oh-package.json5中依赖的包使用的别名，图右框选内容为依赖包的oh-package.json5的name，两者不一致会有报错，若涉及重命名，需同步修改两处并保持名称一致。

正确示例：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/bI02TsEXSjqy0zfasHyK-Q/zh-cn_image_0000002658808919.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9637330AE3C42426C0B5EFC7DFDF880E227F524ACE8B11E83E8B460B221B950 "点击放大")

对本地引用库进行重命名时，同步修改oh-package.json5中依赖的包使用的别名和依赖包的oh-package.json5的name，使其保持一致。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/F-6z3UppRBCc2yxUqus-OQ/zh-cn_image_0000002628569548.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8A0EC05973A4F3F7BD468B9D8737E8C20E1298799A1653F52DC5D9920AC950D "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/mi21BiIBQMyvziJn3MDlvg/zh-cn_image_0000002658928873.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=11A282394EDFB5DF2FBF5729CF3D2D26C488636D862082A65A182D66F636A003 "点击放大")

在相关引用处，将导入的库名调整为重命名后的名称。

