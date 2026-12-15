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
|FAST_EXPORT [FAST_ErrorCode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_errorcode-1) [HMS_FAST_RectPartition_SetAlgo](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#hms_fast_rectpartition_setalgo) ([FAST_RectPartitionConfig](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_rectpartitionconfig) *config, const char *name)|设置矩形划分求解器使用的算法。目前仅支持扫描线算法"SweepLineAlgo"，输出数量尽可能少（不保证最优性）的不相交矩形集合，复杂度为![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/cdMYuhAaRSq_6ua9htAmcw/zh-cn_image_0000002834387919.png?HW-CC-KV=V1&HW-CC-Date=20261215T061822Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA97559D14BB0680C35467D21B6D4DE02CF7EB3701E492EDC21A64B50AB8A292)。|
|FAST_EXPORT [FAST_ErrorCode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_errorcode-1) [HMS_FAST_RectPartition_Solve](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#hms_fast_rectpartition_solve) ([FAST_RectPartitionConfig](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_rectpartitionconfig) *config, size_t size, const [FAST_Rect](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit--fast-rect) *origin, [FAST_Rect](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit--fast-rect) *result, size_t *resultSize)|在指定不透明配置下解决矩形划分问题。函数接收若干个彼此不相交的矩形作为输入，计算出覆盖相同区域的矩形划分方案，并使输出的矩形数量尽可能少。 **说明**： 1. 输入须保证矩形两两不相交（即任意两个矩形满足：![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/gPyUzi1WQRCCh4bqLapzNg/zh-cn_image_0000002805988226.png?HW-CC-KV=V1&HW-CC-Date=20261215T061822Z&HW-CC-Expire=31536000000&HW-CC-Sign=507F21B97CDD59FD08A50780543315E8EF743332B2E353B1CD611DE4D7AF34E4) 或 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/2bu7GIKWTp6A3Hi0iSdkeQ/zh-cn_image_0000002834467921.png?HW-CC-KV=V1&HW-CC-Date=20261215T061822Z&HW-CC-Expire=31536000000&HW-CC-Sign=160B9CDC37F6799A3935153707470ACC744BD1C264DF1E774C3D20C5C68B2255)或![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/6XHCkURCSQy2xvv7Y1D4rg/zh-cn_image_0000002806148164.png?HW-CC-KV=V1&HW-CC-Date=20261215T061822Z&HW-CC-Expire=31536000000&HW-CC-Sign=36E8E0AAC859B7B7E25CBD946F712C08E8F747965F765D57319218F3342E75B2)或 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/07w-5LjdRb6zHYCcLiPv5Q/zh-cn_image_0000002834387921.png?HW-CC-KV=V1&HW-CC-Date=20261215T061822Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAA5944B255A7B94F7E9427371B152F873FFFF7CFE90561B0009B04DF425399B)），否则函数返回FAST_ERROR_CODE_ILLEGAL_INPUT。 2. 函数保证输出矩形的数量小于等于输入矩形的数量。|

