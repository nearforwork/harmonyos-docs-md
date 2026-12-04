# 使用hdc shell param命令查询软件版本报错

## 问题现象

执行hdc shell param get const.product.software.version.name命令报错：Get parameter "xxx" fail! errNum is:106!

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/8tKiUuZzTqqBT3zmOPD6LA/zh-cn_image_0000002658808993.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=69B9C1ACB3E75D12C58A08FA2B25D70A55A67D34755A68B9547EB803E5CA9F66 "点击放大")

## 解决方案

原因：该命令是查询设备的软件版本，报错的原因是设备不支持该命令，不同的手机支持的查询命令不同。

解决方案：

1. 执行hdc list targets保证设备连接正确。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/b_Lr1yBVQVKr4kFeci4hBg/zh-cn_image_0000002628409728.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=775F65F7AFEE83967790F5C8C2A9FA5E144C9CD88D5D08342A51F0F1CFBA14A1)

2. 进入hdc shell模式，执行param get | grep "const.product.software"命令，查找该设备所支持的命令参数，然后基于返回的结果进行软件版本的查看。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/nX4wJNmYQI-Yf-Nqab1iVg/zh-cn_image_0000002628569630.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A72B8ECE661DE4CDC4443A883CBBDAA97FF97D45F3E42A916D14F2140BD9DBF "点击放大")

## 总结

hdc shell命令在不同的设备支持情况可能会有差异，使用hdc shell param get命令可以获取该设备的支持情况，比如使用const.product字段可以查询API版本、软件版本、硬件版本等信息。

