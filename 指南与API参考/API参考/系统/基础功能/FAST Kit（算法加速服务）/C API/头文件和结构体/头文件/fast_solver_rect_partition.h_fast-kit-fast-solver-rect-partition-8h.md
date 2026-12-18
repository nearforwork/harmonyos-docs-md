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
|FAST_EXPORT [FAST_ErrorCode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_errorcode-1) [HMS_FAST_RectPartition_SetAlgo](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#hms_fast_rectpartition_setalgo) ([FAST_RectPartitionConfig](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_rectpartitionconfig) *config, const char *name)|设置矩形划分求解器使用的算法。目前仅支持扫描线算法"SweepLineAlgo"，输出数量尽可能少（不保证最优性）的不相交矩形集合，复杂度为![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/dPjSLrB1TLOx0aZ8ft4OVA/zh-cn_image_0000002810366688.png?HW-CC-KV=V1&HW-CC-Date=20261217T121237Z&HW-CC-Expire=31536000000&HW-CC-Sign=E10028B2FC35FA8C9348186191A5A24C323D85E0F7CD84FF93E74FED0BB0C977)。|
|FAST_EXPORT [FAST_ErrorCode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_errorcode-1) [HMS_FAST_RectPartition_Solve](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#hms_fast_rectpartition_solve) ([FAST_RectPartitionConfig](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast#fast_rectpartitionconfig) *config, size_t size, const [FAST_Rect](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit--fast-rect) *origin, [FAST_Rect](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit--fast-rect) *result, size_t *resultSize)|在指定不透明配置下解决矩形划分问题。函数接收若干个彼此不相交的矩形作为输入，计算出覆盖相同区域的矩形划分方案，并使输出的矩形数量尽可能少。 **说明**： 1. 输入须保证矩形两两不相交（即任意两个矩形满足：![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/xfAR4oDDSZO93faU5jNPVg/zh-cn_image_0000002838526587.png?HW-CC-KV=V1&HW-CC-Date=20261217T121237Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E5553D9246EDDCB92EED14EFC6CD8F8B4E968552A4B488592761870254464F7) 或 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/bvm7gDvUQTiQ0VxxNdrTUw/zh-cn_image_0000002810526684.png?HW-CC-KV=V1&HW-CC-Date=20261217T121237Z&HW-CC-Expire=31536000000&HW-CC-Sign=F05C4E51469F6467ED25CEF62300D04EB84CD1C99CFABF9D45A2920BBFE4762C)或![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/F685Ln4qSwi7Ivn5p6qZ9Q/zh-cn_image_0000002838486617.png?HW-CC-KV=V1&HW-CC-Date=20261217T121237Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD1D61773BD49BF39B401FE787FB9879065B98C6E788FBD93F17A2C6CE1D119E)或 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/7WQRafRaQKysQuqEMRs6fA/zh-cn_image_0000002810366690.png?HW-CC-KV=V1&HW-CC-Date=20261217T121237Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE60D418ACFB2FCB6F04B4D35AAC60760A3FE95C60A5CC572BB7B31B72C1AA6F)），否则函数返回FAST_ERROR_CODE_ILLEGAL_INPUT。 2. 函数保证输出矩形的数量小于等于输入矩形的数量。|

