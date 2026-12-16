# 编译报错"Duplicate 'routerMap' object names detected."

**错误描述**

routerMap配置中存在重复名称。

**可能原因**

当前模块的router_map.json文件中存在name重复的routerMap配置，或者当前模块与依赖模块之间存在name重复的routerMap配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/iBj_5L0dSF23d5Vlml91jQ/zh-cn_image_0000002624478642.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=C74AEED320A8878F8858151896423478C323B83B4F7375766B5D7643F0CDECB8)

**解决措施**

修改router_map.json文件中的name字段，确保其值唯一。

