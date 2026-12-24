# OH_NN_QuantParam

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+

```c
typedef struct OH_NN_QuantParam {...} OH_NN_QuantParam
```

## 概述

> phone | 2in1 | tablet | tv

量化信息。

在量化的场景中，32位浮点型数据根据以下公式量化为定点数据：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/h6Q3eVHTQn27ROOifxqXAw/zh-cn_image_0000002812588228.png?HW-CC-KV=V1&HW-CC-Date=20261221T083121Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B4D60679DDBC3773089958B62D1BDDDEFFF8FC6CAB0506768392695AE0C75D5)

其中s和z是量化参数，在OH_NN_QuantParam中通过scale和zeroPoint保存，r是浮点数，q是量化后的结果，q_min是量化后下界，q_max是量化后的上界，计算方式如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/Iip18FWtQ-C0BgdqjmMQtg/zh-cn_image_0000002812748232.png?HW-CC-KV=V1&HW-CC-Date=20261221T083121Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6381442AA6EDD62729B386B93E429C0A3CAC888D7D5453CC7C4AF96F701F5B1)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/ufUOtMtwS-iygxdNsmCUgQ/zh-cn_image_0000002840748075.png?HW-CC-KV=V1&HW-CC-Date=20261221T083121Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B00288D88D5344B1EFB427A4F3D9E6D567230D50513A58DA7104B451597CB44)

clamp函数定义如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/aZGB9h9PRFyappSEoTPhkA/zh-cn_image_0000002840628089.png?HW-CC-KV=V1&HW-CC-Date=20261221T083121Z&HW-CC-Expire=31536000000&HW-CC-Sign=48785C3E4A1AF189EB5E696EADFC86195B2AE7255E4866BAEC27B77FDA5E4E97)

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

