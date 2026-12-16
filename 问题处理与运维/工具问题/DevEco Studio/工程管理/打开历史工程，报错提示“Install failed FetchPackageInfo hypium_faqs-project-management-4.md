# 打开历史工程，报错提示"Install failed FetchPackageInfo: hypium failed"

**问题现象**

在DevEco Studio打开历史工程，依赖安装不成功，报错信息为"Install failed FetchPackageInfo: hypium failed"。

**解决措施**

导致该问题的原因是包名使用错误。在工程级**oh-package.json5** 中，将**devDependencies**字段下"hypium"修改为"@ohos/hypium"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/1AKbBeEvQra69tMx7euNrQ/zh-cn_image_0000002654837735.png?HW-CC-KV=V1&HW-CC-Date=20261216T093752Z&HW-CC-Expire=31536000000&HW-CC-Sign=61EAAB27BC489B81A568A300ACF6F7DE7E8BEF55F9C9CC5954CB83AF0DD36742)

@ohos/hypium版本号可通过ohpm命令获取，在DevEco Studio中打开Terminal，输入**ohpm info @ohos/hypium**命令，输出结果中dist-tags下方即为版本号。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/R0UcvEYxT4-7Ly1--nbh7g/zh-cn_image_0000002624478424.png?HW-CC-KV=V1&HW-CC-Date=20261216T093752Z&HW-CC-Expire=31536000000&HW-CC-Sign=44FC3F8738CFC3EAB2D5B855CC6AB40C70601F14B7801B9BBCBF366D4851D0CE)

