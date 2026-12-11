# 采集性能数据

## 前提条件

游戏性能调优工具已[设置采集要求](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-setting-0000002321517289)。

## 操作步骤

1. 在HiSmartPerf-Editor主界面左侧导航点击"游戏性能测试"。
2. 工具识别到手机设备上安装的应用后，您可以在搜索框内搜索或下拉选择待采集数据的游戏。 说明
   > * 若工具未识别手机安装的游戏，建议点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/Kv1HnSg2Sbi-0ogOPNu1FA/zh-cn_image_0000002348453780.png?HW-CC-KV=V1&HW-CC-Date=20261211T004033Z&HW-CC-Expire=31536000000&HW-CC-Sign=660CAEC3D31AA1501C258B0D815A32F19EFA8BD4C3C4786B8CCAA44EEDCB3BA5)实时刷新。
   > * 设备支持点击右下方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/o5fVxrNiSWiz3U7N12QAfQ/zh-cn_image_0000002382174181.png?HW-CC-KV=V1&HW-CC-Date=20261211T004033Z&HW-CC-Expire=31536000000&HW-CC-Sign=C02ACDB1D4ABC35A569EA5E04799F2D141B4243C969847C04CE7C3C0B1F6C1FC)开启手机投屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/lOsx37NEQD2dLGZNfmr7EA/zh-cn_image_0000002780650596.png?HW-CC-KV=V1&HW-CC-Date=20261211T004033Z&HW-CC-Expire=31536000000&HW-CC-Sign=976D1B765830C00DB60C920B6ED7CF19AD6C0EC52663B13E9D09EF9420336A7F)
3. 点击"启动"，手机自动启动对应的游戏后，您可以手动进入到特定的游戏场景。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/BTjaAM9OS4OFbtIknFjGlw/zh-cn_image_0000002487500885.png?HW-CC-KV=V1&HW-CC-Date=20261211T004033Z&HW-CC-Expire=31536000000&HW-CC-Sign=993FDA254647148578842EDBA494EF0234388A0061E8BD0CFBAC6141FFFCDEA7)

4. 确保启动状态为"测试中"，点击"![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/Z0DgxdcHS2icXl1ERTSVtA/zh-cn_image_0000002348294012.png?HW-CC-KV=V1&HW-CC-Date=20261211T004033Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C1312926877C3F2B7B9E06DD78132B598B807C7980B3AFAEF238133D33D1909)记录数据"即可开始采集游戏数据。如需采集当前运行的不同进程的性能数据，点击进程下拉框，选择不同进程（默认为Main process）即可切换。 说明
   > * 测试过程中如需抓帧，点击"抓帧"按钮即可开始抓取，显示抓帧完成后，可点击"查看帧文件"进行查看及分析。
   > * 查看帧文件需[测试设备连接Graphics Profiler工具](https://developer.huawei.com/consumer/cn/doc/Tools-Guides/frame-capture-0000001050701440#section53031221124)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/atSA0tbtTeiWPubQcbrAqA/zh-cn_image_0000002454421146.png?HW-CC-KV=V1&HW-CC-Date=20261211T004033Z&HW-CC-Expire=31536000000&HW-CC-Sign=277A98DA6F68FE231A0F935640C08D7D7FB90783255141C63314612B43ABA300)
5. 采集数据的过程中，您需在手机上进行游戏操作。若想停止采集，请手动点击"![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/HYr9Xuv-RJW9Zx5nuLXUjQ/zh-cn_image_0000002382174205.png?HW-CC-KV=V1&HW-CC-Date=20261211T004033Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AE35DE4C4C0C21DE5821E6F1CE5087F4FFAD4E3564E78CF694B45E4F007A136)保存数据"结束。若想结束测试，请手动点击"测试中"结束。 说明
   > * 在生成测试报告的过程中请保持手机和工具的连接顺畅，否则报告可能会生成失败。
   > * 建议单次采集时长不超过30分钟，否则可能因为数据量过大造成报告生成失败。
   > * 采集实时数据的过程中可监控数据变化，采集后台数据的过程中则无法查看数据变化及其测试报告。
   > * 在测试过程中，您可以随时点击记录数据和保存数据来生成测试报告。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/7gKyZ_yLQQew2fitmPWZjg/zh-cn_image_0000002487420857.png?HW-CC-KV=V1&HW-CC-Date=20261211T004033Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD7DCFF9367B062F0DCF961FCF141B37F82B7D28D829E42BB6B2E3259ADB6DD1)
6. 若[通用设置](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-setting-0000002321517289#section54291923471)的测试报告保存设置为**自动保存** **/自动上传** ，采集到的**数据项** 和**游戏截图** 将自动保存至本地并自动上传至云端。若设置为**询问保存/询问上传** ，您可以在弹出的"保存设置"窗口中决策是否保存至本地或上传至云端。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/1KLiiyJlS-anlBrkDZhh-A/zh-cn_image_0000002382174189.png?HW-CC-KV=V1&HW-CC-Date=20261211T004033Z&HW-CC-Expire=31536000000&HW-CC-Sign=63536DC7CEAF6696A657EC792E024546529510FB33CA9ECDF180F0C38EFD4229)

