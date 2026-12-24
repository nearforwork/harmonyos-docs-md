# Native工程CMake编译NOTFOUND报错问题排查

**Q：Native工程使用find_path时出现报错，因find_path未在CMAKE_SYSROOT限定路径中找到目标文件而触发该报错，如何解决？**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/LI5OYqENT-G3hyvVdB0RhA/zh-cn_image_0000002799410683.png?HW-CC-KV=V1&HW-CC-Date=20261224T062307Z&HW-CC-Expire=31536000000&HW-CC-Sign=4368016D02AF9F28FE7AB639196E3915E15892BAD5E775336EA2E9508E66F194 "点击放大")

**A**：OpenHarmony SDK的ohos.toolchain.cmake文件限制搜索路径为CMAKE_SYSROOT。

如果开发者需要添加搜索路径，可在CMakeList.txt中使用list接口添加自定义路径，如将"D:/demo"添加至搜索路径：

list(APPEND CMAKE_FIND_ROOT_PATH_MODE_INCLUDE "D:demo")

添加后，即可使用find_path查找"D:/demo"目录下的文件。

