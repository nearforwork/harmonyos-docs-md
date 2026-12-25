# 编译报错"Unrecognized archive format in parameterFile"

**错误描述**

parameterFile中包含无法识别的格式。

**可能原因**

使用parameterFile参数化配置的本地依赖既不是目录，也不是.har或.tgz文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/otmjiA11QUi1tJ8Z44VEFQ/zh-cn_image_0000002624478638.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=562FE51D9F82A5FCB5D9F58AF49244402F346F2D638CA965896BB1C9FDF40E58)

**解决措施**

将本地依赖修改为模块目录或模块编译后的har/tgz文件。

