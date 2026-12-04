# 应用上架审核稳定性驳回日志获取问题排查

**Q：应用上架因为稳定性等原因审核被驳回，应用如何获取到被驳回原因的日志来定位问题，HarmonyOS是否提供用来检测应用稳定性的工具？**

**A** ：处理方式如下：

* 在[互动中心](https://developer.huawei.com/consumer/cn/doc/doccenter-submission/50000-1#section7366111721215)查看是否有日志附件，若没有找到相关日志，可在互动中心召唤人工咨询[处理应用审核问题](https://developer.huawei.com/consumer/cn/doc/doccenter-submission/50000-1#section7366111721215)。
* [使用Deveco Testing进行稳定性测试](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-deveco-testing)，根据稳定性测试日志定位问题。
* 使用云测试进行[稳定性测试](https://developer.huawei.com/consumer/cn/doc/app/agc-help-cloudtest-stabilitytest-0000002254933876)，提供长时间遍历测试及随机测试，以检测应用在华为手机上的崩溃、冻屏、内存泄漏、进程（线程）限制、文件资源限制等稳定性问题。

