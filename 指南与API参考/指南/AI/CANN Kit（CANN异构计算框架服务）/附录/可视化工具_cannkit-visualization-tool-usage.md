# 可视化工具

## 概述

[Netron](https://github.com/lutzroeder/netron/tags)是一个神经网络模型可视化工具，支持许多主流AI框架模型的可视化。[Netron](https://github.com/lutzroeder/netron/tags) 5.1.6版本开始支持.om模型可视化。如下图所示，使用Netron工具加载.om模型后，可以展示模型的拓扑结构、图、节点的信息等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/Y2Wfej0fRbu8Q0R8n4q5-w/zh-cn_image_0000002829748359.png?HW-CC-KV=V1&HW-CC-Date=20261208T060747Z&HW-CC-Expire=31536000000&HW-CC-Sign=619DED64A0A19A1DE2F5EEDC8F0A6606230C89307E5929F20C42F0D4897063B6)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/5EgeLfFDTW2D07Gg_qpcEw/zh-cn_image_0000002801308502.png?HW-CC-KV=V1&HW-CC-Date=20261208T060747Z&HW-CC-Expire=31536000000&HW-CC-Sign=A44434623E46F2E951E9B3F61767C22160A97B8899EFAD40D664BBBD72E3FEAD)
3. 查看子图节点的NODE PROPERTIES、ATTRIBUTES、INPUTS和OUTPUTS等信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/Aym-MtmCSHuVcTpXy0R8Bw/zh-cn_image_0000002801148562.png?HW-CC-KV=V1&HW-CC-Date=20261208T060747Z&HW-CC-Expire=31536000000&HW-CC-Sign=A688CBA1617781BBFA278F708282AC49DC709F76DF1D16BEEB6603B80462F19D)
4. 点击左上角箭头，返回主图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/FDk7cOcpRVGiGYiSuDGjMw/zh-cn_image_0000002829708417.png?HW-CC-KV=V1&HW-CC-Date=20261208T060747Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C9A77A09060148A2617D5CDFD0B7F4178341A6FD69E6A35C1505759526123E3)

