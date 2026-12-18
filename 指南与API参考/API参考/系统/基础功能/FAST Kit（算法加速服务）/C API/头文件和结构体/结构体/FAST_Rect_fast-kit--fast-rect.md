# FAST_Rect

> phone 6.0.2(22)+ | 2in1 6.0.2(22)+ | tablet 6.0.2(22)+

## 概述

> phone | 2in1 | tablet

定义矩形的数据结构（坐标系说明：X轴从左到右递增，Y轴从上到下递增）。

**系统能力：** SystemCapability.FAST.Core

**起始版本：** 6.0.2(22)

**相关模块：** [FAST](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast)

**所在头文件：** [fast_solver_rect_partition.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast-solver-rect-partition-8h)

## 汇总

> phone | 2in1 | tablet

### 成员变量

> phone | 2in1 | tablet

|名称|描述|
|:------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|int32_t [left](#left)|横坐标左边界（![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/H4HpwGaISgWN1P8niEcAJQ/zh-cn_image_0000002838486619.png?HW-CC-KV=V1&HW-CC-Date=20261217T121237Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2E31DBBAFF41A3BA5F35B3F5FBFCD44C56747D717C79572EFC9630981C964EE)）。|
|int32_t [top](#top)|纵坐标上边界（![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/4z7P-UL6Rhe86AhFH8KJBA/zh-cn_image_0000002810366692.png?HW-CC-KV=V1&HW-CC-Date=20261217T121237Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EB416D535AEE77772C22F04F97E11F1362C037DC4A4C1EE3356F943FDC8EDC8)）。|
|int32_t [right](#right)|横坐标右边界（![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/ma9dQPcTRJunneD41jQ-PA/zh-cn_image_0000002838486619.png?HW-CC-KV=V1&HW-CC-Date=20261217T121237Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF0BFD9FCE4E0A34F1FADB1C42DA4CA7A19585CF296FBC117B5B7886972ED4FD)）。|
|int32_t [bottom](#bottom)|纵坐标下边界（![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/fqTLdTdYTJWRlPxvH6jtrw/zh-cn_image_0000002810366692.png?HW-CC-KV=V1&HW-CC-Date=20261217T121237Z&HW-CC-Expire=31536000000&HW-CC-Sign=57681520172038E5039CCD3B4600F28D10FBB44FD224BDCFB3BF3678A730EC96)）。|

## 结构体成员变量说明

> phone | 2in1 | tablet

### bottom

> phone 6.0.2(22)+ | 2in1 6.0.2(22)+ | tablet 6.0.2(22)+

```c
int32_t FAST_Rect::bottom
```

**描述**

纵坐标下边界。

### left

> phone 6.0.2(22)+ | 2in1 6.0.2(22)+ | tablet 6.0.2(22)+

```c
int32_t FAST_Rect::left
```

**描述**

横坐标左边界。

### right

> phone 6.0.2(22)+ | 2in1 6.0.2(22)+ | tablet 6.0.2(22)+

```c
int32_t FAST_Rect::right
```

**描述**

横坐标右边界。

### top

> phone 6.0.2(22)+ | 2in1 6.0.2(22)+ | tablet 6.0.2(22)+

```c
int32_t FAST_Rect::top
```

**描述**

纵坐标上边界。

