# 优化应用性能常见问题

## Native Leaks泳道录制捕获的泄露数据减少或丢失

**问题现象**

应用生命周期中，使用Allocation模板在当前会话录制ArkTS Snapshot泳道后，未重启应用在后续会话直接录制Native Leaks泳道，可能会导致捕获的泄露数据减少或丢失问题。

**解决措施**

录制ArkTS Snapshot泳道后，需重启应用，再录制Native Leaks泳道。

## Allocation模板录制时，仅能录制Memory泳道数据，重启应用后应用的进程号不变

**问题现象**

使用Allocation模板录制时，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/sXbqPvoSSo6AoI10GRd50w/zh-cn_image_0000002824684387.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=6982EBB2BFD092C94E96AB049F89609C781B385B386AB7EDCB03427C6AD05329)开启启动模式后，单击任务窗口左上角的 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/gINCaGf1Qna6AvmvL8OzuA/zh-cn_image_0000002796204356.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=458A29DF068A5512BBC96397301BC17628173B91FE951BF1CD5728D7912B7E7A)或左侧的任务列表中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/xW5q-T87SweL4pbj5QJQ0w/zh-cn_image_0000002796044412.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0580E8F9886FB67B0B0BEAD27794266CE79360977A65AA6A518DD203B8F2904)，启动录制。当前仅能录制Memory泳道数据，不录制其它泳道数据；以及重启应用后，应用的进程号不变。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/YeEI53UUQuuARlYlKbMX3g/zh-cn_image_0000002824564397.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=056A1A7FF5FDC7962A1FB94947B7B21927F7F2BCC4ECEE0A418182D25B467882 "单击放大")

**可能原因**

启动录制时，应用会先退出[快启启动](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/js-apis-app-ability-hypersnapmanager)，再按常规方式启动，此时可正常抓取数据。当前启动录制时，应用未能退出快启模式，导致数据抓取失败。

**解决措施**

重启手机，或卸载并重新安装应用。

完成上述操作后，DevEco Profiler能够识别当前为录制数据场景，启动录制时，应用会退出快启启动（表现为每次启动应用后进程号发生改变），随后即可正常录制数据。

