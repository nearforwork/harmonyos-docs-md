# 代码索引（clangd）

在打开C/C++大工程时，代码索引耗时较长，且持续占用CPU和内存，开发者通常需要等待一段时间才能进入编码状态，影响开发效率。

从26.0.0版本开始，DevEco Studio支持切换C/C++代码索引模式，满足不同工程规模和开发需求。代码索引模式包括无索引（No index）、轻量化索引（Lightweight index）、全量索引（Full index），默认为全量索引。

* 无索引：无需依赖clangd后台索引，资源占用最小化，加载速度相对最快。该索引模式会影响代码跳转、代码引用查找、代码重命名和Safe Delete等功能。
* 轻量化索引：聚焦核心符号，构建精简索引，减少索引时长，索引效率较高。该索引模式会影响template<>相关场景下的代码跳转、代码引用查找、代码重命名和Safe Delete等功能。
* 全量索引：构建全局符号索引，索引时长较长和资源开销较高，实现精准高效的语言服务。

> 说明
>
> 该配置对当前工程持续生效。

点击菜单栏**File** **>** **Settings（macOS为DevEco Studio > Preferences/Settings）** **>** **Advanced Settings** **>** **Clangd**，进行索引模式切换。切换索引模式后，需要重启DevEco Studio。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/i1D2Pc1CRR6BsE2KYDN2uw/zh-cn_image_0000002793022866.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=621F4408C74136A2D35EC2ECB3BD2E27C2E5E8CB0580AD4B715F0A66605D60DA)

打开C/C++大工程时，DevEco Studio右下角会弹出提示，建议切换索引模式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/5GmZ2ugYQtKkcKJDx3z5HA/zh-cn_image_0000002821742805.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=654934C31E1922536FAAF006E4A94928E48D4D5AAAB4A68DF6BE2A659FBB7E70)

