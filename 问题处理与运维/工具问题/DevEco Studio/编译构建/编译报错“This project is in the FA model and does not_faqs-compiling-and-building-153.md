# 编译报错"This project is in the FA model and does not allow for external dependencies."

**错误描述**

FA模型项目不得依赖外部项目模块。

**可能原因**

在FA模型项目中，build-profile.json5文件的srcPath字段引用了外部项目模块。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/bH6FJ2t8RPqkglJPNXdJZw/zh-cn_image_0000002654837947.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=64C331B2BD657E6DBF59F6A739DF4817C88D90E3A117B5528457A4B0B26EB416)

**解决措施**

在项目根目录的build-profile.json5文件中，移除srcPath字段依赖的外部项目模块。

