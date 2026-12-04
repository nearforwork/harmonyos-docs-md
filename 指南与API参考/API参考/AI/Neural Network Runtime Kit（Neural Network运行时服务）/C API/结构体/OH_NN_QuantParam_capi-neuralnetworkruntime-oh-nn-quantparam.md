# OH_NN_QuantParam

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+

```c
typedef struct OH_NN_QuantParam {...} OH_NN_QuantParam
```

## 概述

> phone | 2in1 | tablet | tv

量化信息。

在量化的场景中，32位浮点型数据根据以下公式量化为定点数据：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/eZ6D-xIOSbGSPU3_xQa4nA/zh-cn_image_0000002797994650.png?HW-CC-KV=V1&HW-CC-Date=20261130T072746Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BB6855D9676B63228E5B6968304C7A500F9D6708C59CBF3B96DF4C3E9BB763A)

其中s和z是量化参数，在OH_NN_QuantParam中通过scale和zeroPoint保存，r是浮点数，q是量化后的结果，q_min是量化后下界，q_max是量化后的上界，计算方式如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/zYcKrReaR8yEh397KWxzKg/zh-cn_image_0000002826634519.png?HW-CC-KV=V1&HW-CC-Date=20261130T072746Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CEFFCCE2A3D1F2BA57ADDD3B3AEC030978168350D95D400CE4E9B3638E8C0CE)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/wag4bxSDQAm0DFU90TRsOA/zh-cn_image_0000002826514581.png?HW-CC-KV=V1&HW-CC-Date=20261130T072746Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF4824F4EBEC2D2B41A35B4664FA53DD1241B2F3DFAAC1C78ACE4D805B315C0D)

clamp函数定义如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/iYv-wnX1T1yJ_U0yu_JEkA/zh-cn_image_0000002798154586.png?HW-CC-KV=V1&HW-CC-Date=20261130T072746Z&HW-CC-Expire=31536000000&HW-CC-Sign=0721663A97DE386DF3387B0837343BAE88BE39E9435A58E5488C1EA90854B6B3)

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

