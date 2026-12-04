# 超大字符串文件拆分解决资源引用卡顿问题

## 问题现象

开发者资源相关文件全部放在一个单独的har内，总共五种语言，每种大概七千左右的key、value键值对。在工程其他的module中，借助资源访问符访问字符串，IDE会卡顿加载出来耗时较长，基本点不动。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/KBznXTVST9-XyMr3469alA/zh-cn_image_0000002628567962.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=E998822249978B99A2C5DEB158C506D09B8E8C68C74E9B4B0C14D63810D84B30 "点击放大")

## 背景知识

字符串资源文件string.json，超过一定大小，会导致IDE加载键值对慢，匹配转圈，本地测试超28000行（2.56M左右）会复现卡顿，建议超大资源文件做拆分。

## 解决方案

如果存在字符串资源文件string.json超大的情况，可以考虑做文件拆分，具体操作如下：

1. 右键element，选择New，然后选择Element Resource File。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/J49O845ARly63iY2Mt2Keg/zh-cn_image_0000002658927285.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=3996115039509A36DEF4B2AC2ADA5365E845C0CE7A5CCFFBCF351B8BEC60B261 "点击放大")

2. File name写与string不一样的名称就可以了，比如string1，Root element选择string。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/-hIhEN1IS2marxI7N3yDMw/zh-cn_image_0000002658807329.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=16D4A864C8478E6B7F56F72D7F66A2611A091F9A810F34BEF5D23934D6EE3C55 "点击放大")

3. 在新建的string1.json文件中新增键值对（如test_string_new），其他地方使用时，只要大小符合规范IDE很快会加载出来。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/TrI5fEJJS7-Qc8OwOM2XzQ/zh-cn_image_0000002628408068.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9342C0B4634BAEC04D12C76BD30C932642BC79FD4D5B528657325C8A6C8615B "点击放大")

