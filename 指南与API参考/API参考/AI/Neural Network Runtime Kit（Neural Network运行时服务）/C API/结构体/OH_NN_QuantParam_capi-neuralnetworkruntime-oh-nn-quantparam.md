# OH_NN_QuantParam

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+

```c
typedef struct OH_NN_QuantParam {...} OH_NN_QuantParam
```

## 概述

> phone | 2in1 | tablet | tv

量化信息。

在量化的场景中，32位浮点型数据根据以下公式量化为定点数据：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/31HDr50eQRWQOZYVZ352Cg/zh-cn_image_0000002815581198.png?HW-CC-KV=V1&HW-CC-Date=20261225T101723Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DBE9B51D36025A5AA69F3ACF4C28695E5FBCFCF8633AE378C25FA2A3EA45493)

其中s和z是量化参数，在OH_NN_QuantParam中通过scale和zeroPoint保存，r是浮点数，q是量化后的结果，q_min是量化后下界，q_max是量化后的上界，计算方式如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/ErUrfK8STFO60-axweW_fg/zh-cn_image_0000002843860939.png?HW-CC-KV=V1&HW-CC-Date=20261225T101723Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BA9E25890854BDDE2195A57A50A90FFC34BB6E1AF3E6EB2E19338D232517408)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/usbPrXLTQWC9HKqdBSDqrw/zh-cn_image_0000002843780961.png?HW-CC-KV=V1&HW-CC-Date=20261225T101723Z&HW-CC-Expire=31536000000&HW-CC-Sign=C86A91B60119B6E45270434F48C261F93A3F78D89A46C28C04EEFC1AF7B24EB4)

clamp函数定义如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/Nwx_-s9rRsC50MlT3STTNw/zh-cn_image_0000002815741170.png?HW-CC-KV=V1&HW-CC-Date=20261225T101723Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2F784B0212926867D6FA076C9566CE4535BC26ACA7648DAF2020E7EF3A33F57)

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

