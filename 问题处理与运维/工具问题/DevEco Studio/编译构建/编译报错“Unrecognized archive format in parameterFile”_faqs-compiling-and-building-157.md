# 编译报错"Unrecognized archive format in parameterFile"

**错误描述**

parameterFile中包含无法识别的格式。

**可能原因**

使用parameterFile参数化配置的本地依赖既不是目录，也不是.har或.tgz文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/otmjiA11QUi1tJ8Z44VEFQ/zh-cn_image_0000002624478638.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D4AC636CD17423C2BD0933F6C58688381B19D1CBE5C006CD95AAF39B014E98A)

**解决措施**

将本地依赖修改为模块目录或模块编译后的har/tgz文件。

