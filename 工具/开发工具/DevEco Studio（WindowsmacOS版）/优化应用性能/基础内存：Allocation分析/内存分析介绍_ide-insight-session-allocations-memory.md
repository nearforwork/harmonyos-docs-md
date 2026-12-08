# 内存分析介绍

## 操作步骤

### DevEco Studio 6.1.0 Beta1及以上版本

在设备连接完成后，可按照如下方法查看内存分析结果：

1. 构建应用前请参考[模块级build-profile.json5文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-build-profile)，增加strip字段并赋值为false，不移除当前模块.so文件中的符号表、调试信息。采集函数栈解析符号需要附带符号表信息，无符号表信息可能采集不到函数名称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/XI61_v3YRpiiTV6uiOTA0Q/zh-cn_image_0000002793022976.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=F83B5D17760611F0790A2ABA2C53B70F579B88858D64C1CCA6BD36432D79D410)

2. 创建Allocation分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/deep-recording)，在录制前单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/MGxnaeKfQCGd2jYGUQSa0Q/zh-cn_image_0000002821742903.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=8265787EA9D7455239125E6E3688296CABDE9BE36A06139FC7A1CB4842CC777F "单击放大")指定要录制的泳道，或在会话区选择**Open File**，导入历史数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/usyCNY03SJyiX_idohEemg/zh-cn_image_0000002821742925.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBBA05A92572F6AAC3F484F012221B2FC512BC837F483F1EDF658E727DAFBB15 "单击放大")

   > 说明
   > * 在任务录制过程中，单击分析窗口左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/B8umusnGTuyVVOFnznCPKA/zh-cn_image_0000002793022942.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=18715436414C76F2911A65FD439D219D1559EE9DB956511493EB38FA07F40032 "单击放大")可启动内存回收机制。
   > * 当方舟虚拟机的调优对象的某个程序/进程占用的部分内存空间在后续的操作中不再被该对象访问时，内存回收机制会自动将这部分空间归还给系统，降低程序错误概率，减少不必要的内存损耗。

   * **Memory泳道** ：显示当前进程的物理内存使用情况，计算方式为PSS+GL+Graph。PSS表示进程独占内存和按比例分配共享库占用内存之和。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/Jme5lT0gSdm3iB1qOMJ2gA/zh-cn_image_0000002821822917.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D42D27B4E60AB4C5ADDA8B56A6D96ED016E02222591103C5A61401E4C29F2E0)

     展开Memory泳道，子泳道展示的是按照内存类型将进程PSS值拆分开的各个维度的内存信息，包含ArkTS Heap、Native Heap、GL、Graph、Guard、AnonPage Other、FilePage Other、Dev、Stack、ArkWeb PA、JS Heap、.hap、.so、.ttf。默认展示其中的五个子泳道，可以点击主泳道的options标签并勾选其他子泳道查看其他子泳道。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/3nFoNCkfSzm6lnHFMsqetA/zh-cn_image_0000002821822947.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=6470A99CD0E9DDF01F805A85CE216DCA26911FA61D9B7B7F7348B16BFDD1CEA4 "单击放大")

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

   * **ArkTS Allocation泳道** ：用于显示方舟虚拟机上的内存分配信息。该泳道默认不展示，如需录制该泳道数据，在录制前单击左上角菜单栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/_nb8OPY9Sg2rPOA90Ek13g/zh-cn_image_0000002821742907.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC784F27503D6EA9D94DA01E2BA6DF6AC3B9CC774B7EFABB6F938B8E7577A502 "单击放大")图标，勾选ArkTS Allocation泳道。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。 说明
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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/s6D45PvKRzaixQuV_Do97w/zh-cn_image_0000002793022932.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B89F2CEF53ED776F844E55B2F0CDD976BB82EBCC1037CD80A4E5944B3E0AAFC "单击放大")
   * **All Heap & Anonymous VM泳道** ：用于显示具体的Native内存分配情况，包括静态统计数据、分配栈、每层函数栈消耗的Native内存等信息。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。

     单击工具控制栏中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/GRVOWfa6QAWXo_k1fkRCww/zh-cn_image_0000002821822883.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB5225231EE32FDE8FF014F26D0F6CFA274758C689C520F4E84F68EE063D5ED4 "单击放大")按钮，可以设置是否为统计模式、回栈模式、JS回栈、JS回栈深度、Native回栈深度、开启异步栈缝合等，设置项的具体说明请参考下表。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/PUgSuvjpSaq73rFY9iE3TQ/zh-cn_image_0000002824577291.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=51282BFEAD569F26408E290C2B3FCBC344970378749C2CB035D7F3ED483766A8 "单击放大")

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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/MVIQiGQtRTKtZGDd3mUv7g/zh-cn_image_0000002792862964.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=31AA765AD3B0A4A0CAC018ED63B363FF4F8384273DF3D524EC61EA0ACF1C0D73 "单击放大")
   * **All Anonymous VM泳道** ：用于显示匿名内存使用分布。展开主泳道，包括VM:ION、VM:ASHMem、VM:.so、VM:others四条子泳道。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。
     * VM:ION子泳道：用于显示DMA内存分配数据。
     * VM:ASHMem子泳道：用于显示匿名共享内存。
     * VM:.so子泳道：用于显示.so文件内存消耗。
     * VM:others子泳道：用于显示除ION、ASHMem、**.**so外的mmap类型数据。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/6KToWXTKTFuHMlgnlVCy6g/zh-cn_image_0000002821822875.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AB4D993FC1FB48010AA6712E40EC0F3BDD1C5F18618B265CB0303024EDE9F69 "单击放大")
   * **System Resources泳道** ：DevEco Studio 6.1.0 Beta2版本新增，用于显示进程的系统资源使用情况。展开主泳道，包括File Descriptors、Threads两条子泳道。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。
     * File Descriptors子泳道：用于显示进程的文件句柄使用情况。
     * Threads子泳道：用于显示进程的线程使用情况。

     > 说明
     >
     > 泳道录制时可选的设置项具体请参考[All Heap & Anonymous VM泳...](#li1060214731415)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/4QbrV_YxQty_8q_fhnh2ZQ/zh-cn_image_0000002821822877.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BB4BD46C031FF6F9E8E2CDB72D7D0BBB5DFDE15C399E6552AABEDAC19E2ECD5 "单击放大")
   * **Graphic Memory泳道** ：用于显示图形渲染相关的内存分配情况。该泳道默认不展示，如需录制该泳道数据，在录制前单击左上角菜单栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/hUt3NgNATOeos96LRa2n4g/zh-cn_image_0000002793022936.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=78C8B908195B52C4A387BB25B746AC4F66DBFA1F4C04253C43C0DE57EF017278 "单击放大")图标，勾选Graphic Memory泳道。展开主泳道，包括Vulkan、OpenGL ES、OpenCL三条子泳道。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。
     * Vulkan子泳道：用于显示GPU_VK类型的内存分配数据。
     * OpenGL ES子泳道：用于显示GPU_GLES类型的内存分配数据。
     * OpenCL子泳道：用于显示GPU_CL类型的内存分配数据。

     > 说明
     >
     > 泳道录制时可选的设置项具体请参考[All Heap & Anonymous VM泳...](#li1060214731415)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/3YkDvNlUS9mvT0mGw9BJxA/zh-cn_image_0000002792863020.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=A38E8CC98F22A9B35DAB51E51D423F2C7E86A5E6477D5225EDCFA957962FA3A5 "单击放大")
   * **Native Leaks泳道** ：26.0.0版本新增，用于标记内存泄漏点，不包括纯系统栈泄漏点和无调用栈泄漏点。默认不展示该泳道，如需录制，在录制前单击左上角菜单栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/qXwnUoBWQ-GfhrkDs0Eyxw/zh-cn_image_0000002821742893.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5E4A5A5A67AF650DBD7D936565190D766139CFF7348A28FCF211035AF27128C "单击放大")图标，勾选Native Leaks泳道。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。 说明
     > * 泳道录制时可选的设置项具体请参考[All Heap & Anonymous VM泳...](#li1060214731415)。
     > * 设备系统要求：API 26.0.0及以上版本。
     > * 26.0.0版本，Native Leaks泳道录制时，不支持开启设置中的Statistics Mode（统计模式）和Local Handle。在录制该泳道前，需要单击工具控制栏中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/ag--s9QmQiGFNzGegULmpA/zh-cn_image_0000002793022958.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C0AABA255A35E897E487AABA7B534D9D88F8FAC7709917893F1B7016A962041 "单击放大")按钮关闭Statistics Mode和Local Handle，否则影响正常录制。从26.0.1版本开始，Native Leaks泳道录制时，支持开启设置中的Statistics Mode（统计模式）。
     > * 26.0.1版本开始，支持将Native Leaks泳道会话数据的导入导出。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/3bhtowfTRoipjdQ8aeaq1Q/zh-cn_image_0000002821822889.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=17790E812CEA3A5B6370C7052F9154788F37483171E2D063D48D290D43F77F3D "单击放大")

3. 在目标泳道上长按鼠标左键并拖拽，框选要展示分析的时间段，查看此时间段内指定类型的内存分析统计信息。

   * **Memory泳道：**
     * **Statistics**区域：26.0.0版本新增，用于显示当前框选时间段内的虚拟内存区域数量的最小值（VMA Count Min）、虚拟内存区域数量的最大值（VMA Count Max）、虚拟内存区域数量的平均值（VMA Count Avg）、PSS内存最小值（PSS Min）、PSS内存最大值（PSS Max）、PSS内存平均值（PSS Avg），以及共享脏内存平均值（Shared Dirty Avg）、共享干净内存平均值（Shared Clean Avg）、私有脏内存平均值（Private Dirty Avg）、私有干净内存平均值（Private Clean Avg）、Swap内存平均值（Swap Avg）等。
     * **Details** 区域：显示当前框选时间段内各采样点的应用内存PSS总和，以及各种内存页面状态的内存占用总和。包括时间戳、PSS内存大小、共享脏内存大小、共享干净内存大小、私有脏内存大小、私有干净内存大小、Swap内存大小、Swap PSS内存大小、VMA数量等。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/q6t2YX-PSb-jC3A5dp8aoA/zh-cn_image_0000002793022934.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E21EBC7AE08CD6C549E6E5E076925390915D6949D647133D72A4C7634223FAB "单击放大")
   * **Memory** **子泳道** ：**Details** 区域中显示该泳道所代表的内存类型的框选时间段内各采样点的PSS总和以及各种内存页面状态的实际占用情况。

     从26.0.1版本开始，FilePage Other、.so、.ttf、.hap类型子泳道的**Details** 区域中新增Path列，用于显示各采样点PSS占比最大的文件路径。选中采样点，右侧**Path List**列表按PSS占比降序显示文件路径，最多显示10条，占比为0的文件路径不显示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/8Nd3IiOCSLuii03iYFm-Og/zh-cn_image_0000002793022966.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1AD9C6B737338922A60A96D995F78019BE8550FBC85812AA6A8EECF71AA10CD "单击放大")
   * **ArkTS Allocation泳道** ：

     主泳道：显示被选择进程所使用的所有ArkTS内存总和，框选后展示此时段内录制到的所有方舟实例的对象分配信息。

     子泳道：显示当前框选时段内运行对象的内存使用情况，包括层级、对象自身内存大小、对象关联内存大小等。

     Details区域中带![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/rKxJoe3WS-2c06cvhtcSig/zh-cn_image_0000002793022954.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD93BEC3A5141C7E34EED4E2E680DACC90078F09A81598461339EAA3590BBEC6 "单击放大")标识的对象，表示其可以通过窗口访问。每个时段内已经释放的内存标记为灰色，未释放的内存标记为绿色。
     > 说明
     >
     > 该泳道即将下线，推荐使用[Snapshot模板](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-snapshot-basic-operations)分析ArkTS内存泄漏。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/kJzX1CttStmmbvN6bojMUQ/zh-cn_image_0000002793022972.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=5493E2D61F3C9426F1DB30DD5D8672DFAB85B948B1C641F5B9D4CDCBB1FB5284 "单击放大")
   * **ArkTS Snapshot泳道** ：在**Statistics** 区域中点击任一对象后，右侧More区域**Native List** 区域将展示引用该实例对象的Native堆栈信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/pHqpi9FlQNqh1uZsnucygw/zh-cn_image_0000002792863028.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=F97EF77F2CB80A382C603C183ECCFE77FE7ADA63DE40B1289B57BFEDD5D72AD8 "单击放大")
   * **All Heap & Anonymous VM或All Heap或All Anonymous VM或System Resources或Graphic Memory泳道** ：框选子泳道后显示具体的内存分配，包括静态统计数据、分配栈等。
     * **Statistics** 区域：显示该段时间内的静态分配情况，包括分配方式、总分配内存大小、总分配次数、尚未释放的内存大小、尚未释放次数、已释放的内存大小、已释放次数。点击任意对象上的跳转按钮，可跳转至此类对象的详细占用/分配信息。统计模式下不支持跳转。 说明
       > * 在System Resources子泳道的Statistics区域中不提供内存大小数据。
     * **Call Trees** 区域：显示线程的内存分配栈情况，包括函数地址或符号、分配大小、占比以及函数栈帧的类别、so库的构建ID（Build ID）等。 说明
       > * System Resources子泳道的Call Trees区域中不提供分配大小数据。
       > * 从26.0.0版本开始，支持展示so库的构建ID（Build ID）。
       > * 26.0.0以下版本，当未开启统计模式（Statistics Mode），且录制ArkTS Snapshot泳道时，框选All Heap & Anonymous VM/All Heap/Native Heap子泳道，单击任一行栈帧，More区域显示经过该栈帧的分配内存最大的调用栈和ArkTS对象列表（ArkTS Object List）。否则，单击任一行栈帧，More区域显示经过该栈帧的分配内存最大的调用栈。 26.0.0及以上版本，无论是否开启统计模式，录制ArkTS Snapshot泳道，框选All Heap & Anonymous VM/All Heap/Native Heap子泳道，单击任一行栈帧，More区域都会显示经过该栈帧的分配内存最大的调用栈和ArkTS对象列表（ArkTS Object List）。

       点击**ArkTS Object List**列表中的跳转按钮，跳转到ArkTS Snapshot泳道中的目标对象节点。

       从26.0.0版本开始，点击右侧More区域中**Heaviest Stack** 列表左侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/3PC56UhSSiCfH8XJtAx-bA/zh-cn_image_0000002792862992.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D05FCCBEE97E8A708A835D5F1F9E53F17D461B5B026E171E1AB8FC0134940FF "单击放大")按钮，将Heaviest Stack列表中的数据导出到本地进行保存。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/ZLcHeJ3mTtC5Nglu8qKU2w/zh-cn_image_0000002793022944.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=A927E37695C192028DA71028F318B7A9018540D76519E4A8891B24C9947E157A "单击放大")
     * **Allocations List** 区域：显示内存分配的详细信息，包括内存块起始地址、时间戳、当前活动状态、大小、调用的库、调用库的具体函数、事件类型（与Statistics区域的分配方式对应）等。选择任一对象，右侧会展示与该对象相关的所有库和调用者。 说明
       > * System Resources子泳道的Allocations List区域中不提供内存块起始地址、大小。
       > * 统计模式（Statistics Mode）开启后，不存在Allocations List信息。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/Kckv2rx5Tpebubao1v0kJw/zh-cn_image_0000002821822919.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=E990D089B9C8D657C8DE7DC604F115E142C85BB829BD71001AA90D107AD4D56C "单击放大")
   * **Native Leaks泳道** ：框选或点选泄漏点后展示泄漏点的数据，包括Native泄漏对象名称、聚类后的总数、聚类后的总内存大小、单行栈帧的类型、内存分配栈等。 说明
     > * 统计模式（Statistics Mode）开启后，Symbol Name不提供线程名信息。

     从26.0.1版本开始，点击Detail区域左侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/KPP_54SZT6GwakyDkB2DVg/zh-cn_image_0000002793023002.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B7EC3F3A59CD0F8FD6E2B2DC7FA024C50BADA31DEE55260E678B33EA0708D56 "单击放大")按钮，可将Native Leaks详细数据导出到本地进行保存。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/N7I3PiX7QT2rRU958gPjKg/zh-cn_image_0000002821822937.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BB232587B94DF4A007E900AAC967D128B9DF75A3AF46ADD31418D5FE091E60F "单击放大")

4. （可选）根据分析结果，双击可能存在问题的调用栈，跳转至相关代码。开发者可根据实际需要进行优化。

   > 说明
   >
   > Release应用暂不支持跳转到用户侧Native代码。

### DevEco Studio 6.1.0 Beta1以下版本

在设备连接完成后，可按照如下方法查看内存分析结果：

1. 构建应用前请参考[模块级build-profile.json5文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-build-profile)，增加strip字段并赋值为false（strip：是否移除当前模块.so文件中的符号表、调试信息，配置为false代表不移除）。采集函数栈解析符号需要附带符号表信息，无符号表信息可能采集不到函数名称，因此请按照下图进行配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/-CUhIsaSSdCx_Pu6AEd40w/zh-cn_image_0000002793022938.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=76BF2344E3965E68E863401D068DF516C4779C163F9E12372C89CECC57E423C5 "单击放大")

2. 创建Allocation分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/deep-recording)，或在会话区选择**Open File** ，导入历史数据。在录制前单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/uUyGy2MDQNGQX4KlWRfoPg/zh-cn_image_0000002821822933.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=D41DAF412BC21DDEC45A82B695E24ECEDB4E8D9D0E8E9060F1850B661DD979B7 "单击放大")指定要录制的泳道。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/cpzW-MzdQjew8VWaIDW47Q/zh-cn_image_0000002793022982.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=07B1D856ECA3D72BEE050A747D7CECA11467B614D63B9DC458C998B2CC171CA7 "单击放大")
   > 说明
   > * 在任务分析窗口，可以通过"Ctrl+鼠标滚轮"缩放时间轴，通过"Shift+鼠标滚轮"左右移动时间轴。或使用快捷键W/S放大或缩小时间轴，使用A键/D键可以左右移动时间轴。
   > * 将鼠标悬停在泳道任意位置，可以通过M键添加单点时间标签。
   > * 鼠标框选要关注的时间段，可以通过"Shift+M"添加时间段时间标签。
   > * 在任务分析窗口，可以通过"Ctrl+, "向前选中单点时间标签，通过"Ctrl+. "向后选中单点时间标签。
   > * 在任务分析窗口，可以通过"Ctrl+[ "向前选中时间段时间标签，通过"Ctrl+]"向后选中时间段时间标签。
   > * Allocation分析支持离线符号解析能力，请参见[离线符号解析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-time#section186881175012)。
   > * 在任务录制过程中，单击分析窗口左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/BlxwTXefQ02JXensmyxnlw/zh-cn_image_0000002821822913.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=FEFDDFD202D6EA2E38BEF8CB6304D00B6822A4CEDC62F2E8A813FF8447933D22 "单击放大")可启动内存回收机制。
   > * 当方舟虚拟机的调优对象的某个程序/进程占用的部分内存空间在后续的操作中不再被该对象访问时，内存回收机制会自动将这部分空间归还给系统，降低程序错误概率，减少不必要的内存损耗。

   * **Memory泳道** ：显示当前进程的物理内存使用情况，其度量方式包含：

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/ZqxiPpJ1RI-CNcmJPgeaJA/zh-cn_image_0000002821742887.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F4F77AB5EC24063575E32CFD90F6CCFEA81B783B132FB1732A548F867AD68D1) PSS：进程独占内存和按比例分配共享库占用内存之和。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/oR_cRP6WTGO1YCJ2GUb4sA/zh-cn_image_0000002821822927.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=E748790EEDD11FA1908CB8EC4D41434829D378FD15EAE5BF7318989E22CECCB5) RSS：进程独占内存和相关共享库占用内存之和。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/uSq_NM9RS9KCKOCJBIcOeQ/zh-cn_image_0000002821742931.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CCFE9648805CF5D50FC3BE864924E7E17BA7B9BEB63709631FADBAD6698C53F) USS：进程独占内存。

     默认只显示PSS的统计图，如需要查看USS或RSS，需要在Memory泳道的右上角点选相关数据类型。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/rN18p-LDQ2usxZNgap_L6A/zh-cn_image_0000002793022968.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D5C471A01C6296F6A8F3CDEE3C04DE109B385C1745F6AF2D5AAC5B8F9E50224)

     展开Memory泳道，子泳道展示的是按照内存类型将进程PSS值拆分开的各个维度的内存信息，类型包含ArkTS Heap/Native Heap/GL/Graph/Guard/AnonPage Other/FilePage Other/Dev/Stack/.hap/.so/.ttf。默认展示其中的五个子泳道，如要显示其他子泳道，可以点击主泳道的options标签并勾选其他泳道来查看。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/qSNe9K7KQ8S5EATO4aXYAg/zh-cn_image_0000002793022950.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=A30044E85C98ED356CE55A6663B939020F531B4BC5E50C2B8B073D2F11CEEBB8 "单击放大")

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

   * **ArkTS Allocation泳道** ：显示方舟虚拟机上的内存分配信息。该泳道默认不展示，如需录制该泳道数据，在录制前单击左上角菜单栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/j2rbSDH5QtiYRkM5ZxrV-g/zh-cn_image_0000002793022978.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=19FE146AABB66B97E5F004FC2DDC8A35A2688020957C11F79B35DA79C90C4A6E "单击放大")图标，勾选ArkTS Allocation泳道。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。该泳道即将下线，推荐使用Snapshot模板分析ArkTS内存泄漏。 说明
     >
     > 由于较大的性能开销可能导致卡顿/卡死问题，暂不支持同时录制ArkTS Allocation和Native Allocation两条泳道，以及ArkTS Allocation和Graphic Memory两条泳道。
   * **Native Allocation泳道** ：显示具体的Native内存分配情况，包括静态统计数据、分配栈、每层函数栈消耗的Native内存等信息。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。

     单击工具控制栏中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/hi7-9U2dRM69-3S9QFvXjw/zh-cn_image_0000002792863026.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=0527A90AFF2DB76FA465867FFDF28276849C7C6DDAB9A67E9C24F48B6B346C1B "单击放大")按钮，可以设置是否为统计模式、统计间隔、最小跟踪内存、回栈模式、JS回栈、JS回栈深度和Native回栈深度。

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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/0AM2zeFxRUqVoTVkx3NWEQ/zh-cn_image_0000002821822887.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5C4FACC03F0BE5ACC0581001E6618838A60C2E15FCE947C22A6173AB15C2143 "单击放大")
   * **Graphic Memory泳道** ：DevEco Studio 6.0.2 Beta1版本新增，显示图形渲染相关的内存分配情况。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。

     展开主泳道，包括Vulkan、OpenGL ES、OpenCL三条子泳道。其中Vulkan子泳道对应GPU_VK类型的内存分配数据，OpenGL ES子泳道对应GPU_GLES类型的内存分配数据，OpenCL子泳道对应GPU_CL类型的内存分配数据。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/emgmqxCxTOGxZ1aPcp7ZkQ/zh-cn_image_0000002792862988.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=478AB818ACB17598A0E88540D9766396582F68675050C4DEBE84491AB49B402C "单击放大")

3. 在目标泳道上长按鼠标左键并拖拽，框选要展示分析的时间段，Details区域中显示此时间段内指定类型的内存分析统计信息。

   * **Memory泳道** ：
     * 主泳道的详情区域显示当前框选时间段内各采样点的应用内存PSS总和，以及各种内存页面状态的内存占用总和。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/M1FWu1PZTmClxqPeNKliVg/zh-cn_image_0000002821742937.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF945CA827FA7BC5B98382B9B7BDE3246D81C23A68082FA3EAF147FD239A9F87 "单击放大")

     * 子泳道的详情区域显示该泳道所代表的内存类型的框选时间段内各采样点的PSS总和以及各种内存页面状态的实际占用情况。 注意
       >
       > Graph字段统计方式为：计算/proc/process_dmabuf_info节点下该进程使用的内存大小。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/U3B_hIulQj2Ibc1yPRcfZg/zh-cn_image_0000002792863032.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=E576472658136B20D2D8CEBC403AC61075FCCDA2495290428B01D3962FA22EA0 "单击放大")
   * **ArkTS Allocation泳道** ：显示被选择进程所使用的所有ArkTS内存总和，框选后展示此时段内录制到的所有方舟实例的对象分配信息。框选子泳道后显示当前框选时段内运行对象的内存使用情况，包括层级、对象自身内存大小、对象关联内存大小等。该泳道即将下线，推荐使用Snapshot模板分析ArkTS内存泄漏。

     "Details"区域中带![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/gcREa7VbTyCS6ubDysw9Ng/zh-cn_image_0000002792862984.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=63E7ED1E8BE1C3EFD491BC8227B94E2F0AC2057DF585CDADDEEDCCF9055A2732 "单击放大")标识的对象，表示其可以通过窗口访问。每个时段内已经释放的内存标记为灰色，未释放的内存标记为绿色。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/l3lzRB39RJWQ2cwf9fnWeA/zh-cn_image_0000002792863010.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3DECA0D5B70146B40FE9197647891D8C7B6B0BBCE5FB20841F0750F96D7B837 "单击放大")
   * **Native Allocation或Graphic Memory泳道** ：框选子泳道后显示具体的内存分配，包括静态统计数据、分配栈等。
     * Statistics区域中显示该段时间内的静态分配情况，包括分配方式（Malloc或Mmap）、总分配内存大小、总分配次数、尚未释放的内存大小、尚未释放次数、已释放的内存大小、已释放次数。 点击任意对象上的跳转按钮，可跳转至此类对象的详细占用/分配信息。当前统计模式下不支持跳转。

     * Call Trees区域显示线程的内存分配栈情况，包括函数地址或符号、分配大小、占比以及函数栈帧的类别等。单击任一行栈帧，"More"区域将显示经过该栈帧的分配内存最大的调用栈。
     * Allocations List显示内存分配的详细信息，包括内存块起始地址、时间戳、当前活动状态、大小、调用的库、调用库的具体函数、事件类型（与Statistics区域的分配方式对应）等。 说明
       >
       > 统计模式（Statistics Mode）开启后，不存在Allocations List信息。

       选择任一对象，右侧会展示与该对象相关的所有库和调用者。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/rrYYCSoUQVq29wdQjg3BCw/zh-cn_image_0000002821822929.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=B53D5D4C0E79FD6A7AE778536BFFAC8A1EAA67A0C0A7176A86B3DB4B231ED7BB "单击放大")

4. （可选）根据分析结果，双击可能存在问题的调用栈，跳转至相关代码。开发者可根据实际需要进行优化。

   > 说明
   >
   > Release应用暂不支持跳转到用户侧Native代码。

