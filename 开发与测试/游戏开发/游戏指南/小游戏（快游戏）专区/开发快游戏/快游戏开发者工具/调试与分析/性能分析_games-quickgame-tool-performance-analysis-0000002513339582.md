# 性能分析

快游戏开发者工具内提供了可用于JavaScript性能分析的工具，并提供了Chart、Heavy (Bottom Up)和Tree (Top Down)三种模式，帮助您在调试时全面地分析快游戏的JavaScript性能问题，并进行针对性优化。

## JS-CPU-Profiler

快游戏开发者工具中的DEVTOOL调试器内提供了性能分析工具JS-CPU-Profiler。您可以在DEVTOOL内点击"右上角三个点的按钮 > More tools > JavaScript Profiler"，打开性能分析面板。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/3lxMbldCQH-36oH7_7ERjA/zh-cn_image_0000002513179664.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=4289FC5F444EC379B25CFF0714D2AC4EF38A549D8EEECBD941546D0AA71AB1F5)

## 性能分析步骤

1. 确保手机已成功连接后，点击"开始运行"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/N09BepJZQq2a4SYU1E88EQ/zh-cn_image_0000002513339592.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=017203D605FAE09046A134A670B0FB94B72DD9FFDEF408AF8FE59FBE8B58A7BD)

2. 游戏运行后，您可以在JavaScript Profiler面板内点击"Start"开始抓取profiler数据。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/ML35AAY_TLegZCwmUTn1pw/zh-cn_image_0000002544939565.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=72FCFE5C4100D2C97B5257E7ECFDD5A438FAB105846BE54DBD124486D92E139C)

3. 运行一段时间后点击"Stop"停止抓取，您可以在JavaScript Profiler面板内看到CPU的使用情况，如下图所示。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/_iFASArfR8CsyNETvs1veg/zh-cn_image_0000002544859559.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D00974CFDA96E4CA4F0BC0CDF0FB6EFBED6D30D4297BF535939DD5C50D8CA68)

4. 点击左上角的下拉菜单，您可以选择您所希望查看数据的模式：
   * Chart：显示按时间顺序排列的火焰图。
   * Heavy (Bottom Up)：按照函数对性能的影响排列，同时可以检查函数的调用路径。
   * Tree (Top Down)：显示调用结构的总体状况，从调用堆栈的顶端开始。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/8dDLZ90dQTeFMFpY3wcSLg/zh-cn_image_0000002513179666.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2AC842F7ED06C6AA38CD29B8F8A5012CE9EC43ACBD538E901D61A3D779BB5BB)
5. 您可以结合三种模式按照以下步骤对快游戏的JavaScript性能问题进行全面的分析，并进行针对性优化。
   1. 查看Heavy (Bottom Up)模式获取优化目标。
   2. 查看Tree (Top Down)模式，分析调用链关系，判断是否可以优化调用层级。
   3. 查看Chart模式，判断函数的时间分布情况。

