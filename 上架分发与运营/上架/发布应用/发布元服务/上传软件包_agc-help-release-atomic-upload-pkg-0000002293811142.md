# 上传软件包

您需要先上传待发布的正式版本，以便在发布时能选择到对应的版本。上传时，HarmonyOS 开发者中心会对上传的包进行合法性检测，同时还提供了上架自检功能来助您提高应用审核通过率。

## 提交软件包

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"应用管理"页面。
2. 左上角筛选要发布的元服务。
3. 左侧导航选择"元服务上架 > 软件包管理"，点击页面右上角的"上传"。
4. 在"上传包"窗口，先选择"使用场景"，然后点击"+"上传软件包。 若上传的软件包只用于测试发布，可以选择"仅测试"。若软件包需要在全网正式发布，请选择"测试和正式上架"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/hh29ewW5QsWNdfOEwbGvog/zh-cn_image_0000002718929324.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=B240F51CFBE61841B8A213CAB6B0A20C2EB06FE11DCD0E196DE7D3B8DE403C17)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/qsYIdKZ3RUixxBtesxpaxw/zh-cn_image_0000002748529145.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=82E4389FFEDB5F83CD8605A4CB000BB5E336D357E4111BCCD8E8099A48C6540F)

## 合法性检测

HarmonyOS 开发者中心会对每个上传的包进行合法性检测，检测不通过的软件包不允许发布。您可以在软件包记录中查看合法性检测结果。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"应用管理"页面。
2. 左上角筛选要发布的元服务。
3. 左侧导航选择"元服务上架 > 软件包管理"，查看软件包对应的"合法性"栏。
   * 已达标：表示软件包完全满足鸿蒙生态规范要求，可以提交上架。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/fiulQhMsRk-DSTwGHTum7A/zh-cn_image_0000002718929344.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2EB082479C9577E40B3E4B3F7D3AB52E1BCF3F96E986083FD30484325E8A8DD)

     点击"报告"，可查看检测结果详情。如下图示例，已达标的软件包各个检查项结果均为"通过"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/_WXHYwecRtKfRGmQjjxLpA/zh-cn_image_0000002748609243.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDC0E856FA7E141B583F6249F884BEA507695D2BD79EFA3F88DDC5482CF23A8F)

   * 待优化：表示软件包允许提交上架，但仍存在一些问题可能导致后续被审核驳回，或者影响应用体验，建议进一步优化软件包。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/Y0mvBpI-TE-mPKIBRmzlew/zh-cn_image_0000002748529167.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B640FBAC4D275DB46C8FF64AD18D438B9CAFC7ABDD1B94B78B29DE1D820C0E0)

     点击"报告"，可查看检测结果详情。如下图示例，"结果"列显示"告警"的检查项即为可优化项，"修改意见"列提供了解决措施。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/WMKeOrm6ROi1bV_ms9Pl6w/zh-cn_image_0000002748609245.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=06DDA3232472BAF38A429CC145D117F004C9D1B78FA714578F0C895F24A2DDA5)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/MhgqyeGRQiCuUZndWGFz_w/zh-cn_image_0000002748529163.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=66DB2B35EDA4B97B86151F1BC8FF0C1F0910BCC922E5256F04616B6DC6831658)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/qzh9lIgCQdK363TU0RsdYA/zh-cn_image_0000002748609237.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF160FBD5F879F3B80AA9DFC2EF20AC4B7C192848D3B0CB100B65B0B6454C24A)

     以上图鸿蒙生态规则检测项为例，按"修改意见"列提示，点击"详情"链接，打开错误详情报告页，根据建议修改即可。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/MmyFW1rfSvWK7GIOj_bqlA/zh-cn_image_0000002719089246.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=17BDE86D4F7628B9A7B25A7F10E8C541F67746EAA5E5FEDDCC9FC3FC748EE88A)

   * 不通过：表示软件包不满足上架基本要求，不允许上架。
     * 若"不通过"后显示错误码，如下图"993"，可点击错误码链接查看相关FAQ，根据FAQ提供的原因与建议进行修改。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/z-OvxWRpQtCI9vCkDr2ZXA/zh-cn_image_0000002719089270.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0B8983B9147EA881D3AAD54C71E0252A670EC216D8DBF076C6AF8560D8AB8C4)

     * 若"不通过"后显示"报告"，可点击"报告"打开检测结果详情页。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/T0x5akBzRjS3MxYNFezwEg/zh-cn_image_0000002748609229.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=19517C79F35FC9BE6EA6C2423726C4AF48EA1B4E4F67AB8882B5ACAC1D969C72)

       如下图示例，"结果"列显示"不通过"的检查项即为必改问题，请根据"修改意见"列修改包。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/lKbQyyMMStml6dCfVwA3Ug/zh-cn_image_0000002719089266.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=424B2E9828746258C9AAF4F308896C271C3698910E4C243B246F68D48E6D7FC9)

## （推荐）上架自检

为提高元服务审核通过率，建议您使用上架自检功能。该功能使用热门移动终端设备，按照华为应用市场上架标准对元服务进行兼容性、稳定性、性能、功耗、UX、隐私等测试，可帮助您提前发现和解决问题。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"应用管理"页面。
2. 左上角筛选要发布的元服务。
3. 左侧导航选择"元服务上架 > 软件包管理"，点击软件包"操作"列"启动自检"。 说明
   >
   > 每个元服务同时只能进行2个上架自检任务（包含状态为"终止中"和"检测中"的任务）。自检启动后，可随时点击"终止自检"结束任务。若您在启动自检后删除了软件包，自检任务将继续执行，需等待自检任务结束才可以执行新的自检任务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/Q2p72BlITBmycKkbR_pO_Q/zh-cn_image_0000002748609241.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=01CE003E419820CF3F6A180E5497867F4006E7D302D3EB46F0B602E3151909E6)
4. 在"上架自检"栏查看检测进度与结果。检测完成后，HarmonyOS 开发者中心将发送邮件通知您，您可以点击邮件中的"软件包管理"链接前往"软件包管理"页面查看检测结果。
   * 检测中：表示正在检测软件包。检测时长可能受终端设备数量和排队情况影响，请耐心等待。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/fioGiD7jR2WyD64pbByknA/zh-cn_image_0000002718929352.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=FEC8BA15CECBE38C38C93B9157099AE959DEC9BB5C6E26C91B8A1D6453415568)

   * 通过：表示检测通过，可以提交上架。点击"报告"可查看详细的检测报告。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/TXtYZ95vT2WCNlnkVEg80w/zh-cn_image_0000002719089264.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B3ADBE484B2E05CB4D427C3B127B04C0387E6EF4956808AEC69E62D7E05C580)

   * 待优化：表示检测未通过。点击"报告"可查看详细的异常信息与日志等。若合法性检测通过、但上架自检未通过，不影响元服务提交上架申请，但存在被审核驳回的风险，推荐您基于报告定位和修改问题。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/XJEUAzLUQ7mRXbAIteebIg/zh-cn_image_0000002719089250.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=27E0795DF026189BC152325DC0BADCF964C718161C0F9D33D57001F7E6D4178E)

   * 系统异常：表示系统发生错误。点击"报告"可查看详细原因。如不展示"报告"，请点击"启动自检"重试。若还有疑问，请[联系客服](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/interactive/feedback/1/)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/3fFKOKolRfy0LBQQDZf_Ww/zh-cn_image_0000002718929338.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=8ACA42C71CC87E8D619712799D17B27A49AF000AC1F6165E6CBBA1E4EF1253BB)
   * 终止中：表示正在终止上架自检任务，请稍作等待。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/pRiKpR4HRLOB6ovrD_D98A/zh-cn_image_0000002719089252.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=889B6C22CC3C05A538E385CB595FABEBFEC021CC239CEC3B99148A296C92BDFE)

   * 已终止：表示上架自检任务已终止，已终止任务无法恢复启动。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/gEKwwU2FSZe_mG7G_LNFCg/zh-cn_image_0000002718929336.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=7611D019DADBDAD4C9864B53A8CC3F115BC05ED95B0F3A3D771A36382850ABB9)

