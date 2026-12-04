# IDE编写C++代码时没有提示

## 问题现象

IDE编写C++代码没有自动补全提示，点击变量名也无法快速定位或者跳转，且IDE右下角服务点为红色。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/nTvT4X9kQc6waJB_W8ggog/zh-cn_image_0000002658924309.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=23B6D609FFC355DD365ACD42211743BF88D04450449A4B093B1BC3826D1FE6A0 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/LN6XFpmcRRuSyT3ftzRDFQ/zh-cn_image_0000002658804363.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C5BFA5CF8AED1387A8C4FB4BDA6FD78B8B89B64E3F68E1F9D149B66AF6E53D7 "点击放大")

## 背景知识

[DevEco Studio](https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/faqs-development-environment)是基于IntelliJ IDEA Community开源版本打造，面向HarmonyOS应用/元服务开发场景的一站式集成开发环境。提供AI辅助编程、编译构建、UI实时预览、代码调试、性能调优、模拟器等功能，帮助高效开发HarmonyOS应用及元服务。

## 问题定位

进入IDE安装目录例如："C:\Program Files\Huawei\DevEco Studio\tools\llvm\server\lsp\win"，点击clangd.exe文件，看下是否有报错vcruntime140.dll文件缺失。

## 分析结论

由于vcruntime140.dll文件缺失导致IDE服务无法正常拉起，编写代码没有提示也无法快速定位或者跳转。

## 修改建议

在网上下载vcruntime140.dll文件并放入："C:\Windows\System32"下，重新运行clangd.exe成功后，再重启IDE后问题解决。

