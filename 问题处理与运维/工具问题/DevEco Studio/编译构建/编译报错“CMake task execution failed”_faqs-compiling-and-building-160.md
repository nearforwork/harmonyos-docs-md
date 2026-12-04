# 编译报错"CMake task execution failed"

**错误描述**

CMake任务执行时提示"CMake task execution failed"错误信息。

**可能原因**

需要手动删除 .cxx 目录，并在 build-profile.json5 文件的 arguments 字段中添加 "--version" 参数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/a5pWeaxaQL-l8wNIRztscw/zh-cn_image_0000002654837953.png?HW-CC-KV=V1&HW-CC-Date=20261204T072906Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D981082975B8F2CD3C76C579947EFD340B9F173884F3B5E5067C3F0087B2CCF)

**解决措施**

移除arguments字段中的"--version"参数。

