# 优化应用性能常见问题

## Native Leaks泳道录制捕获的泄露数据减少或丢失

**问题现象**

应用生命周期中，使用Allocation模板在当前会话录制ArkTS Snapshot泳道后，未重启应用在后续会话直接录制Native Leaks泳道，可能会导致捕获的泄露数据减少或丢失问题。

**解决措施**

录制ArkTS Snapshot泳道后，需重启应用，再录制Native Leaks泳道。

## Allocation模板录制时，仅能录制Memory泳道数据，重启应用后应用的进程号不变

**问题现象**

使用Allocation模板录制时，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/gmPCuDRnSDyzZ7ktblGEaQ/zh-cn_image_0000002824684387.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B19FD58FE51C1F2708A9B695BDDF7F0C9AB2AFA530DDF503F2FBBBBF8681300)开启启动模式后，单击任务窗口左上角的 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/IRbMA1rrR3iasx-5034YYQ/zh-cn_image_0000002796204356.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DF17A2CBC7C16EEDF4419E25ABA55F1AB999C082A4EF35397879D3DCE7A2F67)或左侧的任务列表中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/tfKMMhO7TpqLElRaBT8dAg/zh-cn_image_0000002796044412.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB7F56794FC1740278F921AC5D090DA18EEBE01BEBA25FA46E2E87D2C86B631F)，启动录制。当前仅能录制Memory泳道数据，不录制其它泳道数据；以及重启应用后，应用的进程号不变。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/ZF--0a7mSRudGACh4PyDWQ/zh-cn_image_0000002824564397.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=8274BED4EE161EA99B8BD3BCFC1564641B9B0C6531EFDCC4E29BEFC7FB5DCB25 "单击放大")

**可能原因**

启动录制时，应用会先退出[快启启动](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/js-apis-app-ability-hypersnapmanager)，再按常规方式启动，此时可正常抓取数据。当前启动录制时，应用未能退出快启模式，导致数据抓取失败。

**解决措施**

重启手机，或卸载并重新安装应用。

完成上述操作后，DevEco Profiler能够识别当前为录制数据场景，启动录制时，应用会退出快启启动（表现为每次启动应用后进程号发生改变），随后即可正常录制数据。

