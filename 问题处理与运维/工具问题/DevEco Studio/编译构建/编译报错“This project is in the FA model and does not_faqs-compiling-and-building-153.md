# 编译报错"This project is in the FA model and does not allow for external dependencies."

**错误描述**

FA模型项目不得依赖外部项目模块。

**可能原因**

在FA模型项目中，build-profile.json5文件的srcPath字段引用了外部项目模块。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/bH6FJ2t8RPqkglJPNXdJZw/zh-cn_image_0000002654837947.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=195862A3E614D7A63C483F64267AE9D17420BBCA2B12935DF54EC2441807E992)

**解决措施**

在项目根目录的build-profile.json5文件中，移除srcPath字段依赖的外部项目模块。

