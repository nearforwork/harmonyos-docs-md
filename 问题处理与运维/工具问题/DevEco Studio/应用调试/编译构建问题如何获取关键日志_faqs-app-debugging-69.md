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

1. 首先获取IDE版本、SDK版本（编译工具链版本，与hvigor强相关）、hvigor版本，以及hvigor-config.json5配置信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/7AS4yUWSQiWBpAffWAJZxw/zh-cn_image_0000002628569314.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=51B50CC258BA9F4047FA300334A1BDF88EEF8B62E31A4F4B8884DFCDDB365086 "点击放大")

2. 将stacktrace设置为true，并重新编译，详见步骤3。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/nA1Wr7ISS-KYM9UAlU8qwg/zh-cn_image_0000002658928629.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBEF1994BAFF658746C262FF64017A5483C943C5CBAF8CB07BE8B015F72E48E8 "点击放大")

3. 再次编译，给出Build窗口的编译报错信息（含堆栈）。需要完整的包含报错堆栈上下文的完整构建日志（最好是构建报错完整txt文本）。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/k3Qp-UXoTtCZT2xoAxHkQQ/zh-cn_image_0000002628409408.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=01A81450C2E891B61EBBA48BCA4614D4874AC837199158DBBA314D5021AD3019 "点击放大")

**daemon类问题** ：

1. 获取hvigor版本，需要hvigor-config.json5截图。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/fDveDiG-Q1O81oAsI4JkdA/zh-cn_image_0000002658808677.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E676A7FC0970C0B54F8CC54399ED5947117663728638A24F5DC1E87A414F45D "点击放大")

2. 在Build窗口获取daemon日志。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/iT70I3IZRLOKIMB9qws2Jw/zh-cn_image_0000002628569316.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B0F6235F41D662E9C564DDD3E840063CA79B607FE4A08ADB49FB8F889824B28 "点击放大")

   如果出现上图报错给出了daemon具体地方，获取该daemon日志即可，如果没出现需要复现问题并重新获取daemon日志。如下获取路径为：C:\Users\xxxxx\.hvigor\daemon\log\5.19.0。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/bOFRlkxjTZSb3LBJ9F_Iag/zh-cn_image_0000002658928631.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=44A295A84CBEBCEB0C57AED8C9E28D05DCC8800126341DC6807D1026EE880242 "点击放大")
3. 获取idea.log的日志。点击IDE上方选项：Help->Show Log in Explorer。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/3WrtA5VtTh6mVf4qT0UhNw/zh-cn_image_0000002628409410.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=B71A2742666BA1AA96583ADCE5262ED898D5181E4EECCD9662AFC2C7EFD70606 "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/XBWdb3M-TD6qLhjcMcqq4Q/zh-cn_image_0000002658808679.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0DD98F27CFE71620DE566A02B0F866031CA6CF9D14A76E8A1EC43B4B12C54FE "点击放大")

**构建耗时问题** ：

1. 获取IDE和hvigor版本。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/nCMTCAINQpGsMpI2KhRgbw/zh-cn_image_0000002628569318.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC64F3FC5C15BB17EA6DBAB49E86DACF639AC3D4980DB39335717AE7351FDDD0 "点击放大")

2. 勾选高级模式，并重新构建工程获取新的分析日志。在Settings中搜索Hvigor，勾选Use build analysis mode，选择verbose（旧版本）/advanced（新版本）。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/xen2eUULRR22M30P3vlW6Q/zh-cn_image_0000002658928633.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=9EFF13830206B106ECD4B4EB3F5FCE639711FA986084713E900894362366C6FA "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/e3YmIcp1SUC_TUTo2L4P_A/zh-cn_image_0000002628409412.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=7667B7BA7AA247F29999CE23DAA7505BD11622D2044D5007CBFFF20D40E334C9 "点击放大")
3. 找到耗时久的任务。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/BLjhJVTOTGS3iAO2sOaZRA/zh-cn_image_0000002658808681.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=A103B26B8F027593ADB78D86DC811D8318AD91928A1B3E549C80D25A97A875F2 "点击放大")

4. 一直展开，找到耗时最久的几个小任务。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/biU7tx-aTWKGDB0TpDcP6g/zh-cn_image_0000002628569320.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6C68468355A36FA628D4EE802351E060D8EB0FA6F58CFAC50F25C60246DB3EA "点击放大")

5. 最后获取report.json（最好找到此次编译的report.json），点击右上角导出按钮，导出report。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/x6StFFM7QDaL1vUOtmwS2Q/zh-cn_image_0000002658928637.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=67D80BEA8B6B8D75E1FBEC60914009C55401F1274A84C98A2F7D8A95BFC7C9FC "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/VXcbmZHLQiOOGWVfxyJrGA/zh-cn_image_0000002628409414.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=0015A3137D843FA65306C1B75234196C32B1A60F56414EB14E8B858E15256988 "点击放大")

## 常见FAQ

Q：IDE编译项目报错构建信息较多，如何快速定位报错信息？

A：在IDE的Build中搜索"hvigor ERROR"可快速定位到hvigor构建的相关报错信息。

Q：IDE编译的错误信息在build Output输出窗口中会淹没在warning信息，如何快速过滤出来？

A：Build Output下的左边第二个open Build Analyzer下的Tasks，可以点击Error看到具体的报错。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/D6dWsN1WSxmhBNkLOJfLBA/zh-cn_image_0000002658808683.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2A14C6751143419BFCA736B765417FD072E82FECB4090077347E3C4E19C5AB5 "点击放大")

## 总结

大部分问题可以通过分析日志发现问题根因，还有部分问题需要结合运行场景和条件进行分析，在收集日志时还需要注意：

* 日志时效性：设备重启后部分日志可能丢失，建议发现问题后立即导出分析。
* 混淆工程：Release包崩溃需通过IDE反混淆工具还原符号表，确保可关联源码。

