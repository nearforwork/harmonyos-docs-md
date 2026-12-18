# 编程范式

编程范式描述了算子实现的固定流程，基于编程范式进行编程，可以快速搭建算子实现的代码框架。

根据[硬件架构抽象](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cannkit-hardware-architecture-abstraction)可以了解到，AI Core内部的执行单元异步并行地执行接收到的指令。如下图所示，从输入数据到输出数据需要经过3个阶段任务的处理（T1、T2、T3），多个执行单元并行处理，每个执行单元只会专注于一个任务的处理，会处理所有的数据分片。可以看出，流水线并行和工业生产中的流水线是类似的，每一个执行单元都可以看成是流水线上的节点，通过流水线并行的方式来提高计算效率：执行单元1完成对某个数据分片的处理后，将其加入到通信队列，执行单元2空闲时就会从队列中取出数据继续处理；可以类比为生产流水线中的工人只完成某一项固定工序，完成后就交由下一项工序负责人继续处理。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/lGnf2tu3RbemVM9dwdisdA/zh-cn_image_0000002838525163.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E59BCBB293EA2C5CD6DAD1217B153C1028B8CB0089A430CE605C178FB2C4A55)

AscendC编程范式就是这样一种流水线式的编程范式，把算子核内的处理程序，分成多个**流水任务** ，通过队列(Queue)完成**任务间通信和同步** ，并通过统一的**资源管理**模块(Pipe)来统一管理内存、事件等资源。

## Vector编程范式

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/AvljtOYwTHKVcR_mZnV63g/zh-cn_image_0000002810525260.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=381FCC920C36C7C79B99EE1736866461E1C7D3EEE21E8656BAB58F1B1B500962)

如上图所示，Vector编程范式把算子的实现流程分为3个基本任务：CopyIn，Compute，CopyOut。

* **CopyIn**负责搬入操作：将输入数据从Global Memory搬运到Local Memory（VECIN用于表达矢量计算搬入数据的存放位置），完成搬运后执行入队列操作。

* **Compute**负责矢量指令计算操作：完成队列出队后，从Local Memory获取数据并计算，计算完成后执行入队操作。

* **CopyOut**负责搬出操作：完成队列出队后，将计算结果从Local Memory（VECOUT用于表达矢量计算搬出数据的存放位置）搬运到GM。

上文中提到的VECIN/VECOUT是TPosition的概念。AscendC管理不同层级的物理内存时，用一种抽象的逻辑位置(TPosition)来表达各级别的存储，代替了片上物理存储的概念，达到隐藏硬件架构的目的。除了VECIN/VECOUT，矢量编程中还会使用到VECCALC，一般在定义临时变量时使用此位置。这些TPosition与物理内存的映射关系如下表。

**表1** TPosition与物理内存映射关系

|TPosition|物理内存|
|:--------|:-------------|
|GM|Global Memory|
|VECIN|Unified Buffer|
|VECOUT|Unified Buffer|
|VECCALC|Unified Buffer|

从编程的角度来讲，具体流程（如下文的伪代码）和流程图如下。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/exH3RuLFQ420G5s38-XVoA/zh-cn_image_0000002838485193.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=2983066395D78522FDF7557022DECC823B3370CE966F62F1645348C1050862CD)

```cpp
AscendC::TPipe pipe; // 创建全局的资源管理
AscendC::TQue<AscendC::QuePosition::VECIN, 1> queIn; // 创建CopyIn阶段的队列
AscendC::TQue<AscendC::QuePosition::VECOUT, 1> queOut; // 创建CopyOut阶段的队列
// Init阶段：
pipe.InitBuffer(queIn, 2, 1024); // 开启double buffer，将待处理的数据一分为二，实现流水并行
for-loop {
    // CopyIn阶段{
    auto tensor = queIn.AllocTensor<half>(); // 从Que上申请资源，长度1024字节
    AscendC::DataCopy(tensor, gm, len); // 搬运数据从GM到VECIN
    queIn.EnQue(tensor);
    // }
    // Compute阶段{
    auto tensor = queIn.DeQue<half>();
    auto tensorOut = queOut.AllocTensor<half>();
    AscendC::Abs(tensorOut, tensor, 1024);
    queIn.FreeTensor(tensor);
    queOut.EnQue(tensorOut);
    // }
    // CopyOut阶段{
    auto tensor = queOut.DeQue<half>();
    AscendC::DataCopy(gmOut, tensor, 1024);
    queOut.FreeTensor(tensor);
    // }
}
```

任务间数据传递使用到的内存、事件等资源统一由管理模块Pipe进行管理。如下所示的内存管理示意图，TPipe通过[InitBuffer](https://www.hiascend.com/document/detail/zh/CANNCommunityEdition/latest/API/ascendcopapi/docs/zh/api/SIMD-API/basic_api/resource_management/TPipe/InitBuffer.md)接口对外提供Queue内存初始化功能，开发者可以通过该接口为指定的Queue分配内存。

Queue队列内存初始化完成后，需要使用内存时，通过调用[AllocTensor](https://www.hiascend.com/document/detail/zh/CANNCommunityEdition/latest/API/ascendcopapi/docs/zh/api/SIMD-API/basic_api/resource_management/TQue/AllocTensor.md)来为LocalTensor分配内存，当创建的LocalTensor完成相关计算无需再使用时，再调用[FreeTensor](https://www.hiascend.com/document/detail/zh/CANNCommunityEdition/latest/API/ascendcopapi/docs/zh/api/SIMD-API/basic_api/resource_management/TQue/FreeTensor.md)来回收LocalTensor的内存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/3xOhBJqdSzq2r-JCD3mk2w/zh-cn_image_0000002810365266.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=13373FF73A28158566B4581DB964C25C42BA11A57EFC51D5C64EDD66856F11F7)

编程过程中使用到的临时变量内存同样通过Pipe进行管理。临时变量可以使用TBuf数据结构来申请指定TPosition上的存储空间。使用TBuf申请的内存空间只能参与计算，无法执行Queue队列的入队出队操作。具体的接口使用说明请参考[TBuf](https://www.hiascend.com/document/detail/zh/CANNCommunityEdition/latest/API/ascendcopapi/docs/zh/api/SIMD-API/basic_api/resource_management/TBuf/TBuf_intro.md)。

按照上述编程范式进行编程即可实现单核上数据的并行处理。需要处理的数据被切分成n片，每个并行任务（Stage1、2、3）需要依次完成n个数据切片的处理。Stage间的箭头表达数据间的依赖关系，比如Stage1(CopyIn)处理完第一个数据分片之后，Stage2(Compute)才能对该分片进行处理。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/yd0HBc1aSnygGzY8Kuc__Q/zh-cn_image_0000002838525165.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=3113265CE0213F9356DD7AEEAC0EEF537B6E844A0638CF364510ED548B5CA016)

上图中的流水任务运行起来的示意图如下，Progress1、2、3代表处理的数据分片，从运行图中可以看出，对于同一片数据，Stage1、Stage2、Stage3之间的处理具有依赖关系，需要串行处理。不同的数据切片，同一时间点，可以有多个任务在并行处理，由此达到任务并行、提升性能的目的。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/KoqpyH4cS9iHbO0zBJz7dA/zh-cn_image_0000002810525262.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=0ED13724DF1D5F01792B2F6A70F584DDADC1FD1CCC0CEB7C9C48E372D962C040)

## Cube编程范式

Cube计算的典型数据流图如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/RfVvgoCqRV-b4kczBHLZXA/zh-cn_image_0000002838485195.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=592605174D3E87CAF7C5CA6E104D5B84226BEFE52B8146A3A580E6746AFA1E83)

和矢量编程范式一样，同样也使用逻辑位置(TPosition)来表达数据流，Cube编程范式中主要使用的逻辑位置定义如下。

* 搬入数据的存放位置：A1，用于存放整块A矩阵，可类比CPU多级缓存中的二级缓存。

* 搬入数据的存放位置：B1，用于存放整块B矩阵，可类比CPU多级缓存中的二级缓存。

* 搬入数据的存放位置：A2，用于存放切分后的小块A矩阵，可类比CPU多级缓存中的一级缓存。

* 搬入数据的存放位置：B2，用于存放切分后的小块B矩阵，可类比CPU多级缓存中的一级缓存。

* 结果数据的存放位置：CO1，用于存放小块结果C矩阵，可理解为Cube Out。

* 结果数据的存放位置：CO2，用于存放整块结果C矩阵，可理解为Cube Out。

* 搬入数据的存放位置：VECIN，用于矢量计算，实际业务在数据搬入Vector计算单元时使用此位置。

* 搬入数据的存放位置：VECCALC，用于矢量计算，实际业务一般在计算需要临时变量时使用此位置。

* 搬出数据的存放位置：VECOUT，用于矢量计算，实际业务在将Vector计算单元结果搬出时使用此位置。

上述TPosition与物理内存的映射关系如下。

**表2** TPosition与物理内存映射关系

|TPosition|物理内存|
|:--------|:---------------------------------|
|GM|Global Memory|
|VECIN|Unified Buffer|
|VECCALC|Unified Buffer|
|VECOUT|Unified Buffer|
|A1|L1 Buffer|
|A2|L0A Buffer，Kirin9050系列产品为L1 Buffer|
|B1|L1 Buffer|
|B2|L0B Buffer|
|C1|L1 Buffer|
|C2|BT Buffer|
|CO1|L0C Buffer，Kirin9050系列产品为L1 Buffer|
|CO2|Global Memory|

Cube计算流程同样也可以理解为CopyIn、Compute、CopyOut这几个阶段，因为流程相对复杂，Matmul高阶API提供对此的高阶封装，编程范式如下。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/8J7dqSdzTgGdWzwe9b8MVA/zh-cn_image_0000002810365268.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=47D4EBD7C9CDEA1D47DCA87F4B149E8F6DD303DCC6E7BE47AFF445BB62B8144B)

图中线条表示数据流向

具体流程可参考如下示例：

```cpp
// 创建Matmul对象 创建对象时需要传入A、B、C、Bias的参数类型信息， 类型信息通过MatmulType来定义，包括：内存逻辑位置、数据格式、数据类型。
typedef MatmulType<TPosition::GM, CubeFormat::ND, half> aType;
typedef MatmulType<TPosition::GM, CubeFormat::ND, half> bType;
typedef MatmulType<TPosition::GM, CubeFormat::ND, float> cType;
typedef MatmulType<TPosition::GM, CubeFormat::ND, float> biasType;
Matmul<aType, bType, cType, biasType> mm;
 
REGIST_MATMUL_OBJ(&pipe, GetSysWorkSpacePtr(), mm, &tiling); // 初始化
// CopyIn阶段：完成从GM到LocalMemory的搬运
mm.SetTensorA(gm_a); // 设置左矩阵A
mm.SetTensorB(gm_b); // 设置右矩阵B
mm.SetBias(gm_bias); // 设置Bias
// Compute阶段：完成矩阵乘计算
while (mm.Iterate()) {
    // CopyOut阶段：完成从LocalMemory到GM的搬运
    mm.GetTensorC(gm_c);
}
// 结束矩阵乘操作
mm.End();
```

## 融合算子编程范式

支持Vector与Cube混合计算的算子称之为融合算子。AscendC提供**融合算子的编程范式**，方便开发者基于该范式表达融合算子的数据流，快速实现自己的融合算子。

**融合算子数据流**指融合算子的输入输出在各存储位置间的流向。以一个典型的Cube和Vector融合算子为例，逻辑位置间的数据流向如下图所示（为了简化描述，没有列出bias）：

* Cube的输出可以作为Vector的输入：CO2->VECIN

* Vector的输出可以作为Cube的输入：VECOUT->A1->A2、VECOUT->B1->B2

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/Mhh0oV2_SCS9dBqiBbwl3g/zh-cn_image_0000002838525167.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=42EAC7DC90F19D5B61AEEFCADFE0EDC90C94CED6D75365DC9CECD80BA7903A5F)

基于Matmul高阶API的融合算子编程范式，对上述数据流简化表达如下。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/80mrzXP-TGq1Y25LPGgDHA/zh-cn_image_0000002810525264.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FF1ACA695926AB1C0D5D6F0E6CB6C74296FE01F1F7244EDC745627A15C1FE67)

1. 初始化一个MatMul对象，将输入数据从Global Memory搬运到Cube核上。

2. 进行MatMul内部的计算。

3. 将MatMul的计算结果搬运到Vector核上。

4. 进行Vector矢量计算。

5. 将输出结果搬运到Global Memory上。

整个过程的示例代码如下（伪代码）：

```cpp
template<typename aType, typename bType, typename cType, typename biasType> 
__aicore__ inline void MatmulLeakyKernel<aType, bType, cType, biasType>::Process()
{
    // 步骤1：初始化一个MatMul对象，将输入数据从Global Memory搬运到Cube核上。
    REGIST_MATMUL_OBJ(&pipe, GetSysWorkSpacePtr(), matmulObj);
    matmulObj.Init(&tiling);
    matmulObj.SetTensorA(aGlobal);
    matmulObj.SetTensorB(bGlobal);
    matmulObj.SetBias(biasGlobal);
     
    while (matmulObj.template Iterate<true>()) { // 步骤2：进行MatMul内部的计算。
        // 步骤3：将MatMul的计算结果搬运到Vector核上。
        reluOutLocal = reluOutQueue_.AllocTensor<cType>();
        matmulObj.template GetTensorC<true>(reluOutLocal, false, true);
       // 步骤4：进行Vector矢量计算。
        AscendC::LeakyRelu(reluOutLocal, reluOutLocal, (cType)alpha, tiling.baseM * tiling.baseN);
        reluOutQueue_.EnQue(reluOutLocal);
        // 步骤5：将输出结果搬运到Global Memory上
        reluOutQueue_.DeQue<cType>();
        // ...
        AscendC::DataCopy(cGlobal[startOffset], reluOutLocal, copyParam);
        reluOutQueue_.FreeTensor(reluOutLocal);
    }
    matmulObj.End();
}
```

## 编程模型背后的奥秘

由上文可知，AscendC的并行编程范式核心要素是：任务并行计算、队列管理通信和同步、自定义任务资源调度。本节介绍编程模型的实现原理，作为扩展阅读，便于开发者更好的理解编程模型的设计思路和优势，对于后续的深度开发也会有所帮助。

每个并行任务Stage的编程范式如下。

1. 获取Local Memory的内存，调用[AllocTensor](https://www.hiascend.com/document/detail/zh/CANNCommunityEdition/latest/API/ascendcopapi/docs/zh/api/SIMD-API/basic_api/resource_management/TQue/AllocTensor.md)申请内存，或者从上游队列[DeQue](https://www.hiascend.com/document/detail/zh/CANNCommunityEdition/latest/API/ascendcopapi/docs/zh/api/SIMD-API/basic_api/resource_management/TQue/DeQue.md)一块内存数据。

2. 完成计算或者数据搬运。

3. 把上一步处理好的数据调用[EnQue](https://www.hiascend.com/document/detail/zh/CANNCommunityEdition/latest/API/ascendcopapi/docs/zh/api/SIMD-API/basic_api/resource_management/TQue/EnQue.md)入队。

4. 调用[FreeTensor](https://www.hiascend.com/document/detail/zh/CANNCommunityEdition/latest/API/ascendcopapi/docs/zh/api/SIMD-API/basic_api/resource_management/TQue/FreeTensor.md)释放不再需要的内存。

以最简单的矢量编程范式为例，在调用上述接口时，实际上会给各执行单元下发一些指令，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/sqXduU1bRoKwXkVe4sapdA/zh-cn_image_0000002838485197.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=D27ABFD857DBDD0903F0C6105AD371CC26835F2BD862DCCD116EE2EF58945FB7)

### EnQue/DeQue处理流程

1. 标量执行单元读取算子指令序列。

2. 把这些指令发射到对应的执行单元的指令队列。

3. 各个执行单元并行执行这些指令序列。

4. EnQue/DeQue解决对内存的写后读问题。

   * EnQue调用会发射同步指令set，发送信号激活wait。
   * DeQue调用会发射同步指令wait，等待数据写入完成。
   * wait需要等到set信号才能执行否则阻塞。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/TJKUMIvqQ_2IGhVv0LB8jQ/zh-cn_image_0000002810365270.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=F008664AA3AE897EF1F66A43FD32583CDA9F736D51597307F5E7A4EF6434269E)

由此可以看出，EnQue/DeQue主要解决了存在数据依赖时，并行执行单元的写后读同步控制问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/KiGuhR0HQhmkG4-r2_GHKg/zh-cn_image_0000002838525169.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F4311C54322C362CD92CCB61F7F3FC8214FB7BDA334FB27C093604251FC750B)

### AllocTensor/FreeTensor处理流程

1. 标量执行单元读取算子指令序列。

2. 把这些指令发射到对应的执行单元的指令队列。

3. 各个执行单元并行执行这些指令序列。

4. AllocTensor/FreeTensor，解决对内存的读后写问题。

   * AllocTensor调用会发射同步指令wait等待内存被读完成。
   * FreeTensor调用会发射同步指令set，通知内存释放，可以重复写。
   * wait需要等到set信号才能执行否则阻塞。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/GswCI69STWa3ZwhFXkSIwQ/zh-cn_image_0000002810525266.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AACD0E08C47E2100861B20B5F93A8CE817503DA8803FBBB6F0C5C738168FFC0)

由此可以看出，AllocTensor/FreeTensor主要解决了存在数据依赖时，并行执行单元的读后写同步控制问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/xaC-a5HdQNOgPohyl7LFjQ/zh-cn_image_0000002838485199.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=42621DDA632270914F101633CD91918140348782375EC7D3D210542F50FE4738)

通过上文的详细说明，可以看出异步并行程序需要考虑复杂的同步控制，而AscendC编程模型将这些流程进行了封装，同时对外接口通过EnQue/DeQue/AllocTensor/FreeTensor这种开发者熟悉的资源控制方式来体现，同时达到了简化编程和易于理解的目的。

