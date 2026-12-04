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

1. 编辑配置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/CuIF396iQwqW8tDiElVtYA/zh-cn_image_0000002658928501.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=733C72F1A4150C1A2398A180089DDCE61557F95F879EFEA034686534E590D88E "点击放大")

2. 点击加号创建Shell Script。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/KbtnmugPSmajyHiA49B5ew/zh-cn_image_0000002628409282.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=9096E34BC7AC27E8337976E5E2D29AEA57176A54F9D705F99642DB12E8867DB1 "点击放大")

3. 选择Script text，将命令写入，多个命令用分号隔开。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/5J_5ARE8SBGI1hpmcvXJeA/zh-cn_image_0000002658808553.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=25C9AE52FF980B3FB1A5B251D89C94D90109A7BD44FA3AB67F3F729D6E2B847B "点击放大")

4. 切换创建的脚本，执行。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/KGx4HKV-QKC5RYhw2f5fMg/zh-cn_image_0000002628569178.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B29D2B108F86A173B840E5C8BFE996DFF3C23CBE90DC0779E6128A9149C5077 "点击放大")

