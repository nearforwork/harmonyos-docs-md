# DevEco Testing设备投屏时切换流畅模式提示暂不支持如何解决

## 问题现象

使用DevEco Testing的流畅模式进行设备投屏时提示"当前版本不支持流畅模式，请切换标准模式"。

## 背景知识

DevEco Testing的[实用工具](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/tool)支持将设备界面实时投放到PC上，并支持在PC上对设备进行操作，如按键操作、查看设备/应用信息，文件管理、自定义指令等常用操作。

## 问题定位

1. 连接设备，执行"hdc shell param set persist.ace.testmode.enabled 1"命令是否success。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/wCiNBpx6SL-MqNN5nxhfFg/zh-cn_image_0000002658803453.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=199558CCE3B4D6AD65D8EEE69FE380351393110EA2D36DB7DF5D7221856FD5D9)

2. 执行"hdc shell pidof uitest"命令，查看是否存在被占用的线程。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/wvfSpwOSTqqZPqPazBz_fg/zh-cn_image_0000002628404190.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=369BC7F5D9E60AF7802AB7A3AE6EDA403289EB54C31C1237621ED8C640A6A152)

3. 执行"hdc shell uitest start-daemon singleness"命令，检查是否有信息打印。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/oEwGTrZ5R_29BvoKT2z2gQ/zh-cn_image_0000002628564092.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E76AD0C4F607DDED251F76039E8FFAF28B44A117DEC625779A58EB7EA1D30C5)

## 分析结论

投屏通道被占用，需要清理被占用的通道。

## 修改建议

1. 执行"hdc shell kill -9 41894"清理被占用的通道，其中41984是被占用的线程号。
2. 重启DevEco Testing客户端，选择流畅模式重新进行投屏。

