# 报错ERROR: unknown option '--serve'

**问题现象：**

1. 点击启动按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/lEWx6r01TNaUSKtoad6zdQ/zh-cn_image_0000002807303214.png?HW-CC-KV=V1&HW-CC-Date=20261214T074731Z&HW-CC-Expire=31536000000&HW-CC-Sign=D25F0526FCD91D82714D2C98699BDEA3461F4E93C58734BB8BDD6061A88E3BF4)后长时间无反应，元服务无法正常启动。

2. 命令行启动热重载，报错信息为：error: unknown option '--serve'。

**可能原因：**

ASCF ToolKit版本低于最低依赖版本要求。

**解决措施：**

请将ASCF ToolKit版本升级至1.0.4以上，方法请参考：[升级已有项目的ASCF Toolkit版本](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-plugin#升级已有项目的ascf-toolkit版本)。

