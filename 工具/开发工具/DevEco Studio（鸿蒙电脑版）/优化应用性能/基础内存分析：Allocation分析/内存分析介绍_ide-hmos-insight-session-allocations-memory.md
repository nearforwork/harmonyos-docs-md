# 内存分析介绍

在设备连接完成后，可按照如下方法查看内存分析结果：

1. 构建应用前请参考模块级[build-profile.json5文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-build-profile)，增加strip字段并赋值为false（strip：是否移除当前模块.so文件中的符号表、调试信息，配置为false代表不移除）。采集函数栈解析符号需要附带符号表信息，无符号表信息可能采集不到函数名称，因此请录制模板前按照下图进行配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/ccYUobvdQMqIfC8I07aq9g/zh-cn_image_0000002798751138.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=93CBDC437631CD20B394DFA12F6FD72A471A625213CF86C4BD870896E5486505)
2. 创建Allocation分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-deep-recording)，或在[会话区](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-profiler-session)点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/y-AIoyDqTTOtOegk6n3GRg/zh-cn_image_0000002798751136.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=741BF8E10A9037E745C3A1E842E728453A90AC264D02B2650C51F2DC4A23EFBD)图标，导入历史数据。在录制前单击录制按钮旁![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/fmBLwjBGSoy3aegaf3-lmg/zh-cn_image_0000002798751128.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=F04A0058E8E3DAF9CA184852A992139642CC01E224DEB5F6752BA5B1E63C3E5F)按钮，点击**录制设置** 指定要录制的泳道。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/LEkCbOm-RqCFLqtb6v0W7g/zh-cn_image_0000002827191065.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAFA293D9A02E6DA5BF902FDEB9DECBCB59F2D400A7F0BC65863D18A5A579CBF "单击放大")

   * **Memory泳道** ：显示当前进程的物理内存使用情况，其度量方式包含：

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/5S23TPxoQBSeFaeSnKrSew/zh-cn_image_0000002798591214.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=97F64C66205D51455FAF387C974103980B1D5FCCB02BDF7DEAD2BBA55BEC6276)PSS：进程独占内存和按比例分配共享库占用内存之和。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/Ff3slo7rTge7bMEkHwSAzw/zh-cn_image_0000002827191061.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F62D1D4BCD3D6DF3B139316CEE97E44E29478E3B880416D1ABB51045C12A0A3)RSS：进程独占内存和相关共享库占用内存之和。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/ULMRttljTeqpNjWHfn1Oug/zh-cn_image_0000002827191059.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D67B96D5B7941A37DD16E92719B8C686E0505E9822F5666BFB8FE65BD7483D9)USS：进程独占内存。

     默认只显示PSS的统计图，如需要查看USS或RSS，需要在Memory泳道的右上角点选相关数据类型。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/2zDmyDV7SnOzEuMrX9r9yw/zh-cn_image_0000002827191063.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=42695B9453C38C1D0EE96B54821B69440885D05888BAA3914DDB1752A5194BDE "单击放大")

     展开Memory泳道，子泳道展示的是按照内存类型将进程PSS值拆分开的各个维度的内存信息，类型包含ArkTS Heap/Native Heap/GL/Graph/Guard/AnonPage Other/FilePage Other/Dev/Stack/.hap/.so/.ttf。默认展示其中的五个子泳道，如要显示其他子泳道，可以点击主泳道的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/k_wSu69ATmOYSkkP_dDQdg/zh-cn_image_0000002827031099.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=264E30785643C33CAA768F8CA2EEA49581F2B8A20BF65159FC931C77DDF74F28 "单击放大")图标并勾选其他泳道来查看。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/HPwwVkAbTUyk4M50xBlmKg/zh-cn_image_0000002798591210.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCDB68BFBF4F7D43B86B6543B4431342254C74ECE912CDE58B4E1C2B69A1A8A4 "单击放大")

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

     点击录制按钮旁![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/6-mJtPRbTwOMegDeBz0VTw/zh-cn_image_0000002798751134.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=699BD9D1C299BA990E7FA2002A102F40BBA1F786545759FCFC7E087CB508364E)按钮，选择**录制设置**，可以设置是否为统计模式、统计间隔、最小跟踪内存、回栈深度、回栈模式。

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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/W3tnvgp-Rc-Y0-jhK-sx0Q/zh-cn_image_0000002798751132.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA6A80CD54308D260BB0E3B0356F0876AA4B612FCE0E6E583E630DD4920D385D "单击放大")
3. 在目标泳道上长按鼠标左键并拖拽，框选要展示分析的时间段，Details区域中显示此时间段内指定类型的内存分析统计信息。
   * **Memory泳道：**
     * 主泳道的详情区域显示当前框选时间段内各采样点的应用内存PSS总和以及各种内存页面状态的内存占用总和。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/Q5B0Vr2QSGar2226ABiRvw/zh-cn_image_0000002827031101.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7466F9E62ED1F3643CB6E7D476D49D3523585CF614D0C008977A9689EBDCA2D "单击放大")

     * 子泳道的详情区域显示该泳道所代表的内存类型的框选时间段内各采样点的PSS总和以及各种内存页面状态的实际占用情况。 注意
       >
       > Graph字段统计方式为：计算/proc/process_dmabuf_info节点下该进程使用的内存大小。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/qYVfxZn-RMGClR5GrDhYVA/zh-cn_image_0000002827191053.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=435ADC374A958905B1059AE3390EEF126855D5961BBF42A3A1718A0C7D5219B0 "单击放大")
   * Native Allocation泳道：框选子泳道后显示具体的内存分配，包括静态统计数据、分配栈等。
     * Statistics页签中显示该段时间内的静态分配情况，包括分配方式（Malloc或Mmap）、总分配内存大小、总分配次数、尚未释放的内存大小、尚未释放次数、已释放的内存大小、已释放次数。
     * Call Trees页签显示线程的内存分配栈情况，包括函数地址或符号、分配大小、占比以及函数栈帧的类别等。单击任一行栈帧，**More**区域将显示经过该栈帧的分配内存最大的调用栈。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/JkB9zu2_SguubRJ0foCEdA/zh-cn_image_0000002798591212.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DB84E538DE2C45D7F8DEE871E0CD7BAA43EF9A17815FD861FE3D4D199D01011 "单击放大")

