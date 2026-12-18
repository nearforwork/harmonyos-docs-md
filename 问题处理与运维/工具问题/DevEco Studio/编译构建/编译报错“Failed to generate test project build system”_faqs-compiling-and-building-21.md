# 编译报错"Failed to generate test project build system"

**问题现象**

执行多模块Native模块构建时，出现"Failed to generate test project build system."错误信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/NOexis7LTl-GgwfG-8ttzw/zh-cn_image_0000002624638396.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE5B6568C434E3C2B633642C10D375C76721D812A912FD157A5B54106433B3CB)

**解决措施**

请删除报错模块下的.cxx文件夹，然后选中需要构建的模块，执行Make Module {moduleName}完成单独构建。注意：此方案需避免多模块并行构建。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/BvOqyucfRCSc8xDR12eEpA/zh-cn_image_0000002654837805.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD210775C0C487794D7CBA83A0E06C49E0E3465E7283F5FE2E913613A9FC7489)

