# 可视化工具

## 概述

[Netron](https://github.com/lutzroeder/netron/tags)是一个神经网络模型可视化工具，支持许多主流AI框架模型的可视化。[Netron](https://github.com/lutzroeder/netron/tags) 5.1.6版本开始支持.om模型可视化。如下图所示，使用Netron工具加载.om模型后，可以展示模型的拓扑结构、图、节点的信息等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/6SO7EAWES0eCdx4WyFdRUA/zh-cn_image_0000002826513071.png?HW-CC-KV=V1&HW-CC-Date=20261130T072724Z&HW-CC-Expire=31536000000&HW-CC-Sign=645D6FEC6501FA452DC65E0F5B84AFB7E31B259F06CA5015D19DACE16E9FDE05)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/T2mlQlv1QCe1QxRAf9U7lQ/zh-cn_image_0000002798153072.png?HW-CC-KV=V1&HW-CC-Date=20261130T072724Z&HW-CC-Expire=31536000000&HW-CC-Sign=409F101F8BC575FEACF502540CFA5AE2DB7AB843CDB62A6136714A8ACBDEA4CC)
3. 查看子图节点的NODE PROPERTIES、ATTRIBUTES、INPUTS和OUTPUTS等信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/7g0_R6W4QCqTOXNBDgfaaA/zh-cn_image_0000002797993144.png?HW-CC-KV=V1&HW-CC-Date=20261130T072724Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D112CCA7B77B6F8D9B76FD80098B4DAD94D6168556837DA3D7900E65F10A094)
4. 点击左上角箭头，返回主图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/A46aZUtrQYqXqLsSq223wA/zh-cn_image_0000002826633013.png?HW-CC-KV=V1&HW-CC-Date=20261130T072724Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3D7D3E493ECF67B3461A17424DA48A95B0AE70AF6E497513FF9D7470A84D80E)

