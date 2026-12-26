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
|int32_t [left](#left)|横坐标左边界（![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/agdvj9xgQkmB-F96D1nG6w/zh-cn_image_0000002843780581.png?HW-CC-KV=V1&HW-CC-Date=20261225T101805Z&HW-CC-Expire=31536000000&HW-CC-Sign=158D750E9B2E81672D3A7085077DDC5BB76B5F2E175AC0ADA1D950E8D7E1BF0E)）。|
|int32_t [top](#top)|纵坐标上边界（![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/GRkhMB-PQh6dYBdtZMdX1w/zh-cn_image_0000002815740792.png?HW-CC-KV=V1&HW-CC-Date=20261225T101805Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4E124CE7432E4A95C61DB9C60A653A0DA88AFCCAE368C8FC2BFD7181B8AB311)）。|
|int32_t [right](#right)|横坐标右边界（![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/GqACqlH-T1yRj45t6cfnZQ/zh-cn_image_0000002843780581.png?HW-CC-KV=V1&HW-CC-Date=20261225T101805Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BA514662EF60401FE8B1B6C65D1528BE9CFFF54E9BFBC99AA62619897311BA6)）。|
|int32_t [bottom](#bottom)|纵坐标下边界（![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/B0dvV_9IRBChHcFG27mSFA/zh-cn_image_0000002815740792.png?HW-CC-KV=V1&HW-CC-Date=20261225T101805Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F8D5716CE3860D878FA260738CFADABE12F03139A09A6D159B1EE575523C22C)）。|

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

