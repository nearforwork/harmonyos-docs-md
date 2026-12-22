# 上架前体检

从DevEco Studio 6.0.0 Beta1版本开始，AppAnalyzer新增上架前体检，针对上架阻塞问题进行快速检测，提前发现可能影响上架的问题，检测完成之后可以选择上传检测结果，用于应用市场上架参考，提升上架效率。

## 前置操作

1. 通过以下任意一种方式，打开AppAnalyzer。
   * 点击菜单栏**Tools >** **AppAnalyzer**，打开AppAnalyzer页面。
   * 在编辑窗口右侧的工具栏，点击**AppAnalyzer** 或![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/6PJ2kxn-RnSUfYkyldxz-g/zh-cn_image_0000002810431072.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA88CAA1BF98385E7E07902846EAA5B6D54B72EF5A1CD84E79C8E2C9F93EEEEE)，打开AppAnalyzer页面。
2. 确保[DevEco Studio与真机设备已连接](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-run-device)，并对应用进行[签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing)。
3. 如果使用DevEco Studio 6.0.1版本，未配置Python环境时，请根据界面提示，下载Python及三方库。或者点击AppAnalyzer底部**Python 配置**按钮进行配置。

## 进行体检

### DevEco Studio 6.0.1 Beta1及以上版本

1. 在**AppAnalyzer** 页面，选择**上架前体检** ，点击预置的体检卡片，在弹框中选择待上架的产物和调试签名。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/QajePlWqQIm5j7Zf5_u-NQ/zh-cn_image_0000002838590983.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7AD4CA64134D2FAA1B2BD0631BD5C9181B17B5583548C019908A56AB3097972)
2. 该体检模式无法自定义测试方式和体检规则，默认勾选所有规则，这些规则是[规则体检](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-app-analyzer-all-rules)的子集。单击底部的**开始体检**按钮，等待AppAnalyzer完成构建、签名、安装等操作。
3. 安装完成后，根据提示登录账号，开始进行测试。在测试过程中，请保持连接的设备为解锁亮屏状态。
4. 测试完成后，查看测试报告如下。
   * 如果测试分数是100分，可点击右上角**Sync To AG** 按钮，确认弹框内容后点击**OK** ，上传本次的检测报告，用于应用市场上架参考。上传报告后，无法再次上传报告。 说明
     >
     > 如需上传报告，请在体检结束后上传，[历史报告](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-app-analyzer-history-reports)中无法上传报告。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/oksK3rBsTEyj8DA4jVibVw/zh-cn_image_0000002810431070.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=50490D9B38C10FF63ECAEC59B072D1B72F8E0D8627B3EA262D479A1277F8D656)
   * 如果测试分数不是100分，无法上传报告，可根据详情报告中的信息，对问题进行分析优化，详情报告的具体内容可参考[规则体检](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-app-analyzer-rules#li22241112508)。

   从DevEco Studio 6.0.2 Beta1版本开始，如果在体检中遇到问题，可点击报告右上角的**User Feedback**向我们反馈。

   从DevEco Studio 6.1.0 Release版本开始，支持导出报告，以实现报告的共享，具体可查看[导出报告](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-app-analyzer-history-reports#section78017171818)。

### DevEco Studio 6.0.1 Beta1以下版本

1. 在**AppAnalyzer** 页面，选择**上架前体检** ，弹出上架前检测配置的弹框，选择待上架的产物和调试签名。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/gxCbn_dMRFuzSGOs23Xjew/zh-cn_image_0000002838590981.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=C18CD8FF1FB43BDF5A132D497941A6012958250351FD342442B18C3C993898CE)
2. 该体检模式无法自定义测试方式、模块和体检规则，默认勾选所有规则，这些规则是[规则体检](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-app-analyzer-all-rules)的子集。单击底部的**开始**按钮，等待AppAnalyzer完成构建、签名、安装等操作。
3. 安装完成后，根据提示登录账号，开始进行测试。在测试过程中，请保持连接的设备为解锁亮屏状态。
4. 测试完成后点击**结束** 按钮停止测试任务，等待数据解析完成后，查看测试结果如下。
   * 如果测试分数是100分，可点击右上角**报告同步** 按钮，确认弹框内容后点击**OK** ，上传本次的检测报告，用于应用市场上架参考。上传报告后，无法再次上传报告。 说明
     >
     > 如需上传报告，请在体检结束后上传，[历史报告](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-app-analyzer-history-reports)中无法上传报告。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/6MmJX9AUQ8qLVAP_zaPUCw/zh-cn_image_0000002810431076.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3418DE34CF8C9DF08A51A2EFCBAE5AE6D5E06395B5F4914E45B9F1F839BF0A5)
   * 如果测试分数不是100分，无法上传报告，可根据详情报告中的信息，对问题进行分析优化，详情报告的具体内容可参考[规则体检](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-app-analyzer-rules#li131614342254)。

