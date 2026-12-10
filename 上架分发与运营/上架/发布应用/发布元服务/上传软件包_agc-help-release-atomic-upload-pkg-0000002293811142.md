# 上传软件包

您需要先上传待发布的正式版本，以便在发布时能选择到对应的版本。上传时，HarmonyOS 开发者中心会对上传的包进行合法性检测，同时还提供了上架自检功能来助您提高应用审核通过率。

## 提交软件包

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"应用管理"页面。
2. 左上角筛选要发布的元服务。
3. 左侧导航选择"元服务上架 > 软件包管理"，点击页面右上角的"上传"。
4. 在"上传包"窗口，先选择"使用场景"，然后点击"+"上传软件包。 若上传的软件包只用于测试发布，可以选择"仅测试"。若软件包需要在全网正式发布，请选择"测试和正式上架"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/hh29ewW5QsWNdfOEwbGvog/zh-cn_image_0000002718929324.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=34B5CB7508B2F8C4FC9526255B16D7D6ACB8095561919E2A72DF54D39AEC5BD1)

上传完成后，软件包管理页面会生成一条记录，展示软件包基本信息。

* 文件名：软件包文件名。
* 包名：元服务包名，对应包内的bundleName字段。
* 版本（版本号）：版本名称与版本号，分别对应包内的versionNumber和versionCode字段。
* 构建版本：构建版本号，用于区分同一主版本下的不同测试子版本，对应包内的buildVersion字段。如包内无buildVersion字段，则显示"--"。
* 设备类型：支持的设备类型，对应包内的deviceTypes字段。
* 使用场景：传包时选择的使用场景。
* 上传时间：上传包的时间。
* 合法性：合法性检测结果，具体请参见[合法性检测](#section161521438134716)。
* 上架自检：上架自检结果，具体请参见[上架自检](#section15203163921310)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/qsYIdKZ3RUixxBtesxpaxw/zh-cn_image_0000002748529145.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=46F1EE840F342155BC9F7DDF8762E1CFA4634BC6B68BF53810648589D70E91D3)

## 合法性检测

HarmonyOS 开发者中心会对每个上传的包进行合法性检测，检测不通过的软件包不允许发布。您可以在软件包记录中查看合法性检测结果。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"应用管理"页面。
2. 左上角筛选要发布的元服务。
3. 左侧导航选择"元服务上架 > 软件包管理"，查看软件包对应的"合法性"栏。
   * 已达标：表示软件包完全满足鸿蒙生态规范要求，可以提交上架。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/fiulQhMsRk-DSTwGHTum7A/zh-cn_image_0000002718929344.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDD4FDFC1A2014405B122728CD5F3807A9E623CF22D54EDF61926CF56A0C64EA)

     点击"报告"，可查看检测结果详情。如下图示例，已达标的软件包各个检查项结果均为"通过"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/_WXHYwecRtKfRGmQjjxLpA/zh-cn_image_0000002748609243.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=4113550A421BAD68AD20B79842B69811099A455F55031D485DF7A6C507F10948)

   * 待优化：表示软件包允许提交上架，但仍存在一些问题可能导致后续被审核驳回，或者影响应用体验，建议进一步优化软件包。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/Y0mvBpI-TE-mPKIBRmzlew/zh-cn_image_0000002748529167.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E597B0073FB3651B0DAD1B21E358E9B2E826F3E202B70F921FFC9597646E024)

     点击"报告"，可查看检测结果详情。如下图示例，"结果"列显示"告警"的检查项即为可优化项，"修改意见"列提供了解决措施。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/WMKeOrm6ROi1bV_ms9Pl6w/zh-cn_image_0000002748609245.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=F59F1A0EFE1247B789995B3784732395A306D1BFAA81D90F6CDD2ABD5819B1F5)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/MhgqyeGRQiCuUZndWGFz_w/zh-cn_image_0000002748529163.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DA15AF58AD4A3FF9265BE2CEF5C8BC16F1DAA667B5784FE00A2897B11E32440)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/qzh9lIgCQdK363TU0RsdYA/zh-cn_image_0000002748609237.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BB18964CD5598F1865E090648C3F9E63A4EBF8B3DBDA548FFE71B9879E877BC)

     以上图鸿蒙生态规则检测项为例，按"修改意见"列提示，点击"详情"链接，打开错误详情报告页，根据建议修改即可。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/MmyFW1rfSvWK7GIOj_bqlA/zh-cn_image_0000002719089246.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EC3FB6603E3CC7252DD3C6040748BE245A8F7C628D42A42D175C65299184A20)

   * 不通过：表示软件包不满足上架基本要求，不允许上架。
     * 若"不通过"后显示错误码，如下图"993"，可点击错误码链接查看相关FAQ，根据FAQ提供的原因与建议进行修改。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/z-OvxWRpQtCI9vCkDr2ZXA/zh-cn_image_0000002719089270.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=398A49A74F774B15361D10D39C49E74E0D98DCF66D97B54AD4DAFE81FDA0B2D1)

     * 若"不通过"后显示"报告"，可点击"报告"打开检测结果详情页。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/T0x5akBzRjS3MxYNFezwEg/zh-cn_image_0000002748609229.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D420EFD4D8D5742D000D06C8A63BED608F2862C3D2D2BE015B030B4F7F7717E)

       如下图示例，"结果"列显示"不通过"的检查项即为必改问题，请根据"修改意见"列修改包。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/lKbQyyMMStml6dCfVwA3Ug/zh-cn_image_0000002719089266.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7BC8CB56081E2AFDD072FFE590E7FCFDBA2C6D13A86380B036DE91107D482C8)

## （推荐）上架自检

为提高元服务审核通过率，建议您使用上架自检功能。该功能使用热门移动终端设备，按照华为应用市场上架标准对元服务进行兼容性、稳定性、性能、功耗、UX、隐私等测试，可帮助您提前发现和解决问题。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"应用管理"页面。
2. 左上角筛选要发布的元服务。
3. 左侧导航选择"元服务上架 > 软件包管理"，点击软件包"操作"列"启动自检"。 说明
   >
   > 每个元服务同时只能进行2个上架自检任务（包含状态为"终止中"和"检测中"的任务）。自检启动后，可随时点击"终止自检"结束任务。若您在启动自检后删除了软件包，自检任务将继续执行，需等待自检任务结束才可以执行新的自检任务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/Q2p72BlITBmycKkbR_pO_Q/zh-cn_image_0000002748609241.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=9610055FF7DEE67A161C17731472B28F778934DC1733E76B621A88521A7A2F74)
4. 在"上架自检"栏查看检测进度与结果。检测完成后，HarmonyOS 开发者中心将发送邮件通知您，您可以点击邮件中的"软件包管理"链接前往"软件包管理"页面查看检测结果。
   * 检测中：表示正在检测软件包。检测时长可能受终端设备数量和排队情况影响，请耐心等待。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/fioGiD7jR2WyD64pbByknA/zh-cn_image_0000002718929352.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B2FC785DD2BCA52A922623EA9F168311F99EC5325CB2CD0F50F3428EB3AE359)

   * 通过：表示检测通过，可以提交上架。点击"报告"可查看详细的检测报告。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/TXtYZ95vT2WCNlnkVEg80w/zh-cn_image_0000002719089264.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD1462B722B2FD7ECEEF0E20A0759F67F889E429B84055CB1443086E2B2731F6)

   * 待优化：表示检测未通过。点击"报告"可查看详细的异常信息与日志等。若合法性检测通过、但上架自检未通过，不影响元服务提交上架申请，但存在被审核驳回的风险，推荐您基于报告定位和修改问题。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/XJEUAzLUQ7mRXbAIteebIg/zh-cn_image_0000002719089250.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=0406245C91C3B3E5AE064DA5BBBDD110F3E494925DDDC6FA7852AE326A4F2D6A)

   * 系统异常：表示系统发生错误。点击"报告"可查看详细原因。如不展示"报告"，请点击"启动自检"重试。若还有疑问，请[联系客服](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/interactive/feedback/1/)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/3fFKOKolRfy0LBQQDZf_Ww/zh-cn_image_0000002718929338.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=0900BA4FF592F17F3F30EA66B294E8D65157057B27512161E140EACB2F1754A9)
   * 终止中：表示正在终止上架自检任务，请稍作等待。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/pRiKpR4HRLOB6ovrD_D98A/zh-cn_image_0000002719089252.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BAE1988B469CF3BCF4C5BE2E81AB6A1FA44629DE03BE5763B9A8A8FC7B488C5)

   * 已终止：表示上架自检任务已终止，已终止任务无法恢复启动。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/gEKwwU2FSZe_mG7G_LNFCg/zh-cn_image_0000002718929336.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0AC5E3988282C51DEA9DD0E71D2B458A607E623760E1769D86B7EEAFD520EC2)

