# 变更说明

## 5.0.5.200至5.0.5.300

### 编译构建对卡片引用HSP增加校验

升级到DevEco Studio 5.0.1 Release（5.0.5.300）及以上版本，Form卡片直接或间接引用HSP的场景，编译构建会报错。

**变更影响**

如果历史工程使用了Form卡片并且在卡片页面文件（form_config.json文件src字段对应的值）中直接或间接引用了HSP模块，则编译会报错，并提示相关文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/ebMo4AsWTcGfxFSqbwgW5Q/zh-cn_image_0000002300332792.png?HW-CC-KV=V1&HW-CC-Date=20261209T015631Z&HW-CC-Expire=31536000000&HW-CC-Sign=20956A8B74943D627D46CFA98E786D1A93A86D543B522B81D73EA9785A042DC9 "点击放大")

**适配指导**

根据报错提示的信息，找到直接或间接引用HSP的卡片文件，将对应的HSP模块移除，并修改为引用HAR模块的方式。

