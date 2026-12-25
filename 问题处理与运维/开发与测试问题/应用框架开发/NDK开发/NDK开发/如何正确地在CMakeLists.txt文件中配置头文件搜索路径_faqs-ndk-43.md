# 如何正确地在CMakeLists.txt文件中配置头文件搜索路径

请按照以下示例进行配置：

**例1** **：**

目录结构：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/ZD_6m9VRQpKuy1ncEMjpbA/zh-cn_image_0000002654835209.png?HW-CC-KV=V1&HW-CC-Date=20261225T062434Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E1A2BB170E976A3FAD6451E5D2E214CA9577CB57F1640DB80A606A51B6E8041)

CMakeLists.txt配置头文件搜索路径：

include_directories(${NATIVERENDER_ROOT_PATH}/include)

cpp文件中引用头文件:

#include 'test.h'

**例2** **：**

目录结构：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/YQWMO5yyQY2Qf_tiZU7xJg/zh-cn_image_0000002654795275.png?HW-CC-KV=V1&HW-CC-Date=20261225T062434Z&HW-CC-Expire=31536000000&HW-CC-Sign=20D56E99C0BCF1B5A8665FC1C10A00AD00BA1AAB07718F758A9B73D79DFBF301)

CMakeLists.txt配置头文件搜索路径：

include_directories(${NATIVERENDER_ROOT_PATH})

cpp文件中引用头文件:

#include 'include/test/test.h'

**例3：**

目录结构：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/Xg8ZYJ4HQKG4hDhYX4jKtg/zh-cn_image_0000002624635808.png?HW-CC-KV=V1&HW-CC-Date=20261225T062434Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FECF51A0C15A985DB80FFF577F3F3BF6BDB2722375D30A9A1FB2ACC791DC4FB)

CMakeLists.txt配置头文件搜索路径：

include_directories(${NATIVERENDER_ROOT_PATH}/include)

cpp文件中引用头文件:

#include 'test/test.h'

**例4:**

目录结构：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/ojYbNuT9RTO-fBNmdoDbnA/zh-cn_image_0000002624475906.png?HW-CC-KV=V1&HW-CC-Date=20261225T062434Z&HW-CC-Expire=31536000000&HW-CC-Sign=077FC70582B5B95ADCA594D8263D55988FD143302EE98BCBD745F94961A82CB8)

CMakeLists.txt配置头文件搜索路径:

include_directories(${NATIVERENDER_ROOT_PATH}/include/test)

cpp文件中引用头文件:

#include 'test.h'

