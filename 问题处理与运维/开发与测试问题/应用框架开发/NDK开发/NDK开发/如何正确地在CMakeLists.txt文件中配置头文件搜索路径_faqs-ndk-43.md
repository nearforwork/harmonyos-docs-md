# 如何正确地在CMakeLists.txt文件中配置头文件搜索路径

请按照以下示例进行配置：

**例1** **：**

目录结构：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/ZD_6m9VRQpKuy1ncEMjpbA/zh-cn_image_0000002654835209.png?HW-CC-KV=V1&HW-CC-Date=20261224T071137Z&HW-CC-Expire=31536000000&HW-CC-Sign=74E423320FA4B4275C56B4276E5710BE97F343093FDC19F4455079432FC8C438)

CMakeLists.txt配置头文件搜索路径：

include_directories(${NATIVERENDER_ROOT_PATH}/include)

cpp文件中引用头文件:

#include 'test.h'

**例2** **：**

目录结构：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/YQWMO5yyQY2Qf_tiZU7xJg/zh-cn_image_0000002654795275.png?HW-CC-KV=V1&HW-CC-Date=20261224T071137Z&HW-CC-Expire=31536000000&HW-CC-Sign=56C717697EA463746BE1598B461BAD13A0271BB26A333395E59F8B869D513055)

CMakeLists.txt配置头文件搜索路径：

include_directories(${NATIVERENDER_ROOT_PATH})

cpp文件中引用头文件:

#include 'include/test/test.h'

**例3：**

目录结构：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/Xg8ZYJ4HQKG4hDhYX4jKtg/zh-cn_image_0000002624635808.png?HW-CC-KV=V1&HW-CC-Date=20261224T071137Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A29F3ABCB6AD312B082970EE358A187276C85807008A07CD29BA07DAF6A67C7)

CMakeLists.txt配置头文件搜索路径：

include_directories(${NATIVERENDER_ROOT_PATH}/include)

cpp文件中引用头文件:

#include 'test/test.h'

**例4:**

目录结构：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/ojYbNuT9RTO-fBNmdoDbnA/zh-cn_image_0000002624475906.png?HW-CC-KV=V1&HW-CC-Date=20261224T071137Z&HW-CC-Expire=31536000000&HW-CC-Sign=803FA8005C1AD9FDF34F8F49C7F210089ED25C3F1060C707CE72FE6ACCAD7340)

CMakeLists.txt配置头文件搜索路径:

include_directories(${NATIVERENDER_ROOT_PATH}/include/test)

cpp文件中引用头文件:

#include 'test.h'

