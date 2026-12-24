# 使用RectPartition求解矩形划分

矩形划分求解器（Rectangular Partition Solver）用于解决矩形划分问题。其接收若干个彼此不相交的矩形作为输入（主要关注这些矩形共同定义的区域的并集），计算出覆盖相同区域的矩形划分方案，并使输出的矩形数量尽可能少（但不保证最优）。形如下方示意图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/lC5M0LtWTnypdXoGO3Uixg/zh-cn_image_0000002812585470.png?HW-CC-KV=V1&HW-CC-Date=20261221T083114Z&HW-CC-Expire=31536000000&HW-CC-Sign=08330B5D4D8FDAF7191BE07098899B8F0394F7A71E1AB715F2F73BB075A1E7FE)

其相关定义如下：一个矩形![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/WzX6CpnYRayDywDsbMEl9A/zh-cn_image_0000002812745474.png?HW-CC-KV=V1&HW-CC-Date=20261221T083114Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC16FD8B0665C983BC24BD6438C4F35F966BB387EEEBDFDD13B4B7169B85B2C7)为二维网格内横纵坐标满足![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/4z6wj9ayQfuQFd-zqEPkng/zh-cn_image_0000002840745317.png?HW-CC-KV=V1&HW-CC-Date=20261221T083114Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0FC1E477B77C58D5A6DE27D20C6DB726F3ADC29467DF9A8F7825BE2E3AD536F)的所有单元矩形构成的集合（坐标系说明：X轴从左到右递增，Y轴从上到下递增）。两个矩形相交，当且仅当它们共享至少一个公共的单元矩形。

在矩形划分问题（Rectangular Partition Problem）中，给定N个彼此不相交的矩形，要求输出M个矩形，使其满足如下几点：

* 输出的M个矩形彼此不相交。

* 输出的M个矩形的并集与输入的N个矩形的并集完全相同。

* 输出的矩形数量M尽可能少。

矩形划分求解器运行的时间复杂度为 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/zOLcd4kWRU2WNmbpfA0kog/zh-cn_image_0000002840625327.png?HW-CC-KV=V1&HW-CC-Date=20261221T083114Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF8E39B2AEF42E71A4111654794D2F016C71F087B9C0AACC5B1166DFEBEE3B0B)，可以高效处理大规模输入数据。在网格数据处理和空间几何计算等优化场景中，可以使用矩形划分求解器提升区域处理效率，减少冗余空间。

## 接口说明

具体API说明详见[接口文档](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast)。

|名称|描述|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FAST_EXPORT [FAST_ErrorCode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_errorcode-1) [HMS_FAST_RectPartition_CreateConfig](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#hms_fast_rectpartition_createconfig) ([FAST_RectPartitionConfig](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_rectpartitionconfig) **config)|创建矩形划分求解器的不透明配置。|
|FAST_EXPORT void [HMS_FAST_RectPartition_DestroyConfig](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#hms_fast_rectpartition_destroyconfig) ([FAST_RectPartitionConfig](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_rectpartitionconfig) *config)|销毁矩形划分求解器的不透明配置。|
|FAST_EXPORT [FAST_ErrorCode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_errorcode-1) [HMS_FAST_RectPartition_SetAlgo](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#hms_fast_rectpartition_setalgo) ([FAST_RectPartitionConfig](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_rectpartitionconfig) *config, const char *name)|设置矩形划分求解器使用的算法。目前仅支持扫描线算法"SweepLineAlgo"，输出数量尽可能少（不保证最优性）的不相交矩形集合，复杂度为![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/AVi4jSQNT8i2loIz8RYnOg/zh-cn_image_0000002840625327.png?HW-CC-KV=V1&HW-CC-Date=20261221T083114Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CF4B0AE27D6FCB9E21A9D848E05A4D29F37675737F6EF624E236ED4FE922191)。|
|FAST_EXPORT [FAST_ErrorCode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_errorcode-1) [HMS_FAST_RectPartition_Solve](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#hms_fast_rectpartition_solve) ([FAST_RectPartitionConfig](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_rectpartitionconfig) *config, size_t size, const [FAST_Rect](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit--fast-rect) *origin, [FAST_Rect](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit--fast-rect) *result, size_t *resultSize)|在指定不透明配置下解决矩形划分问题。函数接收若干个彼此不相交的矩形作为输入，计算出覆盖相同区域的矩形划分方案，并使输出的矩形数量尽可能少。 **说明**： 1. 输入须保证矩形两两不相交（即任意两个矩形满足：![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/5PIitgXfQy281whmWJroYg/zh-cn_image_0000002812585472.png?HW-CC-KV=V1&HW-CC-Date=20261221T083114Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F3CBBECEC78ACF7D0D422DCB7D704C4E740AA98ED469029686847B71C003DA6) 或 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/29FOvHJOSS2ZouNLhQY90A/zh-cn_image_0000002812745476.png?HW-CC-KV=V1&HW-CC-Date=20261221T083114Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B223C3DE4178DA72E9CED17EE8E70CE58C8C4CD5FAF0764A72A3B48A85BA8BA)或![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/pwvnZoc6Saerve7bOJfhMQ/zh-cn_image_0000002840745319.png?HW-CC-KV=V1&HW-CC-Date=20261221T083114Z&HW-CC-Expire=31536000000&HW-CC-Sign=7896D091CA87C8611E293C49DC6176ABE6680654445B025D5F16FE5875EFCAD1)或 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/pz7nXhoQSPKLvdqSRow4BA/zh-cn_image_0000002840625329.png?HW-CC-KV=V1&HW-CC-Date=20261221T083114Z&HW-CC-Expire=31536000000&HW-CC-Sign=0263691C984753DABED75D3B7DBA0290931752A4FBA0D3FE2197D12664C57056)）。若输入的矩形不满足上述条件时，函数返回FAST_ERROR_CODE_ILLEGAL_INPUT错误码，表示输入参数非法。 2. 函数能保证输出矩形的数量小于等于输入矩形的数量。|

## 开发步骤

1. 在CMake脚本中链接相关动态库。

   ```cmake
   find_library(
       lib_fast_solver
       NAMES fast_solver
   )
   target_link_libraries(entry PRIVATE ${lib_fast_solver})
   ```

2. 调用HMS_FAST_RectPartition_CreateConfig生成矩形划分求解器配置实例（FAST_RectPartitionConfig）。

3. 调用HMS_FAST_RectPartition_SetAlgo设置求解算法为"SweepLineAlgo"（扫描线算法）。

4. 调用HMS_FAST_RectPartition_Solve计算矩形划分方案。

5. 调用HMS_FAST_RectPartition_DestroyConfig销毁矩形划分求解器配置实例。

   ```cpp
   #include <cstdio>
   #include <cstdlib>
   #include "FASTKit/fast_solver_rect_partition.h"

   // 定义一个函数来打印矩形
   void print_rect(const FAST_Rect* rect) {
       printf("Rect: left=%d, top=%d, right=%d, bottom=%d\n",
              rect->left, rect->top, rect->right, rect->bottom);
   }

   FAST_ErrorCode rect_partition_demo() {
       // 定义输入矩形
       FAST_Rect origin[] = {
           {1, 4, 1, 6},
           {2, 1, 2, 6},
           {3, 1, 3, 3}
       };
       size_t size = sizeof(origin) / sizeof(FAST_Rect);

       // 定义输出矩形
       FAST_Rect* result = (FAST_Rect*)malloc(size * sizeof(FAST_Rect));
       size_t result_size = 0;

       FAST_RectPartitionConfig* config = nullptr;
       FAST_ErrorCode ret;

       do {
           // 创建配置
           ret = HMS_FAST_RectPartition_CreateConfig(&config);
           if (ret != FAST_ERROR_CODE_SUCCESS) {
               printf("Failed to create config: %d\n", ret);
               break;
           }

           // 设置算法
           ret = HMS_FAST_RectPartition_SetAlgo(config, "SweepLineAlgo");
           if (ret != FAST_ERROR_CODE_SUCCESS) {
               printf("Failed to set algorithm: %d\n", ret);
               break;
           }

           // 计算矩形划分方案
           ret = HMS_FAST_RectPartition_Solve(config, size, origin, result, &result_size);
           if (ret != FAST_ERROR_CODE_SUCCESS) {
               printf("Failed to solve: %d\n", ret);
               break;
           }

           // 打印结果
           printf("Resulting rectangles(result_size=%ld):\n", result_size);
           for (size_t i = 0; i < result_size; ++i) {
               print_rect(&result[i]);
           }
           /*
               Resulting rectangles(result_size=2):
               Rect: left=1, top=4, right=2, bottom=6
               Rect: left=2, top=1, right=3, bottom=3
            */

       } while (0);


       // 销毁配置
       HMS_FAST_RectPartition_DestroyConfig(config);

       // 释放数组
       free(result);

       return ret;
   }
   ```

