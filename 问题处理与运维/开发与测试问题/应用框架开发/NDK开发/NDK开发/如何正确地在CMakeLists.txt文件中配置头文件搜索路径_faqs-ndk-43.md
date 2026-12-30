# 如何正确地在CMakeLists.txt文件中配置头文件搜索路径

请按照以下示例进行配置：

**例1** **：**

目录结构：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/ZD_6m9VRQpKuy1ncEMjpbA/zh-cn_image_0000002654835209.png?HW-CC-KV=V1&HW-CC-Date=20261230T011908Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D97D611AAD0671C5DEA4180BE3E35CAC40EF11EBDC2C4D8FC5E93C19FF30291)

CMakeLists.txt配置头文件搜索路径：

include_directories(${NATIVERENDER_ROOT_PATH}/include)

cpp文件中引用头文件:

#include 'test.h'

**例2** **：**

目录结构：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/YQWMO5yyQY2Qf_tiZU7xJg/zh-cn_image_0000002654795275.png?HW-CC-KV=V1&HW-CC-Date=20261230T011908Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E5D5427ED046F1241440F25E764354C34BABB5426DB535AFF43996D7DEDEE42)

CMakeLists.txt配置头文件搜索路径：

include_directories(${NATIVERENDER_ROOT_PATH})

cpp文件中引用头文件:

#include 'include/test/test.h'

**例3：**

目录结构：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/Xg8ZYJ4HQKG4hDhYX4jKtg/zh-cn_image_0000002624635808.png?HW-CC-KV=V1&HW-CC-Date=20261230T011908Z&HW-CC-Expire=31536000000&HW-CC-Sign=82A32447E1905FF2747D1FF6AE0E433E668F30828E3613D348BA99BE725D11AA)

CMakeLists.txt配置头文件搜索路径：

include_directories(${NATIVERENDER_ROOT_PATH}/include)

cpp文件中引用头文件:

#include 'test/test.h'

**例4:**

目录结构：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/ojYbNuT9RTO-fBNmdoDbnA/zh-cn_image_0000002624475906.png?HW-CC-KV=V1&HW-CC-Date=20261230T011908Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CE87A0D3DDD063CBB2E74AFBC7B700179A45C1E434EED77DE970DC7F7A7BABE)

CMakeLists.txt配置头文件搜索路径:

include_directories(${NATIVERENDER_ROOT_PATH}/include/test)

cpp文件中引用头文件:

#include 'test.h'

