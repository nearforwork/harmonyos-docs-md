# 上传软件包

您需要先上传待发布的正式版本，以便在发布时能选择到对应的版本。上传时，HarmonyOS 开发者中心会对上传的包进行合法性检测，同时还提供了上架自检功能来助您提高应用审核通过率。

## 提交软件包

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，进入"应用管理"页面。
2. 左上角筛选要发布的应用。
3. 左侧导航选择"应用上架 > 软件包管理"，点击页面右上角的"上传"。
4. 在"上传包"窗口，先选择"使用场景"，然后点击"+"上传软件包。 若上传的软件包只用于测试发布，可以选择"仅测试"。若软件包需要在全网正式发布，请选择"测试和正式上架"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/jYKjUfUdQq6Lr77YSFhaOQ/zh-cn_image_0000002748610143.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9EEDDF2D3E00259A7FA5A6334537E756586BB9EB31B1A2CF63A80F645B08E15)

上传完成后，软件包管理页面会生成一条记录，展示软件包基本信息。

* 文件名：软件包文件名。
* 包名：应用包名，对应包内的bundleName字段。
* 版本（版本号）：版本名称与版本号，分别对应包内的versionNumber和versionCode字段。
* 构建版本：构建版本号，用于区分同一主版本下的不同测试子版本，对应包内的buildVersion字段。如包内无buildVersion字段，则显示"--"。
* 设备类型：支持的设备类型，对应包内的deviceTypes字段。
* 使用场景：传包时选择的使用场景。
* 上传时间：上传包的时间。
* 合法性：合法性检测结果，具体请参见[合法性检测](#section161521438134716)。
* 上架自检：上架自检结果，具体请参见[上架自检](#section15203163921310)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/66iId4j6Qr2HEMu3ybE6Dw/zh-cn_image_0000002748610153.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=780B5D6B05B879E15E206BA84AB1B7E01062DE83CB24D0E71049039DF54BD7CB)

## 合法性检测

HarmonyOS 开发者中心会对每个上传的包进行合法性检测，检测不通过的软件包不允许发布。您可以在软件包记录中查看合法性检测结果。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，进入"应用管理"页面。
2. 左上角筛选要发布的应用。
3. 左侧导航选择"应用上架 > 软件包管理"，查看软件包对应的"合法性"栏。
   * 已达标：表示软件包完全满足鸿蒙生态规范要求，可以提交上架。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/1MbQxNdVSlaWco98-4qjQA/zh-cn_image_0000002748530077.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=C15AA66474EC6A318BA75A55304451E9AAB2DC8A5EEBDC486FA84B08AE92E9F5)

     点击"报告"，可查看检测结果详情。如下图示例，已达标的软件包各个检查项结果均为"通过"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/uuteZt52RsiUHcX6jIvs2A/zh-cn_image_0000002719090170.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FF662903D930B3A8841B4831DAA135B73E47E7E419AA15CECFB4A65B39F886B)

   * 待优化：表示软件包允许提交上架，但仍存在一些问题可能导致后续被审核驳回，或者影响应用体验，建议进一步优化软件包。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/x9bF31pJTXmKugKjJVgckw/zh-cn_image_0000002718930248.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=27777B47971BC4286BAD9B2AABED3359B74C22898731B035127C194CB88BF4F4)

     点击"报告"，可查看检测结果详情。如下图示例，"结果"列显示"告警"的检查项即为可优化项，"修改意见"列提供了解决措施。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/p6EaqB2_R-6BIl7xtyhreA/zh-cn_image_0000002748610151.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=81500F1606A409BE411151A55CC63C918CA7A1A70863B2F2EEFE112E35C71A5A)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/wYcWRqPGTuWo2yvD4hmqxg/zh-cn_image_0000002719090160.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF0AF0DA8ED13263790496E2FF2081CDC5250542D201DA646E8DE0BFBA86C6AD)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/87zxixW6RpWCD7kFKhIYFg/zh-cn_image_0000002719090152.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=9ADAA2D72996FCFB18D9055E3DE04A8B434A2EEE96DC2A0506A1B7C80B872335)

     以上图鸿蒙生态规则检测项为例，按"修改意见"列提示，点击"详情"链接，打开错误详情报告页，根据建议修改即可。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/UyW_hCgiT3--ykbaaF4oHA/zh-cn_image_0000002718930234.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=127E53C911FEE9569EEEF8C4413B91BF524D5CAF94D7CC3F5AC6034ED47FA8AE)

   * 不通过：表示软件包不满足上架基本要求，不允许上架。
     * 若"不通过"后显示错误码，如下图"993"，可点击错误码链接查看相关FAQ，根据FAQ提供的原因与建议进行修改。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/LloPCKf6ShWSPvKpuGJpVQ/zh-cn_image_0000002719090164.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA2F4DFD6321A2F3D98FDFC82FABE29C2F5A4034B819B338987CEDF2B95DCC41)

     * 若"不通过"后显示"报告"，可点击"报告"打开检测结果详情页。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/3rHmLpp4QTGDueAweInw7w/zh-cn_image_0000002718930244.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BF0D54A09993C07993E5C09478858B25D399CD8CBC6716CD5B1620E15E7845D)

       如下图示例，"结果"列显示"不通过"的检查项即为必改问题，请根据"修改意见"列修改包。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/-nSGd3YLS6W4ZD3CY4wuDA/zh-cn_image_0000002748610155.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=054116CACEDC97F3634C830256FB53254A2EA10A53D662266AC7B2AC7E2E76E4)

## （推荐）上架自检

为提高应用审核通过率，建议您使用上架自检功能。该功能使用热门移动终端设备，按照华为应用市场上架标准对应用进行兼容性、稳定性、性能、功耗、UX、隐私等测试，可帮助您提前发现和解决问题。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"应用管理"页面。
2. 左上角筛选要发布的应用。
3. 左侧导航选择"应用上架 > 软件包管理"，点击软件包"操作"列"启动自检"。 说明
   >
   > 每个应用同时只能进行2个上架自检任务（包含状态为"终止中"和"检测中"的任务）。自检启动后，可随时点击"终止自检"结束任务。若您在启动自检后删除了软件包，自检任务将继续执行，需等待自检任务结束才可以执行新的自检任务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/78CHr91vRgu4WYMYb_v00Q/zh-cn_image_0000002748530057.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=EEFC90154CD82D56DC42BFEC66863CDA4F0F1C661624746D0240619283664CCC)
4. 在"上架自检"栏查看检测进度与结果。检测完成后，HarmonyOS 开发者中心将发送邮件通知您，您可以点击邮件中的"软件包管理"链接前往"软件包管理"页面查看检测结果。
   * 检测中：表示正在检测软件包。检测时长可能受终端设备数量和排队情况影响，请耐心等待。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/mu-WnHnLSHOAGIUbGMpWmA/zh-cn_image_0000002719090168.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E04F5F47F9DF648F36752220FB4CC3DC99D9A6C1DA4A4872CA3CA9144B977A9)

   * 通过：表示检测通过，可以提交上架。点击"报告"可查看详细的检测报告。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/u4soqKIrShyCJDkOevPlGA/zh-cn_image_0000002719090176.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=197DED628DA92CCF626F0A026FE59C50432D1BBE47763B65829589503B79DA4D)

   * 待优化：表示检测未通过。点击"报告"可查看详细的异常信息与日志等。若合法性检测通过、但上架自检未通过，不影响应用提交上架申请，但存在被审核驳回的风险，推荐您基于报告定位和修改问题。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/C15-ljfLQ4W4jFjtrlltHw/zh-cn_image_0000002748610135.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A054FE11CBC9597D6CCF0496EC6FB0C2B5B29AD604A4E98D1A9BF7D726E29CB)

   * 系统异常：表示系统发生错误。点击"报告"可查看详细原因。如不展示"报告"，请点击"启动自检"重试。若还有疑问，请[联系客服](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/interactive/feedback/1/)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/dLNCScOjTxyUknFjQOb_zQ/zh-cn_image_0000002748610149.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C1570D208B0EA021E823DE9BA178A5CF8BAEDC25FDAA77D727A7CB26C79B6C2)
   * 终止中：表示正在终止上架自检任务，请稍作等待。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/L3CBVWOoTLeTxFgfzPwV8Q/zh-cn_image_0000002719090172.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=705B82E843960321948423C8AE68872EE3EC2637213332F00E6782F56FA961A2)

   * 已终止：表示上架自检任务已终止，已终止任务无法恢复启动。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/ifxC720ETsS2n6vkHQo8qw/zh-cn_image_0000002748610139.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D366868943C93F7692D0EE9DCAE2CF9054287B440BA0838A0692ADAEE08DAF2)

