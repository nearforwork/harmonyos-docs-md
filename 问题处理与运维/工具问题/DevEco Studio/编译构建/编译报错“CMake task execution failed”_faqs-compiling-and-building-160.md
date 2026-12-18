# 编译报错"CMake task execution failed"

**错误描述**

CMake任务执行时提示"CMake task execution failed"错误信息。

**可能原因**

需要手动删除 .cxx 目录，并在 build-profile.json5 文件的 arguments 字段中添加 "--version" 参数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/a5pWeaxaQL-l8wNIRztscw/zh-cn_image_0000002654837953.png?HW-CC-KV=V1&HW-CC-Date=20261218T061638Z&HW-CC-Expire=31536000000&HW-CC-Sign=99CE2B4E3ED6EFA2218401E23DA73AFFD9A4B1A9E7F527729ECB87F5E0DB9697)

**解决措施**

移除arguments字段中的"--version"参数。

