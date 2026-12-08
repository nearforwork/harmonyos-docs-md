# 会话区

DevEco Profiler左侧为会话区，分为两个部分：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/iyv97oFHRSKGQPmtVSiKIg/zh-cn_image_0000002798751172.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4B5DB2FDD4C51145461325907B06688973BAA4E1CDC7734701142B7D3E3A06B "单击放大")

① 调优目标选择区域：选择被调优的设备、应用包及应用进程作为后续调优会话的分析对象。

② 会话列表区域：记录当前已创建的调优分析会话，每一个会话都会包含：会话的名称、会话当前状态、会话对应的录制时长信息。单击列表中的会话后，界面右侧数据区将显示其数据内容。
> 说明
>
> 会话录制完成出现![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/zV49ZrlGTcWccsv58XEF9Q/zh-cn_image_0000002827191097.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=96C51E4065668E67248792172AFBE696BF59D5C35D11F8044757428C5EC1AB3F)图标，表示数据处于解析状态，请耐心等待解析完成。

* **创建会话** ：点击会话列表![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/9wqxiehHSTKcRU_mh7zndQ/zh-cn_image_0000002827031143.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=862B23E80ACE487DE11E990C77F133D5548A3AF88ACBB9A00CED3DB02D1C3BAD)图标，在弹窗中选中任意模板，点击下方**新建会话** 按钮，即可创建出一个全新的会话。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/73YAhY4zRQ6S6xvb_R53xw/zh-cn_image_0000002827191103.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CD32F5CC9BDA52CB2E74F29460FB0B395F1526236CD4E87DFF63593514EF953 "单击放大")
* **数据导入** ：单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/I1p_c9tCSuq5SagcDF1jEg/zh-cn_image_0000002798751174.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=78A556577BDB40E576C1FE3889A610692C432CC7DE6800757BA72ACFCB6A432C)图标选择.insight文件，即可导入历史数据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/OOYTKitNS2e2PGOk4xxQCw/zh-cn_image_0000002827191101.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=3690BF69D79225BC1C504FAB166BEC9ACCA30CF87655AFC130462A8269F3C034 "单击放大")
* **数据导出** ：待数据解析完成后，会话便会进入数据展示状态，将数据可视化展示到右侧的数据区中。此时可以点击会话面板中出现的数据导出按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/ptAGuEOAReig8qq3ZDQ-GQ/zh-cn_image_0000002827191099.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DD9742A64D6ACA44FD7F818DCAAA4B946948F39EEA358D9BA7A0DAA54974510 "单击放大")，将录制到的数据导出到本地进行保存，借助这个能力，开发者可以方便地在团队内共享录制到的性能数据，也可以防止采集到的性能数据丢失。

