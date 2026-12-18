# LABEL_VALUE_ERROR处理指导

**问题现象**

在工程同步、编译构建过程中，提示**LABEL_VALUE_ERROR**错误信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/emjPD_yvT0S4IpgQIfJtLw/zh-cn_image_0000002654797843.png?HW-CC-KV=V1&HW-CC-Date=20261218T061636Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D4F74EFFD92A3311614A8591F3821B73A1400E99810A901B0FE583C6582531A)

**解决措施**

该问题由config.json文件的资源引用规则变更引起，需将"label"字段的取值修改为资源引用方式。

1. 在**resources > base > element**中的string.json中添加对应的字符串信息。
2. 在config.json中重新引用该字符串资源。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/AKKAoKhnRvSrYv5xcIeRVA/zh-cn_image_0000002624638388.png?HW-CC-KV=V1&HW-CC-Date=20261218T061636Z&HW-CC-Expire=31536000000&HW-CC-Sign=D75EECE690C38065F08891219A5321E8E7EB0F1205EB7062C2AF71EDC1511715)

