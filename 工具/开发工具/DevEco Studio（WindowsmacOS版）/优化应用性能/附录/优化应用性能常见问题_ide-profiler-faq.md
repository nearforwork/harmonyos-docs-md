# 优化应用性能常见问题

## Native Leaks泳道录制捕获的泄漏数据减少或丢失

**问题现象**

应用生命周期中，使用Allocation模板在当前会话录制ArkTS Snapshot泳道后，未重启应用在后续会话直接录制Native Leaks泳道，可能会导致捕获的泄漏数据减少或丢失问题。

**解决措施**

录制ArkTS Snapshot泳道后，需重启应用，再录制Native Leaks泳道。

## Allocation模板录制时，仅能录制Memory泳道数据，重启应用后应用的进程号不变

**问题现象**

使用Allocation模板录制时，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/dvuXZkn9TVqp-gL2W2T6fQ/zh-cn_image_0000002824684387.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FBF97B4AA0B80D225248F59AB0DB4954095E47AF79A1CF22EEAE4E72B404852)开启启动模式后，单击任务窗口左上角的 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/H71510OTS32zRkU8AXuOXA/zh-cn_image_0000002796204356.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF925460EEF688714D74C33C88F3283FA33CF6A2F06FFEF00DD470F3CC3422AE)或左侧的任务列表中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/MCru7ERBQSOJ1GL1H_bQKA/zh-cn_image_0000002796044412.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=63A13F418E8B3F35FA67613FBE89BF672E51D18185C6705F8871B57D25836F1F)，启动录制。当前仅能录制Memory泳道数据，不录制其它泳道数据；以及重启应用后，应用的进程号不变。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/cNdYSEMVST2B3BhITyq0Xw/zh-cn_image_0000002842005735.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3558E7274888168312E653E910365AE58CF76453CA6EB674A5ACCFFD91D56A4 "单击放大")

**可能原因**

启动录制时，应用会先退出[快启启动](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/js-apis-app-ability-hypersnapmanager)，再按常规方式启动，此时可正常抓取数据。当前启动录制时，应用未能退出快启模式，导致数据抓取失败。

**解决措施**

重启手机，或卸载并重新安装应用。

完成上述操作后，DevEco Profiler能够识别当前为录制数据场景，启动录制时，应用会退出快启启动（表现为每次启动应用后进程号发生改变），随后即可正常录制数据。

## 如何使用DevEco Code分析调优文件

从26.0.1版本开始，智慧调优功能下线，后续使用DevEco Code分析调优文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/eGNV013aRXCITD_-q_SrCw/zh-cn_image_0000002842014905.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=29C35C0E311BEF5370843F9E763FF8075AB15448392F4B5C09168F09506C9AA8 "单击放大")

参考下述步骤分析调优文件。

1. 导出调优文件。点击会话面板中出现的数据导出按钮，将录制到的数据导出到本地进行保存![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/4MIujuGMQcmBU9SAQjEcIA/zh-cn_image_0000002814055068.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=8796776DBB3DCE367A8A9F8EEC1E3DA98D4CC793113DFEC3D5C37A1111DB9BD4)，更多请参考：[性能调优工具简介](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-description)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/C-Y-z5bTQjOg3lCkB_hZ6Q/zh-cn_image_0000002813895086.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=03B109C029C1BE96256B1F2B75FBB31A5E09B0573BD52A1747DA3ED2FA10F4A0 "单击放大")
2. 安装并启动DevEco Code，具体请参考[DevEco Code使用文档](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-overview)。
3. 在DevEco Code终端交互界面中输入分析提示词，并向DevEco Code提供已导出的调优文件路径，即可启动智能分析。建议在提示词中明确文件路径、分析目标及期望输出，如：请分析D:/profiler/launch.insight性能调优文件，重点关注启动各阶段耗时，定位耗时异常的函数调用栈，并给出对应的代码优化建议。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/nC8e1RdAT7OriQdO5bD2SA/zh-cn_image_0000002842134905.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=33EB7FB0D65DB2E413016681701DFEC0AC2887613DB978BC830B8FD55EB3E148 "单击放大")

