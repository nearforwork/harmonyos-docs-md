# AscendC算子工程开发概述

工程化算子开发是指基于**自定义算子工程**完成算子实现、编译部署、单算子调用代码自动生成等一系列流程。

该开发流程是标准的开发流程，建议开发者按照该流程进行算子开发。该方式下，算子开发的代码会更规范、统一、易于维护；同时该方式考虑了单算子API调用、算子入图、AI框架调用等功能的集成，使得开发者易于借助DDK框架实现上述功能。

工程化算子开发流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/JVXsSZpwR5WQ2FUer5hWQg/zh-cn_image_0000002801308482.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=84A1A492CB6C0C4E8E6E58D35DA11285EEF2C81A7B339A0B2943CE298D242F6A)

1. 环境准备。

   1. CANN软件包安装请参考[环境准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cannkit-environment-preparation)。
   2. [创建算子工程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cannkit-creating-an-operator-project)。基于鸿蒙CANN社区recipe仓的工程模板创建算子开发工程。
2. 算子实现。

   * [算子原型定义实现](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cannkit-operator-prototype-definition)。通过原型定义来描述算子输入输出、属性等信息以及算子在AI处理器上相关实现信息，并关联tiling实现等函数。
   * Kernel侧算子实现和Host侧Tiling实现请参考[算子实现](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cannkit-operator-implementation-overview)；工程化算子开发，支持开发者调用Tiling API基于DDK提供的编程框架进行tiling开发，kernel侧也提供对应的接口方便开发者获取tiling参数，具体内容请参考[Kernel侧算子实现](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cannkit-operator-implementation-on-the)和[Host侧Tiling实现](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cannkit-tiling-implementation-on-the-host)，由此而带来的额外约束也在上述章节说明。
3. [编译部署](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cannkit-operator-project-compilation)。通过工程编译脚本完成算子的编译部署。

4. 算子调用。调用单算子API接口，基于C语言的API执行算子。

