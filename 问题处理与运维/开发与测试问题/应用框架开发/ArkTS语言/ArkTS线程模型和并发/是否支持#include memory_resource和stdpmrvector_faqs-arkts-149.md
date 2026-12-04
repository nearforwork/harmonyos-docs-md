# 是否支持#include <memory_resource>和std::pmr::vector

暂时不支持。

C++从C++17标准开始正式支持 <memory_resource> 和std::pmr::vector等"多态内存资源"容器，开发者可以直接在sdk下查询到当前llvm版本是15.0.4，暂时不支持部分C++17高级特性。

Windows：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/U46FkGNJRW-VFj17jFnA0A/zh-cn_image_0000002654795261.png?HW-CC-KV=V1&HW-CC-Date=20261204T072909Z&HW-CC-Expire=31536000000&HW-CC-Sign=60BBAB6A61438C0A3E675FCA75B764787F808BD0D9BCB82D81E2A1BEBAA293CF "点击放大")

Mac：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/xYT0BX3lT2a4lWvDV2ontw/zh-cn_image_0000002624635792.png?HW-CC-KV=V1&HW-CC-Date=20261204T072909Z&HW-CC-Expire=31536000000&HW-CC-Sign=4227B05B9035BA75F78FABCCC00B62B20709556D03F6A67382DC87A88C7CE227 "点击放大")

