# 上传软件包

上传用于小游戏测试或正式上架的软件包后，HarmonyOS 开发者中心会对软件包自动检测合法性，您可以根据报告或者错误码修复软件包问题。

## 前提条件

确保小游戏软件包已符合上架要求。软件包要求请参见[准备游戏软件包](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-minigame-prepare-0000002424763490#section24731651195720)。
> 注意
>
> 请确保小游戏已申请[JSVM权限](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-minigame-acl-and-ability-0000002425276004#section13637635175211)和[存储空间管理服务](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-minigame-acl-and-ability-0000002425276004#section17374114165216)，并且待上架软件包内已配置相关权限信息.。

## 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入应用管理页面，点击左上角选择待上架的小游戏。左侧导航栏选择"元服务上架 > 软件包管理"，在右侧页面点击"上传"。
2. 在弹出的"上传包"窗口中先选择使用场景，再上传小游戏软件包。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/wPwr_r8lTvet17GyiN65dg/zh-cn_image_0000002719090240.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3DA73F9C9656DBB7255FFC58B0F3AB9C5F733D3E647FDB1BC5680BB2C4500AF)

3. 软件包上传成功后，HarmonyOS 开发者中心自动检测软件包的合法性，检测结果展示在"合法性"列。
   * 已达标：表示小游戏软件包满足规范要求，可以用于正式上架。 点击"报告"查看详细的检测报告。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/mYreILZXTmaTCJfDqyCrMQ/zh-cn_image_0000002748610223.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DB6C2CC7508E65832582D78194DCE54AF25694D1C20AE667687082B25F484B9)
   * 待优化：表示小游戏软件包可以用于正式上架，但仍存在一些问题可能导致后续审核被驳回，或者影响游戏体验。 建议点击"报告"查看详细的检测报告，进一步优化软件包，并在优化后重新上传软件包。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/LgT6YGnNShiMxgCuAebRQQ/zh-cn_image_0000002748530149.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=924082A04939337B09D519A81FFC90367803064393818E29876D92615A19578E)
   * 不通过：表示小游戏软件包不满足上架要求，不允许用于正式上架。 点击"报告"或错误码链接，查看详细的原因与修改建议，并在修改后重新上传软件包。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/PzFBDCRVSViCql6tzF1D2w/zh-cn_image_0000002748530151.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=14AC487F2501AC99E6D29DCAB3503F3C47A584190C9DCA36EEA36145FE5F1907)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/2hl422gfT1KzoyfzGSZJfg/zh-cn_image_0000002718930320.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=F78167E5EE11706368D13817054D74594C4E45715CB61EC4CFCC03683CEA5D8B)
4. （推荐）为了提高小游戏审核的通过率，建议使用"上架自检"检测功能。该功能按照华为应用市场的上架标准，在热门移动终端设备上测试小游戏软件包的兼容性、稳定性、性能、功耗、UX等，可帮助小游戏软件包提前发现问题。 说明
   >
   > 每个小游戏同时只能进行1个自检任务。若您在启动自检后删除了软件包，自检任务将继续执行，需等待自检任务结束才可以执行新的自检任务。

   点击"操作"列的"启动自检"，执行"上架自检"检测功能。启动检测后，可在"上架自检"列查看检测进度与结果。
   * 检测中：表示正在检测小游戏软件包。检测时长可能受终端设备数量和排队情况影响，请耐心等待。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/6sUikws2R2-2TnpQULdBjA/zh-cn_image_0000002718930326.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1B298D2992F6AC0277EA8925E159A7088662363BECF4C2031378DAE77DDA03B)

   * 通过：表示小游戏软件包检测通过，可以用于正式上架。 点击"报告"查看详细的检测报告。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/ad9Vg4zJST6Z8aFu_8mD-g/zh-cn_image_0000002718930318.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=99227628D5740BE61320D982520EE3464FC9FD37B5B9F922C6090B062FDFCC87)
   * 待优化：表示检测未通过。若"合法性"检测通过，但"上架自检"检测未通过，该小游戏软件包可以用于正式上架，但存在审核被驳回的风险。 建议点击"报告"查看详细的检测报告，进一步优化小游戏软件包，并在优化后重新上传软件包。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/fahX8MT9R66b77CHUduK8Q/zh-cn_image_0000002748530143.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=04FBB17514606C324292FB27FB7E0865080123868E24DC5DACBDB54021F8EB70)
   * 系统异常：表示系统发生错误。 点击"报告"查看详细原因。若不展示"报告"，请点击"启动自检"重试。若还有疑问请[联系客服](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/interactive/feedback/1/)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/QTgj4P1zQeK6wjXnXWhObw/zh-cn_image_0000002719090242.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=71C2B748166363D7A4C739CFC2BE1E8CEAFECA1E4AAB7A3A2846CB9EAC21575B)

