# fast_solver_rect_partition.h

> phone 6.0.2(22)+ | 2in1 6.0.2(22)+ | tablet 6.0.2(22)+

## 概述

> phone | 2in1 | tablet | tv | car | wearable

矩形划分求解器相关数据结构及函数定义。

**引用文件：** <FASTKit/fast_solver_rect_partition.h>

**库：** libfast_solver.so

**系统能力：** SystemCapability.FAST.Core

**起始版本：** 6.0.2(22)

**相关模块：** [FAST](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast)

## 汇总

> phone | 2in1 | tablet | tv | car | wearable

### 结构体

> phone | 2in1 | tablet | tv | car | wearable

|名称|描述|
|:--------------------------------------------------------------------------------------------------------|:----------------------------------|
|struct [FAST_Rect](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit--fast-rect)|定义矩形的数据结构（坐标系说明：X轴从左到右递增，Y轴从上到下递增）。|

### 类型定义

> phone | 2in1 | tablet | tv | car | wearable

|名称|描述|
|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------|
|typedef struct [FAST_Rect](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit--fast-rect) [FAST_Rect](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_rect)|定义矩形的数据结构。|
|typedef struct [FAST_RectPartitionConfig](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_rectpartitionconfig) [FAST_RectPartitionConfig](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_rectpartitionconfig)|矩形划分求解器的不透明配置。|

### 函数

> phone | 2in1 | tablet | tv | car | wearable

|名称|描述|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FAST_EXPORT [FAST_ErrorCode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_errorcode-1) [HMS_FAST_RectPartition_CreateConfig](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#hms_fast_rectpartition_createconfig) ([FAST_RectPartitionConfig](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_rectpartitionconfig) **config)|创建矩形划分求解器的不透明配置。|
|FAST_EXPORT void [HMS_FAST_RectPartition_DestroyConfig](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#hms_fast_rectpartition_destroyconfig) ([FAST_RectPartitionConfig](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_rectpartitionconfig) *config)|销毁矩形划分求解器的不透明配置。|
|FAST_EXPORT [FAST_ErrorCode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_errorcode-1) [HMS_FAST_RectPartition_SetAlgo](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#hms_fast_rectpartition_setalgo) ([FAST_RectPartitionConfig](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_rectpartitionconfig) *config, const char *name)|设置矩形划分求解器使用的算法。目前仅支持扫描线算法"SweepLineAlgo"，输出数量尽可能少（不保证最优性）的不相交矩形集合，复杂度为![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/1zzy4uVuSXGUT4j70M8LzA/zh-cn_image_0000002815740788.png?HW-CC-KV=V1&HW-CC-Date=20261225T101805Z&HW-CC-Expire=31536000000&HW-CC-Sign=34904144F86277A900C9DEE1CBAD74C6A64C7DAA87A362B933D202F6D91EED87)。|
|FAST_EXPORT [FAST_ErrorCode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_errorcode-1) [HMS_FAST_RectPartition_Solve](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#hms_fast_rectpartition_solve) ([FAST_RectPartitionConfig](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_rectpartitionconfig) *config, size_t size, const [FAST_Rect](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit--fast-rect) *origin, [FAST_Rect](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit--fast-rect) *result, size_t *resultSize)|在指定不透明配置下解决矩形划分问题。函数接收若干个彼此不相交的矩形作为输入，计算出覆盖相同区域的矩形划分方案，并使输出的矩形数量尽可能少。 **说明**： 1. 输入须保证矩形两两不相交（即任意两个矩形满足：![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/o5_n00mbTi2dDR4BH6AZ1A/zh-cn_image_0000002815580818.png?HW-CC-KV=V1&HW-CC-Date=20261225T101805Z&HW-CC-Expire=31536000000&HW-CC-Sign=4006834FEE9FBB3ACAB4A3057C63A560B6B301C4BEFF37BF60029E31B3F97C51) 或 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/ZrGT5nnMRfWMzb5Pb5L4XA/zh-cn_image_0000002843860559.png?HW-CC-KV=V1&HW-CC-Date=20261225T101805Z&HW-CC-Expire=31536000000&HW-CC-Sign=31A2CCCB4A8E355E36242966BA89CE6D802C589E06E94B208B1F0C067AFB16AE)或![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/iw-u_eSTTeaECa5D-n5oww/zh-cn_image_0000002843780579.png?HW-CC-KV=V1&HW-CC-Date=20261225T101805Z&HW-CC-Expire=31536000000&HW-CC-Sign=F16B4C180C5FA417ABD57D585B3A84C0EC1D2DD94AB76F0C58334F244060E47E)或 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/cAoRiE58Soad9lMQkBYPqQ/zh-cn_image_0000002815740790.png?HW-CC-KV=V1&HW-CC-Date=20261225T101805Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF8011558EA85BDB4C696F87999F09EBF25CB1072FEEDCD063C845F5B321FCFD)），否则函数返回FAST_ERROR_CODE_ILLEGAL_INPUT。 2. 函数保证输出矩形的数量小于等于输入矩形的数量。|

