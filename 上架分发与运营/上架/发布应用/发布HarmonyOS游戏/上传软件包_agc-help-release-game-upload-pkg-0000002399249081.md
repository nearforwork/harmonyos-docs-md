# 上传软件包

您需要先上传待发布的正式版本，以便在发布时能选择到对应的版本。上传时，HarmonyOS 开发者中心会对上传的包进行合法性检测，同时还提供了上架自检功能来助您提高应用审核通过率。

## 前提条件

确保游戏软件包已符合上架要求。软件包要求请参见[准备游戏软件包](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-game-prepare-0000002406557837#section24731651195720)。

## 提交软件包

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，点击"应用管理"，左上角筛选待发布的游戏。
2. 左侧导航栏选择"分发 > 应用上架 > 软件包管理"，在右侧页面点击"上传"。
3. 在弹出的"上传包"窗口中，先选择使用场景，再点击"+"上传游戏软件包。
   * 若上传的游戏软件包用于全网正式发布，请选择"测试和正式上架"。
   * 若上传的游戏软件包仅用于测试发布，请选择"仅测试"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/ttOoHOtwQZehU0IAnltmeA/zh-cn_image_0000002748609857.png?HW-CC-KV=V1&HW-CC-Date=20261207T073831Z&HW-CC-Expire=31536000000&HW-CC-Sign=E280F3B364881FD2BAB114EBA4D386AB0AF289CD70AE30777E2BBF7ED1CA949A)

## 检测软件包的合法性

HarmonyOS 开发者中心会对每个上传的软件包进行合法性检测，检测不通过的游戏软件包不允许发布。

游戏软件包上传成功后，软件包管理页面会生成一条记录，您可以在"分发 > 应用上架 > 软件包管理"的"合法性"列查看合法性检测结果。

主要有如下3种检测结果。

### 已达标

表示游戏软件包满足规范要求，可以用于正式上架。

您可以点击"报告"查看详细的检测指标。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/BzQud3XBTQ6QrnTkbB4DQQ/zh-cn_image_0000002718929946.png?HW-CC-KV=V1&HW-CC-Date=20261207T073831Z&HW-CC-Expire=31536000000&HW-CC-Sign=31C1C72CB24B997CEDFC9288DB0B89DF587F65340454D43176098EC83E0ADEE1)

如下图示例，已达标的软件包各个检查项结果均为"通过"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/UVm7bAugQdSUyjZeAWGcSw/zh-cn_image_0000002719089856.png?HW-CC-KV=V1&HW-CC-Date=20261207T073831Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7C2F135ADDFE930D1EA7C2B40D7257088AC0C2636D6027BAE08C9F1925E8C8E)

### 待优化

表示游戏软件包可以用于正式上架，但仍存在一些问题可能导致后续审核被驳回，或者影响游戏体验。

建议点击"报告"查看详细的检测报告。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/RU1I4aR7R7qv8S1ZIsIR9g/zh-cn_image_0000002748529771.png?HW-CC-KV=V1&HW-CC-Date=20261207T073831Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1FB5FEA281E8E57D37A4DF93FC43B175179709405DEDB5D202F874FA96BCA20)

如下图所例，"结果"列显示"告警"的检查项即为可优化项，"修改意见"列提供了解决措施。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/a8WAQS1ZQLS1PHBv4nXVxg/zh-cn_image_0000002719089860.png?HW-CC-KV=V1&HW-CC-Date=20261207T073831Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CCF063B9B5E1F0F1084B632D0020DB921D1A05E6421A9596EF378375FB793E0)

以"鸿蒙生态规则检测"项为例，按"修改意见"列提示，点击"详情"链接，打开错误详情报告页，根据建议修改即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/YGiZJFWcRuCy9h4HNg4N0g/zh-cn_image_0000002748529773.png?HW-CC-KV=V1&HW-CC-Date=20261207T073831Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F20C1B120BCA5CE58200B92D25B75B4DB7084985D7170CE37A2F7BE9C3BF846)

### 不通过

表示游戏软件包不满足上架要求，不允许用于正式上架。

* 情况一："不通过"后展示错误码，请点击错误码查看对应FAQ，并根据FAQ提供的原因与建议进行修改。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/fURaBVFcS0mL2JWIQQroIA/zh-cn_image_0000002718929944.png?HW-CC-KV=V1&HW-CC-Date=20261207T073831Z&HW-CC-Expire=31536000000&HW-CC-Sign=D28401DB5F0D9E84C751E46B83ECD4384D67F4F973BAE3F9DDB9F3F22077F87E)

* 情况二："不通过"后展示"报告"，请点击"报告"查看详细的检测报告。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/y_P3iGfWSimjCNrVEz2mhA/zh-cn_image_0000002748609837.png?HW-CC-KV=V1&HW-CC-Date=20261207T073831Z&HW-CC-Expire=31536000000&HW-CC-Sign=82533975A7F59EBD48FDD1533AA84AEC311B9A1D2BB02FEA244A5A2BD16077C5)

  如下图所示，根据检测报告进一步修改游戏软件包，并在修改后重新上传游戏软件包。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/7rZoMN2aTByS8Xcn6beoIQ/zh-cn_image_0000002719089862.png?HW-CC-KV=V1&HW-CC-Date=20261207T073831Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB2D4FB0DC139332A9E62D1077ACE5CEEFD7A28B660E46ED410F3E54662BB3AC)

## （推荐）使用上架自检功能

为了提高游戏审核的通过率，建议使用"上架自检"检测功能，该功能按照华为应用市场的上架标准，在热门移动终端设备上测试游戏软件包的兼容性、稳定性、性能、功耗、UX等，可帮助游戏软件包提前发现问题。 说明
>
> 每个游戏同时只能进行1个自检任务。若您在启动自检后删除了软件包，该自检任务依旧计入次数额度，直至自检任务结束。

1. 点击"操作"列的"启动自检"，执行"上架自检"检测功能。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/w_liN3lIRgOBavCGUR3hPg/zh-cn_image_0000002748529785.png?HW-CC-KV=V1&HW-CC-Date=20261207T073831Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FA544D51D9A1363B5D3C2A4851DA2EBC925C82766617B052E6C01CF018A4D54)

2. 启动检测后，可在"上架自检"列查看检测进度与结果。
   * **检测中**

     表示正在检测游戏软件包。检测时长可能受终端设备数量和排队情况影响，请耐心等待。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/haYRDQi2RZyudtUXRaYSDg/zh-cn_image_0000002719089876.png?HW-CC-KV=V1&HW-CC-Date=20261207T073831Z&HW-CC-Expire=31536000000&HW-CC-Sign=D208DAA073F3B2D1D5DBE2950450840CC9F4F34B6082CAD999EBA3B4B988CFFE)
   * **通过**

     表示游戏软件包检测通过，可以用于正式上架。

     您可以点击"报告"查看详细的检测报告。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/fHyt1ugoT9SHxn433kDx3A/zh-cn_image_0000002718929952.png?HW-CC-KV=V1&HW-CC-Date=20261207T073831Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3ADC043A3E80F11186055B79EE91367DAF67479B9641F4C9A2A9DB0EA960B78)
   * **待优化**

     表示检测未通过。

     若"合法性"检测通过，但"上架自检"检测未通过，该游戏软件包可以用于正式上架，但存在审核被驳回的风险。

     建议点击"报告"查看详细的检测报告，进一步优化游戏软件包，并在优化后重新上传软件包。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/VCKruoYlQ-qecXM8MVKc-g/zh-cn_image_0000002719089858.png?HW-CC-KV=V1&HW-CC-Date=20261207T073831Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9CF148BE89640D1DCF185FD4EC7DADA8EBD2903134DB71C96B2DBA3D43333EA)
   * **系统异常**

     表示系统发生错误。

     您可以点击"报告"查看详细原因。若不展示"报告"，请点击"启动自检"重试。若还有疑问请[联系客服](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/interactive/feedback/1/)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/z-qbkwctTdeui0CEUyShbg/zh-cn_image_0000002748609839.png?HW-CC-KV=V1&HW-CC-Date=20261207T073831Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1ECFEE5037BA7082616E6D7ED0ED4A1CA5976C0BE3BC089CD25D63D9955393F)

