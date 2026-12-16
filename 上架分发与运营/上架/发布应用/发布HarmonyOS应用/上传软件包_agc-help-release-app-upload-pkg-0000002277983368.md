# 上传软件包

您需要先上传待发布的正式版本，以便在发布时能选择到对应的版本。上传时，HarmonyOS 开发者中心会对上传的包进行合法性检测，同时还提供了上架自检功能来助您提高应用审核通过率。

## 提交软件包

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，进入"应用管理"页面。
2. 左上角筛选要发布的应用。
3. 左侧导航选择"应用上架 > 软件包管理"，点击页面右上角的"上传"。
4. 在"上传包"窗口，先选择"使用场景"，然后点击"+"上传软件包。 若上传的软件包只用于测试发布，可以选择"仅测试"。若软件包需要在全网正式发布，请选择"测试和正式上架"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/jYKjUfUdQq6Lr77YSFhaOQ/zh-cn_image_0000002748610143.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=35A092463614E31CFCA2C604A6377FCFDE6EC4E7BBE960C20FE23CF0F65EA745)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/66iId4j6Qr2HEMu3ybE6Dw/zh-cn_image_0000002748610153.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=3314ED24B9731A4BEA79A5757B81D76132221D0DFE87885FB1A5E3C2938D5185)

## 合法性检测

HarmonyOS 开发者中心会对每个上传的包进行合法性检测，检测不通过的软件包不允许发布。您可以在软件包记录中查看合法性检测结果。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，进入"应用管理"页面。
2. 左上角筛选要发布的应用。
3. 左侧导航选择"应用上架 > 软件包管理"，查看软件包对应的"合法性"栏。
   * 已达标：表示软件包完全满足鸿蒙生态规范要求，可以提交上架。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/1MbQxNdVSlaWco98-4qjQA/zh-cn_image_0000002748530077.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7BFFF8C57AA8D473B25C9452D5B804EA09E5C2EE7E87520F25E6C00176B32DF)

     点击"报告"，可查看检测结果详情。如下图示例，已达标的软件包各个检查项结果均为"通过"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/uuteZt52RsiUHcX6jIvs2A/zh-cn_image_0000002719090170.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=41B74AEDA5521C4D83C4372583211BB26186EBD5AF4D374397209149127CDAAE)

   * 待优化：表示软件包允许提交上架，但仍存在一些问题可能导致后续被审核驳回，或者影响应用体验，建议进一步优化软件包。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/x9bF31pJTXmKugKjJVgckw/zh-cn_image_0000002718930248.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=B682F2E5456403F0F0CE272EE95B5E1AA8D509BBB1773D2EABBB80AC75B752F3)

     点击"报告"，可查看检测结果详情。如下图示例，"结果"列显示"告警"的检查项即为可优化项，"修改意见"列提供了解决措施。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/p6EaqB2_R-6BIl7xtyhreA/zh-cn_image_0000002748610151.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDA5CD52240E689A2B33DC338AEC78DC6AB77F08EE286F0EBC6CE28203E9D056)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/wYcWRqPGTuWo2yvD4hmqxg/zh-cn_image_0000002719090160.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD24ABFDF506A54AA729A9F8E04506DA53DA393E01AF7B0BD022C8CA04454CF2)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/87zxixW6RpWCD7kFKhIYFg/zh-cn_image_0000002719090152.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=9074A2869FA731F9D6D1093ACBD0F19637E422081EF89B3AF9D5640CDEFEBFDC)

     以上图鸿蒙生态规则检测项为例，按"修改意见"列提示，点击"详情"链接，打开错误详情报告页，根据建议修改即可。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/UyW_hCgiT3--ykbaaF4oHA/zh-cn_image_0000002718930234.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB0525258169D7098A4589AD7EE789211D9C5EDFA111CD6BDC6A34FAA8A3FB0C)

   * 不通过：表示软件包不满足上架基本要求，不允许上架。
     * 若"不通过"后显示错误码，如下图"993"，可点击错误码链接查看相关FAQ，根据FAQ提供的原因与建议进行修改。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/LloPCKf6ShWSPvKpuGJpVQ/zh-cn_image_0000002719090164.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F12FF2344C3A9AABCAA60DF74B156E3E2C7BE301EC5A7646568C842E00CFB82)

     * 若"不通过"后显示"报告"，可点击"报告"打开检测结果详情页。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/3rHmLpp4QTGDueAweInw7w/zh-cn_image_0000002718930244.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=157659F33936078D228FE70EF082F81A1266F00295A26A6A123339661B2AE577)

       如下图示例，"结果"列显示"不通过"的检查项即为必改问题，请根据"修改意见"列修改包。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/-nSGd3YLS6W4ZD3CY4wuDA/zh-cn_image_0000002748610155.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A08E79A637D25F36B11FDC3AB185BE1E25D312862C303B85817E3885CD325BA)

## （推荐）上架自检

为提高应用审核通过率，建议您使用上架自检功能。该功能使用热门移动终端设备，按照华为应用市场上架标准对应用进行兼容性、稳定性、性能、功耗、UX、隐私等测试，可帮助您提前发现和解决问题。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"应用管理"页面。
2. 左上角筛选要发布的应用。
3. 左侧导航选择"应用上架 > 软件包管理"，点击软件包"操作"列"启动自检"。 说明
   >
   > 每个应用同时只能进行2个上架自检任务（包含状态为"终止中"和"检测中"的任务）。自检启动后，可随时点击"终止自检"结束任务。若您在启动自检后删除了软件包，自检任务将继续执行，需等待自检任务结束才可以执行新的自检任务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/78CHr91vRgu4WYMYb_v00Q/zh-cn_image_0000002748530057.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7090D1C6A60C69FF635B01724C79A8CA8BCD2A3A21CE07AD657940F44A36CD7)
4. 在"上架自检"栏查看检测进度与结果。检测完成后，HarmonyOS 开发者中心将发送邮件通知您，您可以点击邮件中的"软件包管理"链接前往"软件包管理"页面查看检测结果。
   * 检测中：表示正在检测软件包。检测时长可能受终端设备数量和排队情况影响，请耐心等待。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/mu-WnHnLSHOAGIUbGMpWmA/zh-cn_image_0000002719090168.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=42F2EC4179DA0622171B89C1C23F3023E28510A2E9E1B3A4C2F68A59CBC2B695)

   * 通过：表示检测通过，可以提交上架。点击"报告"可查看详细的检测报告。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/u4soqKIrShyCJDkOevPlGA/zh-cn_image_0000002719090176.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D4E7A53AB5763BE24F47A78E377B54EDDEA436AFF527AF4B37655E33DD63F11)

   * 待优化：表示检测未通过。点击"报告"可查看详细的异常信息与日志等。若合法性检测通过、但上架自检未通过，不影响应用提交上架申请，但存在被审核驳回的风险，推荐您基于报告定位和修改问题。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/C15-ljfLQ4W4jFjtrlltHw/zh-cn_image_0000002748610135.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=88E42F0AF890F78BAA9C414131A1B859095DE85757DAEEEF84CA74D3AF04F062)

   * 系统异常：表示系统发生错误。点击"报告"可查看详细原因。如不展示"报告"，请点击"启动自检"重试。若还有疑问，请[联系客服](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/interactive/feedback/1/)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/dLNCScOjTxyUknFjQOb_zQ/zh-cn_image_0000002748610149.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A39DC146C43F3DB4E46DDEF67782A114E74B5241B1DDC4258949635DF579831)
   * 终止中：表示正在终止上架自检任务，请稍作等待。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/L3CBVWOoTLeTxFgfzPwV8Q/zh-cn_image_0000002719090172.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8A81E6A0F84721F992328B0081D9FE268201CF08AAA5D1B811C0A4384CAAE82)

   * 已终止：表示上架自检任务已终止，已终止任务无法恢复启动。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/ifxC720ETsS2n6vkHQo8qw/zh-cn_image_0000002748610139.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E19A14EF9A1C4F0711C61DE9E6361C994E8A4AEC73DA8B393DE22EDD187CFBA)

