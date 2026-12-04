# AI框架算子适配概述

本章节内容介绍AI框架调用自定义算子的方法。如下图所示，PyTorch和TensorFlow仅支持图模式。

AI框架调用时，除了需要提供DDK框架调用时需要的代码实现文件，还需要对插件进行适配开发。下文仅展示通过ONNX框架进行算子适配，TensorFlow框架开发流程与ONNX框架开发流程一致。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/yVRerHvUQ6Sp-TQKCvlktA/zh-cn_image_0000002826513055.png?HW-CC-KV=V1&HW-CC-Date=20261130T072724Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA1EE86DE51F2979EA5653EDB3DA13F952E2C36C7A65393B101BBD4AC6929666)

