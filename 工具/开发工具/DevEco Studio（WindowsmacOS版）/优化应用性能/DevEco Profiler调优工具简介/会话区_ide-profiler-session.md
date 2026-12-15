# 会话区

DevEco Profiler左侧为会话区，可以分为三个部分。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/QUwJgrDGRXWMLYTRpRxPQA/zh-cn_image_0000002821823619.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF33FC98420A1228654BF514A776DC6069808F28C668CB824BF03548985BDA1A "单击放大")

① 调优目标选择区域。用于选择设备及要分析的应用和进程。

② 会话列表区域。

* 记录当前已创建的调优分析会话，默认显示实时监控（Realtime Monitor）任务，每个会话包含：会话名称（图例中的"Launch"）、当前状态（图例中的"Recorded"）、录制时长（图例中的"7s 605ms"）；单击列表中会话后，右侧数据区将显示具体的数据内容；会话支持拖拽方式调整顺序。
* 录制/删除会话：将鼠标悬停在图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/PYUNXjpdT4uhl5Mg9pu1yQ/zh-cn_image_0000002793023686.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6895DC9BD67453C3246867596E7F4434DD06287463E6FE2EC015F83C23380E5)上，会话要观测的调优对象的基本信息会以Tooltip形式展示。点击右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/4prg5IoeR2CVnmojR70gqQ/zh-cn_image_0000002821823625.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=09CE7DE821FE0226CB5FAE50405BFFD14D1975FFF9C95D69B9167CA740B67CF9)/![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/Me2m4wuVRSWw9yuyKdS66w/zh-cn_image_0000002793023676.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7DE17A96EFD5725F62FCA5153DE77A795F0818EFD3333A1E9FE1B5F8712ECCB)按钮，开启/停止会话录制，开发者可以操作应用复现性能劣化场景；录制完成出现![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/gzICNvoqQDS7Nwm-_cBE_g/zh-cn_image_0000002793023684.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DCA694B072FDEF764520E696E2FE367B8234693E7AB7E5D3F760EE939801678)图标，表示数据处于解析状态，请等待解析完成。点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/cXQcJUw8RVazhqQSKwBmgw/zh-cn_image_0000002793023692.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=49A3D63E62D00934713C7115D7F1F1E8BB662A0E9C6981BB7BB064FF0D9B0474)将删除该会话。

> 说明
>
> * 仅成功录制或导入的session可长期存留在任务列表中；录制失败或未启动录制的session，在设备/应用切换时自动从任务列表中清除。

* 数据导出：待数据解析完成后，会话便会进入数据展示状态，将数据可视化展示到右侧的数据区中。此时可以点击会话面板中出现的数据导出按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/ynAGkeqfRhObU5RO2H0EuQ/zh-cn_image_0000002792863718.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=14BBD64C621E2E9ED858D6FC11C3332899C4CC71C2669E977E7841FADEC9F196)，将录制到的数据导出到本地进行保存，借助这个能力，开发者可以方便地在团队内共享录制到的性能数据，也可以防止采集到的性能数据丢失。
* 智慧调优：提供[智慧调优](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ai-profiler)功能![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/43eBhvpySy2lEffVQ84oHg/zh-cn_image_0000002821823633.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=B083D14450A1EA0F419073D138F442AF6EE86CA2D061D81032C6C636D9FC70C1 "单击放大")，支持通过自然语言交互，分析并解释当前实例或项目中存在的性能问题，帮助开发者快速定位影响性能的具体原因，目前支持对Launch、Frame、Allocation、Snapshot模板进行智慧调优分析。
* 查看会话：会话区存在活跃会话和历史会话两种，活跃会话可直接看到，历史会话需要点击**View Successful Sessions**查看，两种会话总数量不超过15个。开发者主动选择新的调优目标后，相关会话进入历史会话。历史会话中支持删除会话和数据导出。

③ 场景化模板选择区域。

* 创建会话：DevEco Profiler提供[Frame](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-frame)、[Launch](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-launch-overview)、[Snapshot](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-snapshot)、[Allocation](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-allocations)、[ArkUI](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-arkui-analysis)、[ComMemory](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-commemory)、[Energy](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-energy)、[ArkWeb](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-arkweb)、[Network](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-network)、[Concurrency](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-parallel-concurrency-analysis)、[GPU](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-gpu)、[Time](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-time)、[CPU](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-cpu)、[FileSystem](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-filesystem)等场景化分析模板，提供对不同性能问题场景的数据分析方案，选中任意模板图标，点击下方**Create Session**按钮，即可创建出一个全新的会话。
* 数据导入：在③场景化模板选择区域，点击**Open File**按钮，即可选择数据进行导入。当前支持导入.insight，.htrace， .ftrace，.heapsnapshot，.rawheap, .sys，.perfdata，.data，.nas（包含Native Allocation数据的文件），.txt（包含Native Allocation数据的文件），.acm文件，.zip（包含.htrace、.rawheap和.binpb文件，或只包含.htrace文件）。从26.0.1版本开始支持导入.zip文件。


* 配置Profiler缓存路径：在③场景化模板选择区域，点击左上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/Y6dqba55STaibD9e4dHBwA/zh-cn_image_0000002792863726.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=823E0B02AA503D0098911DECAD67435F6D9B099BB96C47C7C8E8654821B64473 "单击放大")设置按钮，设置Profiler缓存文件的保存路径。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/9kzAg0lmQYaZX8PlyXk19g/zh-cn_image_0000002821743621.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CEF15BD1D311865538154A7468414C0DDA3FFC5DCDE52D7B0B3D3A53F171325)

