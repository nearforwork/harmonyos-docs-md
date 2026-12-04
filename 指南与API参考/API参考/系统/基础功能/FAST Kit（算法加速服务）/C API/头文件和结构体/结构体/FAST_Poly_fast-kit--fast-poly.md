# FAST_Poly

> phone 26.0.0+ | 2in1 26.0.0+ | tablet 26.0.0+

## 概述

> phone | 2in1 | tablet

定义稀疏格式多项式的数据结构。多项式![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/RU6n--ELTXmZctxDpoR1mA/zh-cn_image_0000002826514481.png?HW-CC-KV=V1&HW-CC-Date=20261130T072824Z&HW-CC-Expire=31536000000&HW-CC-Sign=84CAFCC8B41CBDFD680ECA7A6DC0D5014029F94D17756D4D9F6234C320BB88B1)由系数数组coeff和指数数组pow共同描述，且需按指数升序排列。

**系统能力：** SystemCapability.FAST.Core

**起始版本：** 26.0.0

**相关模块：** [FAST](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast)

**所在头文件：** [fast_solver_polynomial.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit-fast-solver-polynomial-8h)

## 汇总

> phone | 2in1 | tablet

### 成员变量

> phone | 2in1 | tablet

|名称|描述|
|:-----------------------|:--------|
|double * [coeff](#coeff)|多项式的系数数组。|
|uint32_t * [pow](#pow)|多项式的指数数组。|
|size_t [length](#length)|多项式的项数。|

## 结构体成员变量说明

> phone | 2in1 | tablet

### coeff

> phone 26.0.0+ | 2in1 26.0.0+ | tablet 26.0.0+

```c
double * FAST_Poly::coeff
```

**描述**

多项式的系数数组，与pow数组一一对应，表示对应指数项的系数值。

### length

> phone 26.0.0+ | 2in1 26.0.0+ | tablet 26.0.0+

```c
size_t FAST_Poly::length
```

**描述**

多项式的项数，即coeff和pow数组的长度。

### pow

> phone 26.0.0+ | 2in1 26.0.0+ | tablet 26.0.0+

```c
uint32_t * FAST_Poly::pow
```

**描述**

多项式的指数数组，与coeff数组一一对应，且需按指数升序排列。

