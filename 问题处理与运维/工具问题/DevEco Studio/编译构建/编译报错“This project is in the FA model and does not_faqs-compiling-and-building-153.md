# 编译报错"This project is in the FA model and does not allow for external dependencies."

**错误描述**

FA模型项目不得依赖外部项目模块。

**可能原因**

在FA模型项目中，build-profile.json5文件的srcPath字段引用了外部项目模块。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/bH6FJ2t8RPqkglJPNXdJZw/zh-cn_image_0000002654837947.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0CBA5E18273F9DDD3EB37BDE8341EA1504D13770B8D3DD7C48F895F081D60D2)

**解决措施**

在项目根目录的build-profile.json5文件中，移除srcPath字段依赖的外部项目模块。

