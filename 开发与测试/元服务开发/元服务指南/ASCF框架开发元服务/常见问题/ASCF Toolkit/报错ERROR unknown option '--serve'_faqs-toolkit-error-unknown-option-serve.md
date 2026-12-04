# 报错ERROR: unknown option '--serve'

**问题现象：**

1. 点击启动按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/dvQqpNRbQJCehBYK4NPAYA/zh-cn_image_0000002797159562.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=938CB311705E0F1A974FAC7B970B6E83157B9FE4A9DE2A9482B492FE4DEECBC7)后长时间无反应，元服务无法正常启动。

2. 命令行启动热重载，报错信息为：error: unknown option '--serve'。

**可能原因：**

ASCF ToolKit版本低于最低依赖版本要求。

**解决措施：**

请将ASCF ToolKit版本升级至1.0.4以上，方法请参考：[升级已有项目的ASCF Toolkit版本](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-plugin#升级已有项目的ascf-toolkit版本)。

