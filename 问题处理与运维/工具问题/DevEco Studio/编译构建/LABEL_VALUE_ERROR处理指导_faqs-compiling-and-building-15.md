# LABEL_VALUE_ERROR处理指导

**问题现象**

在工程同步、编译构建过程中，提示**LABEL_VALUE_ERROR**错误信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/emjPD_yvT0S4IpgQIfJtLw/zh-cn_image_0000002654797843.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=24EEC9E6F63DDC10765848B1DE7BAE44B1548955294067E76309A10F68474A27)

**解决措施**

该问题由config.json文件的资源引用规则变更引起，需将"label"字段的取值修改为资源引用方式。

1. 在**resources > base > element**中的string.json中添加对应的字符串信息。
2. 在config.json中重新引用该字符串资源。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/AKKAoKhnRvSrYv5xcIeRVA/zh-cn_image_0000002624638388.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8D0959368A79A6ACD2C11A42C8312647FA4104B340D6CB195E42A876F8D5DD1)

