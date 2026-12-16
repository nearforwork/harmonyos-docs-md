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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/ttOoHOtwQZehU0IAnltmeA/zh-cn_image_0000002748609857.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=72D3E65D6108E2101E3B130D7B587B169531A363048530B7483A22B87AB26AA4)

## 检测软件包的合法性

HarmonyOS 开发者中心会对每个上传的软件包进行合法性检测，检测不通过的游戏软件包不允许发布。

游戏软件包上传成功后，软件包管理页面会生成一条记录，您可以在"分发 > 应用上架 > 软件包管理"的"合法性"列查看合法性检测结果。

主要有如下3种检测结果。

### 已达标

表示游戏软件包满足规范要求，可以用于正式上架。

您可以点击"报告"查看详细的检测指标。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/BzQud3XBTQ6QrnTkbB4DQQ/zh-cn_image_0000002718929946.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=87550BC1541FB5666524C7ADBAB897520F21A451C507D02A97C1F946D596E18F)

如下图示例，已达标的软件包各个检查项结果均为"通过"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/UVm7bAugQdSUyjZeAWGcSw/zh-cn_image_0000002719089856.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D9C9F04B07B5CF88DA9C9790FF3C9B60A37E37C3049BD07761D22042B9CFBA8)

### 待优化

表示游戏软件包可以用于正式上架，但仍存在一些问题可能导致后续审核被驳回，或者影响游戏体验。

建议点击"报告"查看详细的检测报告。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/RU1I4aR7R7qv8S1ZIsIR9g/zh-cn_image_0000002748529771.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9A1D7238F1B0BE50C606E1A13CC499282B481B172C8969785066B290CA95685)

如下图所例，"结果"列显示"告警"的检查项即为可优化项，"修改意见"列提供了解决措施。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/a8WAQS1ZQLS1PHBv4nXVxg/zh-cn_image_0000002719089860.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=98E3E3F76C877400078E12089FC023A003E5D659100C5068A722FED3AF9140C4)

以"鸿蒙生态规则检测"项为例，按"修改意见"列提示，点击"详情"链接，打开错误详情报告页，根据建议修改即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/YGiZJFWcRuCy9h4HNg4N0g/zh-cn_image_0000002748529773.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=86CDB189518064FEBDC060134A3177EB533181FC0270EF8E30D17C00DD004771)

### 不通过

表示游戏软件包不满足上架要求，不允许用于正式上架。

* 情况一："不通过"后展示错误码，请点击错误码查看对应FAQ，并根据FAQ提供的原因与建议进行修改。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/fURaBVFcS0mL2JWIQQroIA/zh-cn_image_0000002718929944.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB6B9AD3C3666D0D3522834654F2CC65C3DF9F3C263A1EAA0B2DE7DAC28FE9D6)

* 情况二："不通过"后展示"报告"，请点击"报告"查看详细的检测报告。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/y_P3iGfWSimjCNrVEz2mhA/zh-cn_image_0000002748609837.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD267EA30876550568166F4A829177E60FA7C69E32EB32A92FAF68126C37AC7F)

  如下图所示，根据检测报告进一步修改游戏软件包，并在修改后重新上传游戏软件包。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/7rZoMN2aTByS8Xcn6beoIQ/zh-cn_image_0000002719089862.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=109762F19CC45284D8FA514F76ACD8039099C1B9CA69851091C9CDC1BCAB81CA)

## （推荐）使用上架自检功能

为了提高游戏审核的通过率，建议使用"上架自检"检测功能，该功能按照华为应用市场的上架标准，在热门移动终端设备上测试游戏软件包的兼容性、稳定性、性能、功耗、UX等，可帮助游戏软件包提前发现问题。 说明
>
> 每个游戏同时只能进行1个自检任务。若您在启动自检后删除了软件包，该自检任务依旧计入次数额度，直至自检任务结束。

1. 点击"操作"列的"启动自检"，执行"上架自检"检测功能。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/w_liN3lIRgOBavCGUR3hPg/zh-cn_image_0000002748529785.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FEEC5CC2D4AE8F518A16674615F5856AF90C86F11F3D83F64DA253FD64EE915)

2. 启动检测后，可在"上架自检"列查看检测进度与结果。
   * **检测中**

     表示正在检测游戏软件包。检测时长可能受终端设备数量和排队情况影响，请耐心等待。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/haYRDQi2RZyudtUXRaYSDg/zh-cn_image_0000002719089876.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B8B53B83B30B375D00CF53E82305FEFF5190068DEDD903E88FF774EF26D85F1)
   * **通过**

     表示游戏软件包检测通过，可以用于正式上架。

     您可以点击"报告"查看详细的检测报告。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/fHyt1ugoT9SHxn433kDx3A/zh-cn_image_0000002718929952.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=29024E3C1060E2BFBDC2533AD24F1D0B6AA96EF54635497C3275EA82F848C0EC)
   * **待优化**

     表示检测未通过。

     若"合法性"检测通过，但"上架自检"检测未通过，该游戏软件包可以用于正式上架，但存在审核被驳回的风险。

     建议点击"报告"查看详细的检测报告，进一步优化游戏软件包，并在优化后重新上传软件包。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/VCKruoYlQ-qecXM8MVKc-g/zh-cn_image_0000002719089858.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=680AEA5A2673DAF2C8C5FD9796198CF37E055B8D21FCE50E61EECCA989B16241)
   * **系统异常**

     表示系统发生错误。

     您可以点击"报告"查看详细原因。若不展示"报告"，请点击"启动自检"重试。若还有疑问请[联系客服](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/interactive/feedback/1/)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/z-qbkwctTdeui0CEUyShbg/zh-cn_image_0000002748609839.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=F84229C2786ACE53576E7B8DB2D8593B77BC0C5A21E490C637455FCEBA385AF7)

