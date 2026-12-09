# 已经修改SDK版本但上架仍提示应用含有beta版的API该如何处理

## 问题现象

应用上架提示应用含有beta版的API，使用的是beta版本的开发工具，但是已经把所有的SDK改成release版本了，而且检查了一遍没有调用beta版API的地方，应该如何检查？

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/Jh90IZRbS92syY0y3RO1SA/zh-cn_image_0000002628394628.png?HW-CC-KV=V1&HW-CC-Date=20261209T083834Z&HW-CC-Expire=31536000000&HW-CC-Sign=0004E80EC15ED1FD51016539BAF414B288083CEEBBB840EB3EB0608874CDF06B "点击放大")

## 解决方案

beta版的API依赖于开发工具，不是手动就能修改成release版本。如果开发工具是beta版，构建出来的软件包中就会含有beta的API，这种软件包是无法上架应用市场的。

检查构建出来的软件包中pack.info文件中的releaseType是否为beta，若为beta，说明是使用了beta版的开发工具。建议前往[下载中心](https://developer.huawei.com/consumer/cn/download/deveco-studio)下载release版开发工具。

