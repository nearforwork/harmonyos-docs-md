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
|FAST_EXPORT [FAST_ErrorCode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_errorcode-1) [HMS_FAST_RectPartition_SetAlgo](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#hms_fast_rectpartition_setalgo) ([FAST_RectPartitionConfig](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_rectpartitionconfig) *config, const char *name)|设置矩形划分求解器使用的算法。目前仅支持扫描线算法"SweepLineAlgo"，输出数量尽可能少（不保证最优性）的不相交矩形集合，复杂度为![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/9jMnrKW1TvOE7VAmB17s5w/zh-cn_image_0000002840627707.png?HW-CC-KV=V1&HW-CC-Date=20261221T083231Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CDDD02D779426276E1412E4A0D24BE212E29C8562A498FB47ADD5F927D329BC)。|
|FAST_EXPORT [FAST_ErrorCode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_errorcode-1) [HMS_FAST_RectPartition_Solve](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#hms_fast_rectpartition_solve) ([FAST_RectPartitionConfig](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_rectpartitionconfig) *config, size_t size, const [FAST_Rect](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit--fast-rect) *origin, [FAST_Rect](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit--fast-rect) *result, size_t *resultSize)|在指定不透明配置下解决矩形划分问题。函数接收若干个彼此不相交的矩形作为输入，计算出覆盖相同区域的矩形划分方案，并使输出的矩形数量尽可能少。 **说明**： 1. 输入须保证矩形两两不相交（即任意两个矩形满足：![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/o-hOMbZ_RWCr3z6HxjiPLA/zh-cn_image_0000002812587848.png?HW-CC-KV=V1&HW-CC-Date=20261221T083231Z&HW-CC-Expire=31536000000&HW-CC-Sign=85C32965186F349EF14D51C00DFB64E8AEF3AF99C586C242FBAAA2501A47B0CB) 或 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/oJkLODg9TZemWd05ICx9Bg/zh-cn_image_0000002812747852.png?HW-CC-KV=V1&HW-CC-Date=20261221T083231Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFF31EF2A6C6DD90B6C22ED25EBCCBBD4FCABC8A6228D5500015412B3DD7BEEB)或![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/4DfSSzFnSFCZYUiA2mTX4g/zh-cn_image_0000002840747695.png?HW-CC-KV=V1&HW-CC-Date=20261221T083231Z&HW-CC-Expire=31536000000&HW-CC-Sign=331AC0C9124276BA2E682107F4BDF8C4C14C216B763BFD7F29FA834A10156116)或 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/bltPls3ERfmSoFJpxDA7Mw/zh-cn_image_0000002840627709.png?HW-CC-KV=V1&HW-CC-Date=20261221T083231Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB88010119033F74E8EEB92812790BA7885C5ADE08D8EA3E9D1EC42EDE344087)），否则函数返回FAST_ERROR_CODE_ILLEGAL_INPUT。 2. 函数保证输出矩形的数量小于等于输入矩形的数量。|

