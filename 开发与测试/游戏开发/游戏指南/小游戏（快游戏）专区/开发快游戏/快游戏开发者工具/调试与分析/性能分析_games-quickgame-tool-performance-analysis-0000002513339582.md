# 性能分析

快游戏开发者工具内提供了可用于JavaScript性能分析的工具，并提供了Chart、Heavy (Bottom Up)和Tree (Top Down)三种模式，帮助您在调试时全面地分析快游戏的JavaScript性能问题，并进行针对性优化。

## JS-CPU-Profiler

快游戏开发者工具中的DEVTOOL调试器内提供了性能分析工具JS-CPU-Profiler。您可以在DEVTOOL内点击"右上角三个点的按钮 > More tools > JavaScript Profiler"，打开性能分析面板。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/3lxMbldCQH-36oH7_7ERjA/zh-cn_image_0000002513179664.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDD8A5124600F6924D9CFAE399C93AC375E2BFA862BF4B72E5EC75A5271AC35F)

## 性能分析步骤

1. 确保手机已成功连接后，点击"开始运行"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/N09BepJZQq2a4SYU1E88EQ/zh-cn_image_0000002513339592.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=373E3CBD5292F3DC8CF882065A56E9E8F33237D5C34C3593D45F41514640A3AC)

2. 游戏运行后，您可以在JavaScript Profiler面板内点击"Start"开始抓取profiler数据。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/ML35AAY_TLegZCwmUTn1pw/zh-cn_image_0000002544939565.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D8DD068243C5F8E043C6389653137E81FE6691D7177744BA513C17223C48A83)

3. 运行一段时间后点击"Stop"停止抓取，您可以在JavaScript Profiler面板内看到CPU的使用情况，如下图所示。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/_iFASArfR8CsyNETvs1veg/zh-cn_image_0000002544859559.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF21947EE252405DE185746E6D7AC2E0C7851F5C9CA8806CE82ED79613F51153)

4. 点击左上角的下拉菜单，您可以选择您所希望查看数据的模式：
   * Chart：显示按时间顺序排列的火焰图。
   * Heavy (Bottom Up)：按照函数对性能的影响排列，同时可以检查函数的调用路径。
   * Tree (Top Down)：显示调用结构的总体状况，从调用堆栈的顶端开始。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/8dDLZ90dQTeFMFpY3wcSLg/zh-cn_image_0000002513179666.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=4050411A808B07CDCB1E9B5DD7AD3A3F143EAA00FC1D6DC5500115089C43A9D4)
5. 您可以结合三种模式按照以下步骤对快游戏的JavaScript性能问题进行全面的分析，并进行针对性优化。
   1. 查看Heavy (Bottom Up)模式获取优化目标。
   2. 查看Tree (Top Down)模式，分析调用链关系，判断是否可以优化调用层级。
   3. 查看Chart模式，判断函数的时间分布情况。

