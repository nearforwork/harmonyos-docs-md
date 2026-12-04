# 编译报错"ninja: error: mkdir(xxx): No such file or directory"

**问题现象**

Native工程编译时出现以下告警和报错信息。

出现工程目录长度超过250字符的告警，示例如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/WZ6clvpBRCiewl8jKgBT0Q/zh-cn_image_0000002624638402.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C4D8E9B14750E753285E0E2440213938441A219263D69D2438CC4CF1BF15CBE "点击放大")

出现编译错误"ninja: error: mkdir(xxx): No such file or directory"。示例如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/Zprcemf5Qs2tbaWmeQHtog/zh-cn_image_0000002654837811.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0402EC0EC7A6D14BE8D18BF14543EF69AE1A8D412AA099FD650076989E01196 "点击放大")

**解决措施**

CMAKE_OBJECT_PATH_MAX默认值为250，如果工程中object file的实际路径长度超出该值，将导致编译错误。

开发者需在工程的CMakeLists.txt文件中，根据object file实际路径长度设置CMAKE_OBJECT_PATH_MAX的大小，具体方法如下：

* 方法一： 在CMAKE_OBJECT_PATH_MAX默认值基础上增加一个文件名长度即可。 示例中的告警文件为TextMeasureCache.cpp.obj，长度为24字符。在默认值250的基础上增加24，即设置set(CMAKE_OBJECT_PATH_MAX 274)。

* 方法二：根据对象文件的实际路径长度计算CMAKE_OBJECT_PATH_MAX的大小。 计算公式：CMAKE_OBJECT_PATH_MAX = 总路径长度 - object file目录长度 + 32（CMake哈希值字符数）

  * 总路径长度为 object file directory 长度与 object file 长度之和。object file directory 和 object file 如下图所示，两个长度之和为 297 个字符，具体以实际为准。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/5ITiGGlURZKs_7ReMsSh3w/zh-cn_image_0000002624478500.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5A61F1D0B557A626E5F9A8089635E67C79C96A9FC67E74C1EF661A30AC27D67 "点击放大")

  * object file中目录部分长度：示例中"__/__/__/__/__/third-party/rn/ReactCommon/react/renderer/textlayoutmanager"长度为74字符，具体以实际为准。
  * CMake哈希值字符数：CMake将长路径转换为哈希值时，哈希值的长度固定为32。

  代入示例中的长度后，计算可得：CMAKE_OBJECT_PATH_MAX = 297 - 74 + 32 = 255。设置 CMAKE_OBJECT_PATH_MAX 为 255。

