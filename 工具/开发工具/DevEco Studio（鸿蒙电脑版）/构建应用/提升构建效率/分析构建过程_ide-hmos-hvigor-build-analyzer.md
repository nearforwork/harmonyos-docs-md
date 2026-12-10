# 分析构建过程

构建分析器可以展示编译构建过程的重要信息，开发者能够通过构建分析器的可视化分析来排查构建过程中的性能和内存问题。

## 进入构建分析器

构建分析器会在每次构建应用时默认生成一份报告，并在构建分析器窗口进行展示。可以在构建完成后点击左侧边栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/0OwwlptYSySIy6yb7TtVhQ/zh-cn_image_0000002798591342.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5ABC4011360F6F7B704325667C588C332C3068EA81FF71D63505485BBE7A512)按钮打开构建分析器窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/m_Z_R6StRiqBOrfFjG1Lhw/zh-cn_image_0000002798751260.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=80E20CD5EA004E1700DF0BC1A40ADF76740DBB3408CAE9A8D7C84BB00F4EF73E)

## 查看构建历史记录

构建分析器左侧的**构建历史**窗口中按时间顺序显示构建历史记录。点击构建历史记录可以显示对应概览和可视化图谱界面。
> 说明
>
> 本工程的构建历史数据保存在.hvigor/report目录下，超过10条记录后，最早的历史数据将会被自动清理。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/NzBeGbF6TXaz7KiP16-i2Q/zh-cn_image_0000002827191183.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=5416CFB7C3B1A4789E09FE97A804E9F8BE860E1E5BC3F0F784EF1F1BB1E52C2C)

## 查看构建任务时间图谱

完成构建后首次打开构建分析器时，窗口会显示构建分析概览，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/o8vArIWEQKuY95zRzBJ6Ew/zh-cn_image_0000002827191189.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=369374BEBC8038CC088290A3904DAC0DB1B285B27B8FA08EDC35A4549C258D5B)

如需查看构建任务时间图谱，点击下拉菜单选中并点击**任务视图**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/KZXLw1NTRL2htG7P9i7tEQ/zh-cn_image_0000002798751266.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB53FD08EC48F8729714B115D8FF88892687DE575AD915BC3C6C8A90F0EC14D0)

默认进入时间图谱界面。该界面会分块显示构建历史记录、构建任务时长图谱、构建日志以及对应的日志详情信息，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/QRcnwGpFSH68tFDSuNKrpQ/zh-cn_image_0000002798591348.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=87EDE7A276C1B6DE0A521A15EEF9F3CFFD069C17A8407E6FC8451C1EBFEC49F2)

图谱中的构建任务展示按照各个任务总时长占比，以相对长度进行展示。可以对时间块进行缩小放大，查看具体的任务名称及耗时信息。

图谱中构建子任务默认是折叠的，可点击**构建时间线**的节点信息，展开查看子任务的构建时长图谱。

图谱与日志信息是联动的，可点击图谱中的任务信息，即可联动对应的日志以及日志详情；相同的，点击日志时，也可联动对应的上方图谱信息。
> 说明
>
> 构建分析器不会全部显示构建操作中的所有任务，而是重点显示决定构建总时长的任务。

图谱下方日志模块，展示每次构建的所有日志信息，并按日志级别（Info、Debug、Warn、Error）进行区分，并提供日志搜索功能。点击日志，可与上方图谱和右侧**详情**模块，进行联动显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/H7r5LUHsTIWWHaFH5aihWQ/zh-cn_image_0000002827031227.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1313CCA5D610B556DB6A6D393332C579273F68E02BB7E878890B20E92A08904)

## 查看构建任务占比图谱

如需查看决定着构建时长的任务的占比细分数据，请点击概览页面上的**本次构建通用视图**下方链接 ：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/-vQ58oSwTYyQ4yRr2DgBoQ/zh-cn_image_0000002827191193.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=5968E64AE434EC29FDB5DD2F6E42CAC2A48D59638698EF062196F5941BA2BD18)

也可以从下拉菜单中选择**任务视图**并确认您要的任务分组类别。任务以模块、业务类别、Target以及同一模块下的Target、同一模块下的业务类别和同一Target下的业务类别进行分组。图表中任务按照时间占比从大到小排列，点击子任务可详细了解其执行情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/Y-ky2lqmTJGO_5I2isCtug/zh-cn_image_0000002798751256.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FB69E7180B0D24199DB99A9685CFD48BA6EC953B4A153684A22BE79FE1B436E)
> 说明
>
> 1. 由于并行线程的存在，分类任务计算时间可能会比实际总时间长；
>
> 2. 饼图中Configuration代表未记录的任务占比。

## 查看构建过程内存消耗曲线图

如果要分析构建过程的内存消耗情况，需要先[设置构建分析模式为Advanced](#section207890565217)，启用内存监测，构建后会生成内存消耗曲线图。

点击概览页面上**本次构建通用视图** 下方的链接**构建过程内存使用** ，也可以从下拉菜单中选择**任务视图** 和**内存使用**分组，查看内存消耗曲线图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/tMvr6jmgT8GTrYkKqlTh2A/zh-cn_image_0000002827031235.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=935E4A236F10773B1D9228E0EF322691434C44F885BB9B87700F7E9EC4BAE90F)

## 设置构建分析模式

进入****文件 >**设置 > 扩展 >** **Hvigor** 下，查看**设置构建分析能力模式**选项：

* **None**：不记录该次构建数据，不进行分析。
* **Normal**：普通模式（默认选项），记录简单打点数据进行分析。
* **Advanced**：高级模式，记录详细打点数据进行分析。
* **Ultrafine**：超精细化模式，与Advanced模式相比，在ArkTS编译阶段记录更详细的打点数据，但开启后可能导致编译构建时间更长。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/IVIAP1KCQwu0u643dMVA1w/zh-cn_image_0000002798751254.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FCBCBCFF4C9E0AFAA0C798D5446E88461AF5DC6F44A3DFD08D1BD70B4D3C0B6)

## 生成构建可视化html文件

* 通过命令行方式生成构建可视化html文件。如生成HAP模块的构建可视化html文件，命令如下：

  ```bash
  hvigorw assembleHap --analyze=normal --config properties.hvigor.analyzeHtml=true
  ```

* 通过[hvigor-config.json5文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-set-options)中properties.hvigor.analyzeHtml字段生成构建可视化html文件：

  ```json5
  { 
    "properties": {
      "hvigor.analyzeHtml": true  // 生成构建可视化html文件
    }
  }
  ```

  再执行构建，例如执行以下命令：

  ```bash
  hvigorw assembleHap --analyze=normal
  ```

执行以上命令后，在工程的.hvigor/report目录下生成对应的html文件，该文件可直接在浏览器中打开。

