# 编译报错"Duplicate 'Module-Abilities' object names detected."

**错误描述**

Module-Abilities对象名称重复。

**可能原因**

依赖的HAR模块中module.json5的abilities数组中存在重复的ability对象名称。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/nfyP39WrT7WjT53LPAxyHg/zh-cn_image_0000002654837963.png?HW-CC-KV=V1&HW-CC-Date=20261224T062307Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA7185DC7D2B0457ACD811B464F31A10EA631AF81EA5983DFC264D8088D16FE8)

**解决措施**

检查依赖的HAR模块在module.json5文件中的abilities字段，确保每个ability的name唯一。

