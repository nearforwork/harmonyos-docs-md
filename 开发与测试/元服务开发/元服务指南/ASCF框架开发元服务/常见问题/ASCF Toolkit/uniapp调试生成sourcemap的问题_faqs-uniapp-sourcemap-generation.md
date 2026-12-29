# uniapp调试生成sourcemap的问题

**问题现象：**

uniapp编译运行没有sourcemap，无法调试。

**解决措施：**

CLI编译，可以增加环境变量，参考：

```text
（win32）：set UNI_SOCKET_HOSTS=0.0.0.0 && set UNI_SOCKET_PORT=9876 && set UNI_SOCKET_ID=1
（mac）：export UNI_SOCKET_HOSTS=0.0.0.0 && set UNI_SOCKET_PORT=9876 && set UNI_SOCKET_ID=1
```

编译产物如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/oT0KOf0ASY26rVKeQqv5Gw/zh-cn_image_0000002811005714.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=A72F8D5106864DC1185517F14B33BB80636734B3CAA124141AAF230C635AC3F8 "单击放大")

HBuildX编译运行，建议更新最新的IDE版本。

