# Native工程CMake编译NOTFOUND报错问题排查

**Q：Native工程使用find_path时出现报错，因find_path未在CMAKE_SYSROOT限定路径中找到目标文件而触发该报错，如何解决？**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/LI5OYqENT-G3hyvVdB0RhA/zh-cn_image_0000002799410683.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=91E9B8672E0F6E981EB9BD268F07807F5669CB0977F9E370EDBE974126CDC511 "点击放大")

**A**：OpenHarmony SDK的ohos.toolchain.cmake文件限制搜索路径为CMAKE_SYSROOT。

如果开发者需要添加搜索路径，可在CMakeList.txt中使用list接口添加自定义路径，如将"D:/demo"添加至搜索路径：

list(APPEND CMAKE_FIND_ROOT_PATH_MODE_INCLUDE "D:demo")

添加后，即可使用find_path查找"D:/demo"目录下的文件。

