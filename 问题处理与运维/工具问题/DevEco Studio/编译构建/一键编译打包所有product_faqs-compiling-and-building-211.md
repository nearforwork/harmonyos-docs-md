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

1. 编辑配置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/CuIF396iQwqW8tDiElVtYA/zh-cn_image_0000002658928501.png?HW-CC-KV=V1&HW-CC-Date=20261204T072906Z&HW-CC-Expire=31536000000&HW-CC-Sign=35DF22C7B6A23F01EF2DAB5B5F17976F4852356C18DB6E902722533619E6B043 "点击放大")

2. 点击加号创建Shell Script。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/KbtnmugPSmajyHiA49B5ew/zh-cn_image_0000002628409282.png?HW-CC-KV=V1&HW-CC-Date=20261204T072906Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FBE09E9F1BA2B4B119D7FFB1CF9E786C72FF3C1F1580A7842BFC3AB6A7729A9 "点击放大")

3. 选择Script text，将命令写入，多个命令用分号隔开。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/5J_5ARE8SBGI1hpmcvXJeA/zh-cn_image_0000002658808553.png?HW-CC-KV=V1&HW-CC-Date=20261204T072906Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8853923AF9938248DA95E82F65E952E287387543FCE5AFA77F8DE50D9B1B9FB "点击放大")

4. 切换创建的脚本，执行。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/KGx4HKV-QKC5RYhw2f5fMg/zh-cn_image_0000002628569178.png?HW-CC-KV=V1&HW-CC-Date=20261204T072906Z&HW-CC-Expire=31536000000&HW-CC-Sign=10B0655D4E0BCCCD42372D9C8446626F1D7B15B16C908594788B21DD0FA3ED6B "点击放大")

