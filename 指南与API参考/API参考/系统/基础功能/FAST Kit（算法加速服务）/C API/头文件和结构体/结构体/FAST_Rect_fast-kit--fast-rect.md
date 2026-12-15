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
|int32_t [left](#left)|横坐标左边界（![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/_1G5IYVIRE2f0AqR68Pl-g/zh-cn_image_0000002806148166.png?HW-CC-KV=V1&HW-CC-Date=20261215T061822Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8F5A946FA68FAB70DEFDC6D4C76F2EF96E2AB1C3B968F8E1D139FD94232E3B8)）。|
|int32_t [top](#top)|纵坐标上边界（![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/rhUCfLgbTfyaXjklEbvyfw/zh-cn_image_0000002834387923.png?HW-CC-KV=V1&HW-CC-Date=20261215T061822Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1CFD2DFF9ADE0C0A5AC79D53DF305641364CDFA7EC8DC9FB59AB339ED186680)）。|
|int32_t [right](#right)|横坐标右边界（![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/-ArELnr1SWuR-bX83LFjCw/zh-cn_image_0000002806148166.png?HW-CC-KV=V1&HW-CC-Date=20261215T061822Z&HW-CC-Expire=31536000000&HW-CC-Sign=869EFFD6FFDBF1A6767320CBAE5A6EA4CD1A833FEC1CC5963E9F9FCFFCAF810D)）。|
|int32_t [bottom](#bottom)|纵坐标下边界（![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/X5ZIiXUORiq4qeGI00eCHQ/zh-cn_image_0000002834387923.png?HW-CC-KV=V1&HW-CC-Date=20261215T061822Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAE405105870172663F864021D6916DBDE502B6C0450C8F8C6D3F0DC697253DE)）。|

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

