# 采集性能数据

## 前提条件

游戏性能调优工具已[设置采集要求](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-setting-0000002321517289)。

## 操作步骤

1. 在HiSmartPerf-Editor主界面左侧导航点击"游戏性能测试"。
2. 工具识别到手机设备上安装的应用后，您可以在搜索框内搜索或下拉选择待采集数据的游戏。 说明
   > * 若工具未识别手机安装的游戏，建议点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/Kv1HnSg2Sbi-0ogOPNu1FA/zh-cn_image_0000002348453780.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=344A274EB8DA92867B607E7E69903686DF5C4E23F4BA9CF16E945194FF596F1A)实时刷新。
   > * 设备支持点击右下方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/o5fVxrNiSWiz3U7N12QAfQ/zh-cn_image_0000002382174181.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7CC74D45179D313EFDC7BD59DC89659CB58B32AF986381E9AFE31B3265496EE)开启手机投屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/lOsx37NEQD2dLGZNfmr7EA/zh-cn_image_0000002780650596.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F8CFC58D2D1C202F8FA356D050F93D5A1E4776A8014F55FAE692ACC9CE8B04C)
3. 点击"启动"，手机自动启动对应的游戏后，您可以手动进入到特定的游戏场景。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/BTjaAM9OS4OFbtIknFjGlw/zh-cn_image_0000002487500885.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=32E7228D0D45B04B51AB7CF6D18E677A762C28FE78DB57E681E4A3CCCF4B4A1B)

4. 确保启动状态为"测试中"，点击"![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/Z0DgxdcHS2icXl1ERTSVtA/zh-cn_image_0000002348294012.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=213D716166C821C65B01D6C8794114E98EEB13AF962A80C3FDF0184E6F14C3F8)记录数据"即可开始采集游戏数据。如需采集当前运行的不同进程的性能数据，点击进程下拉框，选择不同进程（默认为Main process）即可切换。 说明
   > * 测试过程中如需抓帧，点击"抓帧"按钮即可开始抓取，显示抓帧完成后，可点击"查看帧文件"进行查看及分析。
   > * 查看帧文件需[测试设备连接Graphics Profiler工具](https://developer.huawei.com/consumer/cn/doc/Tools-Guides/frame-capture-0000001050701440#section53031221124)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/atSA0tbtTeiWPubQcbrAqA/zh-cn_image_0000002454421146.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=C704CCED0EA1B452373A8C9BEA1014EF7A352830B777C49851DF904AE3313621)
5. 采集数据的过程中，您需在手机上进行游戏操作。若想停止采集，请手动点击"![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/HYr9Xuv-RJW9Zx5nuLXUjQ/zh-cn_image_0000002382174205.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=9ECE1FFCCEB444C20F54FAE3DCB465D26BBF0D5FE8BF805493B97513CBAEA517)保存数据"结束。若想结束测试，请手动点击"测试中"结束。 说明
   > * 在生成测试报告的过程中请保持手机和工具的连接顺畅，否则报告可能会生成失败。
   > * 建议单次采集时长不超过30分钟，否则可能因为数据量过大造成报告生成失败。
   > * 采集实时数据的过程中可监控数据变化，采集后台数据的过程中则无法查看数据变化及其测试报告。
   > * 在测试过程中，您可以随时点击记录数据和保存数据来生成测试报告。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/7gKyZ_yLQQew2fitmPWZjg/zh-cn_image_0000002487420857.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=B244C3138F46FDDC29076ED6186DED66B99395B3C4F4FE5DE405B88E3DF92F6E)
6. 若[通用设置](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-setting-0000002321517289#section54291923471)的测试报告保存设置为**自动保存** **/自动上传** ，采集到的**数据项** 和**游戏截图** 将自动保存至本地并自动上传至云端。若设置为**询问保存/询问上传** ，您可以在弹出的"保存设置"窗口中决策是否保存至本地或上传至云端。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/1KLiiyJlS-anlBrkDZhh-A/zh-cn_image_0000002382174189.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=F271C0C62EB335C2CA0DA5F007C37BABBB15F7B744F751B05FE19A64C6C66300)

