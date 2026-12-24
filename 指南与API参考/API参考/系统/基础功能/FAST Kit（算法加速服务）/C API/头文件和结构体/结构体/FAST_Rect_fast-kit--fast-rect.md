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
|int32_t [left](#left)|横坐标左边界（![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/GUIIeSTmTvmbTIC5cVpviw/zh-cn_image_0000002840747697.png?HW-CC-KV=V1&HW-CC-Date=20261221T083231Z&HW-CC-Expire=31536000000&HW-CC-Sign=07313A80E5062401A571F7597C407091AF530ECD37B309D47912D9E5D4EA42CB)）。|
|int32_t [top](#top)|纵坐标上边界（![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/PExd9pX5Qk-6ohh4WMfMTg/zh-cn_image_0000002840627711.png?HW-CC-KV=V1&HW-CC-Date=20261221T083231Z&HW-CC-Expire=31536000000&HW-CC-Sign=2139F9A5D75A20647A4FED0BD22AD4448E265A01FB5F0D406112C0AFC9A7E9E7)）。|
|int32_t [right](#right)|横坐标右边界（![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/BteLhkZTTQyOpTi868OYwQ/zh-cn_image_0000002840747697.png?HW-CC-KV=V1&HW-CC-Date=20261221T083231Z&HW-CC-Expire=31536000000&HW-CC-Sign=228053A7F2C4FBEB6F646135CF880C3781BFF2CFEFEA2F4266D83794F34AC703)）。|
|int32_t [bottom](#bottom)|纵坐标下边界（![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/b6kYsHejQS2r5psTxQLuxg/zh-cn_image_0000002840627711.png?HW-CC-KV=V1&HW-CC-Date=20261221T083231Z&HW-CC-Expire=31536000000&HW-CC-Sign=64E76C7E43809124D72F35BE2BF397CA291114419B73A2F50EB0CF6675625CB4)）。|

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

