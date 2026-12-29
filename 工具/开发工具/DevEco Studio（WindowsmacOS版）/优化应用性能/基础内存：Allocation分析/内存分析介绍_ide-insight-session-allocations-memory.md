# 内存分析介绍

## 操作步骤

### DevEco Studio 6.1.0 Beta1及以上版本

在设备连接完成后，可按照如下方法查看内存分析结果：

1. 构建应用前请参考[模块级build-profile.json5文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-build-profile)，增加strip字段并赋值为false，不移除当前模块.so文件中的符号表、调试信息。采集函数栈解析符号需要附带符号表信息，无符号表信息可能采集不到函数名称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/LlFJm6EmSQm0y6vJIcJK1A/zh-cn_image_0000002793022976.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=5729B5A8F46C848382A30C56B0DC6254DD159C9F629A77057056CF617C9AAF86)

2. 创建Allocation分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/deep-recording)，在录制前单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/x6EJJu4aQ3uingQm4ElGaQ/zh-cn_image_0000002821742903.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=66FA3A72011451B9F3E3219E44C06CFFECA28A278F2E2A5679D19065D136A2E2 "单击放大")指定要录制的泳道，或在会话区选择**Open File**，导入历史数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/szmRqLWgS5KCRFN1WJR00A/zh-cn_image_0000002821742925.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EB96523A65AB8B78D8C4ACD2512D901804BD609F006E4650080981B4213F0DB "单击放大")

   > 说明
   > * 在任务录制过程中，单击分析窗口左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/nbQoL5JqRPCHysU95s1okQ/zh-cn_image_0000002793022942.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=C67DF5EFE9F3F8B5BB24579A716B020D6C210B8BF4132B23C011AA5CA43A036A "单击放大")可启动内存回收机制。
   > * 当方舟虚拟机的调优对象的某个程序/进程占用的部分内存空间在后续的操作中不再被该对象访问时，内存回收机制会自动将这部分空间归还给系统，降低程序错误概率，减少不必要的内存损耗。

   * **Memory泳道** ：显示当前进程的物理内存使用情况，计算方式为PSS+GL+Graph。PSS表示进程独占内存和按比例分配共享库占用内存之和。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/4IRfpk7DSFmKB_otMei_zQ/zh-cn_image_0000002821822917.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=08F94D6E6ED1429D402CDCF47DFE0CE5A3C209177BC2E10527F0963B2F07E3F3)

     展开Memory泳道，子泳道展示的是按照内存类型将进程PSS值拆分开的各个维度的内存信息，包含ArkTS Heap、Native Heap、GL、Graph、Guard、AnonPage Other、FilePage Other、Dev、Stack、ArkWeb PA、JS Heap、.hap、.so、.ttf。默认展示其中的五个子泳道，可以点击主泳道的options标签并勾选其他子泳道查看其他子泳道。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/csm9ziSQQASwGmeEO1HZWg/zh-cn_image_0000002821822947.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=F21FE0C2241BD25FA5472971A0AF4C9452D7A09389A312897F29195B2C067317 "单击放大")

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
     |ArkWeb PA|26.0.0版本新增。 Malloc内存分配。|
     |JS Heap|26.0.0版本新增。 ArkWeb Render进程JS堆内存占用。|
     |.hap|进程加载的.hap文件所占内存。|
     |.so|进程加载的.so动态库所占内存。|
     |.ttf|进程加载的.ttf字体文件所占内存。|

   * **ArkTS Allocation泳道** ：用于显示方舟虚拟机上的内存分配信息。该泳道默认不展示，如需录制该泳道数据，在录制前单击左上角菜单栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/hS0_PinYQMCD9jt6ARl4Yw/zh-cn_image_0000002821742907.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A8D78ACFECE829068BC47C01DF1B04BA838F3AC295EC1C07072838254110E0D "单击放大")图标，勾选ArkTS Allocation泳道。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。 说明
     > * 该泳道即将下线，推荐使用[Snapshot模板](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-snapshot)分析ArkTS内存泄漏。
     > * 由于较大的性能开销可能导致卡顿/卡死问题，ArkTS Allocation暂不支持和如下泳道同时录制：
     >   * ArkTS Snapshot泳道
     >   * All Heap & Anonymous VM泳道
     >   * All Heap泳道
     >   * All Anonymous VM泳道
     >   * System Resources泳道
     >   * Graphic Memory泳道
     >   * Native Leaks泳道
   * **ArkTS Snapshot泳道** ：DevEco Studio 6.1.0 Release版本新增，用于抓取ArkTS堆内存快照，结束录制时会自动录制一次快照，默认不支持录制该泳道。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。

     从26.0.0版本开始，ArkTS Snapshot泳道支持解析内存对象，具体操作请参考[解析内存对象](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-snapshot-basic-operations#section12167134834913)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/NH-trw2ZTOSPIa83SI0ghQ/zh-cn_image_0000002793022932.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCECCA65EFD0C0A334D5AE303103FBA403FACB3733F6F0A48EBC15CB5A73109D "单击放大")
   * **All Heap & Anonymous VM泳道** ：用于显示具体的Native内存分配情况，包括静态统计数据、分配栈、每层函数栈消耗的Native内存等信息。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。

     单击工具控制栏中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/sb1WCWKZTAuHukPH5JfMMw/zh-cn_image_0000002821822883.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=29A83743174B42DC1A833AB1AE18BA018A1D94FC45097BE62C5CE1261F003C1F "单击放大")按钮，可以设置是否为统计模式、回栈模式、JS回栈、JS回栈深度、Native回栈深度、开启异步栈缝合等，设置项的具体说明请参考下表。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/pivW5wg-QT6MRDEq1CMobQ/zh-cn_image_0000002824577291.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C4D47FF6A2638A1F6E83020B9A7E1C77A734D30F60C71CE58DF78BF9501F97B "单击放大")

     |设置项名称|说明|
     |:------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
     |Statistics Mode|该项配置代表是否开启统计模式采集数据，默认开启。开启后，数据会每隔Sampling Interval中设置的时间从设备端汇总并返回。关闭后，处于非统计模式，每次内存分配后数据会实时从设备端返回。|
     |Sampling Interval|统计时间间隔。仅在统计模式下需要设置，可设置范围为1s~3600s，默认为10s。|
     |Collect Only Unreleased Memory Events|26.0.0版本新增。 在录制阶段，控制是否保留已释放内存的调用栈数据，默认开启。 开启时，尽量丢弃已释放的调用栈数据，保留未释放的调用栈数据，关注内存泄漏问题定位，减少对被调优应用的性能影响。 关闭时，保留全部申请和释放内存调用栈数据，需要分析内存分配和释放的完整生命周期，如排查内存抖动等问题。|
     |All Heap & Anonymous VM Filter Size|最小跟踪内存，该参数表示最小抓取的内存大小。 可配置范围为0-65535Bytes，默认为1024Bytes。|
     |Sampling Size|DevEco Studio 6.1.1 Release版本新增。 内存数据采样大小，可配置范围为1-1048576Bytes，默认为4096Bytes。 配置后，仅对Native Heap和All Anonymous VM泳道中的mmap类型数据生效。|
     |Backtrace Mode|内存分配栈回栈模式。当前提供FP和DWARF两种回栈模式。FP回栈是通过帧指针（FP寄存器）链接栈帧，直接遍历调用链。DWARF回栈是基于编译器生成的DWARF调试信息进行栈回溯。默认FP回栈。 若选择FP回栈模式，支持配置JS Backtrace Depth（JS回栈深度）和Native Backtrace Depth（Native回栈深度）设置项；若选择DWARF回栈模式，支持配置Backtrace Depth（回栈深度）。 FP回栈性能更好，但在某些特定场景下（例如so的编译参数控制），FP回栈可能失效，此时可选择DWARF回栈尝试。|
     |Record JS Stack|是否开启JS回栈。开启后，系统回栈时会自动从Native向JS层回栈，完成Native到JS的栈缝合，适合ArkTS/JS代码调用Native的场景。 在DevEco Studio 6.1.0 Beta2之前版本，默认关闭。 从DevEco Studio 6.1.0 Beta2版本开始，默认开启。|
     |JS Backtrace Depth|JS回栈深度。可配置范围为1-128，默认10层。|
     |Native Backtrace Depth|Native回栈深度。可配置范围为5-100，默认10层。|
     |Backtrace Depth|回栈深度。仅当Backtrace Mode选择为DWARF模式的情况下存在，其层数代表着JS与Native的共同回栈深度。可配置范围为5-100，默认20层。|
     |Sync Backtrace Depth|DevEco Studio 6.1.1 Beta1版本新增。 同步回栈深度。仅当Record Async Stack开启的情况下存在，其层数代表着JS与Native的共同同步回栈深度。可配置范围为5-100，默认20层。|
     |Record Async Stack|DevEco Studio 6.1.1 Beta1版本新增。 用于开启[异步栈缝合](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-glossary#section58492173810)，默认关闭。仅当Backtrace Mode选择为FP模式时，支持开启。 26.0.0以下版本，开启后，异步回栈时支持多回一层异步栈帧，最大异步回栈层数为16层。 26.0.0及以上版本，支持通过Async Nesting Depth和Async Backtrace Depth设置异步栈嵌套层数和回栈层数。|
     |Async Nesting Depth|26.0.0版本新增。 异步栈嵌套层数，可配置范围为[1,16]，推荐范围为[3,10]，默认为3。 仅当Record Async Stack开启时，支持设置。|
     |Async Backtrace Depth|26.0.0版本新增。 异步回栈层数，指每个异步栈中显示的最大层数，可配置范围为[1,256]，推荐范围为[16,32]，默认16层。 仅当Record Async Stack开启时，支持设置。|
     |Record Data Range Options|DevEco Studio 6.1.0 Release版本新增。 从26.0.1版本开始，新增ArkTS Heap设置项，勾选该设置项后才可录制ArkTS Heap泳道数据。 用于设置采样数据范围，包含Malloc、Local Handle和Global Handle，默认勾选Malloc。 * Malloc记录malloc系列函数的内存分配。 * Local Handle用于管理JS对象生命周期的引用句柄（napi_value），仅支持Phone和PC设备。 * Global Handle允许用户管理ArkTS/JS值的生命周期的引用句柄（napi_ref）。|

     > 说明
     > * 若勾选Local Handle，在应用生命周期内首次录制时会重启应用。若应用在生命周期内被强制终止后重启，再次录制时仍会重启应用。
     > * 最小跟踪内存设置的数值越小，回栈深度越大，这可能会导致DevEco Profiler卡顿，请根据应用实际的调测情况进行合理设置。
     > * 最小跟踪内存设置的数值大小不影响Local Handle和Global Handle。
     > * 统计模式适用于不关注单次分配，但关注应用较长时间的内存变化，将指定的采样间隔内的数据做合并统计，以达到降低处理数据量，提高录制效率和时长。Sampling Interval设置为近似值，将尽可能在接近这个时间内做统计汇总，会有不超过1s偏差，不影响内存分配的正确性。
     > * 使用统计模式时，录制的结束时间需要是Sampling Interval即采样周期的整数倍，例如当采样周期是10s时，停止录制时间建议在11s+/21s+，以此类推，留出余量给系统做数据处理与传输。
   * **All Heap泳道** ：用于显示Heap类型数据之和。展开主泳道，包括Native Heap、ArkTS Heap、JS Heap、JS Heap(ArkWeb-PA)四条子泳道。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。
     * Native Heap子泳道：用于显示Malloc、ArkLocalHandle和ArkGlobalHandle内存分配。
     * ArkTS Heap子泳道：用于显示ArkTS对象内存分配。
     * JS Heap子泳道：用于显示JS对象内存分配。
     * JS Heap(ArkWeb-PA)子泳道：26.0.0版本新增，用于显示ArkWeb中Malloc内存分配。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/Ex2Jio85Qkm2Ixh7SNCa7w/zh-cn_image_0000002792862964.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C2D1C8CF9A3D2A69C92E79071E06323965B494B59E42DD41772C01C14566A98 "单击放大")
   * **All Anonymous VM泳道** ：用于显示匿名内存使用分布。展开主泳道，包括VM:ION、VM:ASHMem、VM:.so、VM:others四条子泳道。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。
     * VM:ION子泳道：用于显示DMA内存分配数据。
     * VM:ASHMem子泳道：用于显示匿名共享内存。
     * VM:.so子泳道：用于显示.so文件内存消耗。
     * VM:others子泳道：用于显示除ION、ASHMem、**.**so外的mmap类型数据。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/AqIXxcOPTKmM-_XDtKxsqg/zh-cn_image_0000002821822875.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=6530955FC6168AEC55A17927A79CF3111A23C74EE003300493C12F575F249257 "单击放大")
   * **System Resources泳道** ：DevEco Studio 6.1.0 Beta2版本新增，用于显示进程的系统资源使用情况。展开主泳道，包括File Descriptors、Threads两条子泳道。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。
     * File Descriptors子泳道：用于显示进程的文件句柄使用情况。
     * Threads子泳道：用于显示进程的线程使用情况。

     > 说明
     >
     > 泳道录制时可选的设置项具体请参考[All Heap & Anonymous VM泳...](#li1060214731415)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/I7U8qqqaSeS95_oDODj_cA/zh-cn_image_0000002821822877.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BA1461341E29952FD53FF80D65D8591ADEA26782D6F29028A892E50EC254383 "单击放大")
   * **Graphic Memory泳道** ：用于显示图形渲染相关的内存分配情况。该泳道默认不展示，如需录制该泳道数据，在录制前单击左上角菜单栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/IC84A1y6QyWj436Z-YVe7Q/zh-cn_image_0000002793022936.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCA57C98B9AB7E67DFA7267B9BE9B580DF2E308B485A564DE52049AC889B0BB6 "单击放大")图标，勾选Graphic Memory泳道。展开主泳道，包括Vulkan、OpenGL ES、OpenCL三条子泳道。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。
     * Vulkan子泳道：用于显示GPU_VK类型的内存分配数据。
     * OpenGL ES子泳道：用于显示GPU_GLES类型的内存分配数据。
     * OpenCL子泳道：用于显示GPU_CL类型的内存分配数据。

     > 说明
     >
     > 泳道录制时可选的设置项具体请参考[All Heap & Anonymous VM泳...](#li1060214731415)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/oBwPoRB6QCiBKiyfydY6AQ/zh-cn_image_0000002792863020.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C21ECE9870B735395470620F4DB94EC0B39F780EED0E0660E355841BA3D389E "单击放大")
   * **Native Leaks泳道** ：26.0.0版本新增，用于标记内存泄漏点，不包括纯系统栈泄漏点和无调用栈泄漏点。默认不展示该泳道，如需录制，在录制前单击左上角菜单栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/ddVl7chXRByzm571ui0LaA/zh-cn_image_0000002821742893.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B9344C503040096190852ED33B5A5BC6558EC0DFCF925AAEAEF9C6142EAC0BA "单击放大")图标，勾选Native Leaks泳道。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。 说明
     > * 泳道录制时可选的设置项具体请参考[All Heap & Anonymous VM泳...](#li1060214731415)。
     > * 设备系统要求：API 26.0.0及以上版本。
     > * 26.0.0版本，Native Leaks泳道录制时，不支持开启设置中的Statistics Mode（统计模式）和Local Handle。在录制该泳道前，需要单击工具控制栏中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/Xoif0wafRhmBI9s6hb3zfQ/zh-cn_image_0000002793022958.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=E13A99A6CDCC4A3E1113420C38CF5E684B303FB3DAA38AA02580E5E9B5C20B34 "单击放大")按钮关闭Statistics Mode和Local Handle，否则影响正常录制。从26.0.1版本开始，Native Leaks泳道录制时，支持开启设置中的Statistics Mode（统计模式）。
     > * 26.0.1版本开始，支持将Native Leaks泳道会话数据的导入导出。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/bxAfA7FFTEWnga0O5scV3A/zh-cn_image_0000002821822889.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=209CFBED73B617D03ABBEE926C52A67C7A00960305AEEB73A52281292F4C35B9 "单击放大")

3. 在目标泳道上长按鼠标左键并拖拽，框选要展示分析的时间段，查看此时间段内指定类型的内存分析统计信息。

   * **Memory泳道：**
     * **Statistics**区域：26.0.0版本新增，用于显示当前框选时间段内的虚拟内存区域数量的最小值（VMA Count Min）、虚拟内存区域数量的最大值（VMA Count Max）、虚拟内存区域数量的平均值（VMA Count Avg）、PSS内存最小值（PSS Min）、PSS内存最大值（PSS Max）、PSS内存平均值（PSS Avg），以及共享脏内存平均值（Shared Dirty Avg）、共享干净内存平均值（Shared Clean Avg）、私有脏内存平均值（Private Dirty Avg）、私有干净内存平均值（Private Clean Avg）、Swap内存平均值（Swap Avg）等。
     * **Details** 区域：显示当前框选时间段内各采样点的应用内存PSS总和，以及各种内存页面状态的内存占用总和。包括时间戳、PSS内存大小、共享脏内存大小、共享干净内存大小、私有脏内存大小、私有干净内存大小、Swap内存大小、Swap PSS内存大小、VMA数量等。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/MBxcLWhgTHqxt4PpSQsWEA/zh-cn_image_0000002793022934.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=5686D3A896B0E307E208E408D9CB43E9CDDC7025331D713ADCE2A61C01F89C5F "单击放大")
   * **Memory** **子泳道** ：**Details** 区域中显示该泳道所代表的内存类型的框选时间段内各采样点的PSS总和以及各种内存页面状态的实际占用情况。

     从26.0.1版本开始，FilePage Other、.so、.ttf、.hap类型子泳道的**Details** 区域中新增Path列，用于显示各采样点PSS占比最大的文件路径。选中采样点，右侧**Path List**列表按PSS占比降序显示文件路径，最多显示10条，占比为0的文件路径不显示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/LJw55BK3RdGCrVI3G5mmZg/zh-cn_image_0000002793022966.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFC3B81828CFC6C16ABDFA1B451C000D04AB607EEE6FD9D0B8DAAAD35B355D2A "单击放大")
   * **ArkTS Allocation泳道** ：

     主泳道：显示被选择进程所使用的所有ArkTS内存总和，框选后展示此时段内录制到的所有方舟实例的对象分配信息。

     子泳道：显示当前框选时段内运行对象的内存使用情况，包括层级、对象自身内存大小、对象关联内存大小等。

     Details区域中带![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/gUI4WU31QZu_mBKt0_aZfg/zh-cn_image_0000002793022954.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=5936E2CBBE1E80218FA42D414C01A258628E7B22D1F85A95CCFF5525E96E799C "单击放大")标识的对象，表示其可以通过窗口访问。每个时段内已经释放的内存标记为灰色，未释放的内存标记为绿色。
     > 说明
     >
     > 该泳道即将下线，推荐使用[Snapshot模板](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-snapshot-basic-operations)分析ArkTS内存泄漏。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/I9VYJdqbRyq3nMtk5w7ltw/zh-cn_image_0000002793022972.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AAEAE77DF9310D1E36A3C37F2EE7C0BDA3801E062736419FEE6C6268D271423 "单击放大")
   * **ArkTS Snapshot泳道** ：在**Statistics** 区域中点击任一对象后，右侧More区域**Native List** 区域将展示引用该实例对象的Native堆栈信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/etxlaS4aTM29js7Vc3tydA/zh-cn_image_0000002792863028.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CFD4590B39F0A742E116EAE95508DC37B12E13BE043BD0233568DE72F6347A7 "单击放大")
   * **All Heap & Anonymous VM或All Heap或All Anonymous VM或System Resources或Graphic Memory泳道** ：框选子泳道后显示具体的内存分配，包括静态统计数据、分配栈等。
     * **Statistics** 区域：显示该段时间内的静态分配情况，包括分配方式、总分配内存大小、总分配次数、尚未释放的内存大小、尚未释放次数、已释放的内存大小、已释放次数。点击任意对象上的跳转按钮，可跳转至此类对象的详细占用/分配信息。统计模式下不支持跳转。 说明
       > * 在System Resources子泳道的Statistics区域中不提供内存大小数据。
     * **Call Trees** 区域：显示线程的内存分配栈情况，包括函数地址或符号、分配大小、占比以及函数栈帧的类别、so库的构建ID（Build ID）等。 说明
       > * System Resources子泳道的Call Trees区域中不提供分配大小数据。
       > * 从26.0.0版本开始，支持展示so库的构建ID（Build ID）。
       > * 26.0.0以下版本，当未开启统计模式（Statistics Mode），且录制ArkTS Snapshot泳道时，框选All Heap & Anonymous VM/All Heap/Native Heap子泳道，单击任一行栈帧，More区域显示经过该栈帧的分配内存最大的调用栈和ArkTS对象列表（ArkTS Object List）。否则，单击任一行栈帧，More区域显示经过该栈帧的分配内存最大的调用栈。 26.0.0及以上版本，无论是否开启统计模式，录制ArkTS Snapshot泳道，框选All Heap & Anonymous VM/All Heap/Native Heap子泳道，单击任一行栈帧，More区域都会显示经过该栈帧的分配内存最大的调用栈和ArkTS对象列表（ArkTS Object List）。

       点击**ArkTS Object List**列表中的跳转按钮，跳转到ArkTS Snapshot泳道中的目标对象节点。

       从26.0.0版本开始，点击右侧More区域中**Heaviest Stack** 列表左侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/8UOjLYykRY2iPa6EczFzew/zh-cn_image_0000002792862992.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E8783F418968C8A9C1A707777C9F047680B27B07071EED2355D5DDE10E4B433 "单击放大")按钮，将Heaviest Stack列表中的数据导出到本地进行保存。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/gbFFehYUT0W1irZRvyhyuQ/zh-cn_image_0000002793022944.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2557BB18E1361A89D3580E924D2726EA92A1D23F4FD287BE1F808FCDEF7723B "单击放大")
     * **Allocations List** 区域：显示内存分配的详细信息，包括内存块起始地址、时间戳、当前活动状态、大小、调用的库、调用库的具体函数、事件类型（与Statistics区域的分配方式对应）等。选择任一对象，右侧会展示与该对象相关的所有库和调用者。 说明
       > * System Resources子泳道的Allocations List区域中不提供内存块起始地址、大小。
       > * 统计模式（Statistics Mode）开启后，不存在Allocations List信息。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/BaO-HXCHSragumow4OupuA/zh-cn_image_0000002821822919.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=51E4870F5E1B7ED26981BF486F0E8475C096DF4461B936EE4C70614CF8665A8C "单击放大")
   * **Native Leaks泳道** ：框选或点选泄漏点后展示泄漏点的数据，包括Native泄漏对象名称、聚类后的总数、聚类后的总内存大小、单行栈帧的类型、内存分配栈等。 说明
     > * 统计模式（Statistics Mode）开启后，Symbol Name不提供线程名信息。

     从26.0.1版本开始，点击Detail区域左侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/0d-OJiPASz2OtR7V0AfbLQ/zh-cn_image_0000002793023002.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE4524614DA1183F27D6927BBEF8D6285483CC78E7B17AC9EFB23DD929243F58 "单击放大")按钮，可将Native Leaks详细数据导出到本地进行保存。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/Gd7XTEguSC-VOOx09vfGfQ/zh-cn_image_0000002821822937.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=08EE921BFE41F45786F06E3803E3B251D697993D96E36064D9497E924D5C9018 "单击放大")

4. （可选）根据分析结果，双击可能存在问题的调用栈，跳转至相关代码。开发者可根据实际需要进行优化。

   > 说明
   >
   > Release应用暂不支持跳转到用户侧Native代码。

### DevEco Studio 6.1.0 Beta1以下版本

在设备连接完成后，可按照如下方法查看内存分析结果：

1. 构建应用前请参考[模块级build-profile.json5文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-build-profile)，增加strip字段并赋值为false（strip：是否移除当前模块.so文件中的符号表、调试信息，配置为false代表不移除）。采集函数栈解析符号需要附带符号表信息，无符号表信息可能采集不到函数名称，因此请按照下图进行配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/mQ43PZlkTj-byZENZzj0_w/zh-cn_image_0000002793022938.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=350F695E880450962CBC2D4BC5803CF8DBCB8E27B27ABAB9E23325DBB09EDCF1 "单击放大")

2. 创建Allocation分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/deep-recording)，或在会话区选择**Open File** ，导入历史数据。在录制前单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/ZwRw7TBHTpqhmgyAO8pO9w/zh-cn_image_0000002821822933.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE42A5B895D57F4472EAEF8543AC5B684AB2B6AEEB42B26BA6C3984C1285CE19 "单击放大")指定要录制的泳道。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/j7b2vosQRe-8XNzEkEGc2Q/zh-cn_image_0000002793022982.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3A07B52ADEE51D1D8A0CD20E6D457759BAC6F42C121E1628ACC44551F35C67E "单击放大")
   > 说明
   > * 在任务分析窗口，可以通过"Ctrl+鼠标滚轮"缩放时间轴，通过"Shift+鼠标滚轮"左右移动时间轴。或使用快捷键W/S放大或缩小时间轴，使用A键/D键可以左右移动时间轴。
   > * 将鼠标悬停在泳道任意位置，可以通过M键添加单点时间标签。
   > * 鼠标框选要关注的时间段，可以通过"Shift+M"添加时间段时间标签。
   > * 在任务分析窗口，可以通过"Ctrl+, "向前选中单点时间标签，通过"Ctrl+. "向后选中单点时间标签。
   > * 在任务分析窗口，可以通过"Ctrl+[ "向前选中时间段时间标签，通过"Ctrl+]"向后选中时间段时间标签。
   > * Allocation分析支持离线符号解析能力，请参见[离线符号解析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-time#section186881175012)。
   > * 在任务录制过程中，单击分析窗口左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/kGkoe9gORveIhe2LWW6ESw/zh-cn_image_0000002821822913.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=F96FAE34681927B2165A6798766213CD13801C988976F98146698F1ACD48471D "单击放大")可启动内存回收机制。
   > * 当方舟虚拟机的调优对象的某个程序/进程占用的部分内存空间在后续的操作中不再被该对象访问时，内存回收机制会自动将这部分空间归还给系统，降低程序错误概率，减少不必要的内存损耗。

   * **Memory泳道** ：显示当前进程的物理内存使用情况，其度量方式包含：

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/oDtkMfX4SnKe7FqXR1Nj0w/zh-cn_image_0000002821742887.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=668C5912FAF7BC068592B6C1ECF924CAE46C4BD8619F43DCD9B1A0981E55ADEB) PSS：进程独占内存和按比例分配共享库占用内存之和。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/vsMI3USIR3GRN9bsLHV5EA/zh-cn_image_0000002821822927.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=5911E1BF4E737F46858F61E1A35359182BD2673476E0E1CF2DD6F8B994016751) RSS：进程独占内存和相关共享库占用内存之和。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/J4CwAjyUTzuFsxSy8J753Q/zh-cn_image_0000002821742931.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=24D2AD08BADA685231F0A38177B8E0ED0E0B4C373096BC18BD51934FE4223EC5) USS：进程独占内存。

     默认只显示PSS的统计图，如需要查看USS或RSS，需要在Memory泳道的右上角点选相关数据类型。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/uTmNDilsS7SxbgSpRWe0uw/zh-cn_image_0000002793022968.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=1495D2F53ADFB8ED3CF5ACC9326EEB4D78BFBAEA6C336B7D1DDE0B5FD09CB7E5)

     展开Memory泳道，子泳道展示的是按照内存类型将进程PSS值拆分开的各个维度的内存信息，类型包含ArkTS Heap/Native Heap/GL/Graph/Guard/AnonPage Other/FilePage Other/Dev/Stack/.hap/.so/.ttf。默认展示其中的五个子泳道，如要显示其他子泳道，可以点击主泳道的options标签并勾选其他泳道来查看。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/e1GGvknBS8yZAWwuwbwVVg/zh-cn_image_0000002793022950.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5F16703D020641439798A15C9152DB07095F222DAC290143DDE70F1D652D237 "单击放大")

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

   * **ArkTS Allocation泳道** ：显示方舟虚拟机上的内存分配信息。该泳道默认不展示，如需录制该泳道数据，在录制前单击左上角菜单栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/j5n6Z8uMT2aOjTQmwCk36g/zh-cn_image_0000002793022978.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC531C21FAD60C7C7CA4FBA77EEE2F3A3517F02100D5F5876D7EC0924CAB4D07 "单击放大")图标，勾选ArkTS Allocation泳道。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。该泳道即将下线，推荐使用Snapshot模板分析ArkTS内存泄漏。 说明
     >
     > 由于较大的性能开销可能导致卡顿/卡死问题，暂不支持同时录制ArkTS Allocation和Native Allocation两条泳道，以及ArkTS Allocation和Graphic Memory两条泳道。
   * **Native Allocation泳道** ：显示具体的Native内存分配情况，包括静态统计数据、分配栈、每层函数栈消耗的Native内存等信息。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。

     单击工具控制栏中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/aV7hHpI2Rx2hMKl1nhFA7Q/zh-cn_image_0000002792863026.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8BD78A7FE559874CA3087A01E831BDE712FA648CA04B04B324FA79F938D56FD "单击放大")按钮，可以设置是否为统计模式、统计间隔、最小跟踪内存、回栈模式、JS回栈、JS回栈深度和Native回栈深度。

     |配置项|说明|
     |:----------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------|
     |Statistics Mode|该项配置代表是否开启统计模式采集数据，默认开启。开启后，数据会每隔Sampling Interval中设置的时间从设备端汇总并返回。关闭后，处于非统计模式，每次内存分配后数据会实时从设备端返回。|
     |Sampling Interval|统计时间间隔。仅在统计模式下需要设置，可设置范围为1s~3600s，默认为10s。|
     |Native Allocation Filter Size|最小跟踪内存，该参数表示最小抓取的内存大小。可配置范围为0-65535Bytes，默认为1024Bytes。|
     |Backtrace Mode|内存分配栈回栈模式。当前提供FP和DWARF两种回栈模式。FP回栈是通过帧指针（FP寄存器）链接栈帧，直接遍历调用链。DWARF回栈是基于编译器生成的DWARF调试信息进行栈回溯。默认FP回栈。FP回栈性能更好，但在某些特定场景下（例如so的编译参数控制），FP回栈可能失效，此时可选择DWARF回栈尝试。|
     |Record JS Stack|是否开启JS回栈。开启后，系统回栈时会自动从Native向JS层回栈，完成Native到JS的栈缝合，适合ArkTS/JS代码调用Native的场景。|
     |JS Backtrace Depth|JS回栈深度。可配置范围为1-128，默认10层。|
     |Native Backtrace Depth|Native回栈深度。可配置范围为5-100，默认10层。|
     |Backtrace Stack|回栈深度。仅当Backtrace Mode选择为DWARF模式的情况下存在，其层数代表着JS与Native的共同回栈深度。可配置范围为5-100，默认20层。|

     > 说明
     > * 设置的最小跟踪内存数值越小、回栈深度越大，可能会导致DevEco Profiler卡顿。请根据应用实际的调测情况进行合理设置。
     > * 统计模式用于不关注单次分配、关注应用较长时间的内存变化情况的场景，将指定的采样间隔内的数据做合并统计，以达到降低处理数据量，提高录制效率和时长的目的。设置的Sampling Interval为近似值，即尽可能地在接近这个时间内做统计汇总，存在一定的偏差，偏差不超过1s，偏差不会对内存分配的正确性产生影响。
     > * 使用统计模式时，录制的结束时间需要是Sampling Interval即采样周期的整数倍，例如当采样周期是10s时，停止录制时间建议在11s+/21s+，以此类推，留出余量给系统做数据处理与传输。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/fcKAJoJXQLiziIYk1owfOg/zh-cn_image_0000002821822887.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=3256CA42AE74908F5B396EDC7506490412F4B4C3BED3E1500F4C84C89CC3F9EB "单击放大")
   * **Graphic Memory泳道** ：DevEco Studio 6.0.2 Beta1版本新增，显示图形渲染相关的内存分配情况。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。

     展开主泳道，包括Vulkan、OpenGL ES、OpenCL三条子泳道。其中Vulkan子泳道对应GPU_VK类型的内存分配数据，OpenGL ES子泳道对应GPU_GLES类型的内存分配数据，OpenCL子泳道对应GPU_CL类型的内存分配数据。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/gfUClJzqTpmZNitN7q2LlA/zh-cn_image_0000002792862988.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D506AD8CA11A3771C5DF5B7353E11EAE900E5187341F0B86F1F55696E927D20 "单击放大")

3. 在目标泳道上长按鼠标左键并拖拽，框选要展示分析的时间段，Details区域中显示此时间段内指定类型的内存分析统计信息。

   * **Memory泳道** ：
     * 主泳道的详情区域显示当前框选时间段内各采样点的应用内存PSS总和，以及各种内存页面状态的内存占用总和。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/iGEq_G1-RAeSjI5vcfuXtw/zh-cn_image_0000002821742937.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEA7C6B83B153A753C91D81A5ABCCC31071BF6C861B7B4A2D80A67FAABADC371 "单击放大")

     * 子泳道的详情区域显示该泳道所代表的内存类型的框选时间段内各采样点的PSS总和以及各种内存页面状态的实际占用情况。 注意
       >
       > Graph字段统计方式为：计算/proc/process_dmabuf_info节点下该进程使用的内存大小。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/Ti4QqqBDSaKuF3pQFr9DTg/zh-cn_image_0000002792863032.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F841123E565C733F63FC490FE0DC380565DB88BA8435F62CD89E43A76BCD4C5 "单击放大")
   * **ArkTS Allocation泳道** ：显示被选择进程所使用的所有ArkTS内存总和，框选后展示此时段内录制到的所有方舟实例的对象分配信息。框选子泳道后显示当前框选时段内运行对象的内存使用情况，包括层级、对象自身内存大小、对象关联内存大小等。该泳道即将下线，推荐使用Snapshot模板分析ArkTS内存泄漏。

     "Details"区域中带![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/V6PGNWQJSpGeovMtYZJwsw/zh-cn_image_0000002792862984.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2260CF14A7E83DE04E10A4684072FF0EC57DB230928BF92E8683FCEBE7CEB0A "单击放大")标识的对象，表示其可以通过窗口访问。每个时段内已经释放的内存标记为灰色，未释放的内存标记为绿色。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/RVD6IJxsToODxJYeHxXWCw/zh-cn_image_0000002792863010.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=111540C46256703872E55BFDFB15F3A5C127CBEBB7A10D53A9C6193A0316FDE6 "单击放大")
   * **Native Allocation或Graphic Memory泳道** ：框选子泳道后显示具体的内存分配，包括静态统计数据、分配栈等。
     * Statistics区域中显示该段时间内的静态分配情况，包括分配方式（Malloc或Mmap）、总分配内存大小、总分配次数、尚未释放的内存大小、尚未释放次数、已释放的内存大小、已释放次数。 点击任意对象上的跳转按钮，可跳转至此类对象的详细占用/分配信息。当前统计模式下不支持跳转。

     * Call Trees区域显示线程的内存分配栈情况，包括函数地址或符号、分配大小、占比以及函数栈帧的类别等。单击任一行栈帧，"More"区域将显示经过该栈帧的分配内存最大的调用栈。
     * Allocations List显示内存分配的详细信息，包括内存块起始地址、时间戳、当前活动状态、大小、调用的库、调用库的具体函数、事件类型（与Statistics区域的分配方式对应）等。 说明
       >
       > 统计模式（Statistics Mode）开启后，不存在Allocations List信息。

       选择任一对象，右侧会展示与该对象相关的所有库和调用者。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/w0sDzezSR3S5h5Tm0h6WeQ/zh-cn_image_0000002821822929.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE483560677849118CA01DB9660B4760E54218028CF1506FE541098BC03C6AF7 "单击放大")

4. （可选）根据分析结果，双击可能存在问题的调用栈，跳转至相关代码。开发者可根据实际需要进行优化。

   > 说明
   >
   > Release应用暂不支持跳转到用户侧Native代码。

