# FAQ

## 点击应用提示"应用已过期"

指定设备发布应用版本存在有效期，当前为90天。使用超过有效期后，该应用版本将无法启动，提示如下。请更新应用版本号后重新编译打包并部署，即可正常下载安装新版本应用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/fbLJn73XS2ynSH8JKLoeCQ/zh-cn_image_0000002748530197.png?HW-CC-KV=V1&HW-CC-Date=20261030T095630Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3D2A84975131229FBD9DF3FED816FDD14F986CC3ED6BA99DE0AFB4A97EBAF82 "点击放大")

## 点击应用提示"无法打开应用"

指定设备发布应用有安装数量限制，超过限制后，应用将无法启动，弹框提示如下。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/ZdqfX7GvRIWTS_aRKZ3TPA/zh-cn_image_0000002748610275.png?HW-CC-KV=V1&HW-CC-Date=20261030T095630Z&HW-CC-Expire=31536000000&HW-CC-Sign=E68A6FBA351A5DAE2FB79415BC0BFCA50701C24E80F67773ACC22AC10FC3E779 "点击放大")

## 指定设备发布应用版本有效期90天，这个时间是怎么计算的？

应用版本有效期是以设备首次安装的时间为起点计算（非版本编译时间），从安装日向后推90个自然日。由于不同设备安装时间不同，同一版本可能出现部分设备提示过期、部分设备未过期的情况。

## 指定设备发布一定要开启开发者模式才能使用吗？

是的，设备需开启开发者模式才能运行应用，不依赖账号或密码验证。若设备未开启开发者模式，应用将无法启动。
