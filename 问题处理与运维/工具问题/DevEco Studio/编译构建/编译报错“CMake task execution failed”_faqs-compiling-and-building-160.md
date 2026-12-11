# 编译报错"CMake task execution failed"

**错误描述**

CMake任务执行时提示"CMake task execution failed"错误信息。

**可能原因**

需要手动删除 .cxx 目录，并在 build-profile.json5 文件的 arguments 字段中添加 "--version" 参数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/a5pWeaxaQL-l8wNIRztscw/zh-cn_image_0000002654837953.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=116740D9CDFD4FD9AAB540910AD8D6E42AD843914820B9C2987DEF6EED81327D)

**解决措施**

移除arguments字段中的"--version"参数。

