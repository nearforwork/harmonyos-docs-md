# 创建并发布测试版本

## 版本号规范

* 测试版本的VersionCode必须高于发布过的全网版本的VersionCode。
* 测试版本的VersionCode不能低于发布过的测试版本的VersionCode。
* 不允许两个在架测试版本的VersionName、VersionCode和构建版本完全一致。 注意
  >
  > 若用户已安装测试版本，支持直接安装更低VersionCode的测试版本与正式版本，无需卸载高版本后重新安装，应用数据亦不会被清除。因此，请您确保用户在降级安装时，不同版本数据相互兼容。

## 发布测试版本

您可创建并发布测试版本，并选择您要分发的测试群组。邀请测试最多允许100个版本同时在架，邀请测试和公开测试的总计版本数量不超过100个。

1. 在左侧导航栏选择"应用测试/元服务测试 > 测试版本列表"，进入"测试版本列表"页面，点击右上角"创建测试版本"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/U4GOAfAgRne640Yg8nFmwQ/zh-cn_image_0000002793454817.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1A689B31E462487669C9BFB892AE630979BA02842C80972464D0C14BDE603DF)

2. 在弹出的"创建测试版本"窗口，选择"邀请测试"，并按下表配置版本相关信息，点击"确定"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/vtRbqeKOTU6ySl7KBjZM7w/zh-cn_image_0000002764135980.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF867F7B67D986B019F0D48AB461E49697C15A401A9EA16F939582DBC4C6EDCA "点击放大")

   |参数|说明|
   |:---|:----------------------------------------|
   |版本描述|自定义测试版本描述，以便于您区分不同的测试版本，不会向用户展示。不超过30个字符。|

3. 系统自动进入版本信息配置页面，您可以开始配置版本基础信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/8Ab0bw_pSdGcxzsQGE5VuA/zh-cn_image_0000002769699686.jpg?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F9045F819407EDF33FDD0D38CD9CE4E201B97F07DE18906BFEE852CCFA77DF0 "点击放大")

   |参数|说明|
   |:---|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |测试阶段|创建版本时选择，不可修改。|
   |测试时间|邀请测试版本的开始时间和结束时间，只有当前时间到达开始时间时，测试用户才能使用邀请测试版本。测试时间到期后，测试用户将无法使用邀请测试版本。 邀请测试的测试时间当前最大有效期为90天。|
   |支持设备|默认勾选创建应用时选择的设备类型，支持在此处增加设备类型。 选择"手机"时，即便包里未声明平板，测试版本也会默认以兼容的方式分发到HarmonyOS平板。 选择"智能手表"时，智能手表上的应用市场版本为 7.0.1.300 及以上，智能手表系统版本为 5.1.0.210 及以上；华为运动健康 App最低版本为：iOS 版华为运动健康 App 版本为 16.1.2.210 及以上，安卓版华为运动健康 App 版本为 16.1.2.300 及以上。|

4. 配置软件版本。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/GjpiKOG1S_Kpahgyb8LPVQ/zh-cn_image_0000002763976088.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D63AD59435B21D076AC21DF9612D91CAA042D418F16D89D817050DE25C853A3)

   |参数|说明|
   |:---|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |发布版本|点击"版本选取"，选择您之前在"软件包管理"菜单上传的软件包，点击"选取"。一个测试版本只允许选取一个软件包。具体操作可参考[选择待发布软件包](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-app-choose-pkg-0000002278981434)。|
   |版本描述|创建测试版本时自定义的版本描述，支持修改。不超过30个字符。|

5. 配置测试信息。 测试信息默认继承全网版本信息或最近一个测试版本填写的信息。如需调整，请在当前测试版本提交前重新审视并修改，测试信息配置不影响全网版本的应用信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/-PQTWCFMT12WJTMK9aRqCg/zh-cn_image_0000002764135986.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB63D06DEDF1FC1BA2879F0A947EC8606D84340E87332E2BFAE1B8DE47C10167)

   |参数|说明|
   |:---|:----------------------------------------------------------------------------------------------------------------------------|
   |语言|默认显示创建应用时设置的默认语言。如需为当前应用添加其他语言，点击"管理语言列表"，在"语言选择"弹窗中勾选语言，点击"确认"。|
   |应用图标|上传应用图标，各设备类型的图标规范请参见[素材规范](https://developer.huawei.com/consumer/cn/doc/app/agc-help-app-visual-asset-spec-0000002277607976)。|
   |应用名称|创建应用时填写的名称，支持更改。|
   |应用介绍|简单描述该应用的功能、产品定位等，不超过8000字符。|
   |测试说明|介绍此测试版本的功能和特性，不超过1000字符。 可在此预留您的联系方式，用于收集用户测试过程中发现的相关问题。|

6. 配置隐私声明。

   HarmonyOS应用支持选择自定义隐私政策或者使用隐私声明托管服务生成隐私声明，元服务仅支持使用隐私声明托管服务生成隐私声明。
   * 自定义隐私政策 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/Mtwx6nDFSPqzNK90fZ0EQA/zh-cn_image_0000002763976094.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF27366823A83A221BC8BCDF072C077ECC84C58EDFAB6017AACA1B3929827E99)

     * 隐私政策网址：该网站将供用户访问，从而了解服务是如何处理敏感的用户数据和设备数据。


     * 隐私权利：提供用户实施其权利的相关网站，例如：删除、修改、导出个人数据的入口。


   * 使用隐私声明托管服务生成隐私声明 使用隐私声明托管服务，可基于HarmonyOS 开发者中心提供的标准化模板生成隐私政策和用户协议。请先点击"协议服务"前往对应菜单生成隐私政策或者用户协议，具体操作可参见[管理隐私声明](https://developer.huawei.com/consumer/cn/doc/app/agc-help-privacy-policy-overview-0000002316881805)。隐私政策或者用户协议生成后，您才可在"隐私政策"或者"用户协议"下拉框中选择到。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/cku-S1S7RqOX8AkadOTeRA/zh-cn_image_0000002764135962.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=141207C14C9BDF5DF7A40803E5E6BF464364C4403FCD5136DB1C73DE192AA4AA)
7. 配置联系方式。 账号归属地为中国大陆地区的开发者，还需预留应用负责人的联系方式，以便于华为审核人员与您联系沟通。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/J_05XPuiSiamrexA-xxcng/zh-cn_image_0000002793454801.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB54D83DEAA885E7ACC8618220DE3BC720E2F0F52FE88B6D6B0053FE90CCD06F "点击放大")
8. 配置应用审核信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/8A8tdVHhQ9a5v9_d3Pk5Kg/zh-cn_image_0000002793374599.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DE8B0D552059ED3968E3311BC2A6CD9E1A2C43E0B95720D2C7C1228736D78D6)

9. 配置上架自检信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/f3yMCtSvQviIfvkY-U7gAg/zh-cn_image_0000002764135976.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=A56B6C50D5EF6CB52E798AB3405FEAD6D042345CCF52B5696CD8595E102057E7 "点击放大")

   若您具有自检报告通知功能，可勾选发送自检报告通知，若自检不通过将通过邮件和互动中心向您发送自检报告。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/IFjYUXnTQTe6nVBr2Q2Wqg/zh-cn_image_0000002763976082.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFB17AB6A86F91B5B45BCD585DD3963F382C9DA222EBBF5780584928BFEF4206 "点击放大")

   |参数|说明|
   |:-----|:----------------------------------------------------------------------------------------------------------------------------------------------------|
   |上架自检|* 选择"是"，将提交邀请测试并按照正式上架的审核要求自检，上架自检预计1天内完成。 * 选择"否"，将仅提交邀请测试审核，不进行正式上架自检。 * 上架自检不影响您邀请测试的上架结果。 * 一个应用仅支持同时存在一个上架自检中的任务，已存在上架自检任务时，再次创建邀请测试将不会展示上架自检选项。|
   |自检报告通知|仅自检不通过时有报告。|

10. "配置测试版本信息"完成，点击右上角"下一步"进入"选择测试用户"步骤。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/MhyA22GoQ8O0GtHCUTLsBw/zh-cn_image_0000002764135990.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=B902CB619EBA142AAFD85BE970A258B6C5A71064E31DEF7CF5C94923E80D9769 "点击放大")

    |参数|说明|
    |:---|:-----------------------------------------------------------------------------------|
    |测试用户|选择需要参加邀请测试的测试群组。测试群组不超过300个，参与的测试用户不超过10000个。 点击"管理测试用户"，还可快捷前往"测试用户"菜单新增、修改或删除测试群组。|

11. 选择测试群组，点击"提交审核"进入"发布测试版本"页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/JEwKsLcWRgmzphasz2dqRA/zh-cn_image_0000002763976072.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E9AA93BFFD40DDEF347712C75DD5C8F128FC20BAC62C6E3BB6BD8962EB292D9)

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/tpUXvxS6SnS9Q9njWpPuUw/zh-cn_image_0000002793374603.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFF0E2D63AB9034748465A12F5A8BADED6438743BA61FD92CD42B24309B7A7AB)

    |参数|说明|
    |:-----|:------------------------------------------------------------------------------------------------------------------|
    |版本状态|显示当前版本状态。|
    |版本分享链接|测试版本提交审核后，分享链接会显示在此处，该链接可直接打开AppGallery应用尝鲜的测试应用详情页。您可以通过分享链接邀请已录入测试群组的用户参与测试。测试版本审核通过后，支持通过分享链接拼接邀请码，邀请外部测试用户参与测试。|

12. 提交成功后，可在"测试版本列表"页面查看版本审核状态和上架自检结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/JLtTFxHSS92ZmMNklT_Fqw/zh-cn_image_0000002763976078.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=A68ACF3C3536EDD185061695BA89E4119B4A18679B6A606B4D422D97CF3C202B "点击放大")

    版本状态共包含以下几种：
    * 正在审核：测试版本提交成功之后的状态。您可以撤销审核，撤销审核后，版本状态变为"准备提交"。
    * 等待生效：审核通过后，还没到测试时间，状态为"等待生效"，下方展示测试时间。您可以手动停止测试，停止测试后，状态变为"已失效"。
    * 正在测试：审核通过后，到达测试时间，状态为"正在测试"，下方展示测试时间。您可以主动停止测试，停止测试后，状态变为"已失效"。
    * 审核不通过：测试版本审核驳回后，状态为"审核不通过"，状态旁会显示审核不通过的原因。
    * 已失效：开发者手动停止测试、华为运营后台停止测试、或者到达测试截止时间时，状态会变为"已失效"，状态旁会显示已失效的原因。

    上架自检结果共包含以下几种：
    * 自检中
    * 测试完成：自检存在中等问题，可能影响正式上架，建议修改
    * 上架自检不通过：自检存在严重问题，影响正式上架，必须修改
    * 上架自检通过

    当上架自检结果为"测试完成"或"上架自检不通过"时，您可点击"上架自检报告"按钮，查看详细的自检报告。（只提交预审检测的报告按钮为"查看报告"）

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/9ATAA6deSDW8mCd0e6rpOg/zh-cn_image_0000002763976070.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=920F6558E00B5092BDDF998FCD821ECB310D9F211D2A50497808C52EBEFCF4C2 "点击放大")

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/NZueSPlNTe-pTZ64qx9b9w/zh-cn_image_0000002763976056.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC844A22BEBB2C2E0AAFBFF56FD0C7D0AF15EB5679D77CF2C9EF5FF1F4F84B35 "点击放大")

    当创建了多个测试版本时，"测试版本列表"页面会将各测试版本按VersionName归类展示。
    * 未上传软件包的测试版本全部归类在"VersionName 未知"栏。
    * 上传软件包之后，HarmonyOS 开发者中心根据包VersionName将测试版本归类到对应的"VersionName"栏。例如，包VersionName为3.0.0的测试版本展示在"VersionName 3.0.0"栏。
    * 每个"VersionName"栏下展示各个测试版本的VersionCode和构建版本。**不允许两个在架测试版本的VersionName、VersionCode和构建版本完全一致。**

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/jD0u5p4xRoy5CE5iPjZZCA/zh-cn_image_0000002793374595.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=C875CE384E4CD7DAC87CAE11B3EE3BF1FBB0DACE8FA7DB3F754668E73FFD88E1)

    已失效状态的测试版本可批量删除，勾选需要删除的邀请测试版本后点击"批量删除"。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/5ljLM5PATwaJlxCbjhS0qA/zh-cn_image_0000002793374589.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=3530010B8E092FF7CD6A859BECC2F244986DE0BC1A06D57DFC1BAC0E9C2093F4)

## （可选）修改测试时间

当测试版本的状态为"等待生效"或"正在测试"时，您还可修改测试时间，如提前启动测试、延长测试时间等。

1. 在左侧导航栏选择"应用测试/元服务测试 > 测试版本列表"，进入"版本列表"页面，点击需要修改测试时间的测试版本。
2. 在"基础信息"栏，点击"测试时间"后的"修改"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/5NGXt90LSQ-O_YQY-lW64Q/zh-cn_image_0000002793454807.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=31EB4924FA8F5FCF1047EAAD14ACE8D158AAD977FBA924A250BD0AEF72B0979F)

3. 在弹出的"修改测试时间"窗口，选择新的测试开始时间和测试结束时间，点击"保存"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/9SzV2KudRc-szQgLKfJvgw/zh-cn_image_0000002793454831.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=385F9FF9F98938A01FEDD268DF564ACD65215100A6CA5672E20541DEBD728884)

   > 注意
   > * "正在测试"状态的测试版本不支持修改测试开始时间。
   > * 若将"等待生效"状态的测试版本的测试开始时间修改为当前时间之前，点击"保存"后，测试版本的状态会立即变为"正在测试"。
   > * 邀请测试最大有效期为90天，若测试时间已达90天，则无法再延长。

## （可选）增加测试群组

在左侧导航栏选择"应用测试/元服务测试 > 测试版本列表"，进入"测试版本列表"页面，进入对应测试版本"选择测试用户"页，点击添加按钮选择新增群组。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/mwSdDthTQN-uJmlt8Lyrpg/zh-cn_image_0000002793454823.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2717DF00AB2579101F4CCE9AC25DD664995DDF1C938EE5787D0CF2FE3A1B95E)

> 注意
>
> * "审核不通过"和"已失效"状态的测试版本不允许添加测试群组。
> * 群组只支持新增，不支持去除。

