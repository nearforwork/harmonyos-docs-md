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
|int32_t [left](#left)|横坐标左边界（![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/h-EOEBATReGikv0BfzxlUg/zh-cn_image_0000002797994552.png?HW-CC-KV=V1&HW-CC-Date=20261130T072824Z&HW-CC-Expire=31536000000&HW-CC-Sign=9655E90C8EDEAA84A185492B4DC165E73C21FD7714E31CF090FE5838C76B1018)）。|
|int32_t [top](#top)|纵坐标上边界（![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/kdq24o71SemZb_9PsntZpw/zh-cn_image_0000002826634421.png?HW-CC-KV=V1&HW-CC-Date=20261130T072824Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBC68CED2172AC13F119ADA79BA2DCADBCC58A82638260E8503015DAA2FA6449)）。|
|int32_t [right](#right)|横坐标右边界（![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/l2HtYOupTS2TIq-yAjee0A/zh-cn_image_0000002797994552.png?HW-CC-KV=V1&HW-CC-Date=20261130T072824Z&HW-CC-Expire=31536000000&HW-CC-Sign=988947AB8AEC4B4A0CEA56E9076AE3E639F928DE0C32DCC2F1ACED4D88D8823C)）。|
|int32_t [bottom](#bottom)|纵坐标下边界（![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/t-83kqLpRfCyLg3E9rG5-A/zh-cn_image_0000002826634421.png?HW-CC-KV=V1&HW-CC-Date=20261130T072824Z&HW-CC-Expire=31536000000&HW-CC-Sign=38BEC5E13347C87EEECD950C51FF603C492DB318DEBD33B50B03FD707F394A18)）。|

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

