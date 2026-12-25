# 命令行方式执行Instrument Test堆栈路径打印错误

**问题现象**

在5.0.3.400版本下，通过命令行执行Instrument Test，堆栈信息中的文件路径和位置有误，出现"|"而不是"/"，升级到5.0.3.401及以上版本仍然有误。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/lfMWo_lZT-WeGeockYlhWQ/zh-cn_image_0000002654838143.png?HW-CC-KV=V1&HW-CC-Date=20261225T062446Z&HW-CC-Expire=31536000000&HW-CC-Sign=346372995B2FC7D072E2803C204B3596EE5B007783EF8C91662500F06E521674 "点击放大")

**原因**

在5.0.3.400版本下生成的.test文件和build文件夹未被同时删除，需要手动删除。

**解决措施**

删除5.0.3.400版本下生成的.test文件和build文件夹，然后重新执行测试用例。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/GJqiZPQIQeS98L6hlcG_ww/zh-cn_image_0000002624478824.png?HW-CC-KV=V1&HW-CC-Date=20261225T062446Z&HW-CC-Expire=31536000000&HW-CC-Sign=08BB5C13CECBE983CDBFD23514B435895ACA5671A1F44111182DFD9DD61766EA "点击放大")

