# 内存分析介绍

在设备连接完成后，可按照如下方法查看内存分析结果：

1. 构建应用前请参考模块级[build-profile.json5文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-build-profile)，增加strip字段并赋值为false（strip：是否移除当前模块.so文件中的符号表、调试信息，配置为false代表不移除）。采集函数栈解析符号需要附带符号表信息，无符号表信息可能采集不到函数名称，因此请录制模板前按照下图进行配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/5Vws-uuTSBiUMxZf5Ufs8g/zh-cn_image_0000002798751138.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0FD7CFCF50B27AC0C4883F4E5D9E9C8E0AA167990B8D22C7B7FB1CF021B1347)
2. 创建Allocation分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-deep-recording)，或在[会话区](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-profiler-session)点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/UqnR7o5-QVK3Tt2vvlvGpA/zh-cn_image_0000002798751136.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7122D93F46763500E98B72A464E209D66B11EE7322ED6E324DA08425A8B3556)图标，导入历史数据。在录制前单击录制按钮旁![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/eTfaTYRvSbq1fJ2W-2kntw/zh-cn_image_0000002798751128.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=89FCFD75549A67D8C7963697244813300015BB0C735A493126A27CADC4AEE822)按钮，点击**录制设置** 指定要录制的泳道。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/CLMHqQhsQ6iNSzbtdU0Dqg/zh-cn_image_0000002827191065.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0A665DB92184690C526C11176A97BE726CDBCE4D12005CB407FC65B5777A4D8 "单击放大")

   * **Memory泳道** ：显示当前进程的物理内存使用情况，其度量方式包含：

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/IPk9OlrmQfGnFfX3xgKFjQ/zh-cn_image_0000002798591214.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C4E1C4FCDA509BBB4497F21B4C266E36C255FF694CE661BF0498AE2E0CF5BB9)PSS：进程独占内存和按比例分配共享库占用内存之和。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/8nUEiS3uT5avXwRTT9vZyw/zh-cn_image_0000002827191061.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DC80B7667D9921336B30CEC7524ACACEF380C5D533EFF499F5CC1C91C9B93EE)RSS：进程独占内存和相关共享库占用内存之和。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/06zUA_eXSzG8VdYFp-NeuA/zh-cn_image_0000002827191059.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=F225E11474D2311380E425F2AE77D5BB19739A5ACB7E3363F5715E11505B54C3)USS：进程独占内存。

     默认只显示PSS的统计图，如需要查看USS或RSS，需要在Memory泳道的右上角点选相关数据类型。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/Br97wJzAQpy_VHLuJ44tjQ/zh-cn_image_0000002827191063.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6C12E5BB06885A56DB3D4F246DD0517F3DA86D6A7FD6B59245CC69403FA0538 "单击放大")

     展开Memory泳道，子泳道展示的是按照内存类型将进程PSS值拆分开的各个维度的内存信息，类型包含ArkTS Heap/Native Heap/GL/Graph/Guard/AnonPage Other/FilePage Other/Dev/Stack/.hap/.so/.ttf。默认展示其中的五个子泳道，如要显示其他子泳道，可以点击主泳道的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/z6elMVY8SAWk0sQSuZ3w8Q/zh-cn_image_0000002827031099.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=D607A2258165483F4B085850C3CE0C543D544D26F98F3BE235D89C04126FEA7F "单击放大")图标并勾选其他泳道来查看。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/ZqVg-dGVTY6mb85eRHvEjw/zh-cn_image_0000002798591210.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=713A224A4E056342C98409B977B72ABC4D5567568590DDA0A7079F94EB00FA96 "单击放大")

     |子泳道|说明|
     |:-------------|:----------------------------------------------------------------------|
     |ArkTS Heap|ArkTS堆的内存占用。|
     |Native Heap|Native层（主要是应用依赖的so库的C/C++代码）使用new/malloc分配的堆内存。|
     |GL|包括应用和RS，应用为纹理内存，RS为纹理和图形渲染内存。|
     |Graph|该进程按去重规则统计的dma内存占用，包括直接通过接口申请的dma buffer和通过allocator_host申请的dma buffer。|
     |Guard|保护段所占内存。|
     |AnonPage Other|其他所有匿名页所占内存（非heap、anon:native_heap、anon:ArkTS heap开头的匿名页）。|
     |FilePage Other|其它映射到文件页但不能被归类到.so/.db/.ttf类型的内存占用。|
     |Dev|进程加载的以/dev开头的文件所占内存。|
     |Stack|栈内存。|
     |.hap|进程加载的.hap文件所占内存。|
     |.so|进程加载的.so动态库所占内存。|
     |.ttf|进程加载的.ttf字体文件所占内存。|

   * **Native Allocation泳道** ：显示具体的Native内存分配情况，包括静态统计数据、分配栈、每层函数栈消耗的Native内存等信息。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。

     点击录制按钮旁![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/JQVhd7uWSfSsL2ocky_Rmw/zh-cn_image_0000002798751134.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B64BDBAB88405DC6E3467F3537AE378EF13B8223BEF7516BF03835C77AB7758)按钮，选择**录制设置**，可以设置是否为统计模式、统计间隔、最小跟踪内存、回栈深度、回栈模式。

     |**设置项名称**|**说明**|
     |:--------|:---------------------------------------------------------------------------------------------------------------------------------------------------------|
     |统计模式|该项配置代表是否开启统计模式采集数据，默认开启。开启后，数据会每隔Sampling Interval中设置的时间从设备端汇总并返回。当前版本尚不支持关闭。|
     |采样间隔(秒)|统计时间间隔。 仅在统计模式下需要设置， 可设置范围为1s~3600s，默认为10s。|
     |过滤大小(字节)|最小跟踪内存。 该参数表示最小抓取的内存大小。 可配置范围为0-65535Bytes, 默认为1024Bytes。|
     |回栈深度|Native回栈深度。 可配置范围为5-100， 默认10层。|
     |回栈模式|内存分配栈回栈模式。当前提供FP和DWARF两种回栈模式。FP回栈是通过帧指针（FP寄存器）链接栈帧，直接遍历调用链。DWARF回栈是基于编译器生成的DWARF调试信息进行栈回溯。默认FP回栈。 FP回栈性能更好，但在某些特定场景下（例如so的编译参数控制），FP回栈可能失效，此时可选择DWARF回栈尝试。|

     > 说明
     > * 设置的最小跟踪内存数值越小、回栈深度越大，对应用造成的影响就越大，可能会导致DevEco Profiler卡顿。请根据应用实际的调测情况进行合理设置。
     > * 统计模式用于不关注单次分配、关注应用较长时间的内存变化情况的场景，将指定的采样间隔内的数据做合并统计，以达到降低处理数据量，提高录制效率和时长的目的。设置的采样间隔为近似值，即尽可能地在接近这个时间内做统计汇总，存在一定的偏差，偏差不超过1s，这个偏差不会对内存分配的正确性产生影响。
     > * 使用统计模式时，录制的结束时间需要是采样间隔即采样周期的整数倍，例如当采样周期是10s时，停止录制时间建议在11s+/21s+，以此类推，留出余量给系统做数据处理与传输。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/IErXcuzvSxKKKlFkxBg09A/zh-cn_image_0000002798751132.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=58C55EB8CDA03316C1D47A1CDA077ABB45026D59F23948C4769829BA9CACACB5 "单击放大")
3. 在目标泳道上长按鼠标左键并拖拽，框选要展示分析的时间段，Details区域中显示此时间段内指定类型的内存分析统计信息。
   * **Memory泳道：**
     * 主泳道的详情区域显示当前框选时间段内各采样点的应用内存PSS总和以及各种内存页面状态的内存占用总和。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/bgXY6KR9TECPCaXB0lUxKQ/zh-cn_image_0000002827031101.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B2D59502D9931C868D028C41D6B2BA5D385283AE72D54248432F6D39F6EDE8E "单击放大")

     * 子泳道的详情区域显示该泳道所代表的内存类型的框选时间段内各采样点的PSS总和以及各种内存页面状态的实际占用情况。 注意
       >
       > Graph字段统计方式为：计算/proc/process_dmabuf_info节点下该进程使用的内存大小。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/qAfXrvGpQkqPGoIOTOGeEQ/zh-cn_image_0000002827191053.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=17F58522F058CACF19A75334E357016F6B0A3522099387111B18A9649B4C5CA9 "单击放大")
   * Native Allocation泳道：框选子泳道后显示具体的内存分配，包括静态统计数据、分配栈等。
     * Statistics页签中显示该段时间内的静态分配情况，包括分配方式（Malloc或Mmap）、总分配内存大小、总分配次数、尚未释放的内存大小、尚未释放次数、已释放的内存大小、已释放次数。
     * Call Trees页签显示线程的内存分配栈情况，包括函数地址或符号、分配大小、占比以及函数栈帧的类别等。单击任一行栈帧，**More**区域将显示经过该栈帧的分配内存最大的调用栈。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/jDsU6gg1RYysk4OPrX8X9w/zh-cn_image_0000002798591212.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEA8FBC2DD00E6A86C338BD7F0DE227781B152D894BC8D060E0EB5EE55C13E54 "单击放大")

