# 如何获取和查看DevEco Testing稳定性测试日志

## 问题现象

使用DevEco Testing进行稳定性测试，执行完成后如何获取和查看稳定性测试日志？

## 解决方案

[稳定性基础质量测试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/stability-testing#section1661194962815)日志存在于hilog和faultlog日志中，其中faultlog为Crash时的堆栈日志，hilog是这整个运行过程中的全量日志。

1. 稳定性测试获取日志途径：
   * 稳定性测试报告中检测异常项，详细日志点击查看，如图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/SrUMt-5MQ8uBWv1UHgcjrg/zh-cn_image_0000002632552628.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=701D69893EB96B9610B16D750D560A900B35B617FE2D5E23DD58F30984C4F3CF "点击放大")

   * 日志详情-定位日志，点击查看，跳转到对应日志，如图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/IGm9SlumTD-pjrY15bDL8g/zh-cn_image_0000002663031767.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2A040AC651CABB3599F15D32DF72495881A8AFABA9550177D69E4F17C416FB9 "点击放大")

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/JZuzQuoETNOI-rtZOmes5A/zh-cn_image_0000002662871817.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B17DBA923BE59256292145EC05114FC65518AC455C9FBB687A141419BE91677 "点击放大")
   * DevEco Testing稳定性测试，发生内存泄漏，如需获取profiler日志，需要执行测试前在"开发者选项"中打开"系统资源泄漏日志"开关（打开或关闭开关均需重启设备），参考[订阅资源泄漏事件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hiappevent-watcher-resourceleak-events-arkts#步骤二订阅资源泄漏事件)。
2. 稳定性日志分析： 稳定性分析将稳定性划分为地址越界、资源泄漏、应用冻屏（AppFreeze）和应用崩溃四大类。分析方法可参考文档[稳定性分析](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-analysis)。

