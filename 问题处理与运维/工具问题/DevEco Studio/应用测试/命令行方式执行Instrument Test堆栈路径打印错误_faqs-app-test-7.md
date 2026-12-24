# 命令行方式执行Instrument Test堆栈路径打印错误

**问题现象**

在5.0.3.400版本下，通过命令行执行Instrument Test，堆栈信息中的文件路径和位置有误，出现"|"而不是"/"，升级到5.0.3.401及以上版本仍然有误。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/lfMWo_lZT-WeGeockYlhWQ/zh-cn_image_0000002654838143.png?HW-CC-KV=V1&HW-CC-Date=20261224T062307Z&HW-CC-Expire=31536000000&HW-CC-Sign=198B833A089177F0A4355F3160C85324F0C439F0A760DADB8F4B402FB809BF39 "点击放大")

**原因**

在5.0.3.400版本下生成的.test文件和build文件夹未被同时删除，需要手动删除。

**解决措施**

删除5.0.3.400版本下生成的.test文件和build文件夹，然后重新执行测试用例。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/GJqiZPQIQeS98L6hlcG_ww/zh-cn_image_0000002624478824.png?HW-CC-KV=V1&HW-CC-Date=20261224T062307Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BA74BC8090054BA68E763A3BE4374B41E3CFAB738A4CE25305032CDD71C40B2 "点击放大")

