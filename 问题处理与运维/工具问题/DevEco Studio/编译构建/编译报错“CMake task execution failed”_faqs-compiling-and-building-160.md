# 编译报错"CMake task execution failed"

**错误描述**

CMake任务执行时提示"CMake task execution failed"错误信息。

**可能原因**

需要手动删除 .cxx 目录，并在 build-profile.json5 文件的 arguments 字段中添加 "--version" 参数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/a5pWeaxaQL-l8wNIRztscw/zh-cn_image_0000002654837953.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=C49D740C1552DA0A5875BFBE19DF4AEEA2BA3B5304861DE275B670B44ED9314D)

**解决措施**

移除arguments字段中的"--version"参数。

