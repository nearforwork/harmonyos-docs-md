# 上传软件包

上传用于小游戏测试或正式上架的软件包后，HarmonyOS 开发者中心会对软件包自动检测合法性，您可以根据报告或者错误码修复软件包问题。

## 前提条件

确保小游戏软件包已符合上架要求。软件包要求请参见[准备游戏软件包](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-minigame-prepare-0000002424763490#section24731651195720)。
> 注意
>
> 请确保小游戏已申请[JSVM权限](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-minigame-acl-and-ability-0000002425276004#section13637635175211)和[存储空间管理服务](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-minigame-acl-and-ability-0000002425276004#section17374114165216)，并且待上架软件包内已配置相关权限信息.。

## 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入应用管理页面，点击左上角选择待上架的小游戏。左侧导航栏选择"元服务上架 > 软件包管理"，在右侧页面点击"上传"。
2. 在弹出的"上传包"窗口中先选择使用场景，再上传小游戏软件包。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/wPwr_r8lTvet17GyiN65dg/zh-cn_image_0000002719090240.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=6385DB30CCD74B36924AB8446B7BBF316816C46AB2B5CA84097C6132991DFB12)

3. 软件包上传成功后，HarmonyOS 开发者中心自动检测软件包的合法性，检测结果展示在"合法性"列。
   * 已达标：表示小游戏软件包满足规范要求，可以用于正式上架。 点击"报告"查看详细的检测报告。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/mYreILZXTmaTCJfDqyCrMQ/zh-cn_image_0000002748610223.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=9358D1BFB4E38A51E52ABC9C70DF8EF4982582FB5AF4742CF7C5F09D1AD164F4)
   * 待优化：表示小游戏软件包可以用于正式上架，但仍存在一些问题可能导致后续审核被驳回，或者影响游戏体验。 建议点击"报告"查看详细的检测报告，进一步优化软件包，并在优化后重新上传软件包。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/LgT6YGnNShiMxgCuAebRQQ/zh-cn_image_0000002748530149.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=77C7731D4B45557FC6F7E7F80A6283B66D100C89605FEBB2EF96961C25F7D4BF)
   * 不通过：表示小游戏软件包不满足上架要求，不允许用于正式上架。 点击"报告"或错误码链接，查看详细的原因与修改建议，并在修改后重新上传软件包。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/PzFBDCRVSViCql6tzF1D2w/zh-cn_image_0000002748530151.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=74D5BA81789FD9707E0F0ABBA759D6AF4D171E1FE9419292315DE0D7276144B9)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/2hl422gfT1KzoyfzGSZJfg/zh-cn_image_0000002718930320.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A2E0BBC5EC18DCF8DAAFC2CE58E3C5DD9742348BC546B8B8C7257E714E1238F)
4. （推荐）为了提高小游戏审核的通过率，建议使用"上架自检"检测功能。该功能按照华为应用市场的上架标准，在热门移动终端设备上测试小游戏软件包的兼容性、稳定性、性能、功耗、UX等，可帮助小游戏软件包提前发现问题。 说明
   >
   > 每个小游戏同时只能进行1个自检任务。若您在启动自检后删除了软件包，自检任务将继续执行，需等待自检任务结束才可以执行新的自检任务。

   点击"操作"列的"启动自检"，执行"上架自检"检测功能。启动检测后，可在"上架自检"列查看检测进度与结果。
   * 检测中：表示正在检测小游戏软件包。检测时长可能受终端设备数量和排队情况影响，请耐心等待。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/6sUikws2R2-2TnpQULdBjA/zh-cn_image_0000002718930326.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=92FFE09F2E57DB8A91F76D0B11EE910D04CA90712FBBD5512FF62D97CB2537CD)

   * 通过：表示小游戏软件包检测通过，可以用于正式上架。 点击"报告"查看详细的检测报告。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/ad9Vg4zJST6Z8aFu_8mD-g/zh-cn_image_0000002718930318.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFAE864F45CDFBABB3D37A14412D2F3E301190077378CC22D4A57DC9A6C58B82)
   * 待优化：表示检测未通过。若"合法性"检测通过，但"上架自检"检测未通过，该小游戏软件包可以用于正式上架，但存在审核被驳回的风险。 建议点击"报告"查看详细的检测报告，进一步优化小游戏软件包，并在优化后重新上传软件包。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/fahX8MT9R66b77CHUduK8Q/zh-cn_image_0000002748530143.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=782774524CF7D20C5D8FF1F55C4F3889BE572517C1FC391BE692C2BB01F3C23C)
   * 系统异常：表示系统发生错误。 点击"报告"查看详细原因。若不展示"报告"，请点击"启动自检"重试。若还有疑问请[联系客服](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/interactive/feedback/1/)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/QTgj4P1zQeK6wjXnXWhObw/zh-cn_image_0000002719090242.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE7FD55C723B2A25EF4566613F177005961C6730A93C8EEF17EBFBBEE107569E)

