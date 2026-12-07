# 报错ERROR: unknown option '--serve'

**问题现象：**

1. 点击启动按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/ML92YUlbTMClXnnqtHIO0Q/zh-cn_image_0000002800717182.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=0560476B7848603328EE7528E908B5CC019D9EC9861D68F4C439CD3493DF8886)后长时间无反应，元服务无法正常启动。

2. 命令行启动热重载，报错信息为：error: unknown option '--serve'。

**可能原因：**

ASCF ToolKit版本低于最低依赖版本要求。

**解决措施：**

请将ASCF ToolKit版本升级至1.0.4以上，方法请参考：[升级已有项目的ASCF Toolkit版本](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-plugin#升级已有项目的ascf-toolkit版本)。

