# 采集性能数据

## 前提条件

游戏性能调优工具已[设置采集要求](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-setting-0000002321517289)。

## 操作步骤

1. 在HiSmartPerf-Editor主界面左侧导航点击"游戏性能测试"。
2. 工具识别到手机设备上安装的应用后，您可以在搜索框内搜索或下拉选择待采集数据的游戏。 说明
   > * 若工具未识别手机安装的游戏，建议点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/Kv1HnSg2Sbi-0ogOPNu1FA/zh-cn_image_0000002348453780.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=37E13DF38C0314D36B9CA03DD8C3CA3C5CE2D40C1C69EF4FC19A4EB5B400F29E)实时刷新。
   > * 设备支持点击右下方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/o5fVxrNiSWiz3U7N12QAfQ/zh-cn_image_0000002382174181.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=782F2900AADBB3FEB70A603BC935FA27F0E6556A04BFA36BEE4A27CAEB796257)开启手机投屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/lOsx37NEQD2dLGZNfmr7EA/zh-cn_image_0000002780650596.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5703C59D675E4A0E64CE1CE3C47E3FD091FF937B39EFDACB3EFE484AE2B5B8C)
3. 点击"启动"，手机自动启动对应的游戏后，您可以手动进入到特定的游戏场景。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/BTjaAM9OS4OFbtIknFjGlw/zh-cn_image_0000002487500885.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=19EF15ADEBED151790978EE65FFFC8B81F0702DF7C23ECDD5D48D924995BF562)

4. 确保启动状态为"测试中"，点击"![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/Z0DgxdcHS2icXl1ERTSVtA/zh-cn_image_0000002348294012.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=210C7A7F9244E6DBBFFA196F3F6AD6D51149DFAB7D1F037F098B4835BDD3EA72)记录数据"即可开始采集游戏数据。如需采集当前运行的不同进程的性能数据，点击进程下拉框，选择不同进程（默认为Main process）即可切换。 说明
   > * 测试过程中如需抓帧，点击"抓帧"按钮即可开始抓取，显示抓帧完成后，可点击"查看帧文件"进行查看及分析。
   > * 查看帧文件需[测试设备连接Graphics Profiler工具](https://developer.huawei.com/consumer/cn/doc/Tools-Guides/frame-capture-0000001050701440#section53031221124)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/atSA0tbtTeiWPubQcbrAqA/zh-cn_image_0000002454421146.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A5EA7D15FEC612E53DB13C8317B2BDE3F76C64B048028E412867F5035D812F9)
5. 采集数据的过程中，您需在手机上进行游戏操作。若想停止采集，请手动点击"![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/HYr9Xuv-RJW9Zx5nuLXUjQ/zh-cn_image_0000002382174205.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A435D58C2B1AED9F1B45F04A2B1935E369511AE6D1715833164394E2C98B2C8)保存数据"结束。若想结束测试，请手动点击"测试中"结束。 说明
   > * 在生成测试报告的过程中请保持手机和工具的连接顺畅，否则报告可能会生成失败。
   > * 建议单次采集时长不超过30分钟，否则可能因为数据量过大造成报告生成失败。
   > * 采集实时数据的过程中可监控数据变化，采集后台数据的过程中则无法查看数据变化及其测试报告。
   > * 在测试过程中，您可以随时点击记录数据和保存数据来生成测试报告。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/7gKyZ_yLQQew2fitmPWZjg/zh-cn_image_0000002487420857.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=94D0FCF2AA8D970469612FE45FD9ABBD62FF358FA6B441A198C7CCFD4F23AE59)
6. 若[通用设置](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-setting-0000002321517289#section54291923471)的测试报告保存设置为**自动保存** **/自动上传** ，采集到的**数据项** 和**游戏截图** 将自动保存至本地并自动上传至云端。若设置为**询问保存/询问上传** ，您可以在弹出的"保存设置"窗口中决策是否保存至本地或上传至云端。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/1KLiiyJlS-anlBrkDZhh-A/zh-cn_image_0000002382174189.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=E850B87EB1E28B8137D9CCE78BE5BE43337D9C75EEF89DE8B0C2D57B0FA6D51F)

