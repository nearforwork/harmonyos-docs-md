# 如何解决编译报错"arkts-no-any-unknown"和"Cannot find module 'xx' or its corresponding type declarations"的问题

**问题现象**

编译报错"arkts-no-any-unknown"和"Cannot find module 'xx' or its corresponding type declarations"。常见于图片中两种错误同时出现。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/iuN-v8b9QyebK2JVicuq6g/zh-cn_image_0000002624638516.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=03D9D9131DB3CED325D5F894FBF007EB3C6CD0056EFF7FDEE7AD01019FD4A09F "点击放大")

**问题** **原因**

大小写敏感导致模块无法找到。

**解决方案**

解决引用中的大小写问题。

