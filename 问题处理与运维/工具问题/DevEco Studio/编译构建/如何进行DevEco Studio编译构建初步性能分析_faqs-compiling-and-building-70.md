# 如何进行DevEco Studio编译构建初步性能分析

Build Analyzer工具显示编译构建的重要信息，帮助开发者分析和排查性能问题。

构建完成后，通过以下方式打开Build Analyzer窗口：

* 在底部的工具栏区域，单击Build Analyzer窗口进行查看。
* 在左侧边栏单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/Xd10NvTdTDav9RAwxY-h_A/zh-cn_image_0000002624638434.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD4F1565266DDAFA6030341D77A3B2C525503398AC9E8BD114DCF9F22292BD9F)，打开Build Analyzer窗口。
* 完成构建后首次打开Build Analyzer时，窗口显示构建分析概览，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/Z5X318GaQcGm6pJq7Tc-Ig/zh-cn_image_0000002654837845.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B2AEE206585C2C92903DD2C8DB11B5F710CE060296157126AA351CE925ABA72 "点击放大")

如需查看构建任务时间图谱，从下拉菜单中点击Tasks，默认进入时间图谱界面。该界面分块显示构建历史记录、构建任务时长图谱、构建日志及日志详情信息，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/3WbCJyy8Tlqt-lJvcdnHTA/zh-cn_image_0000002624478534.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D59308D2915CDE14388378F95428EC8258D541EE001E5C76E99CF79D7578531 "点击放大")

事件信息：

|--------------------|--------------------|-------------------|
|事件|子事件|业务|
|CompileResource|  |资源编译|
|PackageHap|  |打包工具|
|SignHap|  |签名工具|
|BuildNativeWithCmake|  |cpp编译工具链|
|CompileArkTS|watchChangedFiles|ArkUI|
|CompileArkTS|invalidCachePlugin|编译构建|
|CompileArkTS|oh-resolve|编译构建|
|CompileArkTS|moduleInfoMetaPlugin|编译构建|
|CompileArkTS|commonjs|编译构建|
|CompileArkTS|语言和类型编译器|ArkUI 语言和类型编译器|
|CompileArkTS|ArkUI|ArkUI|
|CompileArkTS|buildInstrument|测试框架|
|CompileArkTS|模块化，es2abc|模块化，es2abc 语言和类型编译器|
|CompileArkTS|编译构建|编译构建|
|CompileArkTS|编译构建|编译构建|
|CompileArkTS|ignorePlugin：编译构建工具|编译构建|
|CompileArkTS|api范式|api范式|
|  |commonPlugin：编译构建工具|编译构建|

参考链接：

[分析构建性能](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-build-analyzer)

