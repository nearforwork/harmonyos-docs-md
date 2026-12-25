# 使用hdc shell param命令查询软件版本报错

## 问题现象

执行hdc shell param get const.product.software.version.name命令报错：Get parameter "xxx" fail! errNum is:106!

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/8tKiUuZzTqqBT3zmOPD6LA/zh-cn_image_0000002658808993.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=D44E517564FFD6B59950FDCED9A37B4848B998ED7E24C970576CCDEB61735CE8 "点击放大")

## 解决方案

原因：该命令是查询设备的软件版本，报错的原因是设备不支持该命令，不同的手机支持的查询命令不同。

解决方案：

1. 执行hdc list targets保证设备连接正确。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/b_Lr1yBVQVKr4kFeci4hBg/zh-cn_image_0000002628409728.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E859CDFF5C8D70C7E6F3F6B19A71831C7CDA18BF04E5C183C73F98629B6835C)

2. 进入hdc shell模式，执行param get | grep "const.product.software"命令，查找该设备所支持的命令参数，然后基于返回的结果进行软件版本的查看。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/nX4wJNmYQI-Yf-Nqab1iVg/zh-cn_image_0000002628569630.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=76013233F7D752FCDB5689401AF90E1BF207C7120FA3F92307B73A8898B4A382 "点击放大")

## 总结

hdc shell命令在不同的设备支持情况可能会有差异，使用hdc shell param get命令可以获取该设备的支持情况，比如使用const.product字段可以查询API版本、软件版本、硬件版本等信息。

