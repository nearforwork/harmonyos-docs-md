# OH_NN_QuantParam

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+

```c
typedef struct OH_NN_QuantParam {...} OH_NN_QuantParam
```

## 概述

> phone | 2in1 | tablet | tv

量化信息。

在量化的场景中，32位浮点型数据根据以下公式量化为定点数据：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/k-zuNg6PR1GSj_8r4YcjHg/zh-cn_image_0000002829750193.png?HW-CC-KV=V1&HW-CC-Date=20261208T060810Z&HW-CC-Expire=31536000000&HW-CC-Sign=18E402F39529AC43A6485C2DDF8D043B1ECB112669202B2F3DB1B8BC912FCC28)

其中s和z是量化参数，在OH_NN_QuantParam中通过scale和zeroPoint保存，r是浮点数，q是量化后的结果，q_min是量化后下界，q_max是量化后的上界，计算方式如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/gIQ_nqvHSCqtF7vAYC96fA/zh-cn_image_0000002801310342.png?HW-CC-KV=V1&HW-CC-Date=20261208T060810Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C81E5BAB313A502F831C867BC21A6176380EB5B2C1FF04B805AF023C594047B)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/di3WHK-DSAuuJqxtORpZPQ/zh-cn_image_0000002801150396.png?HW-CC-KV=V1&HW-CC-Date=20261208T060810Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1460EDC2F6B853FCA78560942A4B89DBAC2762976944BE83A46BA1C05AF1E59)

clamp函数定义如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/4U0m2JRbTz68CUTKMvifxQ/zh-cn_image_0000002829710255.png?HW-CC-KV=V1&HW-CC-Date=20261208T060810Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FF4A7686CFCA87FD38C4846E82C4E6D428A595700CF0E099F0D1E749C5A42CB)

**起始版本：** 9

**废弃版本：** 11

**替代接口：** [NN_QuantParam](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-neuralnetworkruntime-nn-quantparam)

**相关模块：** [NeuralNetworkRuntime](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-neuralnetworkruntime)

**所在头文件：** [neural_network_runtime_type.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-neural-network-runtime-type-h)

## 汇总

> phone | 2in1 | tablet | tv

### 成员变量

> phone | 2in1 | tablet | tv

|名称|描述|
|:-----------------------|:---------------------------------------------------------------------------------------------------------------------------------------|
|uint32_t quantCount|指定numBits、scale和zeroPoint数组的长度。在per-layer量化的场景下，quantCount通常指定为1，即一个张量所有通道共享一套量化参数；在per-channel量化场景下，quantCount通常和张量通道数一致，每个通道使用自己的量化参数。|
|const uint32_t *numBits|量化位数。|
|const double *scale|指向量化公式中scale数据的指针。|
|const int32_t *zeroPoint|指向量化公式中zero point数据的指针。|

