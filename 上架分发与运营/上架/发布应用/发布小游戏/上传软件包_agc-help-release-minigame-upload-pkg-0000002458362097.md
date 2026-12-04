# 上传软件包

上传用于小游戏测试或正式上架的软件包后，HarmonyOS 开发者中心会对软件包自动检测合法性，您可以根据报告或者错误码修复软件包问题。

## 前提条件

确保小游戏软件包已符合上架要求。软件包要求请参见[准备游戏软件包](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-minigame-prepare-0000002424763490#section24731651195720)。
> 注意
>
> 请确保小游戏已申请[JSVM权限](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-minigame-acl-and-ability-0000002425276004#section13637635175211)和[存储空间管理服务](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-minigame-acl-and-ability-0000002425276004#section17374114165216)，并且待上架软件包内已配置相关权限信息.。

## 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入应用管理页面，点击左上角选择待上架的小游戏。左侧导航栏选择"元服务上架 > 软件包管理"，在右侧页面点击"上传"。
2. 在弹出的"上传包"窗口中先选择使用场景，再上传小游戏软件包。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/wPwr_r8lTvet17GyiN65dg/zh-cn_image_0000002719090240.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=72789E04EDC5A1891862A7AD442330D5F4973647A495384AACBD66E8B83C360F)

3. 软件包上传成功后，HarmonyOS 开发者中心自动检测软件包的合法性，检测结果展示在"合法性"列。
   * 已达标：表示小游戏软件包满足规范要求，可以用于正式上架。 点击"报告"查看详细的检测报告。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/mYreILZXTmaTCJfDqyCrMQ/zh-cn_image_0000002748610223.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3C675E051B2FA63502C99FD5523298696FF633FAD37A27CD23AD21CF69F17F4)
   * 待优化：表示小游戏软件包可以用于正式上架，但仍存在一些问题可能导致后续审核被驳回，或者影响游戏体验。 建议点击"报告"查看详细的检测报告，进一步优化软件包，并在优化后重新上传软件包。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/LgT6YGnNShiMxgCuAebRQQ/zh-cn_image_0000002748530149.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=900801EDB4FAD1200225D7F4B4745F39A8FE7AF625EDFCF3C90D23B6A7034E1C)
   * 不通过：表示小游戏软件包不满足上架要求，不允许用于正式上架。 点击"报告"或错误码链接，查看详细的原因与修改建议，并在修改后重新上传软件包。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/PzFBDCRVSViCql6tzF1D2w/zh-cn_image_0000002748530151.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE142578441248C341681BA56CA242CB9020D13CDC38D8770FD4B36EC1BFC46F)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/2hl422gfT1KzoyfzGSZJfg/zh-cn_image_0000002718930320.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF377220377F0DB5F6296EF10F0A64E1B9ACBF744E72D97045DC8602A45919F4)
4. （推荐）为了提高小游戏审核的通过率，建议使用"上架自检"检测功能。该功能按照华为应用市场的上架标准，在热门移动终端设备上测试小游戏软件包的兼容性、稳定性、性能、功耗、UX等，可帮助小游戏软件包提前发现问题。 说明
   >
   > 每个小游戏同时只能进行1个自检任务。若您在启动自检后删除了软件包，自检任务将继续执行，需等待自检任务结束才可以执行新的自检任务。

   点击"操作"列的"启动自检"，执行"上架自检"检测功能。启动检测后，可在"上架自检"列查看检测进度与结果。
   * 检测中：表示正在检测小游戏软件包。检测时长可能受终端设备数量和排队情况影响，请耐心等待。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/6sUikws2R2-2TnpQULdBjA/zh-cn_image_0000002718930326.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=25044ADC5B2BD3B436752D36DE752DFBD51FEC886C4ECBE8C85C4A0E13FC82A3)

   * 通过：表示小游戏软件包检测通过，可以用于正式上架。 点击"报告"查看详细的检测报告。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/ad9Vg4zJST6Z8aFu_8mD-g/zh-cn_image_0000002718930318.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=290507063D5C4F435AB2D7913BBADECCEB6A6D80810BFCF0D35BBFAFE32E5848)
   * 待优化：表示检测未通过。若"合法性"检测通过，但"上架自检"检测未通过，该小游戏软件包可以用于正式上架，但存在审核被驳回的风险。 建议点击"报告"查看详细的检测报告，进一步优化小游戏软件包，并在优化后重新上传软件包。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/fahX8MT9R66b77CHUduK8Q/zh-cn_image_0000002748530143.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDBBE718E05F3CB441CD9048747BB5B9D561519B174C4E717C4C1A3414807FBA)
   * 系统异常：表示系统发生错误。 点击"报告"查看详细原因。若不展示"报告"，请点击"启动自检"重试。若还有疑问请[联系客服](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/interactive/feedback/1/)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/QTgj4P1zQeK6wjXnXWhObw/zh-cn_image_0000002719090242.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=D54216264AC07BDC71D5ED8A5E8AC256B5E56ADB080C0EFFBA26321FEF7C7407)

