# Native工程长度限制编译报错和告警问题排查

**Q：Native工程编译报错，出现告警和报错信息。**

出现工程目录长度超过250字符的告警，示例如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/6u8HcIbKTxmHZA2a5PmcWg/zh-cn_image_0000002802391181.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E01AC19401F4D2D512EF878C00EEAF1D44F8336ED850BDB6A80230BBBD890A2 "点击放大")

出现编译报错"(is the command line too long?)"，示例如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/psI2HDf8TK6cdW42FbGDYg/zh-cn_image_0000002802351025.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEB2B41BB1494C5F166B748ABD9795F03FB0518B991A86C34944BB778052E1E1)

**A**：CMAKE_OBJECT_PATH_MAX的默认值为250，是CMake中用于限制object file路径长度的变量。它的作用是在生成构建系统时，避免编译器或操作系统由于路径过长导致的问题。如果项目中对象文件的实际路径长度超过此值，编译将失败并报告错误。理论上CMake对CMAKE_OBJECT_PATH_MAX没有最大限制，但操作系统和工具链会对路径长度有所限制，具体的值需要查询操作系统和工具链的介绍。

开发者需根据object file的实际路径长度，在工程的CMakeLists.txt中设置CMAKE_OBJECT_PATH_MAX的大小。具体方法如下：

* 方法一：在CMAKE_OBJECT_PATH_MAX默认值基础上增加一个文件名长度。 示例中告警文件为TextMeasureCache.cpp.obj，长度为24字符。在默认值250的基础上增加24，即设置set(CMAKE_OBJECT_PATH_MAX 274)。

* 方法二：根据object file实际路径长度计算CMAKE_OBJECT_PATH_MAX。 计算公式：CMAKE_OBJECT_PATH_MAX = 总路径长度 - 目录部分长度 + 32，减去目录部分长度是因为CMake会将目录路径转换为哈希值，只需计算文件名部分的长度。

  * 总路径长度为object file directory长度加上object file长度，两者之和为297个字符，具体如图所示。![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/c9LPk7cBTeyB4kiJtKdpcQ/zh-cn_image_0000002802351089.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D69DD0095EEA77385CB1EFEC258C12DE33429791D8AC7C54A1C3B95F0F6CAA3 "点击放大")
  * object file中目录部分长度：示例中__/__/__/__/__/third-party/rn/ReactCommon/react/renderer/textlayoutmanager长度为74字符，具体以实际为准。
  * CMake哈希值字符数：CMake将长路径转换为哈希值时哈希值的长度固定为32。

  代入示例中的长度后，计算可得：CMAKE_OBJECT_PATH_MAX = 297 - 74 + 32 = 255。设置set(CMAKE_OBJECT_PATH_MAX 255)。
* 方法三：如果设置CMAKE_OBJECT_PATH_MAX后仍然出现相同错误，需要将工程存放在较短的目录下。

