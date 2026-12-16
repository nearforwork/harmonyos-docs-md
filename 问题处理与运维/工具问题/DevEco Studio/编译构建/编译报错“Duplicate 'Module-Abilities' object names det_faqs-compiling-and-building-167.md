# 编译报错"Duplicate 'Module-Abilities' object names detected."

**错误描述**

Module-Abilities对象名称重复。

**可能原因**

依赖的HAR模块中module.json5的abilities数组中存在重复的ability对象名称。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/nfyP39WrT7WjT53LPAxyHg/zh-cn_image_0000002654837963.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1E135FC714D66A837308326C674F7EC8C65B75E28957C5021FF9151AF8AEA5C)

**解决措施**

检查依赖的HAR模块在module.json5文件中的abilities字段，确保每个ability的name唯一。

