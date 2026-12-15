# 可视化工具

## 概述

[Netron](https://github.com/lutzroeder/netron/tags)是一个神经网络模型可视化工具，支持许多主流AI框架模型的可视化。[Netron](https://github.com/lutzroeder/netron/tags) 5.1.6版本开始支持.om模型可视化。如下图所示，使用Netron工具加载.om模型后，可以展示模型的拓扑结构、图、节点的信息等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/V-br-zMTRf2WyeXkXvsi7Q/zh-cn_image_0000002805986832.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA284C2CECE0835F2367D7C24366F18DD9876734B209F8066E7E17F208175497)

## 功能描述

* 支持加载.om模型。

* 支持展示拓扑结构和数据流shape。

* 支持查看模型的format、input和output等参数。

* 支持查看编译后模型的子图和算子设备信息。

* 支持查看节点的NODE PROPERTIES、ATTRIBUTES、INPUTS和OUTPUTS等信息。

* 支持保存可视化结果导出为图片。

## 使用可视化工具

### 安装工具

1. 下载最新的[Netron](https://github.com/lutzroeder/netron/tags)。

2. 安装Netron。

   * macOS: 下载.dmg文件或者执行brew cask install netron。
   * Linux: 下载.AppImage文件或者执行snap install netron。
   * Windows: 下载.exe文件或者执行winget install netron。
   * Python服务器：执行pip install netron安装Netron，然后通过netron [FILE]或netron.start('[FILE]')加载模型。
   * 浏览器：无需安装，直接打开网页端[Netron](https://netron.app/)可使用。
3. 安装完成后，将模型拖入窗口即可打开。

### 查看子图

对于编译后有子图的模型，可按照如下操作查看。

1. 将编译后的模型拖入[Netron](https://netron.app/)工具，即可打开。

2. 点击子图节点，在右侧查找"ATTRIBUTES->subgraph"，点击"subgraph"的属性值。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/wKIaI_9OT7Klokamb7Eo3A/zh-cn_image_0000002834466515.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=91F9C9C7A7418097F6A440B4DCC9CC2AD5A5CE48D279824F397F1C654F4C533C)
3. 查看子图节点的NODE PROPERTIES、ATTRIBUTES、INPUTS和OUTPUTS等信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/_L9cWPb1TwmE0QFyIME-WQ/zh-cn_image_0000002806146764.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=36FD8BD6AF344F9FD82E78C8509B6BFD0FC325E76ABCC9597987A821C608C7D5)
4. 点击左上角箭头，返回主图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/Zja3MQrTRaCQK3V_Tw06LA/zh-cn_image_0000002834386525.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBA5039FE7C9D0D3A58B2CC42BFF8628B87477691128A4075167DD2CE1373FCA)

