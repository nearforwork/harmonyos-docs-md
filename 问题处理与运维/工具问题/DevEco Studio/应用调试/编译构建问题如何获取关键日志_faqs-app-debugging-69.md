# 编译构建问题如何获取关键日志

## 问题现象

在日常开发过程中，会经常使用IDE开发运行项目，也会碰到很多与IDE编译构建相关的问题和报错，那么如何收集信息来定位问题原因？

## 背景知识

* [hvigor-config.json5文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-set-options)主要包含以下内容：
  * 指定当前工程的开发态构建工具版本号、构建任务和脚本的依赖版本等。
  * 指定构建工具的相关能力，包括日志级别、执行策略等。
  * 指定构建的运行时node的相关配置参数，以及其他传递给构建脚本的额外参数等。
* [守护进程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-daemon)是作为后台进程运行而不是在交互式用户的直接控制下运行的计算机程序。Hvigor守护进程是一个持续存在的后台进程，可以减少运行构建所需的时间。
* [Build Analyzer](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-build-analyzer)是一款用于分析和优化项目构建过程的工具，它可以帮助开发者可视化地分析和排查构建过程中的性能和内存问题。

## 解决方案

**Build窗口中编译报错** ：

1. 首先获取IDE版本、SDK版本（编译工具链版本，与hvigor强相关）、hvigor版本，以及hvigor-config.json5配置信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/7AS4yUWSQiWBpAffWAJZxw/zh-cn_image_0000002628569314.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=A761880073D3B65AECF9E03890164D7573A12B298A48050955CD274A0F550767 "点击放大")

2. 将stacktrace设置为true，并重新编译，详见步骤3。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/nA1Wr7ISS-KYM9UAlU8qwg/zh-cn_image_0000002658928629.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=4776207869D19156EE82BCF553C9B9804FC2B652B74FE2F2D8F2F6602200FFCB "点击放大")

3. 再次编译，给出Build窗口的编译报错信息（含堆栈）。需要完整的包含报错堆栈上下文的完整构建日志（最好是构建报错完整txt文本）。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/k3Qp-UXoTtCZT2xoAxHkQQ/zh-cn_image_0000002628409408.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAFD35EA461B176B897153D7A9B2B5B6CD722FB87D36021B635229E223C645A1 "点击放大")

**daemon类问题** ：

1. 获取hvigor版本，需要hvigor-config.json5截图。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/fDveDiG-Q1O81oAsI4JkdA/zh-cn_image_0000002658808677.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=43BB3F63F8A73E996660CC9B1795D2F5EF7E84C65C788AED44473048CEEE5444 "点击放大")

2. 在Build窗口获取daemon日志。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/iT70I3IZRLOKIMB9qws2Jw/zh-cn_image_0000002628569316.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=0569595BD669F45FA7518EED6BBA1278ADC0F63E9EC253CD54F59671D70AB7A6 "点击放大")

   如果出现上图报错给出了daemon具体地方，获取该daemon日志即可，如果没出现需要复现问题并重新获取daemon日志。如下获取路径为：C:\Users\xxxxx\.hvigor\daemon\log\5.19.0。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/bOFRlkxjTZSb3LBJ9F_Iag/zh-cn_image_0000002658928631.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DFF5D691EA27651BC676B5F57A0C4192A2AAC71653E8C474ECE17BFAE888EE3 "点击放大")
3. 获取idea.log的日志。点击IDE上方选项：Help->Show Log in Explorer。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/3WrtA5VtTh6mVf4qT0UhNw/zh-cn_image_0000002628409410.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=69CBE338744C931BFE78C8076A30268C2C91F7A088558FFE782A5D723F12D48E "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/XBWdb3M-TD6qLhjcMcqq4Q/zh-cn_image_0000002658808679.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6B524E1BA2069FE71CCD98B962B4BB9950689680F5C86EFEAC3AFD39F33359C "点击放大")

**构建耗时问题** ：

1. 获取IDE和hvigor版本。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/nCMTCAINQpGsMpI2KhRgbw/zh-cn_image_0000002628569318.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=54917C31B79321FF843A5A9FBE18BEEC0AC31121E786912E7E86A9CA52C854F8 "点击放大")

2. 勾选高级模式，并重新构建工程获取新的分析日志。在Settings中搜索Hvigor，勾选Use build analysis mode，选择verbose（旧版本）/advanced（新版本）。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/xen2eUULRR22M30P3vlW6Q/zh-cn_image_0000002658928633.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB09F3423003ECFCC9B1699D7138997B55F1BD3A33F6BE4F7E5A244DA40BAE6A "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/e3YmIcp1SUC_TUTo2L4P_A/zh-cn_image_0000002628409412.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F351B0914122FCB7C2A7E45CB8B70E32BB826967312E052F6A1D3D36ED568EA "点击放大")
3. 找到耗时久的任务。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/BLjhJVTOTGS3iAO2sOaZRA/zh-cn_image_0000002658808681.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D3D2234DD9501717FD6FD3FDC06A3DE7D83186909C01861553442C06DD61FAD "点击放大")

4. 一直展开，找到耗时最久的几个小任务。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/biU7tx-aTWKGDB0TpDcP6g/zh-cn_image_0000002628569320.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=77BE82E53E0F9DBB23637E858EF7C9572AF687E767072937EACBD26EAED1997F "点击放大")

5. 最后获取report.json（最好找到此次编译的report.json），点击右上角导出按钮，导出report。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/x6StFFM7QDaL1vUOtmwS2Q/zh-cn_image_0000002658928637.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=73CCC2E5E8367E07D6D5DA260FEA4E1A772AC5E99F77E3EF3B55E2B926719453 "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/VXcbmZHLQiOOGWVfxyJrGA/zh-cn_image_0000002628409414.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=E25DCF834A047CB096FAE8F0F7CC43011D29F3DA892FB91D98F454CC87A5189E "点击放大")

## 常见FAQ

Q：IDE编译项目报错构建信息较多，如何快速定位报错信息？

A：在IDE的Build中搜索"hvigor ERROR"可快速定位到hvigor构建的相关报错信息。

Q：IDE编译的错误信息在build Output输出窗口中会淹没在warning信息，如何快速过滤出来？

A：Build Output下的左边第二个open Build Analyzer下的Tasks，可以点击Error看到具体的报错。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/D6dWsN1WSxmhBNkLOJfLBA/zh-cn_image_0000002658808683.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=1628479668EE75E045E5F9AD70854B57766F2607E77A60E965A30A953909BD34 "点击放大")

## 总结

大部分问题可以通过分析日志发现问题根因，还有部分问题需要结合运行场景和条件进行分析，在收集日志时还需要注意：

* 日志时效性：设备重启后部分日志可能丢失，建议发现问题后立即导出分析。
* 混淆工程：Release包崩溃需通过IDE反混淆工具还原符号表，确保可关联源码。

