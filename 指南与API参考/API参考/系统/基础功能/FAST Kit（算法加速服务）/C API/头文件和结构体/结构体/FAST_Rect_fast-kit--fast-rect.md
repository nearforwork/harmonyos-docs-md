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
|int32_t [left](#left)|横坐标左边界（![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/e1Xq4dCeTGKn0hLx333GDg/zh-cn_image_0000002801149962.png?HW-CC-KV=V1&HW-CC-Date=20261208T060855Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF687AE6E64C1FE281ED5654F41ED4BBFFB2949158AFD6CE74FEAA18C0F7605C)）。|
|int32_t [top](#top)|纵坐标上边界（![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/4UqhLWN5SeOM8qS9upDNaw/zh-cn_image_0000002829709817.png?HW-CC-KV=V1&HW-CC-Date=20261208T060855Z&HW-CC-Expire=31536000000&HW-CC-Sign=C156B24878F332B9C631AFE8FA0DC9B698BCAAD9B24422F526B2650BF5A63623)）。|
|int32_t [right](#right)|横坐标右边界（![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/ulJ9qmnzQz-XWNFlGubM5Q/zh-cn_image_0000002801149962.png?HW-CC-KV=V1&HW-CC-Date=20261208T060855Z&HW-CC-Expire=31536000000&HW-CC-Sign=269C05CA7F5190E333C110AF4D3578560E329944475BA2DA5D49179F0292A11B)）。|
|int32_t [bottom](#bottom)|纵坐标下边界（![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/3R0XWVjHRpqojm8oJewvTw/zh-cn_image_0000002829709817.png?HW-CC-KV=V1&HW-CC-Date=20261208T060855Z&HW-CC-Expire=31536000000&HW-CC-Sign=D503BACB0D6A41CA121D59A098ADAEEF9D144C6ECB5001E1BDD5B954AA079EBF)）。|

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

