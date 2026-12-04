# 上传软件包

您需要先上传待发布的正式版本，以便在发布时能选择到对应的版本。上传时，HarmonyOS 开发者中心会对上传的包进行合法性检测，同时还提供了上架自检功能来助您提高应用审核通过率。

## 提交软件包

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"应用管理"页面。
2. 左上角筛选要发布的元服务。
3. 左侧导航选择"元服务上架 > 软件包管理"，点击页面右上角的"上传"。
4. 在"上传包"窗口，先选择"使用场景"，然后点击"+"上传软件包。 若上传的软件包只用于测试发布，可以选择"仅测试"。若软件包需要在全网正式发布，请选择"测试和正式上架"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/hh29ewW5QsWNdfOEwbGvog/zh-cn_image_0000002718929324.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=566289A164167AADE56565478C68911E348BF191D60DFA0C0875C80663E37FBA)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/qsYIdKZ3RUixxBtesxpaxw/zh-cn_image_0000002748529145.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFC8D170BDD6E0ECA2D914CD77590DC5014E1E87994B9C0387CA20C5A20DF65A)

## 合法性检测

HarmonyOS 开发者中心会对每个上传的包进行合法性检测，检测不通过的软件包不允许发布。您可以在软件包记录中查看合法性检测结果。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"应用管理"页面。
2. 左上角筛选要发布的元服务。
3. 左侧导航选择"元服务上架 > 软件包管理"，查看软件包对应的"合法性"栏。
   * 已达标：表示软件包完全满足鸿蒙生态规范要求，可以提交上架。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/fiulQhMsRk-DSTwGHTum7A/zh-cn_image_0000002718929344.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=269948013B51051B96FD71DA6A465143DC6B4130A43C6A458A9143598C8E549A)

     点击"报告"，可查看检测结果详情。如下图示例，已达标的软件包各个检查项结果均为"通过"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/_WXHYwecRtKfRGmQjjxLpA/zh-cn_image_0000002748609243.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=75F6D82F5C40A0098C2D84617909AABEE57763D05BEA7258240C7C1D8E8E95D6)

   * 待优化：表示软件包允许提交上架，但仍存在一些问题可能导致后续被审核驳回，或者影响应用体验，建议进一步优化软件包。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/Y0mvBpI-TE-mPKIBRmzlew/zh-cn_image_0000002748529167.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=D360C48F381DEDC76D1A085FBC9AC674848FCFEDE8DB9C2DD9B2D11305BF81B8)

     点击"报告"，可查看检测结果详情。如下图示例，"结果"列显示"告警"的检查项即为可优化项，"修改意见"列提供了解决措施。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/WMKeOrm6ROi1bV_ms9Pl6w/zh-cn_image_0000002748609245.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=00F13632A66E466B3F990574E07E51E5BB7DF27FF8869DDF10E6E03E32398AD5)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/MhgqyeGRQiCuUZndWGFz_w/zh-cn_image_0000002748529163.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E1CECF1E9E8D297783B27A9730AF992E4D46DBEC401E05C76B4E12190EB8AAF)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/qzh9lIgCQdK363TU0RsdYA/zh-cn_image_0000002748609237.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=9772A80D4125A342FA316E13F9B7C1D330381733600C8E3F891091F49D17A61F)

     以上图鸿蒙生态规则检测项为例，按"修改意见"列提示，点击"详情"链接，打开错误详情报告页，根据建议修改即可。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/MmyFW1rfSvWK7GIOj_bqlA/zh-cn_image_0000002719089246.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=79FCCDCE38EC6C3EF6E35EBB5EF579A4D0B0E907A6370F8B6AED98D1800DE0A4)

   * 不通过：表示软件包不满足上架基本要求，不允许上架。
     * 若"不通过"后显示错误码，如下图"993"，可点击错误码链接查看相关FAQ，根据FAQ提供的原因与建议进行修改。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/z-OvxWRpQtCI9vCkDr2ZXA/zh-cn_image_0000002719089270.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA3A5FDDA9483F11214FB7C8437D7809FFAABF328FB64E3A1F48225DA4F8F34E)

     * 若"不通过"后显示"报告"，可点击"报告"打开检测结果详情页。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/T0x5akBzRjS3MxYNFezwEg/zh-cn_image_0000002748609229.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=73AFE396DA8A04BAB3FFAA72888FE53B5EDFAC3B80EBDE989BBF81818EBC6413)

       如下图示例，"结果"列显示"不通过"的检查项即为必改问题，请根据"修改意见"列修改包。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/lKbQyyMMStml6dCfVwA3Ug/zh-cn_image_0000002719089266.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=93D2C445E8FB29741A2B722E0C11E9FE63C647E235B7902C7AB818A543310064)

## （推荐）上架自检

为提高元服务审核通过率，建议您使用上架自检功能。该功能使用热门移动终端设备，按照华为应用市场上架标准对元服务进行兼容性、稳定性、性能、功耗、UX、隐私等测试，可帮助您提前发现和解决问题。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"应用管理"页面。
2. 左上角筛选要发布的元服务。
3. 左侧导航选择"元服务上架 > 软件包管理"，点击软件包"操作"列"启动自检"。 说明
   >
   > 每个元服务同时只能进行2个上架自检任务（包含状态为"终止中"和"检测中"的任务）。自检启动后，可随时点击"终止自检"结束任务。若您在启动自检后删除了软件包，自检任务将继续执行，需等待自检任务结束才可以执行新的自检任务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/Q2p72BlITBmycKkbR_pO_Q/zh-cn_image_0000002748609241.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=F64C9A49F2D9A9D60A7970CA087AD0253993FA56113B5F1170760668EF1C4C40)
4. 在"上架自检"栏查看检测进度与结果。检测完成后，HarmonyOS 开发者中心将发送邮件通知您，您可以点击邮件中的"软件包管理"链接前往"软件包管理"页面查看检测结果。
   * 检测中：表示正在检测软件包。检测时长可能受终端设备数量和排队情况影响，请耐心等待。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/fioGiD7jR2WyD64pbByknA/zh-cn_image_0000002718929352.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=3392F4ADFFE4BB72AD0D346F726E069DF0BA1CDE6F433749E790E94B1419FC6F)

   * 通过：表示检测通过，可以提交上架。点击"报告"可查看详细的检测报告。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/TXtYZ95vT2WCNlnkVEg80w/zh-cn_image_0000002719089264.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=47598254EF9E268797463AC95D25047656F82BA2A2506BA65262DF3F02BF07C7)

   * 待优化：表示检测未通过。点击"报告"可查看详细的异常信息与日志等。若合法性检测通过、但上架自检未通过，不影响元服务提交上架申请，但存在被审核驳回的风险，推荐您基于报告定位和修改问题。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/XJEUAzLUQ7mRXbAIteebIg/zh-cn_image_0000002719089250.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A0D31EF996CD4D73748D1782AA365B9FC255A790B76B1C0230A4770D61588C1)

   * 系统异常：表示系统发生错误。点击"报告"可查看详细原因。如不展示"报告"，请点击"启动自检"重试。若还有疑问，请[联系客服](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/interactive/feedback/1/)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/3fFKOKolRfy0LBQQDZf_Ww/zh-cn_image_0000002718929338.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=A65715E66E162B594A510F4EF8398EC4AC5F0873506908DE6B09C2D75DC08684)
   * 终止中：表示正在终止上架自检任务，请稍作等待。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/pRiKpR4HRLOB6ovrD_D98A/zh-cn_image_0000002719089252.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=D82F85AF63A59750D7EC7B61A084B5C3FEAA628A795C4C062E05F94EC8896CE7)

   * 已终止：表示上架自检任务已终止，已终止任务无法恢复启动。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/gEKwwU2FSZe_mG7G_LNFCg/zh-cn_image_0000002718929336.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB116DDD7D9EE0A72432E70614999D43D4A613B86BF8D08513D1016EEF809A73)

