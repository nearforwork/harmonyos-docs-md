# LABEL_VALUE_ERROR处理指导

**问题现象**

在工程同步、编译构建过程中，提示**LABEL_VALUE_ERROR**错误信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/emjPD_yvT0S4IpgQIfJtLw/zh-cn_image_0000002654797843.png?HW-CC-KV=V1&HW-CC-Date=20261204T072904Z&HW-CC-Expire=31536000000&HW-CC-Sign=51E542445E61F1FFDA62C4D3CFCC1087C51F5F5A17B55487D21409AF58C3B7FD)

**解决措施**

该问题由config.json文件的资源引用规则变更引起，需将"label"字段的取值修改为资源引用方式。

1. 在**resources > base > element**中的string.json中添加对应的字符串信息。
2. 在config.json中重新引用该字符串资源。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/AKKAoKhnRvSrYv5xcIeRVA/zh-cn_image_0000002624638388.png?HW-CC-KV=V1&HW-CC-Date=20261204T072904Z&HW-CC-Expire=31536000000&HW-CC-Sign=98C66A9EAAD884BD14855E4523020C7809E916CF0173018B2C4D13CFFEEBB822)

