# 上架测试

上架测试按照应用市场应用上架的标准进行测试，为您的应用上架提供质量保证。上架测试可对应用进行兼容性测试、稳定性测试、性能测试、功耗测试、UX测试和隐私测试。
> 注意
>
> 上架测试通过仅表示相关测试项通过，无法确保该应用审核通过。

## 前提条件

* 在使用云测试服务前必须先创建您的项目。
* 请准备好已[配置签名信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-publish-app#section945904791115)且打包时编译模式设置为"release"的应用包，不同格式的应用包大小均不可超过4GB。
* 由于隐私测试需要获取应用的隐私配置信息，在进行隐私测试之前，请确保以下两点：
  * 待检测应用包关联的应用在当前账号下，否则请切换登录账号或加入对应团队后重试。
  * 应用已配置隐私声明和隐私标签。如果尚未配置，请参考[配置隐私声明](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-app-privacy-state-0000002278878296)和[配置隐私标签](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-app-privacy-tag-0000002316420993)完成配置。

## 创建测试任务

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"应用管理"页面。
2. 在左上角的应用列表中点击"切换至项目"，选择需要测试的项目。
3. 在左侧导航栏选择"质量和运维 > 云测试"，进入云测试主界面。
4. 选择"测试任务"页签，点击"创建测试任务"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/e-a5YLYHQrehsFckledm2w/zh-cn_image_0000002764135826.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=D58F5B3F7EBA3F1D596B369F2DE179A4DF499F99044F503462A90737F3DDDA1A "点击放大")

5. 进入"配置测试任务"页面，在"测试对象"区域，上传新的应用软件包或选择之前已上传的应用软件包，并配置应用分类。
   * 上传新应用测试 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/K7j057DaTj6oSXbNPJwtfg/zh-cn_image_0000002764135834.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EB14407CC924FB33CCD934F1D7D6F6E31BD6460BB61201489058F0F8A29E2AE)

     |配置项|**说明**|
     |:-----|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
     |选择待测应用|选择"上传新应用"。|
     |选择应用|点击"选择文件"，上传您准备好的应用release包。应用包需满足以下条件才可成功上传： * 已配置签名，且打包时选择"release"编译模式。 * 应用包为HAP或APP格式，且大小不超过4GB。 当应用包的包名和版本与已上传的应用包相同，或者为In-house应用时，将不允许上传。如上传应用包时遇到其他错误，请根据弹框提示信息或[FAQ](https://developer.huawei.com/consumer/cn/doc/app/agc-help-cloudtest-faq-0000002255036920#section1685818203510)进行问题定位。 每个开发者账号每天最多支持上传500次，上传成功与否均累计计数。|
     |应用分类|应用类别分三级展示，请根据实际情况配置应用的一级、二级和三级分类。|

   * 对已上传应用测试 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/23Is_36jQZinAlSnuph5Rw/zh-cn_image_0000002793374479.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A87468AF0B6772FF2A5DE99147C6C06B6E7B1BE57AB4256194B4014CFB70C20 "点击放大")

     |配置项|**说明**|
     |:-----|:-------------------------------------------------------------------------------------------------------------|
     |选择待测应用|选择"选择已有应用"。|
     |可选应用|应用列表分页展示您已经上传的应用软件包，每页展示15个应用。 可以翻页查找待测应用，也可以在搜索框中输入应用的名称、包名或版本号进行筛选，支持模糊查询。 点击应用列表中某个应用"操作"列的"删除"，可以删除该应用软件包。|
     |应用分类|应用类别分三级展示，请根据实际情况配置应用的一级、二级和三级分类。|

6. 在"测试任务"区域，配置任务名称、测试场景和测试范围。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/60RaNBATTjCbQT_08fOAqQ/zh-cn_image_0000002764135856.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=42498379923D802D84A78D67BC19C6BEA9B8C1A699D06F082FCB430506F1C35E)

   |配置项|**说明**|
   |:------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |任务名称|系统默认以"应用名称+测试场景"预设了任务名称，您可以按需修改。 最长不超过64个字符，只允许输入中文、字母、数字或下划线。|
   |测试场景|选择"上架测试"。 > 说明 > 按照应用上架华为应用市场的标准进行测试，为您的应用上架华为应用市场提供质量保证。|
   |测试范围|取值范围包括：兼容性测试、稳定性测试、性能测试、功耗测试、UX测试、隐私测试。 默认勾选所有测试专项，仅隐私测试支持根据实际需求取消勾选或重新勾选，其它测试专项不支持取消勾选。 > 说明 > * 系统暂不支持对儿童教育、游戏类型的应用或元服务进行性能测试和UX测试。 > * 隐私测试与设备机型无关，单个隐私测试任务只会下发到一个设备上。|
   |单设备测试时长|系统根据您选择的应用包格式、测试范围动态预估单个测试设备的测试时长，不支持修改。 当设定的时间消耗完毕或测试任务提前完成时，系统将终止该测试任务。如果测试实际时长低于系统设定的测试时长，将以实际测试时长扣减时长额度。|

7. 在"预置条件"区域，根据实际情况判断是否需要填写预置条件内容。
   * 如果您的应用需要账号和密码登录后才能正常使用，或者您想在测试过程中自定义某些特定指令，可以参考[预置条件](https://developer.huawei.com/consumer/cn/doc/app/agc-help-cloudtest-presetcontent-0000002254933880)进行配置。配置完成后，点击页面右上角的"下一步"。
   * 如果您的应用不需要账号和密码登录，也不需要自定义特定指令，则无需配置预置条件，直接点击页面右上角的"下一步"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/4lOJ8HN9QdSjryNamzEOBw/zh-cn_image_0000002793374467.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=CAA40510B0408D29BE020F25B6A5E29FEF447E168505E251904062A423E37AA3 "点击放大")
8. 在"选择测试设备"页面，您可以在搜索框中输入机型名称筛选机型，也可以根据设备形态、系统版本、API Level以及我的收藏、是否空闲机型、是否优惠机型等维度筛选您所需的机型。选择完成后，点击右上角的"提交"。 说明
   > * 系统根据您当前设置的测试场景及测试范围，判断设备是否支持本次测试。仅当设备完全支持您选择的测试场景和测试专项时，该设备卡片才会被高亮显示并支持选择；如果有1类测试专项（如性能测试）不支持，该设备卡片左下角将显示"当前设备不适配"字样，且该设备将被置灰不支持选择。如果无适配设备，您可以点击页面右上角的"上一步"，返回至"配置测试任务"页面，修改测试场景和测试范围后重试。
   > * 点亮设备卡片右下角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/y9OlKtkGTUyOQW3ze01mmA/zh-cn_image_0000002763975946.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C624179B07510E04131448BE31FB7FCF793828F3C1D129FD3C303AFE1D59368)可以收藏该设备。后续创建相同测试场景的测试任务时，通过"其他信息"过滤项中的"我的收藏"即可筛选出已收藏的设备。
   > * 当前HarmonyOS 5及以上设备数量有限，为避免排队，建议您错峰在8点~12点期间进行应用软件包测试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/YnR-eXEUQy605Ia5or4RIA/zh-cn_image_0000002793454679.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAFBD3B90D29BFE67E57A5E5F4DDD2FE560F548001C07F85400DA3A231520E54 "点击放大")

   如果被勾选的机型处于繁忙状态，您将在页面右侧已选择设备区域看到红色的提示信息。建议您根据预计排队时长，合理安排测试时间。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/j5dgF6HCRoeYaGwnEho_8Q/zh-cn_image_0000002793454687.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C76D8F8C9C50C89E6887ED8800204DBABDA81E1E068C2FC95E8CD6AED8B0DC5 "点击放大")
9. 在弹出的"使用详情确认"提示框中，点击"提交"。
   * 未开通按量付费且余额充足时，您可直接提交测试。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/HzDp55mvSpWZTeqtV5PHzA/zh-cn_image_0000002793454669.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B238D5F46DC4F6BCF5C10F03AA8C822A940AEF024B37D4ABAE58EFEA1831C18)

   * 未开通按量付费且余额不足时，建议您点击页面中的"购买套餐包"订购付费套餐，或者点击"开通"升级到付费档。具体请参见[订购付费套餐包](https://developer.huawei.com/consumer/cn/doc/app/agc-help-cloudtest-price-0000002254933346#section1973751217156)或[升级付费档](https://developer.huawei.com/consumer/cn/doc/app/agc-help-cloudtest-price-0000002254933346#section14462147149)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/Eed8iayjTx665mwgNqemlQ/zh-cn_image_0000002793374481.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C40A09AA4D80A285D767819A683C11F1F468E204D384FC4F64F4483E73238C5)
   * 已开通按量付费且余额充足，您可直接提交测试。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/Mu1QYLJcSzSe4KKh3m04Jg/zh-cn_image_0000002793374461.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=091CCA138853C0D8A8E52AD6335B6F5F2F7D23519DADC81E4454415BD06CE298)

10. 系统返回至"测试任务"页签，测试任务列表默认按创建时间倒序排列，最新创建的测试任务展示在列表最上方。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/2NZ_jD1HR9Chg8edx5QCmQ/zh-cn_image_0000002763975936.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=3592DED257D87E7A82E7CBC1C80249B3C1836DEE9E50127B1DF51259C0B84998 "点击放大")

## （可选）终止测试任务

测试任务状态包括以下七种：排队中、测试中、通过、未通过、执行失败、已终止、终止中。

* 状态为"排队中"或"测试中"的测试任务尚未执行完成，允许在执行过程中终止，但终止后不支持重新测试，需要重新创建测试任务。
* 状态为"通过"、"未通过"或"执行失败"的测试任务已经执行完成，故不支持终止。
* 状态为"已终止"或"终止中"的测试任务已经执行过终止操作，无需再次终止。

### 终止"排队中"状态的任务

1. 在"测试任务"页签，通过搜索框或测试任务列表中"应用类型"、"测试场景"、"测试状态"右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/UbpAHz8HR9WYIUqpSNjW6g/zh-cn_image_0000002793374487.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDBEF122F723234ABB9A7ECBDE4C9B94853E7D757B43C150EB16F13C24B6C82D)筛选出"排队中"状态的目标测试任务，然后点击"操作"列的"终止"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/lDVCNc8yTK6wQOUcGG5zfw/zh-cn_image_0000002793454685.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4845A7BD81A25C96EBFFFE73205FA1668D892828548D142F4D28BD40C28A1D5 "点击放大")
2. 如确认无误需要终止该测试任务，请在弹出的对话框中点击"确认终止"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/6x8D2cCLQaKiCOw2jkpaJw/zh-cn_image_0000002793374473.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B7AD35B83DFBB4488419655A9C0BD4ABDE42B9B01E3F02DF54858FF9CA403D6)

3. 测试任务的"测试状态"将立即变更为"已终止"，系统将全额退还本次任务预扣的配额时长。由于"排队中"状态的测试任务尚未开始执行，故排队过程中和被终止后均不提供测试报告。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/WlikBuppRHaYlg65TOxuww/zh-cn_image_0000002763975958.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=B17921B94B7370650F79FE0AD0E765664060E57D126DE10FC3D325CE6201DB57 "点击放大")

### 终止"测试中"状态的任务

1. 在"测试任务"页签，通过搜索框或测试任务列表中"应用类型"、"测试场景"、"测试状态"右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/CJl-tB5xRBmT9UNrFIXlpg/zh-cn_image_0000002793374493.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=40615D6FF9C5D4BC56B4FC0DAA280F89ACF5D1959E0C3D2A4F1B5713D9130695)筛选出"测试中"状态的目标测试任务，然后点击"操作"列的"终止"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/JRatsynFS2OssN4D3Pqo_g/zh-cn_image_0000002793374475.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=D38DAD29DF5DF4708A60970732F0016A7E9D8C96E2D7033A5C9ACF81CE7C87B6 "点击放大")
2. 如确认无误需要终止该测试任务，请在弹出的对话框中点击"确认终止"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/PAE2eJBhTQSckwSr3z3qjQ/zh-cn_image_0000002793454671.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=C88C527BE79392A85F227537D1BC371FC1A58F4B57F6CA901D5FC837A13E767D)

3. 任务的"测试状态"将变更为"终止中"。随后，系统将对下发该测试任务的远程真机进行APP卸载、环境重置和计费结算。 说明
   >
   > 终止"测试中"状态的测试任务，系统不会全额退还预扣的配额时长，而是根据远程真机实际被占用的时长进行实时结算扣除。不足1分钟的占用时长，将向下取整扣除，例如任务运行11分钟15秒时被终止，则扣除11分钟配额时长。计算方法如下：
   >
   > 实际扣除的配额时长 = 点击任务"操作"列"终止"按钮的时间 - 各测试专项测试报告详情页中的测试开始时间，然后向下取整相加。例如，任务的测试范围包含兼容性测试、稳定性测试、功耗测试、性能测试和UX测试，20:00:56点击终止按钮时，兼容性测试、性能测试、UX测试尚未启动测试，稳定性测试的测试开始时间为19:37:18，功耗测试的测试开始时间为19:36:16，则实际扣除的配额时长为：[20:00:56 - 19:37:18] + [20:00:56 - 19:36:16] = 47分钟。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/6_D_EcrxTmCxycFRuhCXww/zh-cn_image_0000002764135864.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AD04B9450D4F3BD4754B9E675C64CE3F18ACB6654810BE29FBA5A631CECBF2E "点击放大")

   任务终止过程消耗的时长，系统不会扣减时长额度，终止完成后任务状态将变更为"已终止"，并提供已执行测试专项的测试报告。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/Lqtjbw-YRYKB1kwO4q_Z8Q/zh-cn_image_0000002793454665.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E4A791056CA87E4FBE1C7A5BD3E8A4B9274FD974DEAA2A7AEC69353F7F64F93 "点击放大")

## 查看测试报告

1. 测试任务创建完成后，非"排队中"状态下，您可以随时进入测试报告页面查看任务执行情况。
   * 测试任务执行过程中查看测试报告 测试任务未完成时，在云测试主界面，选择"测试任务"页签，点击待查看测试任务"操作"列的"查看报告"，即可进入测试报告页面。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/a6uLNcz7RjGyimY5OqzFPA/zh-cn_image_0000002763975948.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC4CC01944E5719A9B5BC495EDC2AC98B1841F6D0DA97FB60C82C27B545B30C2 "点击放大")
   * 测试任务执行完成后查看测试报告 测试任务执行完成后，系统会发送邮件通知您。您可以点击邮件中的"云测试"链接返回"测试任务"页签，根据邮件中的测试场景、任务名称信息定位到具体的测试任务，然后点击该任务"操作"列的"查看报告"进入测试报告页面。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/AMyVDiz9QLei71J5J0eSJg/zh-cn_image_0000002763975952.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD4ED83A294B45971A7BE049DE5B86BD47EC13342D703A2A69C01C2E50D2FA6A)
2. 上架测试的测试报告页面默认以总览维度展示被测应用的测试执行情况，包括应用基本信息、各测试专项执行结果以及问题汇总。 测试报告总览页面的信息分布如下：

   * 测试报告信息区域 展示测试报告ID、测试时间以及测试时长信息。点击该区域右侧的"下载应用"，可将该被测应用的原始应用软件包下载至本地。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/nbJeIC0kTnCqk8vzV7Av4g/zh-cn_image_0000002793454703.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF1A7951B0D8AB67AC0CD46EC424BDDB6857A90467570EE4A445100CAD0BA537)


   * 应用与测试信息区域 展示被测应用的名称、版本、API Level、大小、适配设备等应用基本信息，以及测试设备详情、该测试任务的测试场景和测试结果信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/nXfMyJDZSLyzJ6g9v05Q-Q/zh-cn_image_0000002793374471.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6F31FBA112FAD66FFDF686B68A7F212F7BA72A19A4875AE953F5F89AA868B3C "点击放大")
   * 测试总览区域

     展示该测试任务总体执行情况以及所选测试专项的测试结果。当测试任务未完成时，系统会在每个测试专项完成后自动刷新测试总览的统计结果。
     * 左侧采用雷达图展示应用在不同测试专项的达标情况。雷达图中，绿色表示通过，黄色表示通过但存在警告项，红色表示不通过。
     * 中间区域逐行展示各测试专项的统计结果，点击"不通过项"或"警告项"的统计数值可跳转至对应的测试专项页签。
     * 右侧提供问题总体分析与建议。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/PRsZiwFZR2O1AQhllRk3Hw/zh-cn_image_0000002764135868.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=E59049D5CF17C960DB98195047068A05B701B656E5A4CB30AA25866EDC8A7103)
   * 问题总览区域 问题总览列表汇总展示各测试专项中的"不通过"和"警告"类问题，并支持通过"测试结果"下拉框进行问题筛选。

     * 点击"影响机型"列的机型名称可打开被测应用在该机型上的测试报告详情页面，重点提供测试发现的问题项、问题详情、问题描述、异常日志和问题截图。
     * 点击"操作"列的"说明文档"可查看该检测项详细的检测标准。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/yPRcpP1mQKydE6-RB7mtGQ/zh-cn_image_0000002793454667.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E4CFE2B974B11B7AE14A48B18697C6623F48AE396E9D8F1E5DFD706949DBBCD "点击放大")
3. 在测试总览区域，除"总览"页签外，每个测试专项均对应一个TAB页签。每个TAB页签内展示对应测试专项的测试详情（包含测试总项、测试通过率、通过项、不通过项、警告项）、问题类型分布、设备型号分布、系统版本分布和屏幕分辨率分布情况。点击不同测试专项页签，可查看被测应用的测试专项执行情况。各专项的测试报告详情请参见：[兼容性测试](https://developer.huawei.com/consumer/cn/doc/app/agc-help-cloudtest-compatibilitytest-0000002289534101) | [稳定性测试](https://developer.huawei.com/consumer/cn/doc/app/agc-help-cloudtest-stabilitytest-0000002254933876) | [功耗测试](https://developer.huawei.com/consumer/cn/doc/app/agc-help-cloudtest-powerconsumptiontest-0000002255036916) | [性能测试](https://developer.huawei.com/consumer/cn/doc/app/agc-help-cloudtest-performancetest-0000002289647209) | [UX测试](https://developer.huawei.com/consumer/cn/doc/app/agc-help-cloudtest-uxtest-0000002289534109) | [隐私测试](https://developer.huawei.com/consumer/cn/doc/app/agc-help-cloudtest-privacytest-0000002465035109)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/tC1Su9ITRpOd-mtjsuzJkA/zh-cn_image_0000002793454683.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C53C34846204D961707A033B148047637B1745BF4315FC11843BEAF23900041 "点击放大")

