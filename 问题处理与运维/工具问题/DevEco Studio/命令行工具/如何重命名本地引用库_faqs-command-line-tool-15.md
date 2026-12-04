# 如何重命名本地引用库

## 问题现象

DevEco Studio升级到最新的release版本以后，添加本地的依赖重命名报错，有没有对本地引用库进行重命名的方法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/BActxGGsSAGbKiFPe_3T8g/zh-cn_image_0000002658928871.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACD8DC1467BC8AFD96EB3764DB2D7FBA3E748A5C2A730F16151B8E4C7AB04C19 "点击放大")

## 背景知识

升级到DevEco Studio Beta1（5.0.3.800）及以上版本，新建工程的工程级build-profile.json5里[strictMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-build-profile-app#section13181758123312)下的useNormalizedOHMUrl字段默认为true，不允许通过相对路径跨模块或绝对路径导入文件，oh-package.json5中依赖的包使用的别名需要和依赖包的oh-package.json5的name保持一致。

## 解决方案

对本地引用库进行重命名，需确保oh-package.json5中依赖的包使用的别名和依赖包的oh-package.json5的name保持一致，否则编译会报错，具体的适配指导请参考[变更说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-releases/ide-changelog-500-release#section1130320228353)。

错误示例：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/V5zddT-SSd2_v7cf272FRA/zh-cn_image_0000002628409656.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=51DC73A7834B63AC2C17EAD93F582AFC5E44394C907A5DE03F1F34DE4962FDA9 "点击放大")

图左框选内容为oh-package.json5中依赖的包使用的别名，图右框选内容为依赖包的oh-package.json5的name，两者不一致会有报错，若涉及重命名，需同步修改两处并保持名称一致。

正确示例：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/bI02TsEXSjqy0zfasHyK-Q/zh-cn_image_0000002658808919.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AD6693362436F6CD7FC2CEE90DD9FB425D56A36C248A146E53C9475579BC6F7 "点击放大")

对本地引用库进行重命名时，同步修改oh-package.json5中依赖的包使用的别名和依赖包的oh-package.json5的name，使其保持一致。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/F-6z3UppRBCc2yxUqus-OQ/zh-cn_image_0000002628569548.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B36AE67B62BBC92D225E38D09E4ACF691D470F3B923A32F7C124718D29CF10C "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/mi21BiIBQMyvziJn3MDlvg/zh-cn_image_0000002658928873.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B94E03559B976DAFC3B044999465B37D64AC3A900FC350F673FCF6A2633CB19 "点击放大")

在相关引用处，将导入的库名调整为重命名后的名称。

