# 编译报错"Duplicate 'routerMap' object names detected."

**错误描述**

routerMap配置中存在重复名称。

**可能原因**

当前模块的router_map.json文件中存在name重复的routerMap配置，或者当前模块与依赖模块之间存在name重复的routerMap配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/iBj_5L0dSF23d5Vlml91jQ/zh-cn_image_0000002624478642.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5C713D6E8380712059571F96A06D157BE3D57C6BA1B6AFC49A794854D77619E)

**解决措施**

修改router_map.json文件中的name字段，确保其值唯一。

