# OH_NN_QuantParam

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+

```c
typedef struct OH_NN_QuantParam {...} OH_NN_QuantParam
```

## 概述

> phone | 2in1 | tablet | tv

量化信息。

在量化的场景中，32位浮点型数据根据以下公式量化为定点数据：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/pE9SZmCWSuKwI90AzDeQpA/zh-cn_image_0000002838526967.png?HW-CC-KV=V1&HW-CC-Date=20261217T121152Z&HW-CC-Expire=31536000000&HW-CC-Sign=44928F5B5DB58EEF79A18DAA9EBC94C63892E8B113CE7A2AA3113FB05D3C909A)

其中s和z是量化参数，在OH_NN_QuantParam中通过scale和zeroPoint保存，r是浮点数，q是量化后的结果，q_min是量化后下界，q_max是量化后的上界，计算方式如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/IBUsp_SVQ26LxYbKtzSx1w/zh-cn_image_0000002810527064.png?HW-CC-KV=V1&HW-CC-Date=20261217T121152Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4807E6D88CA15862EAACAC847EDA40BEE5E3CBC51DFB9811195BCF2B8EE8628)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/Rh0EFlI8T-2BogDs1r6znQ/zh-cn_image_0000002838486997.png?HW-CC-KV=V1&HW-CC-Date=20261217T121152Z&HW-CC-Expire=31536000000&HW-CC-Sign=75B56A8FF9E3819EE69DEBF2D09716E131857B773CEA576E804A2DABE6C6CE34)

clamp函数定义如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/MZYmygIRQ8CNkUxFE8uidQ/zh-cn_image_0000002810367070.png?HW-CC-KV=V1&HW-CC-Date=20261217T121152Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B4319E32E11F125200A0ED6C3F46E0C369435C9A3A512FD66856DDC76FD51C8)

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

