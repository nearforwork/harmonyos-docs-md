# AI框架算子适配概述

本章节内容介绍AI框架调用自定义算子的方法。如下图所示，PyTorch和TensorFlow仅支持图模式。

AI框架调用时，除了需要提供DDK框架调用时需要的代码实现文件，还需要对插件进行适配开发。下文仅展示通过ONNX框架进行算子适配，TensorFlow框架开发流程与ONNX框架开发流程一致。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/nndD7foyQXm8Qh9FOvnxbQ/zh-cn_image_0000002829748343.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A3F3244F0F2A28CE038576B7F0DA3B0EF2AA01909E5105BB983689EB1D2CE02)

