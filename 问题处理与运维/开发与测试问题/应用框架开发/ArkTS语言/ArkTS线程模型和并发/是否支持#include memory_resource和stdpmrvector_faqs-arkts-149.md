# 是否支持#include <memory_resource>和std::pmr::vector

暂时不支持。

C++从C++17标准开始正式支持 <memory_resource> 和std::pmr::vector等"多态内存资源"容器，开发者可以直接在sdk下查询到当前llvm版本是15.0.4，暂时不支持部分C++17高级特性。

Windows：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/U46FkGNJRW-VFj17jFnA0A/zh-cn_image_0000002654795261.png?HW-CC-KV=V1&HW-CC-Date=20261214T021104Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA0D27943D2E330A53A66B0F2384D6953B76D71B94BF35ECFCFE3EC8B2739CE8 "点击放大")

Mac：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/xYT0BX3lT2a4lWvDV2ontw/zh-cn_image_0000002624635792.png?HW-CC-KV=V1&HW-CC-Date=20261214T021104Z&HW-CC-Expire=31536000000&HW-CC-Sign=8955629522DD2E34489E01538F6508A28D320F2C3544AB34228693E28FD1CE2C "点击放大")

