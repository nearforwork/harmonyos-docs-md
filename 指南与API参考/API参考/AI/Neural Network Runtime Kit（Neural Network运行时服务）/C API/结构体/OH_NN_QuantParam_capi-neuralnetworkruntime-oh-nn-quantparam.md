# OH_NN_QuantParam

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+

```c
typedef struct OH_NN_QuantParam {...} OH_NN_QuantParam
```

## 概述

> phone | 2in1 | tablet | tv

量化信息。

在量化的场景中，32位浮点型数据根据以下公式量化为定点数据：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/pfNOUp92Tp-rfm01PzSUUA/zh-cn_image_0000002805988612.png?HW-CC-KV=V1&HW-CC-Date=20261215T061738Z&HW-CC-Expire=31536000000&HW-CC-Sign=97E5F7C82335943E9D773C2582843B60E40FC9A594EC1E53213AEDDFD1971E71)

其中s和z是量化参数，在OH_NN_QuantParam中通过scale和zeroPoint保存，r是浮点数，q是量化后的结果，q_min是量化后下界，q_max是量化后的上界，计算方式如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/SKBOxkbgQ5-CwJaND4vOsg/zh-cn_image_0000002834468303.png?HW-CC-KV=V1&HW-CC-Date=20261215T061738Z&HW-CC-Expire=31536000000&HW-CC-Sign=39300B5C7FE92227F04D99CB5D17F96169B49796F07D8AB524689DACF55F21EA)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/vPfw1EEhSEOa-mF_YPh9Bw/zh-cn_image_0000002806148546.png?HW-CC-KV=V1&HW-CC-Date=20261215T061738Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FB4157D9C4EEA7931B7B4EDFF76689EA756B9243B1F8189D4EC8ACD046AEA49)

clamp函数定义如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/MzkcR8UcQNurlYifsppIMA/zh-cn_image_0000002834388307.png?HW-CC-KV=V1&HW-CC-Date=20261215T061738Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F401E7349497FA85F8340581FFE5893583BF4BE9EA160EE286B19407B13EE79)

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

