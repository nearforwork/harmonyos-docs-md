# 一键编译打包所有product

## 问题现象

当项目包含多个product时，如何实现一键批量编译打包？目前只能逐个product进行编译打包，效率较低。

## 背景知识

[hvigorw](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-commandline#section16300629103)作为Hvigor的wrapper包装工具，支持自动安装Hvigor构建工具和相关插件依赖，以及执行Hvigor构建命令。

编译构建参数详情见[编译构建](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-commandline#section9580122622012)。

## 解决方案

通过hvigorw命令实现一键编译打包所有product。对应的命令行如下（这里的default、default1、default2替换为对应的product，如有更多product，可按相同格式追加命令）：

```screen
hvigorw -p product=default -p buildMode=release assembleApp; hvigorw -p product=default1 -p buildMode=release assembleApp; hvigorw -p product=default2 -p buildMode=release assembleApp;
```

DevEco Studio配置的详细步骤如下：

1. 编辑配置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/CuIF396iQwqW8tDiElVtYA/zh-cn_image_0000002658928501.png?HW-CC-KV=V1&HW-CC-Date=20261216T093752Z&HW-CC-Expire=31536000000&HW-CC-Sign=80CFDFAB005521E12F70F6388B5032F21F0A97E3067ECE3C7ACD0D6B00395FB7 "点击放大")

2. 点击加号创建Shell Script。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/KbtnmugPSmajyHiA49B5ew/zh-cn_image_0000002628409282.png?HW-CC-KV=V1&HW-CC-Date=20261216T093752Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B28181EEC402380F21535F24BA22CC55F9AB93F916C59DA6186153AD707F25E "点击放大")

3. 选择Script text，将命令写入，多个命令用分号隔开。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/5J_5ARE8SBGI1hpmcvXJeA/zh-cn_image_0000002658808553.png?HW-CC-KV=V1&HW-CC-Date=20261216T093752Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA19ACEA65070377DB1D3936FC0BB6E398CB171D506DD5195096B5B7C3D3CE7F "点击放大")

4. 切换创建的脚本，执行。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/KGx4HKV-QKC5RYhw2f5fMg/zh-cn_image_0000002628569178.png?HW-CC-KV=V1&HW-CC-Date=20261216T093752Z&HW-CC-Expire=31536000000&HW-CC-Sign=529D316A07D4C6453823264E913715314273E79DB2649E450EC43461786E8A4D "点击放大")

