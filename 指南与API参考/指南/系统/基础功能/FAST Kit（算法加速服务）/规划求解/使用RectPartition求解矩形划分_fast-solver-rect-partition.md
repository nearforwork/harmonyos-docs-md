# 使用RectPartition求解矩形划分

矩形划分求解器（Rectangular Partition Solver）用于解决矩形划分问题。其接收若干个彼此不相交的矩形作为输入（主要关注这些矩形共同定义的区域的并集），计算出覆盖相同区域的矩形划分方案，并使输出的矩形数量尽可能少（但不保证最优）。形如下方示意图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/6OzrmGuQQnqEn3lUbZwSMg/zh-cn_image_0000002843778215.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FED27D75B90BC252F6EB7A6CE715F0DC975AF76BBB17DD2CABB4B9AEF5013D3)

其相关定义如下：一个矩形![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/S3qLNWSQTvm_PS2N2snQrw/zh-cn_image_0000002815738424.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=7760AF74A6AFC5278ADBF77583EBE52AE9B01ACCAAEF0E5FA52A6CE8E0693A11)为二维网格内横纵坐标满足![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/IAEp7V0fTNG3YY8GNoYbww/zh-cn_image_0000002815578454.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A94CF730167EC78C8E595718E49EB646600A263225254A6881AB5ED366C5FE9)的所有单元矩形构成的集合（坐标系说明：X轴从左到右递增，Y轴从上到下递增）。两个矩形相交，当且仅当它们共享至少一个公共的单元矩形。

在矩形划分问题（Rectangular Partition Problem）中，给定N个彼此不相交的矩形，要求输出M个矩形，使其满足如下几点：

* 输出的M个矩形彼此不相交。

* 输出的M个矩形的并集与输入的N个矩形的并集完全相同。

* 输出的矩形数量M尽可能少。

矩形划分求解器运行的时间复杂度为 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/JJr64mQeTza5l-rMD6yqow/zh-cn_image_0000002843858197.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=436B619B5109ECEE7DB9F1E3706E506FA2242BEB3EA5CB0979530B21112D7009)，可以高效处理大规模输入数据。在网格数据处理和空间几何计算等优化场景中，可以使用矩形划分求解器提升区域处理效率，减少冗余空间。

## 接口说明

具体API说明详见[接口文档](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast)。

|名称|描述|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FAST_EXPORT [FAST_ErrorCode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_errorcode-1) [HMS_FAST_RectPartition_CreateConfig](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#hms_fast_rectpartition_createconfig) ([FAST_RectPartitionConfig](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_rectpartitionconfig) **config)|创建矩形划分求解器的不透明配置。|
|FAST_EXPORT void [HMS_FAST_RectPartition_DestroyConfig](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#hms_fast_rectpartition_destroyconfig) ([FAST_RectPartitionConfig](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_rectpartitionconfig) *config)|销毁矩形划分求解器的不透明配置。|
|FAST_EXPORT [FAST_ErrorCode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_errorcode-1) [HMS_FAST_RectPartition_SetAlgo](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#hms_fast_rectpartition_setalgo) ([FAST_RectPartitionConfig](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_rectpartitionconfig) *config, const char *name)|设置矩形划分求解器使用的算法。目前仅支持扫描线算法"SweepLineAlgo"，输出数量尽可能少（不保证最优性）的不相交矩形集合，复杂度为![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/6sNdG08SQeuLy1JOZYhZjg/zh-cn_image_0000002843858197.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=309B68D54C054B810F451096621BCD6539720BE9D9B64DEE023434D090FA413D)。|
|FAST_EXPORT [FAST_ErrorCode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_errorcode-1) [HMS_FAST_RectPartition_Solve](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#hms_fast_rectpartition_solve) ([FAST_RectPartitionConfig](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_rectpartitionconfig) *config, size_t size, const [FAST_Rect](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit--fast-rect) *origin, [FAST_Rect](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit--fast-rect) *result, size_t *resultSize)|在指定不透明配置下解决矩形划分问题。函数接收若干个彼此不相交的矩形作为输入，计算出覆盖相同区域的矩形划分方案，并使输出的矩形数量尽可能少。 **说明**： 1. 输入须保证矩形两两不相交（即任意两个矩形满足：![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/5kmj6IgjR1WW9j-xNaf13Q/zh-cn_image_0000002843778217.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=290D3B9563174D2FC5576C70ACFBA2AB5160CE82B834C8628358183722AA65E3) 或 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/m55WmZXqRG2GHWAvlEpSsg/zh-cn_image_0000002815738426.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B152CDB8A7FB556A12AE98F5DB686935C44B2B7B232665A1DEFABC3ABCAE8F5)或![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/cj6oP1qLR32jmublYxDVdQ/zh-cn_image_0000002815578456.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BFF1DC38866931459E68813144BDB70D225AF4C58E84E55E0A231AB8F0B3684)或 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/TOB0dkr-QKiwkSlVT_u8aw/zh-cn_image_0000002843858199.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE11708E8702F18BE54A2D173EE45303F9255F8330C581210894163918617A50)）。若输入的矩形不满足上述条件时，函数返回FAST_ERROR_CODE_ILLEGAL_INPUT错误码，表示输入参数非法。 2. 函数能保证输出矩形的数量小于等于输入矩形的数量。|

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

