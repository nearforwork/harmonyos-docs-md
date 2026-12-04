# 编译报错"Failed to generate test project build system"

**问题现象**

执行多模块Native模块构建时，出现"Failed to generate test project build system."错误信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/NOexis7LTl-GgwfG-8ttzw/zh-cn_image_0000002624638396.png?HW-CC-KV=V1&HW-CC-Date=20261201T073120Z&HW-CC-Expire=31536000000&HW-CC-Sign=395D2EEE61C4CD195B38D179E85F1DF28C47CBDA58766CC42621CC17A02048AE)

**解决措施**

请删除报错模块下的.cxx文件夹，然后选中需要构建的模块，执行Make Module {moduleName}完成单独构建。注意：此方案需避免多模块并行构建。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/BvOqyucfRCSc8xDR12eEpA/zh-cn_image_0000002654837805.png?HW-CC-KV=V1&HW-CC-Date=20261201T073120Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B65F70517B8BEF898649859CA48AB0043942F63E794C7AC7EFEB86DB0ADDD9E)

